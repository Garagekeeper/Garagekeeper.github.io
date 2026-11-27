---
title: "C++ 값 카테고리(Value Category), 이동 시맨틱, 그리고 RVO / NRVO"
date: 2026-07-31 18:24:30 +0900
last_modified_at: 2026-11-27 09:55:00 +0900
description: "lvalue·rvalue·xvalue·prvalue의 구분 기준과 std::move의 진짜 역할, 그리고 언리얼 TUniquePtr 반환 시 NRVO를 깨뜨리지 않는 방법까지 정리"
categories: [Computer Science, Cpp] #[upper, lower]
tags: [cpp, value_category, move_semantics, rvo, nrvo, unreal] #must be lower
math: true
mermaid: true
---

<br>

> 이 글은 **2026-07-31 (RVO/NRVO 보강: 2026-08-12)**에 개인 Obsidian 학습 노트로 작성한 내용을 **2026-11-27**에 블로그 양식으로 다듬어 옮긴 글입니다.  
> 원본 작성 커밋: [0731수업 (2026-07-31) (`a4dda96`)](https://github.com/Garagekeeper/UnrealWikiObsidian/commit/a4dda96371dbbce3aba6014f1aa327fc6c9f69d9) · [0812_수업 / RVO·NRVO (2026-08-12) (`6ea6ac5`)](https://github.com/Garagekeeper/UnrealWikiObsidian/commit/6ea6ac50a6b15d76c8ae4eb9432bff07ee206114)
{: .prompt-info }

# 개요

언리얼에서 `TUniquePtr`이나 `TArray` 같은 리소스를 다룰 때 `MoveTemp()`(C++의 `std::move`)를 언제 써야 하고, 언제는 오히려 쓰면 안 되는지 헷갈릴 때가 많다.
이걸 정확히 이해하려면 C++11에서 정립된 **값 카테고리(Value Category)**, **이동 시맨틱(Move Semantics)**, 그리고 컴파일러의 반환값 최적화인 **RVO / NRVO**를 한 번에 묶어서 보는 게 가장 깔끔하다.

<br>

# 1. lvalue와 rvalue에서 Value Category로

흔히 `int a = 3;`에서 왼쪽에 있는 `a`가 `lvalue`, 오른쪽에 있는 `3`이 `rvalue`라고 직관적으로 설명하지만, 이것만으로는 현대 C++의 모든 표현식을 설명하기 어렵다.

C++11부터 값 카테고리는 두 가지 기준의 조합으로 정의된다.

* **Identity (식별성)**: 메모리 상의 위치를 식별할 수 있는가? (주소를 취할 수 있는가?)
* **Movable (이동 가능성)**: 복사 없이 소유권(자원)을 안전하게 넘겨줄 수 있는가?

![Value Category 계층도](/assets/img/unreal/value_category_tree.webp)
![Value Category 매트릭스](/assets/img/unreal/value_category_matrix.webp)

| 카테고리 | Identity (식별 가능) | Movable (이동 가능) | 대표적인 예시 |
|---|---|---|---|
| **`lvalue`** | O | X | 이름 있는 변수, 함수 이름, 전위 증감(`++i`), 문자열 리터럴, 멤버 참조 |
| **`xvalue`** | O | O | `std::move(x)`, 우측값 참조(`T&&`)를 반환하는 함수 호출, 임시 객체의 멤버 접근(`Data().Print()`) |
| **`prvalue`** | X | O | 문자열을 제외한 리터럴(`3`, `true`), 후위 증감(`i++`), 산술/논리 연산 결과, `this`, 람다, 임시 객체 생성(`Data()`) |

그리고 이 셋을 묶는 상위 카테고리가 두 개 더 있다.

* **`glvalue`** (`lvalue` + `xvalue`): 식별성(Identity)이 있는 표현식
* **`rvalue`** (`prvalue` + `xvalue`): 이동(Movable) 가능한 표현식

<br>

## `xvalue` (Expiring Value) 이해하기

`xvalue`는 말 그대로 **만료되어 가는 값(expiring value)**이다.

* 식별성(주소)은 있지만 곧 수명이 끝나므로 자원을 뺏어가도(이동해도) 안전하다.
* 예를 들어 `Data()` 자체는 순수 임시 값인 `prvalue`지만, `Data().Print()`처럼 멤버 함수를 호출하려면 메모리에 실체화되어야 하므로 이때의 `Data()`는 `xvalue`가 된다.

<br>

# 2. 우측값 참조(`&&`), 이동(Move), 그리고 `std::move`

## 레퍼런스와 `&&`

* 일반 레퍼런스(`T&`)는 주소를 알 수 있는 `lvalue`만 바인딩할 수 있다. (단, `const T&`는 예외적으로 `rvalue`도 받을 수 있다.)
* 우측값 참조(`T&&`)는 `rvalue`를 바인딩해 임시 객체가 즉시 소멸하지 않도록 붙잡을 수 있다.
* **주의**: `void Func(MyObject&& obj)`에서 매개변수 `obj`의 타입은 우측값 참조(`MyObject&&`)지만, **이름이 있으므로 `obj` 표현식 자체는 `lvalue`**다.

## 복사 vs 이동

* **복사(Copy)**: 원본과 별개로 새 메모리를 할당해 내용을 복제한다. (기본 얕은 복사로 포인터만 복사하면 두 객체가 같은 주소를 가리켜 Dangling Pointer나 Double Free가 발생한다.)
* **이동(Move)**: 곧 사라질 객체의 내부 포인터(소유권)만 그대로 넘겨받고, **원본 객체의 포인터를 `nullptr`로 비워버린다.** 임시 객체가 소멸할 때 `nullptr`에 대해 해제하므로 원래 메모리가 안전하게 유지된다.

## `std::move` / `MoveTemp`의 진짜 역할

`std::move`(언리얼에서는 `MoveTemp`)는 **실제로 객체를 이동시키는 함수가 아니다.**
단지 `lvalue`를 **`xvalue`로 캐스팅**해 줄 뿐이다. 캐스팅 결과 `rvalue`가 되었기 때문에 컴파일러가 복사 생성자 대신 **이동 생성자(또는 이동 대입 연산자)**를 선택할 수 있게 된다.

<br>

# 3. RVO와 NRVO

함수에서 객체를 값으로 반환할 때 매번 복사가 일어난다면 비용이 클 것 같지만, C++ 컴파일러는 **반환값 최적화(Copy Elision)**를 수행한다.

## RVO (Return Value Optimization)

함수가 **이름 없는 임시 객체(`prvalue`)**를 반환할 때, 복사/이동 자체를 생략하고 **호출자의 스택 메모리에 반환 객체를 직접 생성**한다. **C++17부터는 RVO가 의무 적용**된다.

```cpp
FVector GetPos()
{
	// RVO로 복사·이동 없이 호출자 스택에 바로 생성
	return FVector(0.f, 0.f, 0.f);
}
```

## NRVO (Named Return Value Optimization)

함수가 **이름이 있는 지역 객체(`lvalue`)**를 반환할 때 복사/이동을 생략하고 호출자 위치에 직접 생성하는 최적화다.

* RVO와 달리 의무 적용은 아니지만, 대부분의 현대 컴파일러가 지원하며 NRVO가 적용되지 않더라도 컴파일러가 자동으로 **복사 대신 이동을 우선 시도**한다.

## 실수하기 쉬운 패턴: `return MoveTemp(LocalVar);`

언리얼에서 `TUniquePtr`을 만들어 반환하는 팩토리 함수를 작성할 때, "유니크 포인터는 복사가 안 되니까 `MoveTemp`로 반환해야겠지?"라고 생각하기 쉽다.

```cpp
TUniquePtr<FMazeData> AMazeActor::MakeMazeData()
{
	TUniquePtr<FMazeData> Maze = MakeUnique<FMazeData>();
	Maze->MakeMaze(Width, Height, Seed, AlgoType);

	// Good: Maze는 lvalue지만 NRVO를 시도하고, 실패해도 자동으로 이동한다.
	return Maze;

	// Bad: MoveTemp를 쓰면 반환 표현식이 xvalue가 되어 NRVO가 막힌다!
	// return MoveTemp(Maze);
}
```

`return Maze;`라고 쓰면 컴파일러가 먼저 NRVO(이동조차 없는 0-cost 생성)를 시도하고, NRVO 조건에 안 맞을 때만 이동을 수행한다. 반대로 `return MoveTemp(Maze);`를 명시하면 타입이 바뀌어 **NRVO 기회를 스스로 차단**하게 되므로 지역 변수 반환 시에는 `MoveTemp` / `std::move`를 붙이지 않는 것이 맞다.

<br>

# 정리

* C++ 값 카테고리는 **Identity(식별성)**와 **Movable(이동 가능성)** 두 축으로 `lvalue`, `xvalue`, `prvalue`로 나뉜다.
* `std::move` / `MoveTemp`는 실제로 메모리를 옮기는 것이 아니라 `lvalue`를 `xvalue`로 캐스팅해 이동 생성자가 선택되게 한다.
* 임시 객체 반환(RVO, C++17 의무)과 지역 객체 반환(NRVO)은 컴파일러가 복사·이동 자체를 생략해 주므로, 지역 변수를 `return`할 때는 불필요하게 `MoveTemp()`로 감싸지 않는다.
