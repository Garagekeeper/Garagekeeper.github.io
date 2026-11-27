---
title: "SpawnActor()와 Persistent Linear Allocator"
date: 2026-08-07 17:31:13 +0900
last_modified_at: 2026-11-27 10:15:00 +0900
description: ""
categories: [Unreal Engine, Memory] #[upper, lower]
tags: [cpp, unreal, spawn_actor, memory_management, allocator] #must be lower
math: true
mermaid: true
---

<br>

> 이 글은 **2026-08-07**에 개인 Obsidian 학습 노트로 작성한 내용을 **2026-11-27**에 그대로 옮겨 게시한 글입니다.  
> 원본 작성 커밋: [SpawnActor의 동작 원리 (2026-08-07) (`bc26f07`)](https://github.com/Garagekeeper/UnrealWikiObsidian/commit/bc26f0785ac32b463a7737b54208f0d5a5dcbf45)
{: .prompt-info }

<br>
## SpawnActor\<T\>,SpawnActor()

`SpawnActor<T>`는 UE에서 제공하는 템플릿 함수로 내부에서 `SpawnActor()`를 호출한다. `SpawnActor<T>()`로 액터를 생성한 경우 생성 여부와 상관 없이
반환된 액터의 포인터가 T 타입으로 캐스팅되는지 확인한다. **Casting이 되지 않는경우 Assert가 발생한다!** Spawn을 타고 들어가다보면 실제 메모리를 할당하는 부분을 볼 수 있는데 조건이 맞으면 `PersistentLinearAllocator`라는 클래스를 사용해서 할당을 진행하고 조건이 맞지 않으면 `FMemory::Malloc()`을 통해서 동적 할당을 진행한다. 자세한 내용은 Persistent Linear Allocator을 살펴보자.

매개변수로 들어간 클래스의 타입 그대로 생성한 것을 T* 로 변환한 것 뿐이다.

```cpp
/**
	 * Spawn Actors with given transform and SpawnParameters
	 * 
	 * @param	Class					Class to Spawn
	 * @param	Location				Location To Spawn
	 * @param	Rotation				Rotation To Spawn
	 * @param	SpawnParameters			Spawn Parameters
	 *
	 * @return	Actor that just spawned
	 */
	UE_API AActor* SpawnActor( UClass* InClass, FVector const* Location=NULL, FRotator const* Rotation=NULL, const FActorSpawnParameters& SpawnParameters = FActorSpawnParameters() );

	/** 
	 *  Templated version of SpawnActor that allows you to specify whole Transform
	 *  class type via parameter while the return type is a parent class of that type 
	 */
	template< class T >
	T* SpawnActor(UClass* Class, FTransform const& Transform,const FActorSpawnParameters& SpawnParameters = FActorSpawnParameters())
	{
		return CastChecked<T>(SpawnActor(Class, &Transform, SpawnParameters), ECastCheckedType::NullAllowed);
	}
```

```cpp
AActor* UWorld::SpawnActor( UClass* Class, FTransform const* UserTransformPtr, const FActorSpawnParameters& SpawnParameters )
{
	...
	
	// actually make the actor object
AActor* const Actor = NewObject<AActor>(LevelToSpawnIn, Class, NewActorName, ActorFlags, Template, false/*bCopyTransientsFromClassDefaults*/, nullptr/*InInstanceGraph*/, ExternalPackage);

	...
}

```

```cpp
template< class T >
FUNCTION_NON_NULL_RETURN_START
	T* NewObject(UObject* Outer, const UClass* Class, FName Name = NAME_None, EObjectFlags Flags = RF_NoFlags, UObject* Template = nullptr, bool bCopyTransientsFromClassDefaults = false, FObjectInstancingGraph* InInstanceGraph = nullptr, UPackage* InExternalPackage = nullptr)
FUNCTION_NON_NULL_RETURN_END
{
	if (Name == NAME_None)
	{
		FObjectInitializer::AssertIfInConstructor(Outer, TEXT("NewObject with empty name can't be used to create default subobjects (inside of UObject derived class constructor) as it produces inconsistent object names. Use ObjectInitializer.CreateDefaultSubobject<> instead."));
	}

#if DO_CHECK
	// Class was specified explicitly, so needs to be validated
	CheckIsClassChildOf_Internal(T::StaticClass(), Class);
#endif

	FStaticConstructObjectParameters Params(Class);
	Params.Outer = Outer;
	Params.Name = Name;
	Params.SetFlags = Flags;
	Params.Template = Template;
	Params.bCopyTransientsFromClassDefaults = bCopyTransientsFromClassDefaults;
	Params.InstanceGraph = InInstanceGraph;
	Params.ExternalPackage = InExternalPackage;

	T* Result = static_cast<T*>(StaticConstructObject_Internal(Params));
	return Result;
}

...

UObject* StaticConstructObject_Internal(const FStaticConstructObjectParameters& Params)
{
	...
	Result = StaticAllocateObject(InClass, InOuter, InName, InFlags, Params.InternalSetFlags, bCanRecycleSubobjects, &bRecycledSubobject, Params.ExternalPackage, SerialNumber, RemoteId, &GCGuard);
	...
}


UObject* StaticAllocateObject
UObject* StaticAllocateObject
(
	const UClass*	InClass,
	UObject*		InOuter,
	FName			InName,
	EObjectFlags	InFlags,
	EInternalObjectFlags InternalSetFlags,
	bool bCanRecycleSubobjects,
	bool* bOutRecycledSubobject,
	UPackage* ExternalPackage,
	int32 SerialNumber,
	FRemoteObjectId RemoteId,
	FGCReconstructionGuard* GCGuard)
{
	...
	
	//UObject를 위한 메모리를 할당 받고 이를 UObject타입으로 변환
	Obj = (UObject *)GUObjectAllocator.AllocateUObject(TotalSize,Alignment,GIsInitialLoad);
	
	...
	
	//plcaement new를 통해서 이미 할당된 메모리 위에서 생성자 호출 (여기서 실제 객체 생성)
	new ((void *)Obj) UObjectBase(const_cast<UClass*>(InClass), InFlags|RF_NeedInitialization, InternalSetFlags, InOuter, InName, OldIndex, OldSerialNumber == 0 ? SerialNumber : OldSerialNumber, 
#if UE_WITH_REMOTE_OBJECT_HANDLE
				OldRemoteId.IsValid() ? OldRemoteId :
#endif
				RemoteId);
				
	...
}
```


```cpp
/**
 * 일반적인 동적 할당과 permanent object pool을 통해서 할당을 진행한다.
 * Allocates a UObjectBase from the free store or the permanent object pool
 *
 * @param Size size of uobject to allocate
 * @param Alignment alignment of uobject to allocate
 * @param bAllowPermanent if true, allow allocation in the permanent object pool, if it fits
 * @return newly allocated UObjectBase (not really a UObjectBase yet, no constructor-like thing has been called).
 */
UE_AUTORTFM_ALWAYS_OPEN
UObjectBase* FUObjectAllocator::AllocateUObject(int32 Size, int32 Alignment, bool bAllowPermanent)
{
	void* Result = nullptr;

	// We want to perform this allocation uninstrumented, so the GC can clean this up if the transaction is aborted.
	// 길게 유지되는 메모리는 GetPersistentLinearAllocator에서 매모리를 할당받는다. 주로 (UObject)
	if (bAllowPermanent && !GPersistentAllocatorIsDisabled)
	{
		// This allocation might go over the reserved memory amount and default to FMemory::Malloc, so we are moving it into the AutoRTFM scope.
		Result = GetPersistentLinearAllocator().Allocate(Size, Alignment);
	}
	else
	{
		//일반적인 메모리는 Malloc으로 할당 받는다.
		Result = FMemory::Malloc(Size, Alignment);
	}

	return (UObjectBase*)Result;
}
```

<br>

## Linear Allocator
`A more efficient LinearAllocator than [UE::FLinearBlockAllocator](API\Runtime\Core\FLinearBlockAllocator), but one tuned for global use for Unreal's persistent core and engine allocations.` UE에서 만든 효율적인 선형 생성자로 오랫동안 유지되는 메모리 할당을 위해 최적화 되었다고 한다.

## 개념
이름 그대로 메모리를 선형으로 할당한다. 시작 주소와 할당이 끝난 지점의 주소만 알고 있으면 된다. 또한 메모리를 할당하려면 그냥 이전의 CurrentoffSet을 할당된 메모리의 시작 주소로 하고, 할당 사이즈만큼 오프셋을 뒤로 보내면 할당이 종료된다. 단순히 포인터 연산만 하기 때문에 `O(1)`의 시간 복잡도를 가진다. 하지만 개별적인 해제가 불가능하고 전체를 한번에 비워야하는 단점이 있다.

![linear_allocator_1](/assets/img/unreal/allocator/linear_allocator_1.webp)


![linear_allocator_2](/assets/img/unreal/allocator/linear_allocator_2.webp)


<br>

## Persistent Linear Allocator
Linear Allocator의 파생 클래스, Linear와 유사하게 동작하지만 메모리를 오래 유지해야 할 때 사용한다.
