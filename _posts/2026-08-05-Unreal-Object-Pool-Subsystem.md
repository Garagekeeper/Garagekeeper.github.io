---
title: "UE5 범용 오브젝트 풀(Object Pool) 설계: DeveloperSettings, Subsystem, DataAsset"
date: 2026-08-05 17:26:26 +0900
last_modified_at: 2026-11-27 09:55:00 +0900
description: "GameInstanceSubsystem과 DeveloperSettings, PrimaryDataAsset을 조합해 풀링 정책·WarmUp·해제까지 갖춘 범용 액터 오브젝트 풀을 구현한 정리"
categories: [Unreal Engine, Architecture] #[upper, lower]
tags: [cpp, unreal, object_pool, subsystem, data_asset, optimization] #must be lower
math: true
mermaid: true
---

<br>

> 이 글은 **2026-08-04 ~ 2026-08-06**에 개인 Obsidian 학습 노트로 작성한 내용을 **2026-11-27**에 블로그 양식으로 다듬어 옮긴 글입니다.  
> 원본 작성 커밋: [0805_수업(범용 풀, 풀 정책) (2026-08-05) (`5042fcf`)](https://github.com/Garagekeeper/UnrealWikiObsidian/commit/5042fcf68e893ba8f4955eb034bbcafa4e02669e) · [0806_수업 (2026-08-06) (`f2c827b`)](https://github.com/Garagekeeper/UnrealWikiObsidian/commit/f2c827bd7d873129879fbc7c7c09f849a90f8b76)
{: .prompt-info }

# 개요

데미지 팝업이나 탄막, 드롭 아이템처럼 짧은 시간에 반복적으로 생성되고 사라지는 액터를 매번 `SpawnActor()` / `Destroy()`로 처리하면 메모리 할당·해제와 GC 부담으로 프레임 드랍이 생기기 쉽다.

이때 풀 관리 로직을 `GameInstance`나 `GameMode`에 직접 넣기 시작하면 클래스가 금방 비대해진다. 대신 언리얼이 제공하는 **`UGameInstanceSubsystem` + `UDeveloperSettings` + `UPrimaryDataAsset`** 조합으로 독립적이고 데이터 기반인 범용 오브젝트 풀을 구성할 수 있다.

```mermaid
flowchart LR
  S["UDeveloperSettings<br/>(프로젝트 설정 ini)"] --> DA["UObjectPoolDataAsset<br/>(타입 / 초기·최대 크기 / 정책)"]
  DA --> SUB["UObjectPoolSubsystem<br/>(TMap&lt;TSubclassOf&lt;AActor&gt;, FActorPool&gt;)"]
  SUB --> A["ReadyActors / ActiveActors<br/>(IPoolable 인터페이스 호출)"]
```

<br>

# 1. `UDeveloperSettings`와 `UPrimaryDataAsset`로 설정 분리

## 풀 정책과 DataAsset 정의

풀에 대기 중인 액터가 없고 이미 최대 크기(`MaxSize`)에 도달했을 때 어떻게 동작할지 세 가지 정책으로 나눴다.

* **`DoNotSpawn`**: 더 이상 생성하지 않고 `nullptr` 반환 (자원 제한 환경)
* **`ForceGrow`**: 최대 크기를 넘기더라도 강제로 새로 생성
* **`ReUseOldest`**: 현재 사용 중인 액터 중 가장 오래된 액터를 회수해 재사용

```cpp
// ObjectPoolEnums.h
UENUM(BlueprintType)
enum class EObjectPoolPolicy : uint8
{
	DoNotSpawn   UMETA(ToolTip = "더 이상 생성하지 않음"),
	ForceGrow    UMETA(ToolTip = "사이즈 무시하고 강제 생성"),
	ReUseOldest  UMETA(ToolTip = "가장 오래된 액터 재사용")
};
```

> 블루프린트에 노출할 `UENUM(BlueprintType)`은 기반 타입을 `uint8`로 지정해야 한다.

이 정책과 풀링 대상 클래스를 `UPrimaryDataAsset`에 담아두면 에디터에서 타입별 풀 설정을 에셋 단위로 관리할 수 있다.

```cpp
// ObjectPoolDataAsset.h
UCLASS()
class UNREAL_CPP_API UObjectPoolDataAsset : public UPrimaryDataAsset
{
	GENERATED_BODY()

public:
	UPROPERTY(EditAnywhere, BlueprintReadOnly)
	TSoftClassPtr<AActor> ActorClass = nullptr;

	UPROPERTY(EditAnywhere, BlueprintReadOnly, meta = (ClampMin = "0"))
	int32 InitialSize = 0;

	UPROPERTY(EditAnywhere, BlueprintReadOnly, meta = (ClampMin = "0"))
	int32 MaxSize = 0;

	UPROPERTY(EditAnywhere, BlueprintReadOnly)
	EObjectPoolPolicy PoolPolicy = EObjectPoolPolicy::ForceGrow;
};
```

![Object Pool DataAsset](/assets/img/unreal/object_pool_dataasset.webp)

## `UDeveloperSettings`로 프로젝트 세팅에 노출

`UDeveloperSettings`를 상속받고 `Config = Game, DefaultConfig`를 지정하면 프로젝트 세팅 창에 전용 섹션이 자동으로 생기며, 설정 값이 `Config/DefaultGame.ini`에 저장된다.

```cpp
// ObjectPoolSettings.h
UCLASS(Config = Game, DefaultConfig, meta = (DisplayName = "Object Pool Settings"))
class UNREAL_CPP_API UObjectPoolSettings : public UDeveloperSettings
{
	GENERATED_BODY()

public:
	UPROPERTY(Config, EditAnywhere, Category = "Pool Type")
	TArray<TSoftObjectPtr<UObjectPoolDataAsset>> PoolableDataAsset;
};
```

![Object Pool Project Settings](/assets/img/unreal/object_pool_settings.webp)

<br>

# 2. `UObjectPoolSubsystem` 구조

`UGameInstanceSubsystem`을 상속하면 별도의 등록 코드 없이 게임 인스턴스 생성 시 자동으로 서브시스템이 생성되고, `GetGameInstance()->GetSubsystem<UObjectPoolSubsystem>()`으로 어디서나 접근할 수 있다.

타입별 풀 컨테이너(`FActorPool`)를 `TMap<TSubclassOf<AActor>, FActorPool>`로 관리한다. (`UClass*` 대신 `TSubclassOf<AActor>`를 쓰면 컴파일 타임에 `AActor` 파생 타입임을 보장받을 수 있다.)

```cpp
// ObjectPoolSubsystem.h
USTRUCT(BlueprintType)
struct FActorPool
{
	GENERATED_BODY()

	FActorPool() {}
	FActorPool(int32 InInitialSize, int32 InMaxSize, EObjectPoolPolicy InPolicy)
		: InitialSize(InInitialSize), MaxSize(InMaxSize), Policy(InPolicy) {}

	// 대기 중인 액터 목록
	UPROPERTY(Transient)
	TArray<TObjectPtr<AActor>> ReadyActors;

	// 현재 활성화된 액터 목록 (액터 -> 스폰 시각)
	UPROPERTY(Transient)
	TMap<TObjectPtr<AActor>, double> ActiveActors;

	UPROPERTY(Transient)
	int32 InitialSize = 0;

	UPROPERTY(Transient)
	int32 MaxSize = 0;

	UPROPERTY(Transient)
	EObjectPoolPolicy Policy = EObjectPoolPolicy::ForceGrow;
};

UCLASS()
class UNREAL_CPP_API UObjectPoolSubsystem : public UGameInstanceSubsystem
{
	GENERATED_BODY()

public:
	UFUNCTION(BlueprintCallable)
	AActor* Spawn(TSubclassOf<AActor> InType, const FTransform& InTransform);

	template<typename T>
	T* Spawn(TSubclassOf<T> InType, const FTransform& InTransform)
	{
		return Cast<T>(Spawn(TSubclassOf<AActor>(InType), InTransform));
	}

	void ReturnPool(AActor* InActor);

	virtual void Initialize(FSubsystemCollectionBase& Collection) override;
	virtual void Deinitialize() override;

	UFUNCTION(BlueprintCallable)
	void WarmUpAll();
	void WarmUp(TSubclassOf<AActor> InClass);

	UFUNCTION(BlueprintCallable)
	void ClearAllPools();
	void ClearPool(TSubclassOf<AActor> InClass);

protected:
	void CreatePool(const UObjectPoolDataAsset* InData);
	void SpawnActorToWorld(TSubclassOf<AActor> Target, AActor*& Spawned, const FTransform& InTransform);

protected:
	UPROPERTY(Transient)
	TMap<TSubclassOf<AActor>, FActorPool> PoolMap;
};
```

<br>

# 3. 초기화, Spawn, Return 구현

## `Initialize()`: 설정 로드 및 풀 메타 생성

`Initialize()`에서는 `GetDefault<UObjectPoolSettings>()`로 설정을 가져와 `TSoftObjectPtr` 데이터 에셋을 로드하고 `PoolMap`에 각 타입의 `FActorPool` 항목을 등록한다.

```cpp
void UObjectPoolSubsystem::Initialize(FSubsystemCollectionBase& Collection)
{
	Super::Initialize(Collection);

	const UObjectPoolSettings* Settings = GetDefault<UObjectPoolSettings>();
	if (!Settings) return;

	for (const TSoftObjectPtr<UObjectPoolDataAsset>& DataAsset : Settings->PoolableDataAsset)
	{
		if (DataAsset.IsNull()) continue;

		if (UObjectPoolDataAsset* LoadedDataAsset = DataAsset.LoadSynchronous())
		{
			CreatePool(LoadedDataAsset);
		}
	}
}

void UObjectPoolSubsystem::CreatePool(const UObjectPoolDataAsset* LoadedDataAsset)
{
	TSubclassOf<AActor> InClass = LoadedDataAsset->ActorClass.LoadSynchronous();
	if (!InClass) return;

	if (PoolMap.Contains(InClass))
	{
		ClearPool(InClass);
	}

	PoolMap.FindOrAdd(
		InClass,
		FActorPool(LoadedDataAsset->InitialSize, LoadedDataAsset->MaxSize, LoadedDataAsset->PoolPolicy)
	);
}
```

<br>

## `Spawn()`과 풀링 정책 분기

대기 중인 `ReadyActors`가 있으면 꺼내 위치만 갱신하고, 비어 있으면 설정된 `Policy`에 따라 분기한다.
실제 활성화/비활성화 처리는 `UPoolable` 인터페이스를 구현한 액터라면 `IPoolable::Execute_OnSpawn()` / `Execute_OnReturn()`을 호출하고, 일반 액터라면 Hidden·Tick·Collision 토글로 기본 처리한다.

```cpp
AActor* UObjectPoolSubsystem::Spawn(TSubclassOf<AActor> InType, const FTransform& InTransform)
{
	if (!InType || !GetWorld()) return nullptr;

	FActorPool* Pool = PoolMap.Find(InType);
	if (!Pool)
	{
		UE_LOG(LogTemp, Log, TEXT("This class is not poolable."));
		return nullptr;
	}

	AActor* Spawned = nullptr;

	if (Pool->ReadyActors.Num() > 0)
	{
		Spawned = Pool->ReadyActors.Pop();
		Spawned->SetActorTransform(InTransform, false, nullptr, ETeleportType::TeleportPhysics);
	}
	else
	{
		switch (Pool->Policy)
		{
		case EObjectPoolPolicy::ReUseOldest:
			if (Pool->ActiveActors.Num() >= Pool->MaxSize)
			{
				TObjectPtr<AActor> Oldest = nullptr;
				double MinTime = GetWorld()->GetTimeSeconds();

				for (auto& [ActorKey, SpawnTime] : Pool->ActiveActors)
				{
					if (SpawnTime < MinTime)
					{
						Oldest = ActorKey;
						MinTime = SpawnTime;
					}
				}

				Spawned = Oldest;
				if (Spawned)
				{
					Spawned->SetActorTransform(InTransform, false, nullptr, ETeleportType::TeleportPhysics);
				}
			}
			else
			{
				SpawnActorToWorld(InType, Spawned, InTransform);
			}
			break;

		case EObjectPoolPolicy::DoNotSpawn:
			if (Pool->ActiveActors.Num() < Pool->MaxSize)
			{
				SpawnActorToWorld(InType, Spawned, InTransform);
			}
			break;

		case EObjectPoolPolicy::ForceGrow:
			SpawnActorToWorld(InType, Spawned, InTransform);
			break;
		}
	}

	if (Spawned)
	{
		if (Spawned->GetClass()->ImplementsInterface(UPoolable::StaticClass()))
		{
			IPoolable::Execute_OnSpawn(Spawned);
		}
		else
		{
			Spawned->SetActorHiddenInGame(false);
			Spawned->SetActorTickEnabled(true);
			Spawned->SetActorEnableCollision(true);
		}

		Pool->ActiveActors.Add(Spawned, GetWorld()->GetTimeSeconds());
	}

	return Spawned;
}
```

### `ReUseOldest` 구현 방식 비교: Timestamp 순회 vs Linked List + Map

가장 오래된 액터를 찾는 방법은 크게 두 가지로 비교해 볼 수 있다.

| 방식 | 자료구조 | 가장 오래된 액터 탐색 | 중간 반납(`ReturnPool`) | 특징 |
|---|---|---|---|---|
| **Timestamp 맵** | `TMap<AActor*, double>` | `O(N)` 전체 순회 | `O(1)` | 구현이 매우 단순, 풀 크기가 작으면 충분 |
| **연결 리스트 + 맵** | Doubly Linked List + `TMap<AActor*, Node*>` | **`O(1)`** (Head 꺼내기) | **`O(1)`** (Map으로 노드 찾아 제거) | LRU 캐시 구조와 동일, 대규모 풀에 유리 |

활성화된 액터를 리스트의 Tail에 넣고, 중간에 반납되는 액터는 `Map`에서 노드 포인터를 찾아 `O(1)`로 제거하면, 가장 오래된 액터는 항상 리스트의 Head에 유지된다.

<br>

## `ReturnPool()`

```cpp
void UObjectPoolSubsystem::ReturnPool(AActor* InActor)
{
	if (!InActor) return;

	FActorPool* Pool = PoolMap.Find(InActor->GetClass());
	if (!Pool) return;

	if (InActor->GetClass()->ImplementsInterface(UPoolable::StaticClass()))
	{
		IPoolable::Execute_OnReturn(InActor);
	}
	else
	{
		InActor->SetActorHiddenInGame(true);
		InActor->SetActorTickEnabled(false);
		InActor->SetActorEnableCollision(false);
	}

	Pool->ActiveActors.Remove(InActor);
	Pool->ReadyActors.Add(InActor);
}
```

> 풀에서 액터를 꺼내 재사용할 때는 이전 사용 시 남아 있던 상태(체력, 타이머, 속도, 이펙트 등)가 남지 않도록 `OnSpawn` / `OnReturn`에서 초기화를 철저히 해야 한다.

<br>

# 4. WarmUp과 Deinitialize 주의점

## 왜 `Initialize()`에서 `WarmUp()`을 하면 안 될까?

오브젝트 풀을 만들어 두고 미리 채워두지 않으면, 게임 시작 직후 풀이 채워지는 동안 계속 `SpawnActor()`가 호출되어 결국 인게임 프레임 드랍이 발생한다. 차라리 로딩 시점에 `InitialSize`만큼 미리 생성해 두는(`WarmUp`) 편이 낫다.

단, `UObjectPoolSubsystem`은 **`UGameInstanceSubsystem`**이기 때문에 `Initialize()` 시점에는 아직 `UWorld`가 존재하지 않는다. 액터 스폰에는 월드가 필수이므로 `WarmUpAll()`은 **`GameMode::BeginPlay()`** 같은 월드 준비 이후 시점에 호출해야 한다.

```cpp
void UObjectPoolSubsystem::WarmUp(TSubclassOf<AActor> InClass)
{
	if (FActorPool* Pool = PoolMap.Find(InClass))
	{
		FTransform HiddenTransform(FVector::DownVector * 10000.0f);
		TArray<AActor*> SpawnedArray;
		SpawnedArray.Reserve(Pool->InitialSize);

		for (int32 i = 0; i < Pool->InitialSize; ++i)
		{
			if (AActor* Spawned = Spawn(InClass, HiddenTransform))
			{
				SpawnedArray.Add(Spawned);
			}
		}

		for (AActor* SpawnedActor : SpawnedArray)
		{
			ReturnPool(SpawnedActor);
		}
	}
}
```

## `ClearAllPools()` 순회 중 `Remove` 주의

범위 기반 `for` 루프(`for (auto& [Key, _] : PoolMap)`)로 `PoolMap`을 순회하는 도중에 `ClearPool(Key)` 안에서 `PoolMap.Remove(Key)`를 호출하면 **반복자 무효화(Iterator Invalidation)**로 크래시가 날 수 있다.

따라서 `ClearAllPools()`에서는 각 풀 내부의 액터들만 정리한 뒤 루프가 끝난 다음 `PoolMap.Empty()`를 호출하거나, 키 배열을 복사해서 순회하는 방식으로 안전하게 정리해야 한다.

```cpp
void UObjectPoolSubsystem::ClearAllPools()
{
	for (auto& [Key, Pool] : PoolMap)
	{
		for (AActor* Actor : Pool.ReadyActors)
		{
			if (IsValid(Actor)) Actor->Destroy();
		}
		Pool.ReadyActors.Empty();

		for (auto& [ActiveActor, _] : Pool.ActiveActors)
		{
			if (IsValid(ActiveActor)) ActiveActor->Destroy();
		}
		Pool.ActiveActors.Empty();
	}

	PoolMap.Empty();
}
```

<br>

# 정리

* `UDeveloperSettings` + `UPrimaryDataAsset` + `UGameInstanceSubsystem`을 조합하면 `GameInstance`를 오염시키지 않으면서 에디터 친화적인 범용 오브젝트 풀을 만들 수 있다.
* `UGameInstanceSubsystem::Initialize()` 시점에는 월드가 없으므로 `WarmUp`은 `GameMode::BeginPlay()` 등 월드 생성 이후에 호출한다.
* `ReUseOldest` 정책에서 풀이 커진다면 Timestamp 순회(`O(N)`) 대신 연결 리스트 + 해시맵(`O(1)`) 구조로 확장할 수 있다.
