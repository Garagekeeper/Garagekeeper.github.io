---
title: "UE5 GAS(Gameplay Ability System) 정리 - 1: ASC, AttributeSet, GameplayEffect와 Meta Attribute"
date: 2026-09-17 19:53:31 +0900
last_modified_at: 2026-11-27 09:55:00 +0900
description: "GAS의 핵심 구성요소, ASC와 AttributeSet 초기 세팅, 3가지 디버깅 방법, GameplayEffect 적용과 Meta Attribute 패턴까지 정리"
categories: [Unreal Engine, GAS] #[upper, lower]
tags: [cpp, unreal, gas, attribute_set, gameplay_effect, gameplay_tag] #must be lower
math: true
mermaid: true
---

<br>

> 이 글은 **2026-09-15 ~ 2026-09-17**에 개인 Obsidian 학습 노트로 작성한 내용을 **2026-11-27**에 블로그 양식으로 다듬어 옮긴 글입니다.  
> 원본 작성 커밋: [0917_수업 (2026-09-17) (`9da4de1`)](https://github.com/Garagekeeper/UnrealWikiObsidian/commit/9da4de1f56c883f139a03ca83ad8538ae4189898)
{: .prompt-info }

# 개요

**GAS(Gameplay Ability System)**는 포트나이트에서 검증된 언리얼의 공식 스킬·스탯·버프/디버프 프레임워크다.
초기 러닝 커브가 꽤 있는 편이지만, 데이터 기반으로 스킬과 상태 이상을 구조화할 수 있고 멀티플레이어 예측(Prediction)과 복제까지 체계적으로 지원한다.

이번 1편에서는 GAS의 전체 구조와 **ASC · AttributeSet · 디버깅 · GameplayEffect · Meta Attribute**까지 정리한다.

<br>

# 1. GAS 핵심 구성요소

```mermaid
flowchart LR
  ASC["AbilitySystemComponent (ASC)<br/>전체 관리·실행 주체"] --> GA["GameplayAbility<br/>스킬·행동"]
  ASC --> AS["AttributeSet<br/>체력·스태미나 등 스탯"]
  ASC --> TAG["GameplayTag<br/>계층적 상태 식별자"]
  GA --> GE["GameplayEffect<br/>스탯 변경·버프·디버프"]
  GE --> AS
  GE --> GC["GameplayCue<br/>VFX·사운드·카메라 셰이크"]
```

| 구성요소 | 역할 |
|---|---|
| **AbilitySystemComponent (ASC)** | GAS를 관리하고 구동하는 핵심 컴포넌트 (디버깅 편의상 Pawn 이상에 배치) |
| **AttributeSet** | 캐릭터의 수치 스탯(Health, Stamina, Armor 등) 정의 및 변경 후처리 |
| **GameplayEffect (GE)** | 스탯 증감, 버프/디버프, 쿨다운, 코스트 등을 데이터로 표현 |
| **GameplayAbility (GA)** | 캐릭터가 수행할 수 있는 스킬이나 행동 단위 |
| **GameplayTag** | `GAS.Test.Debuff.Curse` 같은 계층적 상태·조건 식별자 |
| **GameplayCue (GC)** | 이펙트 결과에 따른 파티클·사운드 등 시청각 연출 |

<br>

# 2. ASC와 `UAttributeSet` 기본 세팅

## `UAttributeSet` 작성과 `FGameplayAttributeData`

각 스탯은 `FGameplayAttributeData`로 선언하며 두 값을 가진다.

* **`BaseValue`**: 버프가 모두 해제되었을 때 돌아가는 영구 기본값
* **`CurrentValue`**: 일시적인 버프/디버프 Modifier가 모두 합산된 현재 값

`ATTRIBUTE_ACCESSORS_BASIC` 매크로를 붙이면 `GetHealthAttribute()`, `GetHealth()`, `SetHealth()`, `InitHealth()`가 자동 생성된다. 단, 런타임 수치 변경은 `SetHealth()`를 직접 부르기보다 **GameplayEffect를 통해 변경하는 것이 정석**이다.

```cpp
// StatAttributeSet.h
UCLASS()
class GAS_STUDY_API UStatAttributeSet : public UAttributeSet
{
	GENERATED_BODY()

public:
	UStatAttributeSet();

	UPROPERTY(BlueprintReadOnly, Category = "Base Stat")
	FGameplayAttributeData Health;
	ATTRIBUTE_ACCESSORS_BASIC(UStatAttributeSet, Health);

	UPROPERTY(BlueprintReadOnly, Category = "Base Stat")
	FGameplayAttributeData Stamina;
	ATTRIBUTE_ACCESSORS_BASIC(UStatAttributeSet, Stamina);
};

// StatAttributeSet.cpp
UStatAttributeSet::UStatAttributeSet()
{
	InitHealth(100.f);
	InitStamina(100.f);
}
```

## 캐릭터에 ASC 연결 (`IAbilitySystemInterface`)

캐릭터는 `IAbilitySystemInterface`를 구현해 외부에서 `GetAbilitySystemComponent()`로 ASC에 접근할 수 있게 만든다.
그리고 **`InitAbilityActorInfo(OwnerActor, AvatarActor)`를 먼저 호출한 뒤에** 어트리뷰트 변경 델리게이트를 바인딩해야 정상 동작한다.

* `OwnerActor`: ASC를 논리적으로 소유하는 액터 (예: PlayerState 또는 캐릭터)
* `AvatarActor`: 월드에서 실제로 영향을 받는 물리적 액터 (예: 캐릭터/폰)

```cpp
// TestCharacter.cpp
void ATestCharacter::BeginPlay()
{
	Super::BeginPlay();

	if (IsValid(AbilitySystemComponent))
	{
		AbilitySystemComponent->InitAbilityActorInfo(this, this);

		FOnGameplayAttributeValueChange& OnHealthChange =
			AbilitySystemComponent->GetGameplayAttributeValueChangeDelegate(UStatAttributeSet::GetHealthAttribute());
		OnHealthChange.AddUObject(this, &ATestCharacter::OnHealthChanged);
	}
}
```

<br>

# 3. GAS 디버깅 방법 3가지

`UAttributeSet`은 생성자에서 `CreateDefaultSubobject`로 붙여도 일반 컴포넌트처럼 에디터 디테일 창에 바로 보이지 않는다. 대신 GAS 전용 디버그 도구를 사용한다.

### 1) Gameplay Debugger (`'` 키 → 넘버패드 `3`)
플레이 중 작은따옴표(`'`)를 눌러 Gameplay Debugger를 열고 넘버패드 `3`으로 AbilitySystem 카테고리를 켠다. 컨트롤러가 붙은 Pawn 이상 대상을 자세히 볼 때 유용하다.

![GAS Debug Apostrophe](/assets/img/unreal/gas_debug_apostrophe.webp)

### 2) `AbilitySystem.DebugAttribute [AttributeName ...]`
콘솔 명령어로 특정 어트리뷰트 값 변화만 화면에 고정해 추적할 때 사용한다.

![GAS Debug Attribute](/assets/img/unreal/gas_debug_attribute.webp)

### 3) `ShowDebug AbilitySystem`
가장 범용적인 콘솔 명령어다. 넘버패드가 없어도 쓸 수 있고, `PageUp` / `PageDown` 키로 월드 내 다른 캐릭터로 대상을 빠르게 전환하며 Attribute, Active GE, Granted Tags, Abilities를 한눈에 볼 수 있다.

![ShowDebug AbilitySystem](/assets/img/unreal/gas_showdebug.webp)

<br>

# 4. GameplayEffect (GE)

GameplayEffect는 어트리뷰트를 수정하거나 태그를 부여하는 데이터 에셋이다.

## 주요 설정 항목

* **Duration Policy**: `Instant`(즉시 영구 변경), `Has Duration`(지정 시간 동안 유지), `Infinite`(직접 제거할 때까지 유지)

![GE Duration Policy](/assets/img/unreal/gas_ge_duration.webp)

* **Periodic Inhibition Policy**: 주기적(DoT 등) GE가 태그 조건 때문에 일시 정지(Inhibited)되었다가 해제될 때 타이머를 어떻게 처리할지 결정 (`NeverReset`, `ResetPeriod`, `ExecuteAndResetPeriod`)
* **Components**: `Immunity`(특정 태그/어트리뷰트 변경 면역), `Chance To Apply`(적용 확률) 등. 등록된 모든 Component의 `CanGameplayEffectApply()`가 `true`를 반환해야 GE가 최종 적용된다.

![GE Immunity Component](/assets/img/unreal/gas_ge_immunity.webp)

* **Modifier 크기 지정 방식**:
  * **Scalable Float / Curve Table**: 레벨에 따라 Linear, Constant, Cubic, Composite 커브 테이블에서 수치 조회
  * **Attribute Based**: 다른 어트리뷰트 값에 비례해 계산 (`Snapshot` 체크 시 이펙트 생성 시점의 값 캡처)
  * **Custom Calculation Class (MMC)**: `UGameplayModMagnitudeCalculation` 상속 클래스로 커스텀 계산
  * **SetByCaller**: C++ 코드에서 `FGameplayTag`를 키로 런타임에 수치를 동적으로 주입

![GE SetByCaller](/assets/img/unreal/gas_ge_setbycaller.webp)

## C++에서 GameplayEffect 적용 흐름

```cpp
void ATestActor::ApplyGameplayEffect()
{
	if (!Target || !GameplayEffectClass || !ASC) return;

	UAbilitySystemComponent* TargetASC = Target->GetAbilitySystemComponent();
	if (!TargetASC) return;

	// 1. EffectContext 생성 (출처·가해자 정보 기록)
	FGameplayEffectContextHandle EffectContext = ASC->MakeEffectContext();
	EffectContext.AddSourceObject(this);
	EffectContext.AddInstigator(GetInstigator(), this);

	// 2. EffectSpec 생성
	FGameplayEffectSpecHandle SpecHandle = ASC->MakeOutgoingSpec(GameplayEffectClass, EffectLevel, EffectContext);
	if (!SpecHandle.IsValid()) return;

	// 3. (선택) SetByCaller로 동적 수치 주입
	if (SetByCallerTag.IsValid())
	{
		SpecHandle.Data->SetSetByCallerMagnitude(SetByCallerTag, SetByCallerMagnitude);
	}

	// 4. 대상 ASC에 Spec 적용
	FActiveGameplayEffectHandle ActiveHandle = ASC->ApplyGameplayEffectSpecToTarget(*SpecHandle.Data.Get(), TargetASC);
}
```

<br>

# 5. Meta Attribute 패턴

**Meta Attribute**는 캐릭터에 영구 저장되는 스탯이 아니라, **연산 중간에 값을 임시로 받아 넘기는 통로 역할의 어트리뷰트**다. 대표적으로 `Damage`나 `StaminaCost`가 있다.

* 공격 GE가 `Health`를 직접 깎지 않고 `Damage`라는 Meta Attribute에 값을 더한다.
* `UStatAttributeSet::PostGameplayEffectExecute()`에서 `Damage` 변경을 감지해 방어력 차감, 최소 데미지 보정, 쉴드 흡수, `Health` 클램핑을 **한 곳에서 일괄 처리**하고 `Damage`를 `0`으로 초기화한다.

```cpp
// StatAttributeSet.cpp
void UStatAttributeSet::PostGameplayEffectExecute(const FGameplayEffectModCallbackData& Data)
{
	Super::PostGameplayEffectExecute(Data);

	if (Data.EvaluatedData.Attribute == GetDamageAttribute())
	{
		const float LocalDamage = GetDamage();
		SetDamage(0.0f);

		if (LocalDamage > 0.0f)
		{
			// 방어력, 최소 데미지 등 최종 피해 계산을 한 곳에서 관리
			float FinalDamage = LocalDamage - GetArmor();
			FinalDamage = FMath::Max(1.0f, FinalDamage);

			const float NewHealth = FMath::Clamp(GetHealth() - FinalDamage, 0.0f, GetMaxHealth());
			SetHealth(NewHealth);
		}
	}
	else if (Data.EvaluatedData.Attribute == GetStaminaCostAttribute())
	{
		const float LocalCost = GetStaminaCost();
		SetStaminaCost(0.0f);

		if (LocalCost > 0.0f)
		{
			const float FinalCost = FMath::Max(1.0f, LocalCost);
			const float NewStamina = FMath::Clamp(GetStamina() - FinalCost, 0.0f, GetMaxStamina());
			SetStamina(NewStamina);
		}
	}
}
```

이렇게 "데미지 계산"과 "실제 체력 반영"을 분리해 두면 나중에 보호막이나 피해 감소 기획이 추가되어도 모든 공격 GE를 고치지 않고 `PostGameplayEffectExecute()` 한 곳만 수정하면 된다.

<br>

# 정리

* GAS는 **ASC → AttributeSet / GameplayEffect / GameplayAbility / GameplayTag / GameplayCue**의 역할 분리가 핵심이다.
* `InitAbilityActorInfo()` 이후에 어트리뷰트 변경 델리게이트를 바인딩하며, 런타임 디버깅은 `ShowDebug AbilitySystem`이 가장 편리하다.
* `Damage` 같은 **Meta Attribute**를 두면 피해 공식과 상태 반영 로직을 `PostGameplayEffectExecute()` 한 곳에 깔끔하게 모을 수 있다.

다음 2편에서는 **MMC vs ExecutionCalculation, Stacking, GameplayAbility와 Meta Attribute 코스트 체크, UAbilityTask, GameplayCue**를 이어서 정리한다.
