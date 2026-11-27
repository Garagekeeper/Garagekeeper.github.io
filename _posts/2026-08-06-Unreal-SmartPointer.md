---
title: "Unreal Engine 스마트 포인터 내부 구조 분석 (TSharedPtr, TWeakPtr, TSharedRef, TUniquePtr)"
date: 2026-08-06 19:45:04 +0900
last_modified_at: 2026-11-27 09:55:00 +0900
description: "표준 C++ 스마트 포인터에 이어 언리얼 엔진의 Smart Pointer Library 내부 구현(SharedPointer.h, SharedPointerInternals.h)을 코드로 살펴본 정리"
categories: [Unreal Engine, Memory] #[upper, lower]
tags: [cpp, unreal, smart_pointer, memory_management] #must be lower
math: true
mermaid: true
---

<br>

> 이 글은 **2026-08-06**에 개인 Obsidian 학습 노트로 작성한 내용을 **2026-11-27**에 블로그 양식으로 다듬어 옮긴 글입니다.  
> 원본 작성 커밋: [UE_SmartPointerLibrary (2026-08-06) (`f2baa17`)](https://github.com/Garagekeeper/UnrealWikiObsidian/commit/f2baa17c820fbafc82cd5d860da3676e3b6e2fe6)
{: .prompt-info }

# 개요

이전 [Smart Pointer]({% post_url 2026-06-22-SmartPointer %}) 글에서는 일반 C++ 기준의 동적 할당과 `shared_ptr`, `weak_ptr`의 개념을 다뤘다.
언리얼 엔진은 C++11 표준 스마트 포인터와 대응되는 자체 **Smart Pointer Library**를 제공하며, 여기에 Non-nullable 공유 포인터인 `TSharedRef`가 추가되어 있다.

> **주의**: 언리얼 스마트 포인터(`TSharedPtr`, `TWeakPtr`, `TSharedRef`, `TUniquePtr`)는 **일반 C++ 객체(Slate 위젯, 순수 데이터 클래스 등)용**이다. `UObject` 시스템(GC)에 의해 관리되는 객체에는 사용할 수 없다.

| 언리얼 스마트 포인터 | C++ 표준 대응 | 소유권 / 특징 |
|---|---|---|
| `TSharedPtr` | `std::shared_ptr` | 공유 소유권, `nullptr` 가능 |
| `TSharedRef` | (UE 전용) | 공유 소유권, **Non-nullable 보장** |
| `TWeakPtr` | `std::weak_ptr` | 약한 참조, 순환 참조 방지 및 제어 블록 수명 관리 |
| `TUniquePtr` | `std::unique_ptr` | 단일 소유권, 복사 금지, `MoveTemp()`로 이동만 가능 |

<br>

# 1. TSharedPtr

`TSharedPtr`의 헤더(`SharedPointer.h`)를 열어보면 내부 멤버는 크게 두 가지다.

1. 실제 대상 객체를 가리키는 원시 포인터 `Object`
2. 참조 카운트를 관리하는 `FSharedReferencer<Mode>` (내부에 제어 블록 포인터를 들고 있다)

여기서 템플릿 인자 `Mode`는 `ESPMode` 열거형으로, **`ESPMode::Fast`**(단일 스레드, `int32`)와 **`ESPMode::ThreadSafe`**(멀티스레드, `std::atomic<int32>`)를 선택할 수 있다.

```cpp
// SharedPointer.h
ObjectType* Object;

// 내부에 제어 블록(TReferenceControllerBase<Mode>*) 포인터를 들고 있다.
SharedPointerInternals::FSharedReferencer<Mode> SharedReferenceCount;
```

<br>

## 제어 블록(`TReferenceControllerBase`)과 참조 카운트

`FSharedReferencer` 내부에는 제어 블록인 `TReferenceControllerBase<Mode>* ReferenceController`가 들어 있다. 제어 블록은 두 종류의 카운트를 관리한다.

```cpp
// SharedPointerInternals.h
template <ESPMode Mode>
class TReferenceControllerBase
{
	// ThreadSafe면 atomic<int32>, Fast면 일반 int32로 컴파일 타임에 분기
	using RefCountType = std::conditional_t<Mode == ESPMode::ThreadSafe, std::atomic<int32>, int32>;

public:
	UE_FORCEINLINE_HINT explicit TReferenceControllerBase() = default;

	// 객체의 생명주기를 결정하는 카운트 (0이 되면 대상 객체 파괴)
	RefCountType SharedReferenceCount{1};

	// 제어 블록의 생명주기를 결정하는 카운트 (0이 되면 제어 블록 자체 파괴)
	// SharedReference가 하나 이상 존재하면 WeakReference 1개로 취급하므로 1부터 시작
	RefCountType WeakReferenceCount{1};
	...
};
```

`FSharedReferencer`는 복사 생성자에서 `AddSharedReference()`로 카운트를 올리고, 소멸자에서 `ReleaseSharedReferenceNoInline()`로 카운트를 내린다.

```cpp
// SharedPointerInternals.h
inline FSharedReferencer(FSharedReferencer const& InSharedReference)
	: ReferenceController(InSharedReference.ReferenceController)
{
	if (ReferenceController != nullptr)
	{
		ReferenceController->AddSharedReference();
	}
}

inline ~FSharedReferencer()
{
	TReferenceControllerBase<Mode>::ReleaseSharedReferenceNoInline(ReferenceController);
}
```

<br>

## 주의사항: `this`로 직접 `TSharedPtr` 만들지 않기

원시 포인터를 받는 `TSharedPtr` 생성자는 무조건 **새로운 제어 블록(`NewDefaultReferenceController`)을 생성**한다.

```cpp
inline explicit TSharedPtr(OtherType* InObject)
	: Object(InObject)
	, SharedReferenceCount(SharedPointerInternals::NewDefaultReferenceController<Mode>(InObject))
{
	// TSharedFromThis를 상속한 클래스라면 내부 weak 포인터를 초기화
	SharedPointerInternals::EnableSharedFromThis(this, InObject);
}
```

따라서 이미 `TSharedPtr`로 관리 중인 객체 내부에서 `TSharedPtr<MyClass>(this)`를 만들면 제어 블록이 2개가 되어 **중복 해제(Double Free)**가 발생한다.
자기 자신의 공유 포인터가 필요할 때는 반드시 `TSharedFromThis<T>`를 상속받고 `AsShared()` 또는 `SharedThis(this)`를 사용해야 한다.

<br>

# 2. TWeakPtr

`TWeakPtr` 역시 `Object` 포인터와 `FWeakReferencer<Mode>`(제어 블록 포인터 보유)로 구성되어 있다.

```cpp
// SharedPointer.h
template<class ObjectType, ESPMode Mode>
class TWeakPtr
{
private:
	// 이미 파괴되었을 수 있는 객체 포인터
	ObjectType* Object;

	// 제어 블록을 참조하는 래퍼
	SharedPointerInternals::FWeakReferencer<Mode> WeakReferenceCount;
};
```

<br>

## WeakReferenceCount가 존재하는 이유

`WeakReferenceCount`는 **객체의 수명에 영향을 주지 않는다.** `WeakReferenceCount`가 남아 있어도 `SharedReferenceCount`가 0이 되면 대상 객체는 즉시 파괴된다.

그렇다면 `WeakReferenceCount`는 무엇을 관리할까? 바로 **제어 블록 자체의 수명**이다.

* 객체가 이미 해제되었는지 확인하려면 대상 객체 메모리에 직접 접근할 수 없다(Use-After-Free).
* 대신 `TWeakPtr`가 살아 있는 동안 제어 블록을 유지하면, 제어 블록 안의 `SharedReferenceCount > 0` 여부만 보고 안전하게 생존 여부를 확인할 수 있다.
* 마지막 `TWeakPtr`까지 사라져 `WeakReferenceCount`가 0이 될 때 비로소 제어 블록(`delete this`)을 해제한다.

```cpp
// SharedPointerInternals.h - TReferenceControllerBase::ReleaseWeakReference
void ReleaseWeakReference()
{
	if constexpr (Mode == ESPMode::ThreadSafe)
	{
		UE_AUTORTFM_ONCOMMIT(this)
		{
			int32 OldWeakCount = WeakReferenceCount.fetch_sub(1, std::memory_order_acq_rel);
			checkSlow(OldWeakCount > 0);
			if (OldWeakCount == 1)
			{
				delete this;
			}
		};
	}
	else
	{
		checkSlow(WeakReferenceCount > 0);
		if (--WeakReferenceCount == 0)
		{
			delete this;
		}
	}
}
```

<br>

## `IsValid()`와 `Pin()`

`TWeakPtr`에서 객체에 안전하게 접근하려면 `Pin()`으로 `TSharedPtr`을 얻어 사용하거나 `IsValid()`로 유효성을 확인한다. `IsValid()`는 객체가 아닌 제어 블록의 `GetSharedReferenceCount() > 0`을 검사한다.

```cpp
// SharedPointer.h - TWeakPtr
[[nodiscard]] UE_FORCEINLINE_HINT TSharedPtr<ObjectType, Mode> Pin() &&
{
	return TSharedPtr<ObjectType, Mode>(MoveTemp(*this));
}

[[nodiscard]] UE_FORCEINLINE_HINT bool IsValid() const
{
	return Object != nullptr && WeakReferenceCount.IsValid();
}

// SharedPointerInternals.h - FWeakReferencer
UE_FORCEINLINE_HINT const bool IsValid() const
{
	return ReferenceController != nullptr && ReferenceController->GetSharedReferenceCount() > 0;
}
```

<br>

# 3. TSharedRef

`TSharedRef`는 언리얼에만 있는 스마트 포인터로, `TSharedPtr`과 기능은 거의 같지만 **`nullptr`을 절대 허용하지 않는다(Non-nullable)**는 점이 다르다. 언제든 `TSharedPtr`로 암시적 변환이 가능하다.

내부 구현을 보면 기본 생성자에서도 `nullptr` 대신 `new ObjectType()`을 넣도록 되어 있고, 원시 포인터를 받는 생성자는 `Init()`에서 `check(InObject != nullptr)`로 즉시 검증한다.

```cpp
// SharedPointer.h - TSharedRef
template<class OtherType>
void Init(OtherType* InObject)
{
	// nullptr이 들어오면 즉시 Assert 크래시
	check(InObject != nullptr);

	SharedPointerInternals::EnableSharedFromThis(this, InObject);
}
```

함수 인자나 반환값으로 "이 객체는 절대 null이 아니다"라는 계약을 코드 수준에서 명시하고 싶을 때 유용하다. (실제로 Slate UI 코드 전반에서 `TSharedRef<SWidget>`이 널리 쓰인다.)

<br>

# 4. TUniquePtr

`TUniquePtr`은 `std::unique_ptr`에 대응하며, 객체의 생명주기를 **단 하나의 포인터가 독점 소유**할 때 사용한다.

* 복사 생성자와 복사 대입 연산자가 `= delete`로 삭제되어 있어 복사가 불가능하다.
* 소유권을 넘기고 싶을 때는 `MoveTemp()`를 사용해 이동(Move)해야 한다.

```cpp
// UniquePtr.h
// TUniquePtr<MyClass> Ptr1(new MyClass);     // Ptr1이 소유
// TUniquePtr<MyClass> Ptr2(Ptr1);            // 컴파일 에러 (복사 금지)
// TUniquePtr<MyClass> Ptr3(MoveTemp(Ptr1));  // 소유권 이동, Ptr1은 nullptr

TUniquePtr(const TUniquePtr&) = delete;
TUniquePtr& operator=(const TUniquePtr&) = delete;
```

<br>

# 5. 실무 사용 팁

## `MakeShared` / `MakeUnique` 사용하기

`TSharedPtr<T>(new T())`처럼 생성하면 **대상 객체 동적 할당 1번 + 제어 블록 동적 할당 1번**으로 총 2번 할당이 일어난다.
반면 `MakeShared<T>()`를 사용하면 객체와 제어 블록을 하나의 메모리 블록에 한 번에 할당하므로 메모리 효율과 캐시 지역성이 좋아진다. (`TUniquePtr`도 `MakeUnique<T>()` 사용 권장)

## 스마트 포인터 전용 캐스팅 함수

언리얼 스마트 포인터 간 형 변환에는 C++ 일반 캐스트 대신 전용 헬퍼 함수를 사용한다.

* **`StaticCastSharedPtr<T>()` / `StaticCastSharedRef<T>()`**: 다운캐스팅에 사용
* **`ConstCastSharedPtr<T>()` / `ConstCastSharedRef<T>()`**: `const` 한정자를 제거할 때 사용

<br>

# 정리

* 언리얼 스마트 포인터는 `UObject`가 아닌 일반 C++ 객체의 메모리를 안전하게 관리하기 위한 라이브러리다.
* `ESPMode::Fast`와 `ESPMode::ThreadSafe`를 통해 불필요한 `atomic` 오버헤드를 선택적으로 피할 수 있다.
* `TSharedPtr`은 `SharedReferenceCount`로 객체 수명을, `TWeakPtr`은 `WeakReferenceCount`로 제어 블록 수명을 관리한다.
* Null 불가를 보장해야 할 때는 `TSharedRef`, 단일 소유권이 명확할 때는 `TUniquePtr`을 사용한다.
