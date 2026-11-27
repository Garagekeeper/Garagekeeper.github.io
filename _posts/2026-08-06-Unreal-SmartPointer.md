---
title: "Smart Pointer in UE (TSharedPtr, TWeakPtr, TUniquePtr, TSharedRef)"
date: 2026-08-06 19:45:04 +0900
last_modified_at: 2026-11-27 10:15:00 +0900
description: ""
categories: [Unreal Engine, Memory] #[upper, lower]
tags: [cpp, unreal, smart_pointer, memory_management] #must be lower
math: true
mermaid: true
---

<br>

> 이 글은 **2026-08-06**에 개인 Obsidian 학습 노트로 작성한 내용을 **2026-11-27**에 그대로 옮겨 게시한 글입니다.  
> 원본 작성 커밋: [UE_SmartPointerLibrary (2026-08-06) (`f2baa17`)](https://github.com/Garagekeeper/UnrealWikiObsidian/commit/f2baa17c820fbafc82cd5d860da3676e3b6e2fe6)
{: .prompt-info }

<br>
## Smart Pointer in UE
C++11에 추가된 표준 스마트 포인터와 non-nullable shared pointer 역할의 Shared Reference가 구현되어 있다.


## SmartPointer Library
TSharedPtr
TWeakPtr
TUniquePtr 
TSharedRef

### 팁
TSharedPtr 생성은 `MakeShared`를 활용하자. new를 이용해 스마트 포인터를 생성하면 대상 포인터 따로, 제어블록을 따로 할당하기 떄문에 비효율 적이다. 반면 `MakeShared/MakeUnique` 사용시 한번에 할당을 해준다.  

UE SmartPointer Library간의 형 변환은 전용 헬퍼 함수를 사용하자.
- `StaticCastSharedPtr<T>()` / `StaticCastSharedRef<T>()`
	- DownCasting을 위해서 새용
- `ConstCastSharedPtr<T>()` / `ConstCastSharedRef<T>()`
	- const 붙은걸 뗄때 사용

<br>

## TShaerdPtr
`std::shared_ptr`를 UE에서 구현한 버전이다. 주의할 점은 `UObject System`에 의해서 관리되는 객체에는 사용할 수 없다.
구현된 코드를 살펴보면 2가지 멤버 변수를 가지고 있다. TSharedPtr이 참조할 대상의 주소를 담을 포인터 변수와 참조카운트를 관리할 변수를 FSharedReferencer타입으로 들고 있다. 여기서 Mode는 ESPMode를 의미하며 Fast와 ThreadSafe가 존재한다.

지금까지의 공부를 기반으로 생각해보면 TSharedPtr이 제어블록의 포인터를 들고 있어야하지만 단순히 변수로 들고 있는걸 볼 수 있는데, 이는 FSharedReferencer내부에 제어블록을 가리키는 포인터가 있기 때문이다.
```cpp
	/** The object we're holding a reference to.  Can be nullptr. */
	// 참조할 대상
	ObjectType* Object;

	/** Interface to the reference counter for this object.  Note that the actual reference
		controller object is shared by all shared and weak pointers that refer to the object */
	// 참조 카운트를 관리하기 위한 인터페이스
	// 제어 블록
	SharedPointerInternals::FSharedReferencer< Mode > SharedReferenceCount;
```


<br>


아래의 코드를 보면 내부에 제어블록을 위한 포인터를 들고 있고, 제어블록은 참조 횟수(Reference Count)를 관리한다. 참조 횟수는 SharedRef와 WeakRef로 구분되는데, 두가지 횟수는 용도가 다르다. 

먼저 `SharedReferenceCount`의 경우 참조하는 객체의 생명주기에 관여한다. **해당 횟수가 0으로 변하면 참조하던 객체를 파괴한다**. 포인터를 생성할 때 자동으로 1로 세팅된다. 쉐어드 포인터를 생성하는 것 자체가 누군가를 참조하고 있다는 뜻이기 때문이다. 대입/복사 연산자, 생성자 등에서 값을 증가시킨다. `FSharedReferencer`의 소멸자에서 횟수를 감소 시킨다

다음으로 `WeakReferenceCount`이다. 방금 말한이유와 동일하게 1부터 시작한다. 자세한 내용은 TWeakPtr을 참고하자.


```cpp
// TSharedPtr
class TSharedPtr
{
	...
	
	private:
		/** Pointer to the reference controller for the object a shared reference/pointer is referencing */
		// 현재 공유되는 포인터 혹은 참조를 위한 레퍼런스 컨트롤러를 가리키는 포인터
		// 제어 블록을 가리키는 포인터
		TReferenceControllerBase<Mode>* ReferenceController;
		
}

// 제어 블록 포인터
template <ESPMode Mode>
class TReferenceControllerBase
{
	// 해당 타입은 ThreadSafe이면 atomic<int32>, Fast면 int32로 설정된다.
	using RefCountType = std::conditional_t<Mode == ESPMode::ThreadSafe, std::atomic<int32>, int32>;

public:
	UE_FORCEINLINE_HINT explicit TReferenceControllerBase() = default;

	// Number of shared references to this object.  When this count reaches zero, the associated object
	// will be destroyed (even if there are still weak references!), but not the reference controller.
	//
	// This starts at 1 because we create reference controllers via the construction of a TSharedPtr,
	// and that is the first reference.  There is no point in starting at 0 and then incrementing it.
	// 타입에 따라서 atomic<int32> 혹은 int32 타입이 된다.
	RefCountType SharedReferenceCount{1};

	// Number of weak references to this object.  If there are any shared references, that counts as one
	// weak reference too.  When this count reaches zero, the reference controller will be deleted.
	//
	// This starts at 1 because it represents the shared reference that we are also initializing
	// SharedReferenceCount with.
	// 타입에 따라서 atomic<int32> 혹은 int32 타입이 된다.
	RefCountType WeakReferenceCount{1};
	
	...
}

class FSharedReferencer
{
	...
	
	// 복사 생성자에서 SharedReference를 증가 시키는 모습
	inline FSharedReferencer( FSharedReferencer const& InSharedReference )
		: ReferenceController( InSharedReference.ReferenceController )
	{
		// If the incoming reference had an object associated with it, then go ahead and increment the
		// shared reference count
		if( ReferenceController != nullptr )
		{
			ReferenceController->AddSharedReference();
		}
	}
	
	
	/** Destructor. */
	// 소멸자에서 SharedReference를 줄이는 모습
	inline ~FSharedReferencer()
	{
		TReferenceControllerBase<Mode>::ReleaseSharedReferenceNoInline(ReferenceController);
	}
	...
}

```


TSharedPtr는 주의할 점이 있는데, 아래 생성자를 보면 알 수 있듯 생성자로 포인터를 넘겨주면 새로운 제어블록을 생성한다. 제어블록이 다른 스마트 포인터는 다른 대상을 가리킨다는 의미이다. 그런데 가끔 this를 통해서 TSharedPtr을 만들어야하는 경우가 있는데, 이런 경우에는  `std::enable_shared_from_this`와 같은 역할을 하는 `TSharedFromThis::SharedThis`를사용하자 (해당 클래스를 상속 받아서 사용!)
```cpp
	inline explicit TSharedPtr( OtherType* InObject )
		: Object( InObject )
		, SharedReferenceCount( SharedPointerInternals::NewDefaultReferenceController< Mode >( InObject ) )
	{
		// If the object happens to be derived from TSharedFromThis, the following method
		// will prime the object with a weak pointer to itself.
		SharedPointerInternals::EnableSharedFromThis( this, InObject );
	}
```

<br>

## TWeakPtr
`std::weak_ptr`을 UE에서 구현한 버전이다. 주의할 점은 `UObject System`에 의해서 관리되는 객체에는 사용할 수 없다.
구현된 코드를 살펴보면 2가지 멤버 변수를 가지고 있다. TWeakPtr 참조할 대상의 주소를 담을 포인터 변수와 참조카운트를 관리할 변수를 FSharedReferencer타입으로 들고 있다. 여기서 Mode는 ESPMode를 의미하며 Fast와 ThreadSafe가 존재한다.

여태 공부한 바로는 TWeakPtr 제어블록의 포인터를 들고 있어야하지만 단순히 변수로 들고 있는걸 볼 수 있는데, 이는 FWeakReferencer 내부에 제어블록을 가리키는 포인터가 있기 때문이다.

```cpp
class TWeakPtr
{
private:
	/** The object we have a weak reference to.  Can be nullptr.  Also, it's important to note that because
	    this is a weak reference, the object this pointer points to may have already been destroyed. */
	// 참조할 대상을 가리키는 포인터 (이미 파괴되었을 수 있음)
	ObjectType* Object;

	/** Interface to the reference counter for this object.  Note that the actual reference
		controller object is shared by all shared and weak pointers that refer to the object */
	// 제어블록을 위한 변수
	SharedPointerInternals::FWeakReferencer< Mode > WeakReferenceCount;
}
```

아래의 코드를 보면 내부에 제어블록을 위한 포인터를 들고 있고, 제어블록은 참조 횟수(Reference Count)를 관리한다. 참조 횟수는 SharedRef와 WeakRef로 구분되는데, 두가지 횟수는 용도가 다르다. 

먼저 `SharedReferenceCount`의 TSharedPtr을 참고하자.

다음으로 `WeakReferenceCount`이다. 포인터를 생성하는 것 자체가 누군가를 참조하고 있다는 뜻이기 때문에 1부터 시작한다.
조금 특이한 특성을 가지는데. TWeakPtr를 통해서 참조를 하면 `WeakReferenceCount`가 증가하고, TSharedPtr을 통해서 참조하는 경우 또한 `WeakReferenceCount`가 증가한다. 
하지만 이 횟수는 **객체의 수명에 영향을 끼치지 않는다**. `SharedReferenceCount`가 0으로 변하면  **`WeakReferenceCount`의 값에 상관없이 `SharedReferenceCount`가 0이되면 참조하고 있는 객체를 파괴한다**. 

그렇다면 객체의 소멸을 막지 않는 이 카운트는 왜 사용할까? 객체의 소멸을 막지 않기 때문에 TSharedPtr의 순환 참조 문제를 해결하기 위해 사용된다. 하지만 이것이 `WeakReferenceCount`를 관리하는 이유는 아니다. `WeakReferenceCount`는 **제어블록의 수명**을 관리하는데 사용된다. 해당 값이 0이되면 제어블록 자체가 사라진다. 제어블록을 유지하면 객체를 안전하게 확인할 수 있다. 객체가 살아 있는지 확인 해야하는데, 제어 블록이 없다면 해당 객체에 접근하는 행위 자체가 위험하다. 하지만 weak을 통해서 제어 블록을 유지하면 `SharedReferenceCount`의 값만 보고 해당 객체가 살아있는지 아닌지 알 수 있다.

`Pin`을 통해서 해당 TWeakPtr을 TSharedPtr로 변환 시킬 수 있고, `IsValid`를 통해 객체가 유효한지(메모리에 있는지) 확인할 수 있다

```cpp

// 제어블록 클래스
class TRederenceControllerBase
{
		...
		
		/** Releases a weak reference to this counter */
		// 약한 참조 횟수를 감소 시킨다.
		void ReleaseWeakReference()
		{
			if constexpr (Mode == ESPMode::ThreadSafe)
			{
				UE_AUTORTFM_ONCOMMIT(this)
					{
						// See ReleaseSharedReference for the same reasons that std::memory_order_acq_rel is used in this function.

						int32 OldWeakCount = WeakReferenceCount.fetch_sub(1, std::memory_order_acq_rel);
						checkSlow(OldWeakCount > 0);
						if (OldWeakCount == 1)
						{
							// Disable this if running clang's static analyzer. Passing shared pointers
							// and references to functions it cannot reason about, produces false
							// positives about use-after-free in the TSharedPtr/TSharedRef destructors.
#if !defined(__clang_analyzer__)
							// No more references to this reference count.  Destroy it!
							delete this;
#endif
						}
					};
			}
			else
			{
				checkSlow( WeakReferenceCount > 0 );

				// 약한 참조 횟수가 0이되면 제어 블록 자체를 삭제한다.
				if( --WeakReferenceCount == 0 )
				{
					// No more references to this reference count.  Destroy it!
#if !defined(__clang_analyzer__)
					delete this;
#endif
				}
			}
		}
		
		...
}
```

```cpp
class TWeakPtr
{
	...
	/**
	 * Converts this weak pointer to a shared pointer that you can use to access the object (if it
	 * hasn't expired yet.)  Remember, if there are no more shared references to the object, the
	 * returned shared pointer will not be valid.  You should always check to make sure the returned
	 * pointer is valid before trying to dereference the shared pointer!
	 *
	 * @return  Shared pointer for this object (will only be valid if still referenced!)
	 */
	 // TWeakPtr의 멤버 함수로, TWeakPtr을 TSharedPtr로 변환시킨다
	[[nodiscard]] UE_FORCEINLINE_HINT TSharedPtr< ObjectType, Mode > Pin() &&
	{
		return TSharedPtr< ObjectType, Mode >( MoveTemp( *this ) );
	}
	...
	
	/**
	 * Checks to see if this weak pointer actually has a valid reference to an object
	 *
	 * @return  True if the weak pointer is valid and a pin operator would have succeeded
	 */
	 
	// 포인터가 가리키는 객체가 유효한지 확인
	[[nodiscard]] UE_FORCEINLINE_HINT bool IsValid() const
	{
		return Object != nullptr && WeakReferenceCount.IsValid();
	}
	
	...
	
}
```

```cpp
class FWeakReferencer
{
	...
		/**
		 * Tests to see whether or not this weak counter contains a valid reference
		 *
		 * @return  True if reference is valid
		 */
		// 제어 블록이 가리키는 대상이 유효한지 확인하는 함수
		// 해당 객체에 바로 접근하는 것이 아니라  GetSharedReferenceCount의 값으로 확인
		UE_FORCEINLINE_HINT const bool IsValid() const
		{
			return ReferenceController != nullptr && ReferenceController->GetSharedReferenceCount() > 0;
		}

	...
}
```

<br>

## TUniquePtr 
`std::unique_ptr`을 UE에서 구현한 버전이다. 주의할 점은 `UObject System`에 의해서 관리되는 객체에는 사용할 수 없다.

`UniquePtr`은 다른 스마트 포인터들과는 달리 **유일한 소유권**을 부여할 때 사용된다. UE의 설명에 따르면 객체의 생명주기가 하나의 포인터에 의해서만 관리되기를 바랄때 사용한다. 소유한다는 개념이기 때문에 복사는 금지된다. 하지만 rvalue, lvalue에서 살펴보았던 `이동`은 가능하다. 이동은 소유권 자체가 옮겨가는 개념이라고 생각하면 이해가 쉽다. UE에서는 `MoveTemp()`를 통해서 이동이 가능하다.

```cpp

// Single-ownership smart pointer in the vein of std::unique_ptr.
// Use this when you need an object's lifetime to be strictly bound to the lifetime of a single smart pointer.
//
// This class is non-copyable - ownership can only be transferred via a move operation, e.g.:
//
// TUniquePtr<MyClass> Ptr1(new MyClass);    // The MyClass obj is owned by Ptr1.
// TUniquePtr<MyClass> Ptr2(Ptr1);           // Error - TUniquePtr is not copyable
// TUniquePtr<MyClass> Ptr3(MoveTemp(Ptr1)); // Ptr3 now owns the MyClass object - Ptr1 is now nullptr.

	// Non-copyable
	// 복사를 방지하기 위해서 복사 생성자와 복사 대입 연산자를 삭제
	TUniquePtr(const TUniquePtr&) = delete;
	TUniquePtr& operator=(const TUniquePtr&) = delete;
```

<br>

## TSharedRef
TSharedRef은 UE에만 있는 스마트 포인터로 언제나 TSharedPtr로 변환될 수 있고 거의 동일한 기능을 하지만 **null이 불가능한 객체를 참조**해야한다. **참조한 오브젝트가 null이 아님을 보장**할때 사용한다.

```cpp
class TSharedRef
{
	/**
	 * Constructs default shared reference that owns the default object for specified type.
	 *
	 * Used internally only. Please do not use!
	 */
	 // 기본 생성자를 사용하지 말라고 강조하고 있다.
	 // 기본생성자에 nullptr이 들어가느 것을 막기위해 new ObjectType()를 넣어줌
	TSharedRef()
		: Object(new ObjectType())
		, SharedReferenceCount(SharedPointerInternals::NewDefaultReferenceController<Mode>(Object))
	{
		EnsureRetrievingVTablePtrDuringCtor(TEXT("TSharedRef()"));
		Init(Object);
	}

	...
	// 포인터를 인자로 받는 생성자
	inline explicit TSharedRef( OtherType* InObject )
		: Object( InObject )
		, SharedReferenceCount( SharedPointerInternals::NewDefaultReferenceController< Mode >( InObject ) )
	{
		Init(InObject);
	}
	
	...
	
		template<class OtherType>
	void Init(OtherType* InObject)
	{
		// If the following assert goes off, it means a TSharedRef was initialized from a nullptr object pointer.
		// Shared references must never be nullptr, so either pass a valid object or consider using TSharedPtr instead.
		// nullptr이 들어오면 바로 크래시
		check(InObject != nullptr);

		// If the object happens to be derived from TSharedFromThis, the following method
		// will prime the object with a weak pointer to itself.
		SharedPointerInternals::EnableSharedFromThis(this, InObject);
	}
}
```
