---
title: "UE5 GAS(Gameplay Ability System) 정리 - 2: Execution, Ability, AbilityTask, GameplayCue"
date: 2026-09-22 14:54:35 +0900
last_modified_at: 2026-11-27 09:55:00 +0900
description: "MMC와 ExecutionCalculation의 차이, GE Stacking 정책, GameplayAbility 생명주기와 Meta Attribute용 CheckCost 오버라이드, UAbilityTask, GameplayCue까지 정리"
categories: [Unreal Engine, GAS] #[upper, lower]
tags: [cpp, unreal, gas, gameplay_ability, ability_task, gameplay_cue, execution] #must be lower
math: true
mermaid: true
---

<br>

> 이 글은 **2026-09-18 ~ 2026-09-22**에 개인 Obsidian 학습 노트로 작성한 내용을 **2026-11-27**에 블로그 양식으로 다듬어 옮긴 글입니다.  
> 원본 작성 커밋: [0918_수업 (2026-09-18) (`ae54aa0`)](https://github.com/Garagekeeper/UnrealWikiObsidian/commit/ae54aa035e5c726a53a6c2f8de557c2389e96247) · [0922_수업 (2026-09-22) (`e260cd6`)](https://github.com/Garagekeeper/UnrealWikiObsidian/commit/e260cd691a0aa64c363c36825d6b333732b9db3a)
{: .prompt-info }

# 개요

이전 [GAS 정리 - 1]({% post_url 2026-09-17-Unreal-GAS-1-ASC-Attribute-Effect %})에서 ASC, AttributeSet, GameplayEffect, Meta Attribute의 기본 흐름을 다뤘다.
이번 2편에서는 실전 스킬 구현에 바로 쓰이는 **MMC vs ExecutionCalculation · Stacking · GameplayAbility · UAbilityTask · GameplayCue**를 정리한다.

<br>

# 1. MMC vs ExecutionCalculation (`ExecCalc`)

복잡한 데미지 공식을 C++로 작성할 때 주로 두 클래스를 쓰게 되는데, 역할이 분명히 다르다.

| 구분 | MMC (`UGameplayModMagnitudeCalculation`) | ExecCalc (`UGameplayEffectExecutionCalculation`) |
|---|---|---|
| **수정 가능한 어트리뷰트** | Modifier 1개(단일 수치 반환) | **여러 어트리뷰트를 동시에 수정 가능** |
| **실행 위치** | 클라이언트 예측(Prediction) 포함 실행 가능 | **서버에서만 실행** |
| **적합한 용도** | 공격력·방어력 기반 순수 수학 공식 | **치명타 확률(랜덤), 스택 조회, 태그 조건 분기 등 복잡한 판정** |
| **적용 가능 GE 타입** | 모든 Duration Policy | `Instant`, `Periodic` GE에서만 실행 |

> **주의**: 치명타처럼 확률(랜덤)이 들어가는 판정을 MMC에 넣으면 멀티플레이 예측·동기화가 어긋나기 쉽고 외부로 치명타 여부를 전파하기도 어렵다. MMC는 순수 계산용으로 두고, 확률·복합 판정은 **`ExecCalc`**에서 처리하는 것이 정석이다.

![GAS Execution](/assets/img/unreal/gas_execution.webp)

## `ExecCalc` 구현 예시 (디버프 스택 + 치명타 데미지)

```cpp
// EC_StackDamage.cpp
struct FStackDamageStatics
{
	DECLARE_ATTRIBUTE_CAPTUREDEF(AttackPower);
	DECLARE_ATTRIBUTE_CAPTUREDEF(CriticalChance);

	FStackDamageStatics()
	{
		// Source의 공격력과 치명타 확률을 이펙트 생성 시점(Snapshot = true) 기준으로 캡처
		DEFINE_ATTRIBUTE_CAPTUREDEF(UStatAttributeSet, AttackPower, Source, true);
		DEFINE_ATTRIBUTE_CAPTUREDEF(UStatAttributeSet, CriticalChance, Source, true);
	}
};

static const FStackDamageStatics& StackDamageStatics()
{
	static FStackDamageStatics Statics;
	return Statics;
}

UEC_StackDamage::UEC_StackDamage()
{
	RelevantAttributesToCapture.Add(StackDamageStatics().AttackPowerDef);
	RelevantAttributesToCapture.Add(StackDamageStatics().CriticalChanceDef);
}

void UEC_StackDamage::Execute_Implementation(
	const FGameplayEffectCustomExecutionParameters& ExecutionParams,
	FGameplayEffectCustomExecutionOutput& OutExecutionOutput) const
{
	const UAbilitySystemComponent* TargetASC = ExecutionParams.GetTargetAbilitySystemComponent();
	if (!TargetASC) return;

	// 1. 대상에게 쌓인 디버프 스택 카운트 집계
	int32 StackCnt = 0;
	if (Debuff)
	{
		FGameplayEffectQuery Query;
		Query.EffectDefinition = Debuff;
		for (const FActiveGameplayEffectHandle& Handle : TargetASC->GetActiveEffects(Query))
		{
			if (const FActiveGameplayEffect* ActiveGE = TargetASC->GetActiveGameplayEffect(Handle))
			{
				StackCnt += ActiveGE->Spec.GetStackCount();
			}
		}
	}

	// 2. 캡처된 Source/Target 태그 및 어트리뷰트 추출
	const FGameplayEffectSpec& Spec = ExecutionParams.GetOwningSpec();
	FAggregatorEvaluateParameters EvalParams;
	EvalParams.SourceTags = Spec.CapturedSourceTags.GetAggregatedTags();
	EvalParams.TargetTags = Spec.CapturedTargetTags.GetAggregatedTags();

	float AttackPower = 0.f;
	float CriticalChance = 0.f;
	ExecutionParams.AttemptCalculateCapturedAttributeMagnitude(StackDamageStatics().AttackPowerDef, EvalParams, AttackPower);
	ExecutionParams.AttemptCalculateCapturedAttributeMagnitude(StackDamageStatics().CriticalChanceDef, EvalParams, CriticalChance);

	// 3. 서버에서 안전하게 치명타 판정
	const float CriticalMultiplier = (FMath::FRand() < CriticalChance) ? CriticalRate : 1.0f;

	// 4. 스택 배율 적용 후 Damage Meta Attribute에 출력
	StackCnt = FMath::Clamp(StackCnt, 0, 30);
	const float StackMultiplier = static_cast<float>(1 << StackCnt);
	const float FinalDamage = (BaseDamage + AttackPower) * StackMultiplier * CriticalMultiplier;

	if (FinalDamage > 0.0f)
	{
		OutExecutionOutput.AddOutputModifier(
			FGameplayModifierEvaluatedData(UStatAttributeSet::GetDamageAttribute(), EGameplayModOp::Additive, FinalDamage)
		);
	}
}
```

<br>

# 2. GameplayEffect Stacking

동일한 버프/디버프가 중첩될 때의 동작은 GE의 **Stacking** 설정으로 제어한다.

![GE Stacking 설정](/assets/img/unreal/gas_stacking.webp)

* **Stacking Type**: `No Stacking` / `Aggregate by Target`(대상 기준 통합) / `Aggregate by Source`(시전자별 별도 스택)
* **Stack Limit Count**: 최대 중첩 수
* **Stack Duration Refresh Policy**: 중첩 갱신 시 지속시간 처리 (`RefreshOnSuccessfulApplication`, `NeverRefresh`, `ExtendDuration`)
* **Stack Period Reset Policy**: 중첩 갱신 시 Periodic 틱 타이머 초기화 여부
* **Stack Expiration Policy**: 지속시간 만료 시 처리 (`ClearEntireStack`, `RemoveSingleStackAndRefreshDuration`, `RefreshDuration`)

<br>

# 3. GameplayAbility (GA)

Ability는 ASC에 **부여(`GiveAbility`)**한 뒤 **발동(`TryActivateAbility`)**하는 개념으로 사용한다. 생성자에서 `InstancingPolicy`(예: `InstancedPerActor`)와 `NetExecutionPolicy`를 반드시 지정한다.

![GameplayAbility 생명주기](/assets/img/unreal/gas_ability_lifecycle.png)

## 핵심 생명주기 함수

1. `CanActivateAbility()`: 태그 조건, 코스트, 쿨다운 등 발동 가능 여부 검사
2. `TryActivateAbility()` → `CallActivateAbility()` → `ActivateAbility()`: 실제 스킬 로직 실행
3. `CommitAbility()`: 코스트 GE 및 쿨다운 GE(쿨다운 태그 부여)를 실제 적용
4. `CancelAbility()`: 외부 요인으로 중단될 때 호출
5. `EndAbility()`: 정상 완료든 실패·취소든 **반드시 마지막에 호출**해 정리

## Meta Attribute 사용 시 `CheckCost()` 오버라이드 주의점

Cost GE가 `Stamina`를 직접 차감하는 대신 **`StaminaCost` 같은 Meta Attribute**를 수정하도록 설계했다면, 기본 `CheckCost()`는 `StaminaCost`와 현재 `Stamina`를 비교하지 못해 코스트 부족을 제대로 걸러내지 못한다.

이 경우 `CheckCost()`를 오버라이드해 Cost GE의 Modifier에서 `StaminaCost` 크기를 직접 평가한 뒤 현재 `Stamina`와 비교해야 한다.

```cpp
// GameplayAbility_Blink.cpp
bool UGameplayAbility_Blink::CheckCost(
	const FGameplayAbilitySpecHandle Handle,
	const FGameplayAbilityActorInfo* ActorInfo,
	OUT FGameplayTagContainer* OptionalRelevantTags) const
{
	UGameplayEffect* CostGE = GetCostGameplayEffect();
	if (!CostGE) return true;

	UAbilitySystemComponent* ASC = ActorInfo ? ActorInfo->AbilitySystemComponent.Get() : nullptr;
	if (!ASC) return false;

	const float CurrentStamina = ASC->GetNumericAttribute(UStatAttributeSet::GetStaminaAttribute());

	// Cost GE Spec을 생성해 최종 평가된 StaminaCost 추출
	FGameplayEffectSpec Spec(CostGE, MakeEffectContext(Handle, ActorInfo), GetAbilityLevel(Handle, ActorInfo));
	Spec.CalculateModifierMagnitudes();

	float StaminaCost = 0.0f;
	bool bFoundStaminaModifier = false;
	for (int32 i = 0; i < Spec.Modifiers.Num(); ++i)
	{
		if (Spec.Def && Spec.Def->Modifiers.IsValidIndex(i) &&
			Spec.Def->Modifiers[i].Attribute == UStatAttributeSet::GetStaminaCostAttribute())
		{
			StaminaCost += Spec.Modifiers[i].GetEvaluatedMagnitude();
			bFoundStaminaModifier = true;
		}
	}

	if (!bFoundStaminaModifier)
	{
		return Super::CheckCost(Handle, ActorInfo, OptionalRelevantTags);
	}

	if (StaminaCost <= CurrentStamina)
	{
		return true;
	}

	const FGameplayTag& CostTag = UAbilitySystemGlobals::Get().ActivateFailCostTag;
	if (OptionalRelevantTags && CostTag.IsValid())
	{
		OptionalRelevantTags->AddTag(CostTag);
	}
	return false;
}
```

<br>

# 4. `UAbilityTask` (비동기 이벤트 대기)

`ActivateAbility()` 안에서 몽타주가 끝나길 기다리거나 키를 떼는 시점을 감지하는 등 **비동기 처리**가 필요할 때 `UAbilityTask` 계열 클래스를 사용한다.

* 태스크 생성 → 델리게이트 바인딩 → **`ReadyForActivation()` 호출** 순서로 활성화한다.
* `UAbilityTask_WaitInputPress` / `WaitInputRelease`가 이벤트를 받으려면 캐릭터 입력 쪽에서 `ASC->AbilityLocalInputPressed(InputID)` / `AbilityLocalInputReleased(InputID)`를 `GiveAbility` 시 지정한 `InputID`와 맞춰 호출해 줘야 한다.

```cpp
// GameplayAbility_Sprint.cpp
if (bToggleMode)
{
	if (UAbilityTask_WaitInputPress* WaitPressTask = UAbilityTask_WaitInputPress::WaitInputPress(this))
	{
		WaitPressTask->OnPress.AddDynamic(this, &UGameplayAbility_Sprint::OnWaitInputPressCallback);
		WaitPressTask->ReadyForActivation();
	}
}
else
{
	if (UAbilityTask_WaitInputRelease* WaitReleaseTask = UAbilityTask_WaitInputRelease::WaitInputRelease(this))
	{
		WaitReleaseTask->OnRelease.AddDynamic(this, &UGameplayAbility_Sprint::OnWaitInputReleaseCallback);
		WaitReleaseTask->ReadyForActivation();
	}
}
```

<br>

# 5. GameplayCue (시청각 연출 분리)

**GameplayCue**는 GameplayEffect의 게임플레이 결과와 **파티클·사운드·카메라 셰이크 같은 연출**을 분리하는 기능이다.
Cue 에셋을 별도로 코드에 등록할 필요 없이 **`GameplayCue.*` 하위 태그 이름만 GE와 맞춰주면** 자동으로 실행된다.

![GameplayCue 개요](/assets/img/unreal/gas_cue_overview.webp)

## `GameplayCueNotify` 두 가지 종류

| 종류 | 인스턴스화 여부 | 특징 및 용도 |
|---|---|---|
| **`GameplayCueNotify_Static`** | 인스턴스화 안 함 (CDO 재사용) | 상태 유지 불가. 피격 이펙트, 총구 화염 같은 **단발성(Burst)** 연출에 적합 |
| **`GameplayCueNotify_Actor`** | 액터로 스폰됨 | 상태 유지 가능. 버프·디버프 지속 중 **루핑(Looping)** Niagara 이펙트 등에 적합 |

![GameplayCueNotify 종류](/assets/img/unreal/gas_cue_notify_types.webp)
![GameplayCue 주요 설정](/assets/img/unreal/gas_cue_settings.webp)

## 충돌 지점에 정확히 Hit Cue 띄우기 (`AddHitResult`)

범위 공격에서 피격 지점에 정확히 이펙트를 띄우려면 **1) `SphereOverlapActors`로 후보 수집 → 2) `LineTraceSingleByChannel`로 벽 뒤 장애물 여부 및 충돌 지점 확인 → 3) `EffectContext.AddHitResult(HitResult, true)` 전달** 순서로 처리한다.

