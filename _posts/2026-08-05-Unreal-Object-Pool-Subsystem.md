---
title: "UE5 오브젝트 풀링 (DeveloperSettings, Subsystem, DataAsset)"
date: 2026-08-05 17:26:26 +0900
last_modified_at: 2026-11-27 10:15:00 +0900
description: ""
categories: [Unreal Engine, Architecture] #[upper, lower]
tags: [cpp, unreal, object_pool, subsystem, data_asset, optimization] #must be lower
math: true
mermaid: true
---

<br>

> 이 글은 **2026-08-04 ~ 2026-08-06**에 개인 Obsidian 학습 노트로 작성한 내용을 **2026-11-27**에 그대로 옮겨 게시한 글입니다.  
> 원본 작성 커밋: [0805_수업(범용 풀, 풀 정책) (2026-08-05) (`5042fcf`)](https://github.com/Garagekeeper/UnrealWikiObsidian/commit/5042fcf68e893ba8f4955eb034bbcafa4e02669e) · [0806_수업 (2026-08-06) (`f2c827b`)](https://github.com/Garagekeeper/UnrealWikiObsidian/commit/f2c827bd7d873129879fbc7c7c09f849a90f8b76)
{: .prompt-info }

<br>
## 2. 오브젝트 풀링
풀에 가용한 오브젝트가 없으면
- 리턴 안하기
- 생성하기
- 재활용하기

게임 인스턴스에서 풀을 관리하고 레벨이 바뀌면 리셋되는 방향으로 설계한다. GI, GM에 풀을 계속 늘리면 클래스가 비대해지고 이 현상은 별로 권장되지 않는다. 이번 수업에서는 서브시스템을 도입해서 오브젝트 풀링을 담당한다. 
풀에의해 관리될 액터들은 초기화 함수가 있어야하고 반납을 구현해야한다.

### Developer Settings
이 세팅? 모듈?을 통해서 오브젝트 풀링을 적용할 타입을 저장할 수 있다.
```cpp


#include "CoreMinimal.h"
#include "Engine/DeveloperSettings.h"
#include "ObjectPoolSettings.generated.h"

/**
 * 
 */

// Config = Game : 설정창의 Game 카테고리에 저장 (congif/DeafultGame.ini)
// DefaultConfig : 이 클래스 값이 기본 설정 (프로젝트 설정 원본 = Config 폴더의 ini에 저장)

UCLASS(Config = Game, DefaultConfig, meta = (DisplayName = "Object Pool Settings"))
class UNREAL_CPP_API UObjectPoolSettings : public UDeveloperSettings
{
	GENERATED_BODY()

public:
	// Config : 이 프로퍼티는 ini파일에 저장되고 불러와질 수 있다.
	// TSoftClassPtr : 타입에 대한 소프트 레퍼런스
	UPROPERTY(Config, EditAnyWhere, Category = "Pool Type")
	TSoftClassPtr<AActor> DamagePopupClass = nullptr;
	
};

```

위 코드에 의해서 다음과 같은 설정창 생성

![object_pool_settings_1](/assets/img/unreal/object-pool/object_pool_settings_1.webp)


### 서브 시스템 만들기
서브시스템은 만드는 순간 들어간다. (만드는 순간 적용된다는 말인듯)

```cpp

#include "CoreMinimal.h"
#include "Subsystems/GameInstanceSubsystem.h"
#include "ObjectPoolSubsystem.generated.h"

/**
 * 
 */
 
// 하나의 풀을 담당하는 구조체 
USTRUCT()
struct FActorPool
{
	GENERATED_BODY()

	UPROPERTY(Transient)
	TArray<TObjectPtr<AActor>> ReadyActors;

	// 실제 사용 중인 액터들
	UPROPERTY(Transient)
	TSet<TObjectPtr<AActor>> ActiveActors;
};

UCLASS()
class UNREAL_CPP_API UObjectPoolSubsystem : public UGameInstanceSubsystem
{
	GENERATED_BODY()
	
public:
	// 풀에서 액터를 가져오는 함수
	AActor* Spawn(AActor* InType, const FTransform& InTransForm);
	// 풀에 액터를 반납하는 함수
	void ReturnPool(AActor* InActor);

	// 서브시스템 초기화 함수
	virtual void Initialize(FSubsystemCollectionBase& Collection) override;
	// 특정 타입의 풀을 생성하는 함수
	void CreatePool(TSoftClassPtr<AActor> InActor);

protected:
	// 풀을 관리하는 해시 맵
	UPROPERTY(Transient)
	TMap<UClass*, FActorPool> PoolMap;

	// 풀 사용시 실제 생성될 클래스
	UPROPERTY(Transient)
	TMap<UClass*, TSubclassOf<AActor>> PoolableClass;

protected:

```

```cpp
#include "Framework/SubSystem/ObjectPoolSubsystem.h"
#include "Config/ObjectPoolSettings.h"
#include "Interface/Poolable.h"

AActor* UObjectPoolSubsystem::Spawn(AActor* InType, const FTransform& InTransForm)
{
	if (!IsValid(InType)) return nullptr;
	if (!GetWorld()) return nullptr;
	// 해당 액터가 클래스에 풀 맵에 없는 경우
	if (!PoolMap.Find(InType->GetClass()))
	{
		UE_LOG(LogTemp, Log, TEXT("This class can not ppoolable"));
		return nullptr;
	}

	// 해당 클래스의 UClass를 가져옴
	UClass* Target = InType->GetClass();
	AActor* Spawned = nullptr;


	// 해당 타입의 풀에서 사용 가능한 액터가 있으면
	if (PoolMap[Target].ReadyActors.Num() > 0)
	{
		// 풀에서 가져오기
		Spawned = PoolMap[Target].ReadyActors.Pop();
		Spawned->SetActorTransform(InTransForm);
	}
	// 해당 타입의 풀에 사용 가능한 액터가 없으면
	else
	{
		// 해당 타입이 풀링이 가능한 액터인지 확인
		if (PoolableClass.Contains(Target) && GetWorld())
		{
			// 생성을 위한 파라미터 설정
			FActorSpawnParameters SpawnParam;
			SpawnParam.Owner = nullptr;
			SpawnParam.ObjectFlags = RF_Transient;

			// 실제로 액터 소환
			Spawned = GetWorld()->SpawnActor<AActor>(PoolableClass[Target], InTransForm, SpawnParam);

#if WITH_EDITOR
			// 소환 성공시 아웃라이너의 Pool 폴더에 넣는다
			if (Spawned)
			{
				Spawned->SetFolderPath(FName("Pool"));
			}
#endif
		}
	}

	// 소환 성공시
	if (Spawned)
	{
		// Poolabel 인터페이스를 상속했다면
		if (Spawned->GetClass()->ImplementsInterface(UPoolable::StaticClass()))
		{
			// Spawn시 실행될 함수 실행
			IPoolable::Execute_Onspawn(Spawned);
			// 현재 소환된 액터에 기록록
			PoolMap[Target].ActiveActors.Add(Spawned);
		}
	}

	return Spawned;
}

void UObjectPoolSubsystem::ReturnPool(AActor* InActor)
{
	if (InActor)
	{

		// Poolabel 인터페이스를 상속했다면
		if (InActor->GetClass()->ImplementsInterface(UPoolable::StaticClass()))
		{
			// 반납시 실행될 함수 실행
			IPoolable::Execute_OnReturn(InActor);
		}

		// 대상의 타입을 가져옴
		UClass* Target = InActor->GetClass();
		
		// 사용중인 액터 목록에서 지우고, 풀에 넣는다.
		PoolMap[Target].ActiveActors.Remove(InActor);
		PoolMap[Target].ReadyActors.Add(InActor);
	}
}

void UObjectPoolSubsystem::Initialize(FSubsystemCollectionBase & Collection)
{
	Super::Initialize(Collection);

	const UObjectPoolSettings* Settings = GetDefault<UObjectPoolSettings>();
	if (Settings)
	{
		//if (Settings->DamagePopupClass.IsNull())
		//{
		//	DamagePopupClass = Settings->DamagePopupClass.LoadSynchronous();
		//}

		for (TSoftClassPtr<AActor> PClass : Settings->PoolableClass)
		{
			CreatePool(PClass);
		}
	}
}

void UObjectPoolSubsystem::CreatePool(TSoftClassPtr<AActor> InActor)
{
	UClass* InClass = InActor.Get();
	if (!PoolMap.Find(InClass))
	{
		
		PoolableClass.FindOrAdd(InClass, InActor.LoadSynchronous());
		PoolMap.FindOrAdd(InClass, FActorPool());
	}
}
```

### 실제 사용 예시
```cpp
	if (UGameInstance* GameInstance = GetGameInstance())
	{   
		// 서브시스템 호출 방법
		// 게임 인스턴스 에서 원하는 타입의 서브시스템을 가져온다
		UObjectPoolSubsystem* SubSystem = GameInstance->GetSubsystem<UObjectPoolSubsystem>();
		
		// UObjectPoolSubsystem을 통해서 액터 소환
		AActor* SpawnedActor = SubSystem->Spawn(DamagePopup->GetDefaultObject<AActor>(),PopupTransform->GetComponentTransform());
		
		// 소환된 액터 사용
		ADamagepopupActor* Popup = Cast<ADamagepopupActor>(SpawnedActor);
		if(Popup)
			Popup->OnPopupStart(Damage);
			
	}
	
```

<br>

## 1.  지난시간 실습 풀이
### 일반화된 오브젝트 풀 만들기
키를 `TSubClassOf<AActor>` 와 `UClass*`로 할때의 차이?
사실 `TSubClassOf<AActor>` 자체가 `UClass`를 래핑하는 함수라 어떤걸 써도 동일하게 동작한다. 하지만, 컴파일 타임의 타입 안정성을 위해서 `TSubClassOf<AActor>`을 쓰도록 하자.
### 2. 데이터 에셋을 통한 풀 시스템 구현

#### DataAsset 만들기

```cpp
#pragma once

#include "CoreMinimal.h"
#include "Engine/DeveloperSettings.h"
#include "Data/ObjectPoolDataAsset.h"
#include "ObjectPoolSettings.generated.h"

/**
 * 
 */

// Config = Game : 설정창의 Game 카테고리에 저장 (congif/DeafultGame.ini)
// DefaultConfig : 이 클래스 값이 기본 설정 (프로젝트 설정 원본 = Config 폴더의 ini에 저장)

UCLASS(Config = Game, DefaultConfig, meta = (DisplayName = "Object Pool Settings"))
class UNREAL_CPP_API UObjectPoolSettings : public UDeveloperSettings
{
	GENERATED_BODY()

public:
	// Config : 이 프로퍼티는 ini파일에 저장되고 불러와질 수 있다.
	// TSoftClassPtr : 타입에 대한 소프트 레퍼런스
	UPROPERTY(Config, EditAnyWhere, Category = "Pool Type")
	TArray<TSoftObjectPtr<UObjectPoolDataAsset>> PoolableDataAsset;
	
};
```


![object_pool_settings_2](/assets/img/unreal/object-pool/object_pool_settings_2.webp)


위의 코드를 통해서 프로젝트 세팅에 오브젝트 풀을 위한 섹션이 만들어지고 이를 활용할 수 있다. DataAsset은 풀링 대상의 타입, 초기 크기, 최대 크기, 풀링 정책을 정의하여 범용적인 오브젝트 풀을 만들 수 있도록 도움을 준다.
```cpp
#pragma once

#include "CoreMinimal.h"
#include "Engine/DataAsset.h"
#include "CommonHeader/ObjectPoolEnums.h"
#include "ObjectPoolDataAsset.generated.h"

/**
 * 
 */
UCLASS()
class UNREAL_CPP_API UObjectPoolDataAsset : public UPrimaryDataAsset
{
	GENERATED_BODY()
	
	
public:
	UPROPERTY(EditAnywhere, BlueprintReadOnly)
	TSoftClassPtr<AActor> ActorClass = nullptr;

	UPROPERTY(EditAnywhere, BlueprintReadOnly, meta = (ClampMin = "0"))
	int32 InitialSize;

	UPROPERTY(EditAnywhere, BlueprintReadOnly, meta = (ClampMin = "0"))
	int32 MaxSize;

	UPROPERTY(EditAnywhere, BlueprintReadOnly)
	EObjectPoolPolicy PoolPolicy = EObjectPoolPolicy::ForceGrow;
	
};
```


![object_pool_dataasset](/assets/img/unreal/object-pool/object_pool_dataasset.webp)

사진속 Data Asset은 위의 클래스를 상속받은 것으로 에디터에서 풀링정책을 쉽게 변경할 수 있다. 여기서 말하는 풀링 정책은 풀에 가용한 액터가 없고, 풀의 크기가 최대일때 처리를 말하는데 그게 3가지로 나뉜다
- 생성하지 않음
- 최대크기에 상관하지 않고 생성
- 가장 오래된 액터를 재사용

#### 데이터 에셋을 기반으로 풀 구조체 생성하기

데이터 에셋을 통해서 풀링 정책을 정의했다면 이제 실제 사용을 할 차례다. 저번 시간에는 하나의 액터 타입을 위한 풀을 만들었다. 이번에는 여러 액터가 사용할 수 있도록 풀 서브시스템을 수정한다. 먼저 Pool의 역할을 하는 ReadyActors, ActiveActors를 구조체로 분리해서 타입마다 자신의 고유한 풀을 가질 수 있도록 설계했다.

```cpp
#pragma once

#include "CoreMinimal.h"
#include "Subsystems/GameInstanceSubsystem.h"
#include "Data/ObjectPoolDataAsset.h"
#include "CommonHeader/ObjectPoolEnums.h"
#include "ObjectPoolSubsystem.generated.h"

USTRUCT(BlueprintType)
struct FActorPool
{
	GENERATED_BODY()
	FActorPool() {};
	FActorPool(int32 InInitialSize, int32 InMaxSize, EObjectPoolPolicy InPolicy) 
		:InitialSize(InInitialSize), MaxSize(InMaxSize), Policy(InPolicy){}

	UPROPERTY(Transient)
	TArray<TObjectPtr<AActor>> ReadyActors;

	// 실제 사용 중인 액터들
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
	//template<typename T>
	UFUNCTION(BlueprintCallable)
	//AActor* Spawn(AActor* InType, const FTransform& InTransForm);
	AActor* Spawn(TSubclassOf<AActor> InType, const FTransform& InTransForm);

	void SpawnActorToWorld(TSubclassOf<AActor> Target, AActor*& Spawned, const FTransform& InTransForm);

	template<typename T>
	T* Spawn(TSubclassOf<T> InType, const FTransform& InTransForm)
	{
		return Cast<T>(Spawn(TSubclassOf<AActor>(InType), InTransForm));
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
	
	void CreatePool(const UObjectPoolDataAsset* InADaata);

	UFUNCTION(BlueprintCallable)
	bool RegisterPoolDataAsset(const UObjectPoolDataAsset* InDataAsset, bool bWarmUp = false);
	UFUNCTION(BlueprintCallable)
	bool UnregisterPoolDataAsset(const UObjectPoolDataAsset* InDataAsset);

protected:
	UPROPERTY(Transient)
	TMap<TSubclassOf<AActor>, FActorPool> PoolMap;
};

```


설계를 알맞게 했다면 이제 설계를 통해서 실제 풀을 생성한다. 서브 시스템의 초기화 단계에서 데이터 에셋을담은 디벨로퍼 세팅을 불러온다. 디벨로퍼 세팅에는 앞서 말한 데이터에셋을 담은 배열이 들어있는데 내부의 데이터 에셋은 `TSoftObjecPtr`타입 이므로 명시적으로 로딩을 하고 넘어간다. 로딩한 에셋을 기반으로 풀을 생성하면서 초기 크기, 최대 크기, 정책등을 정해준다.

```cpp
void UObjectPoolSubsystem::Initialize(FSubsystemCollectionBase& Collection)
{
	Super::Initialize(Collection);

	const UObjectPoolSettings* Settings = GetDefault<UObjectPoolSettings>();
	if (Settings)
	{
		//Settings 내부의 데이터에셋 Tarray를 순회
		for (const TSoftObjectPtr<UObjectPoolDataAsset>& DataAsset : Settings->PoolableDataAsset)
		{
			// 데이터 에셋이 없으면 건너뜀
			if (DataAsset.IsNull()) continue;
			
			// 데이터 에셋을 로딩(SoftObjectPtr)
			TObjectPtr<UObjectPoolDataAsset> LoadedDataAsset = DataAsset.LoadSynchronous();
			// 데이터 에셋을 기반으로 풀 생성
			CreatePool(LoadedDataAsset);
			//PoolMap.FindOrAdd(LoadedDataAsset->ActorClass.LoadSynchronous());
		}
	}
}

void UObjectPoolSubsystem::CreatePool(const UObjectPoolDataAsset* LoadedDataAsset)
{

	// 데이터 에셋 내부에서 풀링할 타입을 불러옴
	TSubclassOf<AActor> InClass = LoadedDataAsset->ActorClass.LoadSynchronous();
	
	// 해당 타입의 풀이 이미 있으면, 지우고 시작
	if (PoolMap.Find(InClass))
	{
		ClearPool(InClass);
	}

	// 새로운 풀을 만들고, 맵에 등록
	PoolMap.FindOrAdd(InClass, 
		FActorPool(LoadedDataAsset->InitialSize, LoadedDataAsset->MaxSize, LoadedDataAsset->PoolPolicy));

}
```


#### 풀을 사용한 Spawn

풀의 로직은 지난 코드와 크게 다르지는 않지만 호출자가 소환할 액터를 전달하는 방식으로 변경 되었다. 소환할 액터를 전달하면 ReadyActor 즉 Pool에 가용한 자원이 있으면 Pool에서 받아오고 그렇지 않은 경우는 새롭게 생성하는게 저번시간의 방식이었다. 이번에는 정의한 풀링 정책을 기반으로 새롭게 액터를 생성한다. Pool의 크기가 설정한 최대 사이즈보다 작다면 그냥 새로 만들면 된다. 아래에서 이야기하는 정책들은 풀이 꽉 찼을때를 의미한다.

먼저 ReuseOldest의 경우 가장 오래된 액터를 재사용하는 정책이다. 이를 위해서는 가장 오래된 액터가 어떤 것인지 구분할 기준이 필요했다. 다른 여러 방법들이 있겠지만 가장 먼저 떠오른 방법은 액터를 Pool에서 받아올 때 일종의 TimeStamp를 찍어서 기록하는 것이었다. 물론 풀의 사이즈가 커지고 액터들이 많아지면 가장 오래된 TimeStamp를 찾는데 많은 시간을 쓰겠지만 제일 간단하기도 하고 무엇보다 다른 방법은 떠오르지 않았다. (0806 수업을 듣고 다른 방법이 있는지 알아보자) 현재 사용중인 액터들을 순회하며 타임 스탬프를 보고 가장 오래된 타임 스탬프를 가진 액터를 소환한 액터로 간주하고 위치만 초기화 해주면 마무리된다.

DoNotSpawn은 말그대로 소환하지 않는 정책이다. 자원이 한정적인 환경에서 사용할 듯 하다.

ForceGrow은 최대크기는 상관하지 않고 요청이 들어오는대로 계속 만들어준다. 저번 시간에 사용한 방식이다.

```cpp

// InType 타입의 액터를 소환시도하는 함수
AActor* UObjectPoolSubsystem::Spawn(TSubclassOf<AActor> InType, const FTransform& InTransForm)
{
	if (!InType) return nullptr;
	if (!GetWorld()) return nullptr;
	if (!PoolMap.Find(InType))
	{
		UE_LOG(LogTemp, Log, TEXT("This class can not ppoolable"));
		return nullptr;
	}

	AActor* Spawned = nullptr;

	// 풀에 대기중인 액터가 있으면(풀에 가용한 액터가 있으면)
	if (PoolMap[InType].ReadyActors.Num() > 0)
	{
		// 풀에서 받아와서 반환해준다
		Spawned = PoolMap[InType].ReadyActors.Pop();
		Spawned->SetActorTransform(InTransForm, false, nullptr, ETeleportType::TeleportPhysics);

	}
	// 풀에 대기중인 액터가 없으며면!
	else
	{
		// 정책에 따라서 분기한다.
		switch (PoolMap[InType].Policy)
		{
			// 재사용 정책
			case EObjectPoolPolicy::ReUseOldest:
				// 현재 사용중인 액터가 설정된 최대 크기보다 같거나 크면
				if (PoolMap[InType].ActiveActors.Num() >= PoolMap[InType].MaxSize)
				{
					// 가장 오래된 액터를 찾는다
					// 타임 스탬프 기반 탐색
					TObjectPtr<AActor> Oldest = nullptr;
					double MinVal = GetWorld()->GetTimeSeconds();
					
					// 해당 타입의 풀을 순회
					for (auto& [Key, Val] : PoolMap[InType].ActiveActors)
					{
						if (Val < MinVal)
						{
							Oldest = Key;
							MinVal = Val;
						}
					}

					// 가장 오래된 액터를 반환
					Spawned = Oldest;
					Spawned->SetActorTransform(InTransForm, false, nullptr, ETeleportType::TeleportPhysics);
					UE_LOG(LogTemp, Log, TEXT("%s, Reused by ReUseOldest"), *(InType->GetName()));
				}
				else
				{
					// 풀에 대기중인 액터는 없지만 사이즈가 설정한 최댓값보다 작은 경우
					// 그냥 소환한다.
					SpawnActorToWorld(InType, Spawned, InTransForm);
				}
				break;

				//소환하지 않는 정책
			case EObjectPoolPolicy::DoNotSpawn:
				if (PoolMap[InType].ActiveActors.Num() < PoolMap[InType].MaxSize)
				{
					SpawnActorToWorld(InType, Spawned, InTransForm);
				}
				else
				{
					UE_LOG(LogTemp, Log, TEXT("%s, Not Spawned by DoNotSpawn"), *(InType->GetName()));
				}

				break;
				
				// 상관없이 늘리는 정책책
			case EObjectPoolPolicy::ForceGrow:
				if (PoolMap[Target].ActiveActors.Num() >= PoolMap[InType].MaxSize)
					UE_LOG(LogTemp, Log, TEXT("%s, Spawned by ForceGrow"), *(InType->GetName()));
				SpawnActorToWorld(InType, Spawned, InTransForm);
				break;
			default:
				break;
		}

	}

	// 소환된 액터(진짜 생성, 풀에서 받아옴, 재활용 함 등)가 있으면
	if (Spawned)
	{
		// 해당 액터가 풀러블 인터페이스를 상속 받았는지 확인하고
		// 소환시 이벤트 호출
		if (Spawned->GetClass()->ImplementsInterface(UPoolable::StaticClass()))
		{
			IPoolable::Execute_Onspawn(Spawned);
		}

		else
		{
			// 일반 액터의 경우 그냥 화면에만 안보이게
			Spawned->SetActorHiddenInGame(false);
			Spawned->SetActorTickEnabled(true);
			Spawned->SetActorEnableCollision(true);
		}

		// 해당 타입의 풀에 등록
		PoolMap[InType].ActiveActors.Add(Spawned, GetWorld()->GetTimeSeconds());
	}

	return Spawned;
}


// 사용이 끝난 액터를 풀에 반환
void UObjectPoolSubsystem::ReturnPool(AActor* InActor)
{
	if (!InActor) return;
	UClass* Target = InActor->GetClass();

	if (!PoolMap.Find(Target)) return;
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

	// 사용중인 액터 목록에서 지우고 대기중에 액터 목록으로 이동
	PoolMap[Target].ActiveActors.Remove(InActor);
	PoolMap[Target].ReadyActors.Add(InActor);

}
```


#### Warmup

오브젝트 풀을 사용하면서 미리 풀에 액터를 채워놓지 않는다면 오브젝트 풀의 장점을 반만 사용하는 것이다. 오브젝트 풀은 반복적인 소환 삭제를 줄여서 메모리 파편화 혹은 성능의 개선을 기대하는데 미리 채워놓지 않으면 어느정도 풀이 채워지기 전까지는 풀의 역할을 하지 못한다. 탄막 게임을 예시로 들면 로딩 시에 액터를 미리 100개 풀에 채워 넣으면 로딩이 조금 오래 걸릴 지언정 게임에서 풀의 장점을 적극 활용하게 된다. 반면 풀을 미리 채워놓지 않는다면 적절한 액터의 개수가 되기까지 계속해서 새로 생성하게 되고 인게임 상에서 프레임 드랍의 원인이 될 수 있다. 게이머 입장에서 봐도 게임에서 프레임 드랍이 발생하는 것 보다는 로딩이 조금 더 걸리는 편이 낫다.
우리가 만든 서브 시스템에서는 Initailize할때 Warmup을 할 수 없다는 것에 주의해야 한다. `ObjectPoolSubSystem`은 게임 인스턴스의 서브시스템이기 때문에 Initailize시점에 World가 없다. Actor를 소환하려면 World가 있어야하기 때문에 이 타이밍에는 할 수 없고 게임모드의 `BeginPlay()` 등에서 실행하자.

```cpp

void UObjectPoolSubsystem::WarmUpAll()
{
	for (auto& [Key, _] : PoolMap)
	{
		WarmUp(Key);
	}
}

// 풀에 액터를 미리 채워주는 함수
void UObjectPoolSubsystem::WarmUp(TSubclassOf<AActor> InClass)
{
	if (FActorPool* Pool = PoolMap.Find(InClass))
	{
		// 눈에 보이지 않는 곳으로 소환
		FTransform Init(FVector::DownVector * 10000.0f);
		TArray<AActor*> SpawnedArray;
		// 초기 사이즈 만큼 생성
		for (int i = 0; i < Pool->InitialSize; i++)
		{
			AActor* Spawned = Spawn(InClass, Init);
			SpawnedArray.Add(Spawned);
		}
		
		// 생성되서 사용중인 액터 목록으로 들어간 상태이므로
		// 반환처리
		for (auto SpawnedActor : SpawnedArray)
		{
			ReturnPool(SpawnedActor);
		}
	}
}
```


#### Deinitialize
데이터 에셋을 통해서 풀을 생성하고 warmup 하는 것도 중요하지만, 적절하게 삭제하는 것 또한 중요하다. 레벨이 바뀌거나 하는 경우에 사용하지 않는 풀들을 삭제해서 자원 사용을 줄여보자.

```cpp
void UObjectPoolSubsystem::Deinitialize()
{
	ClearAllPools();
	Super::Deinitialize();
}

void UObjectPoolSubsystem::ClearAllPools()
{
	for (auto& [Key, _] : PoolMap)
	{
		ClearPool(Key);
	}
	PoolMap.Empty();
}

// 해당 타입의 풀을 삭제하는 함수
void UObjectPoolSubsystem::ClearPool(TSubclassOf<AActor> InClass)
{
	if (!InClass) return;
	if (FActorPool* Pool = PoolMap.Find(InClass))
	{
		// 대기중인 액터들 삭제
		for (AActor* Actor : Pool->ReadyActors)
		{
			if (IsValid(Actor)) Actor->Destroy();
		}
		
		// ReadyActor 지우기
		Pool->ReadyActors.Empty();
		
		// 사용중인 액터들 삭제
		for (auto& [Key,_] : Pool->ActiveActors)
		{
			if (IsValid(Key)) Key->Destroy();
		}
		// ActiveActors 지우기
		Pool->ActiveActors.Empty();
		
		// 해당 타입의 풀을 맵에서 지우기
		// 원래 여기서 문제가 발생해야하는데, ClearAllPools에서 반복자를 통해서 돌고 있으니까는.....
		PoolMap.Remove(InClass);
	}
}
```

## 4. 기타 팁
- rangefor 순회중 중간 내용 변경되면 터짐
- UENUM() 을 BP에서도 사용하려면 타입은 uint8로 해주자
	```cpp
	UENUM(BlueprintType)
enum class EObjectPoolPolicy : uint8
{
		DoNotSpawn		UMETA(ToolTip = "더 이상 생성하지 않음"),
		ForceGrow		UMETA(ToolTip = "사이즈 무시하고 강제 생성"),
		ReUseOldest		UMETA(ToolTip = "가장 오래된 액터 재사용")
}};
	```

<br>

## 풀 정책 구현하기
나의 방식은 사용중인 액터 목록을 맵으로 만들어서 키를 객체, value를 시간으로 저장해서 시간을 기준으로 오래된 액터를 판별해서 반환
수업 내용의 경우 연결리스트로 추가적인 추가적인 정보를 저장. 기본적으로 큐와 비슷하게 사용하는데 중간 삭제를 빠르게 하기 위해서 Map을 추가적으로 생성해서 매핑. 이 경우 기본적으로는 풀에서 꺼내온 액터를 Tail에 삽입하기 때문에 가장 오래된 Actor는 Head에서 가져오면 된다. 하지만 중간에 있는 액터가 먼저 return 혹은 삭제될 수 있기 때문에 빠른 탐색을 위해서 Map에 키를 액터로, 값을 연결리스트의 노드로 매핑해 해당 액터를 리스트에서 빠르게 찾아온다.
