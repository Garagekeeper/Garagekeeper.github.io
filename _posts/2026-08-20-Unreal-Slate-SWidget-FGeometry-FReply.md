---
title: "UE5 Slate 기초: SWidget, FGeometry, FReply로 이해하는 UMG 내부 구조"
date: 2026-08-20 20:38:20 +0900
last_modified_at: 2026-11-27 09:55:00 +0900
description: "UMG의 UWidget이 내부적으로 Slate의 SWidget을 감싸는 구조와, 좌표 정보(FGeometry)·입력 응답(FReply)의 핵심 개념을 정리"
categories: [Unreal Engine, UI] #[upper, lower]
tags: [cpp, unreal, slate, umg, swidget, ui] #must be lower
math: true
mermaid: true
---

<br>

> 이 글은 **2026-08-20**에 개인 Obsidian 학습 노트로 작성한 내용을 **2026-11-27**에 블로그 양식으로 다듬어 옮긴 글입니다.  
> 원본 작성 커밋: [0820_수업 (2026-08-20) (`fb94e8d`)](https://github.com/Garagekeeper/UnrealWikiObsidian/commit/fb94e8deb133e2c12060b9a7db4be6596ca91f36)
{: .prompt-info }

# 개요

언리얼에서 게임 UI를 만들 때는 주로 UMG(`UUserWidget`, `UImage`, `UTextBlock` 등)를 쓰지만, 조금만 깊이 들어가 드래그 앤 드롭이나 정확한 위젯 위치 계산, 에디터 패널 제작까지 건드리게 되면 반드시 **Slate**의 `SWidget`, `FGeometry`, `FReply`를 만나게 된다.

이 세 가지가 서로 어떻게 연결되어 있는지 엔진 코드와 함께 정리했다.

<br>

# 1. `SWidget`과 `UWidget`의 관계

**Slate**는 순수 C++ 기반의 언리얼 UI 프레임워크다. 언리얼 에디터 자체와 Widget Reflector 역시 모두 Slate로 만들어졌다.

* `SWidget`은 Slate의 최상위 기본 클래스다.
* `UObject`가 아니므로 언리얼 GC의 관리를 받지 않으며, 대신 **언리얼 스마트 포인터(`TSharedPtr`, `TSharedRef`, `TWeakPtr`)**로 수명을 관리한다.
* 우리가 블루프린트/에디터 디자이너에서 다루는 **`UWidget`(UMG)은 사실 순수 C++ 객체인 `SWidget`을 에디터와 블루프린트에서 쉽게 조작할 수 있도록 감싼 래퍼(Wrapper) 클래스**다.

실제 `UWidget` 헤더를 보면 내부에 `TWeakPtr<SWidget>`을 들고 있는 것을 확인할 수 있다.

```cpp
// Widget.h
protected:
	/** The underlying SWidget. */
	TWeakPtr<SWidget> MyWidget;

	/** The underlying SWidget for the Component wrapper widget. */
	TWeakPtr<SWidget> ComponentWrapperWidget;
```

그리고 `UImage::SynchronizeProperties()` 같은 함수를 열어보면, `UWidget` 쪽에서 바뀐 프로퍼티 값을 실제 화면에 그려지는 `SImage`로 그대로 전달해 주는 구조임을 알 수 있다. 에디터에서 프로퍼티 변경을 실시간 반영할 때 `SynchronizeProperties()`를 오버라이드하는 이유가 바로 이 때문이다.

```cpp
// Image.cpp
void UImage::SynchronizeProperties()
{
	Super::SynchronizeProperties();

	TAttribute<FSlateColor> ColorAndOpacityBinding = PROPERTY_BINDING(FSlateColor, ColorAndOpacity);
	TAttribute<const FSlateBrush*> ImageBinding = OPTIONAL_BINDING_CONVERT(FSlateBrush, Brush, const FSlateBrush*, ConvertImage);

	if (MyImage.IsValid())
	{
		MyImage->SetImage(ImageBinding);
		MyImage->InvalidateImage();
		MyImage->SetColorAndOpacity(ColorAndOpacityBinding);
		MyImage->SetOnMouseButtonDown(BIND_UOBJECT_DELEGATE(FPointerEventHandler, HandleMouseButtonDown));
	}
}
```

> 결국 Slate를 이해하면 게임 내 UMG 커스텀뿐만 아니라, 언리얼 에디터 자체의 패널이나 툴 UI를 원하는 대로 확장(플러그인 제작 등)하는 데까지 그대로 이어진다.

<br>

# 2. `FGeometry` (위젯의 위치와 크기 정보)

`FGeometry`는 Slate에서 특정 위젯의 **로컬 크기, 스케일, 변환, 그리고 절대 좌표(Absolute Position)**를 표현하는 구조체다.

## 주의할 점 2가지

1. **절대 좌표의 원점 `(0, 0)`**
   * `FGeometry`가 다루는 절대 좌표는 게임 뷰포트 좌상단이 아니라 **모니터(데스크톱) 화면의 좌상단이 `(0, 0)`**이다. 뷰포트 기준 좌표가 필요할 때는 좌표 변환 함수를 거쳐야 한다.
2. **`GetTickSpaceGeometry()`의 호출 시점**
   * 해상도나 레이아웃 변경에 따라 위젯 크기와 위치는 바뀔 수 있으므로 최신 지오메트리를 얻을 때 `GetTickSpaceGeometry()`를 사용한다.
   * 단, `GetTickSpaceGeometry()`는 **직전 프레임의 렌더링 결과를 캐시해 반환**하므로, `NativeConstruct()` 시점에는 크기와 위치 값이 비어(0) 있다. 첫 번째 `NativeTick()` 이후부터 유효한 값을 얻을 수 있다는 점을 주의해야 한다.

<br>

# 3. `FReply` (입력 이벤트 처리 결과)

`FReply`는 마우스 클릭이나 키 입력 같은 Slate 입력 이벤트 핸들러의 반환 타입이다. 단순히 "성공/실패"만 돌려주는 것이 아니라 **Slate 입력 시스템에게 이 이벤트를 어떻게 후속 처리할지 지시**하는 역할을 한다.

* `FReply::Handled()`: 현재 위젯이 이벤트를 소비했으므로 상위/뒤쪽 위젯으로 전파하지 않음
* `FReply::Unhandled()`: 처리하지 않았으므로 이벤트를 통과시켜 다음 위젯이나 게임 입력으로 넘김
* `.DetectDrag(TakeWidget(), EKeys::LeftMouseButton)`: 현재 마우스 입력이 드래그로 이어지는지 Slate 시스템에 감지를 요청

인벤토리 슬롯에서 마우스 왼쪽 버튼을 눌렀을 때 드래그 감지를 시작하는 예시는 아래와 같다.

```cpp
// InventorySlotWidget.cpp
FReply UInventorySlotWidget::NativeOnMouseButtonDown(const FGeometry& InGeometry, const FPointerEvent& InMouseEvent)
{
	if (InMouseEvent.IsMouseButtonDown(EKeys::LeftMouseButton))
	{
		if (FInventorySlot* InvenSlot = TargetInventory->GetSlot(Index))
		{
			if (InvenSlot->IsEmpty())
			{
				return Super::NativeOnMouseButtonDown(InGeometry, InMouseEvent);
			}

			// 이벤트를 소비하고, 좌클릭 드래그 감지를 Slate에 요청
			return FReply::Handled().DetectDrag(TakeWidget(), EKeys::LeftMouseButton);
		}
	}

	return Super::NativeOnMouseButtonDown(InGeometry, InMouseEvent);
}
```

<br>

# 정리

* **`SWidget`**: Slate의 핵심 순수 C++ 위젯(스마트 포인터 기반). UMG의 `UWidget`은 이를 감싸 에디터·BP와 연결하는 래퍼이며, `SynchronizeProperties()`로 변경 사항을 동기화한다.
* **`FGeometry`**: 위젯의 크기와 모니터 기준 절대 위치 정보. `GetTickSpaceGeometry()`는 첫 `NativeTick` 이후부터 유효하다.
* **`FReply`**: Slate 입력 이벤트의 소비 여부(`Handled`/`Unhandled`)와 드래그 감지(`DetectDrag`), 포커스 등 후속 동작을 시스템에 전달하는 응답 구조체다.