```cpp
// 1. 대상 ASC 확인
UAbilitySystemComponent* TargetASC =
	UAbilitySystemBlueprintLibrary::GetAbilitySystemComponent(OverlappedActor);
if (!TargetASC) return;

// 2. EffectContext에 충돌 정보(ImpactPoint, ImpactNormal 등) 기록
FGameplayEffectContextHandle EffectContextHandle = TargetASC->MakeEffectContext();
EffectContextHandle.AddSourceObject(this);
EffectContextHandle.AddInstigator(this, this);
EffectContextHandle.AddHitResult(HitResult, true);

// 3. Spec 생성 후 적용 -> 등록된 GameplayCue 태그가 충돌 지점에서 자동 실행
FGameplayEffectSpecHandle SpecHandle =
	TargetASC->MakeOutgoingSpec(HitEffectClass, EffectLevel, EffectContextHandle);

if (SpecHandle.IsValid())
{
	TargetASC->ApplyGameplayEffectSpecToSelf(*SpecHandle.Data.Get());
}
```

> `AddHitResult()`가 빠지면 Cue가 충돌 지점이 아니라 대상 액터의 피벗(중심) 위치에서 재생될 수 있다.

<br>

# 정리

* 순수 계산은 **MMC**, 치명타·스택·다중 어트리뷰트 수정처럼 서버 권한과 복합 조건이 필요한 로직은 **ExecutionCalculation**에 둔다.
* Meta Attribute로 코스트를 처리할 때는 `GameplayAbility::CheckCost()`를 오버라이드해 실제 스탯과 비교해야 한다.
* 지속/비동기 입력 처리는 `UAbilityTask` + `ReadyForActivation()`으로 구성하고, 시청각 연출은 `GameplayCue.*` 태그와 `AddHitResult()`를 통해 게임플레이 로직과 깔끔하게 분리한다.
