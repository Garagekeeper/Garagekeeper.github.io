---
title: "C++ Value Category, rvalue/lvalue, RVO, NRVO"
date: 2026-07-31 18:24:30 +0900
last_modified_at: 2026-11-27 10:15:00 +0900
description: ""
categories: [Computer Science, Cpp] #[upper, lower]
tags: [cpp, value_category, move_semantics, rvo, nrvo, unreal] #must be lower
math: true
mermaid: true
---

<br>

> 이 글은 **2026-07-31 (RVO/NRVO: 2026-08-12)**에 개인 Obsidian 학습 노트로 작성한 내용을 **2026-11-27**에 그대로 옮겨 게시한 글입니다.  
> 원본 작성 커밋: [0731수업 (2026-07-31) (`a4dda96`)](https://github.com/Garagekeeper/UnrealWikiObsidian/commit/a4dda96371dbbce3aba6014f1aa327fc6c9f69d9) · [0812_수업 / RVO·NRVO (2026-08-12) (`6ea6ac5`)](https://github.com/Garagekeeper/UnrealWikiObsidian/commit/6ea6ac50a6b15d76c8ae4eb9432bff07ee206114)
{: .prompt-info }

<br>
## ValueCategory

![value_category_tree](/assets/img/unreal/value-category/value_category_tree.webp)


C++11 부터 단순 lvalue, rvalue외에도 새로운 값의 개념이 추가 되었다. 이 카테코리는 `Identity` 와 `Movable` 이다. 여기서 Identity는 식별이 가능한가를 의미하는 속성인데 간단히 말하면 주소를 통해서 접근할 수 있는지를 말한다.  `Movable`은 해당 값을 안전하게 이동할 수 있는지의 여부를 묻는다. 조금 더 자세히 설명하면 값의 복사 없이 소유권을 안전하게 넘겨 줄 수 있는가


![value_category_matrix](/assets/img/unreal/value-category/value_category_matrix.webp)


### glvalue
- 식별성이 있는 값들
- 객체, 함수 등 메모리상에서 위치를 식별할 수 있는 값들

### lvalue
- 식별성이 있지만 이동을 할 수 없는 값들
- 변수, 함수의 이름, 복합 대입 연산자, 전위 증감 연산자, 문자열 리터럴, 클래스 멤버 참조

### rvalue
- 이동을 할 수 있는 식들

### prvalue
  * 이동이 가능하지만 식별할 수 없는 식.
  * 식이 끝나면 사라질 순수한 임시 값
  * 문자열을 제외한 리터럴, 후위 연산자, 산술 연산자, 논리 연산자
  * 주소 연산자 식, this, enum, 람다

### xvalue
- 식별도 가능하고, 이동도 가능한 표현식들
- expiring value에서 따왔다고 하는데 말 그대로 만료되어가는 값을 의미한다
- 그래서 해당 식이 끝난 후 표현식이 가리키던 주소로 가면 값이 존재할 수도 있고 없을 수도 있다.
- rvalue 레퍼런스를 포함한 식들의 결과들에 사용 (우측값 참조를 반환하는 함수의 결과)
- prvalue가 메모리에 올라간 상태의 표현식이 xvalue
	- Data() 라는 표현식 자체는 prvalue
	- Data().Print(); 여기서 Data()는 xvalue, why?  Print를 위해 메모리에 올려야 하니까

<br>

## rvalue, lvalue
직관적인 이해는 표현식 (expression)의 왼쪽, 오른쪽에 있는 값을 의미한다. 하지만 이런 방식의 설명은 모든 경우를 대변하지 못한다. 

```cpp
int a = 3;
// 여기서 a는 lvalue, 3은 rvalue
```
### lvalue
주소를 취할 수 있는 값 또는 메모리에 존재하는 값으로 표현식의 좌변과 우변 둘 다 위치할 수 있다. 레퍼런스는 좌측값에 대해서만 가능한데 이는 앞선 개념으로 설명할 수 있다. `&`을 통해서 레퍼런스를 하려면 원본이 어디 있는지 알아야한다. 하지만 rvalue의 경우 바로 사라질 값이기 떄문에 원본을 알 수 없어 불가능하다. 하지만 `const T&`의 경우는 **우측값 참조를 받을 수 있다.**

### rvalue
주소를 취할 수 없는 값, 표현식을 지나면 사라질 값을 의미한다. rvalue는 표현식의 우변에만 위치할 수 있다. `&&`을 통해서 rvalue 레퍼런스를 사용할 수 있다. `MyObject&& obj`형태로 rvalue를 받을 수 있는데 여기서 obj 자체는 lvalue이다. 좌측값이지만 타입이 MyObject의 rvalue ref일 뿐이다. rvalue ref를 통해서 복사가 아니라 **이동**을 구현할 수 있다. 
rvalue ref의 특징 중 하나는 임시 변수(객체)가 소멸하지 않도록 붙잡는다.
### xvalue
값 카테고리 중 하나로 

### 이동
복사는 원본과 복사본이 따로 존재한다. 복사 실행시 원본의 내용을 복사해서 새로운 대상에서 넘겨준다.
하지만 이동의 경우 소유권을 넘겨 받는다. 곧 사라질 객체의 자원을 복사하지 않고 넘겨받는 방식. 기본 복사 생성자에서는 원본 객체의 주소를 복사본도 들고 있는 형태이다. 즉 2개의 객체가 같은 곳을 가리키는 방식이라 dangling pointer, double free 같은 문제가 발생할 수 있다. 
이동 생성자의 경우 포인터를 복사 하는 것 까지는 같은데 원본의 포인터를 nullptr로 밀어야한다. 이러면 임시 객체가 사라질 때 원래 값이 존재 했던 메모리를 삭제할 수 없다. 임시 객체가 가졌던 소유권이 다른 객체로 이동된 경우라고 볼 수 있다.
이동 대입 연산자의 경우도 동일하다.

### std::move
std::move는 lvalue를 rvalue로 캐스팅해주는 함수로 실제 객체를 이동 시키는 함수가 아님에 주의하자. 단지 이동이 가능한 상태로 만들어  줄뿐이다.
정확한 설명은 객체를 xvalue로 캐스팅한다. xvalue에 관한 설명은 Value Category를 참고하자. xvalue가 되었기 때문에 복사 대신에 이동이 가능해진다.

<br>

## RVO(Return Value Optimization)
컴파일러가 수행하는 반환값 최적화의 한 종류로 함수가 **임시객체**를 반환할때 복사/이동이 생략되고 함수를 호출한 객체의 스택 메모리에 반환값을 바로 생성하는 것을 의미한다. 
원래는 반환값을 호출한 객체에 복사하는 과정이 있어야했는데 이를 줄여준다. C++17부터는 RVO가 의무적으로 적용된다.


```cpp
FVector GetPos()
{
	// RVO로 인해서 복사/이동이 생략되어 호출자의 스택에 생성
	return FVector(0,0,0);
}
```

<br>

## NRVO(Named Return Value Optimization)
컴파일러가 수행하는 반환값 최적화의 한 종류로 함수가 **지역객체**(주로 이름이 있는 객체)를 반환할때 복사/이동이 생략되고 함수를 호출한 객체의 스택 메모리에 반환값을 바로 생성하는 것을 의미한다.
원래는 반환값을 호출한 객체에 복사하는 과정이 있어야했는데 이를 줄여준다. 조건을 충족한다고 무조건 적용되는 것은 아니고 적용이 안된경우 복사가 아니라 이동을 우선으로 적용해준다.

```cpp
TUniquePtr<FMazeData> AMazeActor::MakeMazeData()
{
	TUniquePtr<FMazeData> Maze = MakeUnique<FMazeData>();
	Maze->MakeMaze(Width, Height, Seed, AlgoType);

	// Maze 자체는 Lvalue이지만, NRVO를 시도해서 호출자 위치에 바로 생성하거나 실패시 이동시킴
	// 여기서 std::move 혹은 MoveTemp()를 사용하면 NRVO의 이점을 활용하지 못함.
	return Maze;
}
```
