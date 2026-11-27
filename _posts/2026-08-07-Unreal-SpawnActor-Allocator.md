---
title: "SpawnActor()에서 메모리 할당까지: UE5 액터 생성과 PersistentLinearAllocator"
date: 2026-08-07 17:31:13 +0900
last_modified_at: 2026-11-27 09:55:00 +0900
description: "UWorld::SpawnActor<T> 호출이 NewObject, StaticAllocateObject, FUObjectAllocator를 거쳐 Linear Allocator로 메모리를 할당받는 과정을 엔진 코드로 추적한 정리"
categories: [Unreal Engine, Memory] #[upper, lower]
tags: [cpp, unreal, spawn_actor, memory_management, allocator] #must be lower
math: true
mermaid: true
---

<br>

> 이 글은 **2026-08-07**에 개인 Obsidian 학습 노트로 작성한 내용을 **2026-11-27**에 블로그 양식으로 다듬어 옮긴 글입니다.  
> 원본 작성 커밋: [SpawnActor의 동작 원리 (2026-08-07) (`bc26f07`)](https://github.com/Garagekeeper/UnrealWikiObsidian/commit/bc26f0785ac32b463a7737b54208f0d5a5dcbf45)
{: .prompt-info }

# 개요

언리얼에서 액터를 동적으로 생성할 때 가장 자주 쓰는 함수가 `GetWorld()->SpawnActor<T>()`다.
단순히 "액터를 월드에 소환한다"로 끝내지 않고, 내부 호출 스택을 끝까지 따라가 보면 `UObject`가 실제로 어디서 어떤 방식으로 메모리를 할당받는지 확인할 수 있다.

```mermaid
flowchart TD
  A["UWorld::SpawnActor&lt;T&gt;()"] --> B["UWorld::SpawnActor(UClass*, ...)"]
  B --> C["NewObject&lt;AActor&gt;()"]
  C --> D["StaticConstructObject_Internal()"]
  D --> E["StaticAllocateObject()"]
  E --> F["GUObjectAllocator.AllocateUObject()"]
  F -- "bAllowPermanent && !Disabled" --> G["GetPersistentLinearAllocator().Allocate()"]
  F -- "일반 동적 할당" --> H["FMemory::Malloc()"]
  G --> I["placement new UObjectBase(...)"]
  H --> I
```

<br>

# 1. `SpawnActor<T>()`와 `CastChecked<T>`

`SpawnActor<T>`는 `UWorld`가 제공하는 템플릿 래퍼 함수로, 내부에서 비템플릿 버전의 `SpawnActor()`를 호출한 뒤 결과를 `CastChecked<T>`로 캐스팅한다.

```cpp
// World.h
UE_API AActor* SpawnActor(
	UClass* InClass,
	FVector const* Location = NULL,
	FRotator const* Rotation = NULL,
	const FActorSpawnParameters& SpawnParameters = FActorSpawnParameters()
);

template<class T>
T* SpawnActor(
	UClass* Class,
	FTransform const& Transform,
	const FActorSpawnParameters& SpawnParameters = FActorSpawnParameters()
)
{
	return CastChecked<T>(SpawnActor(Class, &Transform, SpawnParameters), ECastCheckedType::NullAllowed);
}
```

여기서 주의할 점이 있다.

* 실제로 생성되는 객체의 타입은 템플릿 인자 `T`가 아니라 **매개변수로 넘긴 `UClass* Class`**다.
* 반환된 액터를 `T*`로 변환할 때 `CastChecked<T>`를 사용하므로, `Class`가 `T`의 하위 클래스가 아니어서 **캐스팅에 실패하면 Assert가 발생한다.** (`ECastCheckedType::NullAllowed`이므로 스폰 자체가 실패해 `nullptr`이 반환되는 경우는 허용한다.)

<br>

# 2. `NewObject` → `StaticAllocateObject`

`UWorld::SpawnActor()` 내부로 들어가면 실제 액터 객체는 `NewObject<AActor>()`로 생성된다.

```cpp
// LevelActor.cpp
AActor* UWorld::SpawnActor(UClass* Class, FTransform const* UserTransformPtr, const FActorSpawnParameters& SpawnParameters)
{
	...
	// 실제 액터 객체 생성
	AActor* const Actor = NewObject<AActor>(
		LevelToSpawnIn, Class, NewActorName, ActorFlags, Template,
		false /*bCopyTransientsFromClassDefaults*/,
		nullptr /*InInstanceGraph*/,
		ExternalPackage
	);
	...
}
```

`NewObject()`는 생성자 안에서 잘못 호출되지 않았는지, 넘긴 `Class`가 `T`의 자식 클래스인지 검사한 뒤 `StaticConstructObject_Internal()` → `StaticAllocateObject()`로 넘어간다.

```cpp
// UObjectGlobals.h / UObjectGlobals.cpp
template<class T>
T* NewObject(UObject* Outer, const UClass* Class, FName Name = NAME_None, ...)
{
	if (Name == NAME_None)
	{
		FObjectInitializer::AssertIfInConstructor(Outer, TEXT("..."));
	}

#if DO_CHECK
	CheckIsClassChildOf_Internal(T::StaticClass(), Class);
#endif

	FStaticConstructObjectParameters Params(Class);
	Params.Outer = Outer;
	Params.Name = Name;
	...
	return static_cast<T*>(StaticConstructObject_Internal(Params));
}

UObject* StaticConstructObject_Internal(const FStaticConstructObjectParameters& Params)
{
	...
	Result = StaticAllocateObject(InClass, InOuter, InName, InFlags, ...);
	...
}
```

그리고 `StaticAllocateObject()`에서 드디어 **메모리 할당**과 **placement new를 통한 생성자 호출**이 분리되어 일어난다.

```cpp
// UObjectGlobals.cpp
UObject* StaticAllocateObject(...)
{
	...
	// 1. UObject용 원시 메모리 할당
	Obj = (UObject*)GUObjectAllocator.AllocateUObject(TotalSize, Alignment, GIsInitialLoad);
	...
	// 2. 이미 할당된 메모리 위에 placement new로 UObjectBase 생성자 호출
	new ((void*)Obj) UObjectBase(
		const_cast<UClass*>(InClass),
		InFlags | RF_NeedInitialization,
		InternalSetFlags,
		InOuter,
		InName,
		OldIndex,
		OldSerialNumber == 0 ? SerialNumber : OldSerialNumber,
		...
	);
	...
}
```

<br>

# 3. `FUObjectAllocator::AllocateUObject()`

실제 메모리를 할당하는 `FUObjectAllocator::AllocateUObject()`를 보면 조건에 따라 두 경로로 나뉜다.

```cpp
// UObjectAllocator.cpp
UE_AUTORTFM_ALWAYS_OPEN
UObjectBase* FUObjectAllocator::AllocateUObject(int32 Size, int32 Alignment, bool bAllowPermanent)
{
	void* Result = nullptr;

	// 초기 로드 등 오래 유지되는 객체는 PersistentLinearAllocator에서 할당
	if (bAllowPermanent && !GPersistentAllocatorIsDisabled)
	{
		Result = GetPersistentLinearAllocator().Allocate(Size, Alignment);
	}
	else
	{
		// 일반적인 런타임 객체는 FMemory::Malloc으로 할당
		Result = FMemory::Malloc(Size, Alignment);
	}

	return (UObjectBase*)Result;
}
```

* 초기 로드 시점(`GIsInitialLoad`)처럼 오래 유지되는 영구 풀 대상이라면 `GetPersistentLinearAllocator().Allocate()`를 사용한다.
* 일반적인 런타임 액터 생성이라면 `FMemory::Malloc()`으로 할당받는다.

<br>

# 4. Linear Allocator와 Persistent Linear Allocator

여기서 등장한 `PersistentLinearAllocator`는 **Linear Allocator**의 파생 클래스로, 엔진 실행 동안 오래 유지되는 코어/초기 객체 할당에 최적화되어 있다.

## Linear Allocator의 원리

이름 그대로 미리 확보해 둔 연속 메모리 공간에 **선형으로** 메모리를 할당한다.

![Linear Allocator 구조](/assets/img/unreal/linear_allocator_1.webp)
![Linear Allocator 오프셋 이동](/assets/img/unreal/linear_allocator_2.webp)

* 필요한 정보는 시작 주소와 현재 할당 끝 지점(`CurrentOffset`)뿐이다.
* 할당 요청이 들어오면 현재 `CurrentOffset` 주소를 반환하고, 요청한 `Size`만큼 오프셋을 뒤로 밀기만 하면 된다.
* 단순 포인터 연산만으로 끝나므로 할당 시간 복잡도가 **`O(1)`**로 매우 빠르고, 단편화가 거의 생기지 않는다.
* 대신 **개별 해제가 불가능**하고, 비울 때는 전체 영역을 한 번에 초기화해야 한다.

이 특성 때문에 수명이 제각각인 일반 런타임 액터보다는, 엔진 초기 로드 시 생성되어 프로그램이 끝날 때까지 거의 해제되지 않는 영구 객체들을 `PersistentLinearAllocator`에 몰아넣어 할당 속도와 메모리 밀도를 챙기는 구조다.

<br>

# 정리

* `SpawnActor<T>()`는 매개변수 `Class`로 액터를 생성한 뒤 `CastChecked<T>`로 변환하므로, `T`와 호환되지 않는 클래스를 넘기면 Assert가 발생한다.
* 내부적으로는 `NewObject` → `StaticAllocateObject`를 거쳐 `GUObjectAllocator`에서 원시 메모리를 확보한 뒤 **placement new**로 `UObjectBase`를 초기화한다.
* 오래 유지되는 초기 객체는 `O(1)` 할당이 가능한 `PersistentLinearAllocator`를, 일반 런타임 객체는 `FMemory::Malloc`을 사용한다.
