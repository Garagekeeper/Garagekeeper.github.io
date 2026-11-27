---
title: "UE5 전략 패턴(Strategy Pattern)과 EditInlineNew / DefaultToInstanced"
date: 2026-08-21 18:55:23 +0900
last_modified_at: 2026-11-27 09:55:00 +0900
description: "아이템 사용 효과를 Strategy 패턴으로 추상화하면서, 언리얼의 EditInlineNew와 DefaultToInstanced 지정자로 에디터 작업성을 끌어올린 정리"
categories: [Unreal Engine, Design Pattern] #[upper, lower]
tags: [cpp, unreal, design_pattern, strategy, editinlinenew, defaulttoinstanced] #must be lower
math: true
mermaid: true
---

<br>

> 이 글은 **2026-08-21**에 개인 Obsidian 학습 노트로 작성한 내용을 **2026-11-27**에 블로그 양식으로 다듬어 옮긴 글입니다.  
> 원본 작성 커밋: [0821_수업 (2026-08-21) (`5025b66`)](https://github.com/Garagekeeper/UnrealWikiObsidian/commit/5025b66a35505139a632bb1b06e67f9f315082a7)
{: .prompt-info }

# 개요

인벤토리 시스템을 만들다 보면 "체력 회복", "돈 추가", "무기 장착", "버프 부여"처럼 아이템마다 사용하는 동작이 전부 다르다. 이걸 `switch`문이나 `if-else`로 한곳에 몰아넣으면 아이템 종류가 늘 때마다 기존 코드를 계속 수정해야 한다.

이럴 때 대표적인 해결책이 **전략 패턴(Strategy Pattern)**이며, 언리얼 엔진에서는 여기에 **`EditInlineNew`**와 **`DefaultToInstanced`** 지정자를 붙이면 에디터의 DataAsset 안에서 전략 객체를 바로 생성하고 수치까지 편집할 수 있다.

<br>

# 1. 전략 패턴(Strategy Pattern) 구조

전략 패턴은 행동(알고리즘)을 별도의 전략 객체로 캡슐화해, 실행 시점에 전략을 교체할 수 있도록 **알고리즘과 사용자를 분리**하는 패턴이다.

![Strategy Pattern UML](/assets/img/unreal/strategy_pattern_uml.webp)

* **`StrategyInterface`**: 공통 행동 규약을 추상화 (`UItemAction`)
* **`Strategy`**: 실제 행동을 구현한 파생 클래스 (`UItemAction_Money`, `UItemAction_Heal` 등)
* **`Context`**: 전략 객체를 보유하고 실행을 위임 (`UUsableItemDataAsset`)
* **`Client`**: Context를 통해 전략 실행을 요청 (인벤토리 컴포넌트)

<br>

# 2. 언리얼 C++로 전략 패턴 구현하기

## Strategy 기반 클래스 (`UItemAction`)

```cpp
// ItemAction.h
UCLASS(Abstract, Blueprintable, EditInlineNew, DefaultToInstanced)
class UNREAL_CPP_API UItemAction : public UObject
{
	GENERATED_BODY()

public:
	UFUNCTION(BlueprintNativeEvent, Category = "ItemAction")
	void ExecuteAction(AActor* InInstigator, AActor* InTarget);

	// UHT 제약: Abstract 클래스라도 BlueprintNativeEvent는 순수 가상(= 0)으로 둘 수 없어 빈 바디가 필요하다.
	virtual void ExecuteAction_Implementation(AActor* InInstigator, AActor* InTarget) {}
};
```

## 구체 전략 클래스 (`UItemAction_Money`)

```cpp
// ItemAction_Money.h
UCLASS()
class UNREAL_CPP_API UItemAction_Money : public UItemAction
{
	GENERATED_BODY()

public:
	UPROPERTY(EditAnywhere, BlueprintReadOnly, Category = "Money")
	int32 Money = 100;

public:
	virtual void ExecuteAction_Implementation(AActor* InInstigator, AActor* InTarget) override;
};

// ItemAction_Money.cpp
void UItemAction_Money::ExecuteAction_Implementation(AActor* InInstigator, AActor* InTarget)
{
	if (IInventoryUserInterface* InvenUser = Cast<IInventoryUserInterface>(InTarget))
	{
		FCommandResult Res;
		InvenUser->ExecuteInventoryCommand(FInventoryCommand::MakeMoney(Money), Res);
	}
	UE_LOG(LogTemp, Display, TEXT("돈 %d 추가하기"), Money);
}
```

## Context (`UUsableItemDataAsset`)와 사용처

```cpp
// UsableItemDataAsset.h
UCLASS()
class UNREAL_CPP_API UUsableItemDataAsset : public UMiscItemDataAsset
{
	GENERATED_BODY()

public:
	// UItemAction의 DefaultToInstanced 덕분에 Instanced 지정자가 자동 적용된다.
	UPROPERTY(EditAnywhere, Category = "ItemData|Action")
	TObjectPtr<UItemAction> ItemAction = nullptr;
};
```

```cpp
// 인벤토리 컴포넌트에서 아이템 사용 시
if (Usable && Usable->ItemAction)
{
	Usable->ItemAction->ExecuteAction(GetOwner(), GetOwner());
	UpdateSlotCount(InIndex, -1);
}
```

이제 새로운 아이템 효과가 필요해도 인벤토리 코드를 건드릴 필요 없이 `UItemAction`을 상속한 전략 클래스만 추가하면 된다.

<br>

# 3. 핵심 지정자: `EditInlineNew`와 `DefaultToInstanced`

위 코드의 `UCLASS(Abstract, Blueprintable, EditInlineNew, DefaultToInstanced)`에서 언리얼 특유의 강력함이 나오는 부분이 바로 뒤쪽 두 지정자다.

## `EditInlineNew`

기본적으로 언리얼 디테일 패널에서 `TObjectPtr<UObject>` 타입 프로퍼티에 값을 넣으려면, 콘텐츠 브라우저에 별도의 블루프린트/에셋을 미리 만들어 두고 그 참조를 연결해야 한다.

![EditInlineNew 적용 전](/assets/img/unreal/editinlinenew_before.webp)

하지만 클래스에 **`EditInlineNew`**를 붙이면, 별도의 에셋을 만들지 않아도 **디테일 패널 드롭다운에서 타입을 고르는 즉시 새로운 `UObject` 인스턴스가 인라인으로 생성되고, 내부 프로퍼티(`Money` 등)를 펼쳐서 바로 수정**할 수 있다.

![EditInlineNew 적용 후 드롭다운](/assets/img/unreal/editinlinenew_after_1.webp)
![EditInlineNew 적용 후 인라인 편집](/assets/img/unreal/editinlinenew_after_2.webp)

## `DefaultToInstanced`

인라인으로 생성한 `UObject`가 소유자(여기서는 DataAsset)의 **하위 서브오브젝트(Instanced)**로 직렬화·저장되고 복제 시 Deep Copy되려면, 원래는 해당 프로퍼티마다 `UPROPERTY(EditAnywhere, Instanced)`처럼 `Instanced`를 일일이 붙여줘야 한다.

클래스 선언에 **`DefaultToInstanced`**를 붙여두면, **이 타입을 가리키는 모든 `UPROPERTY` 포인터 변수에 자동으로 `Instanced` 속성이 적용**되어 반복 작업과 누락 실수를 방지할 수 있다.

| 지정자 | 역할 |
|---|---|
| `Abstract` | 기반 클래스 자체는 직접 인스턴스화되지 않도록 막음 |
| `Blueprintable` | 필요 시 블루프린트에서도 새 전략 파생 클래스를 만들 수 있게 허용 |
| `EditInlineNew` | 디테일 패널에서 별도 에셋 없이 즉석으로 인스턴스를 생성하고 프로퍼티 편집 가능 |
| `DefaultToInstanced` | 이 클래스를 참조하는 모든 `UPROPERTY`에 `Instanced` 자동 적용 (소유자와 함께 직렬화 + Deep Copy) |

<br>

# 정리

* 아이템 사용 효과처럼 변하는 로직은 `UObject` 기반 **전략 패턴**으로 분리하면 호출부와 데이터 에셋이 깔끔하게 유지된다.
* `UCLASS(Abstract, Blueprintable, EditInlineNew, DefaultToInstanced)` 조합을 사용하면 기획자나 개발자가 에디터의 DataAsset 안에서 전략 클래스를 골라 수치까지 바로 세팅할 수 있다.
* `Abstract` 클래스에서 `BlueprintNativeEvent`를 선언할 때는 UHT 제약으로 인해 `_Implementation`에 빈 바디를 제공해야 한다.
