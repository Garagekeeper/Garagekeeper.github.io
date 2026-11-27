---
title: "UE5 Slate 기초: SWidget, FGeometry, FReply"
date: 2026-08-20 20:38:20 +0900
last_modified_at: 2026-11-27 10:15:00 +0900
description: ""
categories: [Unreal Engine, UI] #[upper, lower]
tags: [cpp, unreal, slate, umg, swidget, ui] #must be lower
math: true
mermaid: true
---

<br>

> 이 글은 **2026-08-20**에 개인 Obsidian 학습 노트로 작성한 내용을 **2026-11-27**에 그대로 옮겨 게시한 글입니다.  
> 원본 작성 커밋: [0820_수업 (2026-08-20) (`fb94e8d`)](https://github.com/Garagekeeper/UnrealWikiObsidian/commit/fb94e8deb133e2c12060b9a7db4be6596ca91f36)
{: .prompt-info }

<br>
## SWidget
Swidget 은 UE에서 제공하는 Frame Work인 [Slate](https://dev.epicgames.com/documentation/unreal-engine/slate-overview-for-unreal-engine)에서 가장 기본이 되는 객체이다. UWidget이 아니기 때문에 GC를 사용할 수 없어서 내부적으로 스마트 포인터를 사용한다. 언리얼 엔진 에디터도 Slate를 사용해서 제작되었으며 우리가 사용하는 Widget Reflector또한 Slate기반으로 작동한다. 그렇다면 SWidget은 UWidget과 어떤 관계일까? 몇가지 자료들을 살펴본 결과 UWidget은 SWidget을 BluePrint 혹은 에디터상에서 사용할 수 있도록 해주는 래퍼클래스라고 생각하면 될것같다. Slate는 순수 c++을 사용해서 UI를 그려주기 때문에, 이를 GUI를 통해서 생성 조작하기 위해서 UWdiget이라는 형태가 탄생한 것이다. 실제로 UWidget은 내부에 SWidget을 변수로 들고 있으며, UWiget을 변경하면 변경내용을 SWidget으로 그대로 넘겨주는 코드도 많다.

여태까지의 내용은 그다지 흥미롭지 않을 수 있다. 하지만 내가 공부하면서 알아낸것들 중에서 가장 흥미로운 내용은 에디터를 내가 원하는대로 수정할 수 있다는 점이다. 원하는 위치에 원하는 UI를 배치하고 기능을 연결한다면 '마개조'라 칭하는 일들을 할 수 있을지도 모른다.

```cpp
protected:
	// UWidget의 내부에서 SWidGet을 가지고 있다.
	/** The underlying SWidget. */
	TWeakPtr<SWidget> MyWidget;

	/** The underlying SWidget for the Component wrapper widget. */
	TWeakPtr<SWidget> ComponentWrapperWidget;
```

```cpp
// SynchronizeProperties에서는 UImage에서 변화된 값들을 토대로 SImage를 변경해준다. 
// 여기서 SImga가 실제 우리 눈에 보이는 위젯이다.

// 에디터에서 값의 변화를 바로 적용하고 싶을때 SynchronizeProperties를 오버라이드해서 사용했는데 
// 바로 이거다.
void UImage::SynchronizeProperties()
{
	Super::SynchronizeProperties();

PRAGMA_DISABLE_DEPRECATION_WARNINGS
	TAttribute<FSlateColor> ColorAndOpacityBinding = PROPERTY_BINDING(FSlateColor, ColorAndOpacity);
	TAttribute<const FSlateBrush*> ImageBinding = OPTIONAL_BINDING_CONVERT(FSlateBrush, Brush, const FSlateBrush*, ConvertImage);
PRAGMA_ENABLE_DEPRECATION_WARNINGS
	if (MyImage.IsValid())
	{
		MyImage->SetImage(ImageBinding);
		MyImage->InvalidateImage();
		MyImage->SetColorAndOpacity(ColorAndOpacityBinding);
		MyImage->SetOnMouseButtonDown(BIND_UOBJECT_DELEGATE(FPointerEventHandler, HandleMouseButtonDown));
	}
}
```

[SWidget에 직관적인 이해를 얻을 수 있었던 글](https://create-frame.tistory.com/4)

<br>

## [FGeometry](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/SlateCore/FGeometry)
공식 설명에 따르면 Slate에서 Widget의 위치, 크기 그리고 절대위치등을 표현하는 구조체라고 한다. 주로 어떤 위젯에대한 정보를 제공하기 위해서 SWidget과 함께 사용된다고 한다.
여기서 절대좌표란 화면좌표계를 기준으로 해당 위젯이 어디서 시작하는지를 의미하는데, 게임화면의 좌상단에서(0,0)으로 시작하는게 아니라 모니터 기준 좌상단이 (0,0)으로 시작하는 좌표를 의미한다. 여기서 위치 크기등은 화면 해상도에 따라서 바뀔 수 있기때문에 `GetTickSpaceGeometry()`을 통해서 가장 최근의 값을 가져오는것이 좋다. 주의할 점은 `GetTickSpaceGeometry()`은 저번 프레임에서의 랜더링 결과를 가져오기 때문에 `NativeConstruct` 같은 타이밍의 함수에서는 크기와 위치의 값이 비어있다. 첫 번째 NativeTick 이후로 유용하다.

<br>

## [FReply](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/SlateCore/FReply)

FReply는 Slate 이벤트가 반환하는 것으로 단순히 값을 반환하는것이 아니라 시스템에게 이벤트가 어떻게 처리되었는지 알려주는 구조체이다.
`FReply::Handled()`, `FReply::UnHandled()` 과 같은 함수를 통해서 현재 위젯이 이벤트를 처리했는지, 통과 시키는지 시스템에 알려준다. 또한 `.DetectDrag(...)`를 통해서 이 입력이 드래그로 이어지는 Slate에게 탐지 요청을 할 수도 있다.
```cpp
FReply UInventorySlotWidget::NativeOnMouseButtonDown(const FGeometry& InGeometry, const FPointerEvent& InMouseEvent)
{
	if (InMouseEvent.IsMouseButtonDown(EKeys::LeftMouseButton))
	{
		if (FInventorySlot* InvenSlot = TargetInventory->GetSlot(Index))
		{
			if (InvenSlot->IsEmpty()) 
				return Super::NativeOnMouseButtonDown(InGeometry, InMouseEvent);

			return FReply::Handled().DetectDrag(TakeWidget(), EKeys::LeftMouseButton);
		}
	}
	return Super::NativeOnMouseButtonDown(InGeometry, InMouseEvent);
}

```
