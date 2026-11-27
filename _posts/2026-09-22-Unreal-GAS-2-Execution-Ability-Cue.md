---
title: "UE5 GAS 정리 - 2 (Execution, Stacking, Ability, UAbilityTask, GameplayCue)"
date: 2026-09-22 14:54:35 +0900
last_modified_at: 2026-11-27 10:15:00 +0900
description: ""
categories: [Unreal Engine, GAS] #[upper, lower]
tags: [cpp, unreal, gas, gameplay_ability, ability_task, gameplay_cue, execution] #must be lower
math: true
mermaid: true
---

<br>

> 이 글은 **2026-09-18 ~ 2026-09-22**에 개인 Obsidian 학습 노트로 작성한 내용을 **2026-11-27**에 그대로 옮겨 게시한 글입니다.  
> 원본 작성 커밋: [0918_수업 (2026-09-18) (`ae54aa0`)](https://github.com/Garagekeeper/UnrealWikiObsidian/commit/ae54aa035e5c726a53a6c2f8de557c2389e96247) · [0922_수업 (2026-09-22) (`e260cd6`)](https://github.com/Garagekeeper/UnrealWikiObsidian/commit/e260cd691a0aa64c363c36825d6b333732b9db3a)
{: .prompt-info }

<br>
## 1. 지난시간 실습
MMC에서 크리티컬 판정은 영 좋지않은 결과를... 권장되지 않는 방향 MMC는 순수 계산 함수로 사용. 멀티플레이에서 예측과 동기화의 문제가 생길 수 있다.외부로 크리티컬 여부를 알릴 수 없다. **UGameplayEffectExecutionCalculation(ExecCalc)** 에서 판정하는 것이 정석 MMC는 단순 수치 계산만.


<br>


## 2. Execution
GAS에서 복잡한 연산을 처리하기 위한 기능. `UGameplayEffectExecutionCalculation` 를 상속받아서 코드를 작성한다. 
MMC와는 달리 여러 어트리뷰트를 동시에 수정이 가능하고 **서버에서만** 실행되기 때문에 확률 상태등을 안전하게 사용할 수 있다. 
모든 타입의 이펙트에 적용되는 것이 아니고 Instane, Periodic만 실행가능하다.


![gas_0918_execution](/assets/img/unreal/gas/gas_0918_execution.webp)


```cpp
#include "GAS/Execution/EC_StackDamage.h"
#include "Test/TestPlayerCharacter.h"
#include "GAS/StatAttributeSet.h"

//-----------------------------------------------------
struct FStackDamageStatics
{
	DECLARE_ATTRIBUTE_CAPTUREDEF(AttackPower);
	DECLARE_ATTRIBUTE_CAPTUREDEF(CriticalChance);
	FStackDamageStatics()
	{
		// 소스의 공격력을 생성시점 기준 (snap==true)로 캡쳐
		DEFINE_ATTRIBUTE_CAPTUREDEF(UStatAttributeSet, AttackPower, Source, true);
		DEFINE_ATTRIBUTE_CAPTUREDEF(UStatAttributeSet, CriticalChance, Source, true);
	}
};

static const FStackDamageStatics& StackDamageStatics()
{
	static FStackDamageStatics Statics;
	return Statics;
}
//-----------------------------------------------------

UEC_StackDamage::UEC_StackDamage()
{
	RelevantAttributesToCapture.Add(FStackDamageStatics().AttackPowerDef);
	RelevantAttributesToCapture.Add(FStackDamageStatics().CriticalChanceDef);
}

// 서버 에서만 실행댐;;
void UEC_StackDamage::Execute_Implementation(
	const FGameplayEffectCustomExecutionParameters& ExecutionParams, 
	FGameplayEffectCustomExecutionOutput& OutExecutionOutput) const
{
	const UAbilitySystemComponent* TargetASC = ExecutionParams.GetTargetAbilitySystemComponent();
	if (!TargetASC) return;


	// 스택 카운트 세기
	int32 StackCnt = 0;
	if (Debuff)
	{
		FGameplayEffectQuery Query;
		Query.EffectDefinition = Debuff;
		// stack이 원래는 이펙트 하나에 숫자만 올라가는데 혹시 모르니까 순회하면서 확인 
		TArray<FActiveGameplayEffectHandle> ActiveHandles =  TargetASC->GetActiveEffects(Query);
		for (const FActiveGameplayEffectHandle& Handle : ActiveHandles)
		{
			if (const FActiveGameplayEffect* ActiveGE = TargetASC->GetActiveGameplayEffect(Handle))
			{
				StackCnt += ActiveGE->Spec.GetStackCount();
			}
		}
	}


	// 공격력과 크리티컬 확률 가져오기
	
	// 태그 확인하는 법
	// 스펙에 앵간한거 다 들어있음
	// 큐, UI등도 있다면 확인할 수 있다.
	const FGameplayEffectSpec& Spec = ExecutionParams.GetOwningSpec();
	FAggregatorEvaluateParameters EvalueationParameters;
	EvalueationParameters.SourceTags = Spec.CapturedSourceTags.GetAggregatedTags();
	EvalueationParameters.TargetTags = Spec.CapturedTargetTags.GetAggregatedTags();

	// 저주 태그가 붙어 있는지 확인하기
	const FGameplayTagContainer* TargetTags = Spec.CapturedTargetTags.GetAggregatedTags();
	TargetTags->HasTag(FGameplayTag::RequestGameplayTag(FName("GAS.Test.Debuff.Curse")));

	// 생성자에서 캡쳐한 공격력 뽑아오기
	float AttackPower = 0.f;
	ExecutionParams.AttemptCalculateCapturedAttributeMagnitude(StackDamageStatics().AttackPowerDef, EvalueationParameters, AttackPower);
	
	// 생성자에서 캡쳐한 치명타 확률 가져오기
	float CriticalChance = 0.f;
	ExecutionParams.AttemptCalculateCapturedAttributeMagnitude(StackDamageStatics().CriticalChanceDef, EvalueationParameters, CriticalChance);

	float CriticalMultiplier = 1.0f;
	if (FMath::FRand() < CriticalChance)
	{
		CriticalMultiplier *= CriticalRate;
	}


	// Stack 부호비트 침범 방지
	StackCnt = FMath::Clamp(StackCnt, 0, 30);
	// 스택마다 2배씩 강해짐
	const float StackMultiplier = static_cast<int>(1 << StackCnt);
	const float FinalDamage = (BaseDamgae + AttackPower) * StackMultiplier * CriticalMultiplier;
	if (FinalDamage > 0.0f)
	{
		// 모디파이어 추가
		// 여러 모디파이어를 넣을 수 있음 현재는 데미지를 변경하는 모디파이어
		OutExecutionOutput.AddOutputModifier(
			FGameplayModifierEvaluatedData(UStatAttributeSet::GetDamageAttribute(), EGameplayModOp::Additive, FinalDamage)
		);
	}


}
```


<br>


## 3. Stacking

![gas_0918_stacking](/assets/img/unreal/gas/gas_0918_stacking.webp)

말 그대로 이펙트에 스택을 쌓는것 
- Stacking Type
	- No Stacking
	- Stack Per Target
	- Stack Per Source
	
- Stack Limit Count
	- 최대 스택 갯수
	- 
- Stack Duration Refresh Policy
	- 스택이 새로 쌓일 때  Duration을 어떻게 처리할지
	- Refresh On Successful Application : 성공적으로 적용되면 초기화
	- Never Refresh : 초기화 안함
	- Extend Duration : 남은 시간에 Duration만큼 더하기
	- 
- Stack Period Reset Policy
	- 스택이 새로 쌓일때 현재 주기(틱)를 어떻게 할 것이냐
	* Refresh On Successful Application : 성공적으로 적용되면 틱 초기화
	* NeverRest : 틱 초기화 안함.
	
- Stack Expiration Policy
	- 지속시간이 끝났을 때 스택을 없애는 정책
	- Clear Entire Stack : 싹 다 날림
	- Remove Single Stack and Refresh Duration : 하나만 날리고 Dutarion 초기화
	- Refresh Duration : Duration만 초기화 (타이머 같은 느낌)

- Factor in Stack Count 
	- false면 몇개가 쌓여있어도 하나만 적용됨


<br>


## 4. Ability
ASC를 가진 액터가 할 수 있는 행동. Ability를 준다는 개념으로 접근해야 함. Ability를 Activate할 때 Cost와 Cooltime을 만족하는지 판단해서 진행함. 코스트는 어트리뷰트를 만들고, Cooldown의 경우에는 쿨타임 태그를 붙여주는 Duration 이펙트를 만들어서 사용


![gas_0918_ability_lifecycle](/assets/img/unreal/gas/gas_0918_ability_lifecycle.png)


- `CanActivateAbility()` : 조건 확인  
- `TryActivateAbility()` : 발동 요청
- `CallActivateAbility()`  : `TryActivateAbility`와 실제 구현체인 `ActivateAbility` 사이를 이어주는 엔진 내부 래퍼(Wrapper) 함수
- `ActivateAbility()` : 실제 실행
- `CommitAbility()` : 사용한 Cost 반영 및 쿨다운 적용
- `CancelAbility()` : 모종의 사유로 취소 되었을 때
- `EndAbility()` : 스킬 사용 종료 (취소든, 조건 안되든 실행했든 무조건 실행)


<br>


```cpp
#include "CoreMinimal.h"
#include "Abilities/GameplayAbility.h"
#include "GameplayAbility_Blink.generated.h"

/**
 * 
 */
UCLASS()
class GAS_STUDY_API UGameplayAbility_Blink : public UGameplayAbility
{
	GENERATED_BODY()

public:
	UGameplayAbility_Blink();

	virtual void ActivateAbility(
		const FGameplayAbilitySpecHandle Handle, 
		const FGameplayAbilityActorInfo* ActorInfo, 
		const FGameplayAbilityActivationInfo ActivationInfo, 
		const FGameplayEventData* TriggerEventData) override;

protected:
	virtual FVector CalculateBlinkDestination(const ACharacter* InCharacter, float InDistance) const;
	
	UFUNCTION(BlueprintImplementableEvent, Category = "Blink")
	void OnBlinkExecuted(const FVector& StartLocation, const FVector& DestLocation);

protected:
	// 해당 변수는 커브 테이블을 적용시킬 수 있음
	UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "Blink|Distance")
	FScalableFloat BlinkDistance;

	// 충돌 처리시 벽에서 거리를 두기 위한 오프셋
	UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "Blink|Collision")
	float CollisionOffset = 25.0f;

	// 바닥과의 초기 접점 및 낮은 장애물 무시용 
	UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "Blink|Collision")
	float StepOffset = 25.0f;

	// 이동후 캐릭터를 바닥에 착지 시킬지 여부
	UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "Blink|Collision")
	bool bTraceFloor = true;

	// 바닥 감지 최대 깊이
	UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "Blink|Collision")
	float TraceFloorTraceDistance = 500.0f;
};
```

```cpp
#include "GAS/Ability/GameplayAbility_Blink.h"
#include "GAS/StatAttributeSet.h"
#include "AbilitySystemComponent.h"
#include "AbilitySystemGlobals.h"
#include "GameplayEffect.h"
#include "GameFramework/Character.h"
#include "Components/CapsuleComponent.h"

UGameplayAbility_Blink::UGameplayAbility_Blink()
{
	// 어빌리티를 폰이나 캐릭터에게 Give(준다)라는 개념

	// 이 어빌리티는 액터별로 인스턴싱됨.
	InstancingPolicy = EGameplayAbilityInstancingPolicy::InstancedPerActor;
	//NetExecutionPolicy = EGameplayAbilityNetExecutionPolicy::LocalPredicted; // 네트워크 게임일때 정책
}

void UGameplayAbility_Blink::ActivateAbility(const FGameplayAbilitySpecHandle Handle, const FGameplayAbilityActorInfo* ActorInfo, const FGameplayAbilityActivationInfo ActivationInfo, const FGameplayEventData* TriggerEventData)
{
	// 코스트와 쿨다운을 적용한 뒤 
	if (!CommitAbility(Handle, ActorInfo, ActivationInfo))
	{
		EndAbility(Handle, ActorInfo, ActivationInfo, true, true);
		return;
	}


	ACharacter* Character = Cast<ACharacter>(ActorInfo->AvatarActor.Get());
	if (!Character)
	{
		// 캐릭터가 아닌 액터가 이 어빌리티를 사용했다.
		EndAbility(Handle, ActorInfo, ActivationInfo, true, true);
		return;
	}


	// 시작 위치와 현재 회전
	const float CurrentLevel = GetAbilityLevel(Handle, ActorInfo);
	const float Distance = BlinkDistance.GetValueAtLevel(CurrentLevel);


	// 목적지 위치 계산
	const FVector StartLoc = Character->GetActorLocation();
	const FRotator CurrentRotation = Character->GetActorRotation();
	const FVector DestLoc = CalculateBlinkDestination(Character, Distance);


	// 마지막 컴포넌트는 끼임 체크를 하는지 안하는지 (true일 경우 체크 안함)
	const bool bTeleported = Character->TeleportTo(DestLoc, CurrentRotation, false, true);
	if (!bTeleported)
	{
		Character->SetActorLocation(DestLoc, false, nullptr, ETeleportType::TeleportPhysics);
	}

	// 성공적인 종료
	EndAbility(Handle, ActorInfo, ActivationInfo, true, false);
}

FVector UGameplayAbility_Blink::CalculateBlinkDestination(const ACharacter* InCharacter, float InDistance) const
{
	if (!InCharacter) return FVector::ZeroVector;
	UWorld* World = InCharacter->GetWorld();
	if (!World) return InCharacter->GetActorLocation();

	// 이론상 목표 위치
	const FVector StartLoc = InCharacter->GetActorLocation();
	const FVector DesireDestination = StartLoc + (InCharacter->GetActorForwardVector() * InDistance);


	// 충돌 체크용 캡슐 만들기
	const UCapsuleComponent* Capsule = InCharacter->GetCapsuleComponent();
	const float Radius = Capsule->GetScaledCapsuleRadius();
	const float HalfHeight = Capsule->GetScaledCapsuleHalfHeight();
	FCollisionShape CapsuleShape = FCollisionShape::MakeCapsule(Radius, HalfHeight);


	// 스윕 체크할 시작 위치와 종료 위치 게산
	const FVector SweepStart = StartLoc + FVector(0.f, 0.f, StepOffset);
	const FVector SweepEnd = DesireDestination + FVector(0.f, 0.f, StepOffset);

	FCollisionQueryParams QueryParams;
	QueryParams.AddIgnoredActor(InCharacter);

	FHitResult SweepHit;
	bool bHit = World->SweepSingleByChannel(
		SweepHit,
		SweepStart,
		SweepEnd,
		FQuat::Identity,
		ECollisionChannel::ECC_Visibility,
		CapsuleShape,
		QueryParams
	);

	FVector FinalDest = DesireDestination;
	if (bHit && SweepHit.bBlockingHit && !SweepHit.bStartPenetrating && SweepHit.Time > 0.005f)
	{
		FinalDest = SweepHit.Location + (SweepHit.ImpactNormal * CollisionOffset);
		FinalDest.Z = StartLoc.Z;
	}

	if (bTraceFloor)
	{
		FHitResult FloorHit;
		const FVector FloorStart = FinalDest + FVector(0.f, 0.f, 50.f);
		const FVector FloorEnd = FinalDest - FVector(.0f, .0f, TraceFloorTraceDistance);
		if (World->LineTraceSingleByChannel(FloorHit, FloorStart, FloorEnd, ECC_Visibility, QueryParams))
		{
			FinalDest.Z = FloorHit.Location.Z + HalfHeight;
		}
	}

	return FinalDest;
}
```

```cpp
void ATestPlayerCharacter03::GiveTestAbility()
{
	if (!TestAbilityClass) return;

	// 이미 부여된  어빌리티를 다시 부여하는 상황인지 호ㅓㅏㄱ인
	if (FGameplayAbilitySpec* ExistingSpec = AbilitySystemComponent->FindAbilitySpecFromClass(TestAbilityClass))
	{
		ExistingSpec->Level = TestAbilityLevel;
		AbilitySystemComponent->MarkAbilitySpecDirty(*ExistingSpec); //더티 플래그로 스펙 변경 표시
		return;
	}
	
	// 새로 어빌리티를 부여
	FGameplayAbilitySpec Spec(TestAbilityClass, TestAbilityLevel);
	FGameplayAbilitySpecHandle Handle = AbilitySystemComponent->GiveAbility(Spec);
	if (Handle.IsValid())
	{
		// 어빌리티 부여 성공
	}
	else
	{
		// 어빌리티 부여 실패
	}
}

void ATestPlayerCharacter03::Activate()
{
	if (!TestAbilityClass) return;

	// 어빌리티 실행 시도
	const bool bSuccess = AbilitySystemComponent->TryActivateAbilityByClass(TestAbilityClass);
	if (bSuccess)
	{
		// 성공
	}
	else
	{
		// 실패
	}
}
```


<br>

<br>

## 2. GAS Ability (메타 어트리뷰트 연동)
CommitCheck에서 쿨다운과 코스트를 체크 하는데, 메타 어트리뷰트를 사용하는 경우에 제대로된 체크를 할 수 없다. 그러면 어떻게 하나요? -> 체크 코스트를 오버라이드 해서 쓰십시오.... 

```cpp
bool UGameplayAbility_Blink::CheckCost(const FGameplayAbilitySpecHandle Handle, const FGameplayAbilityActorInfo* ActorInfo, OUT FGameplayTagContainer* OptionalRelevantTags) const
{
	UGameplayEffect* CostGE = GetCostGameplayEffect();
	if (!CostGE) return true;

	UAbilitySystemComponent* ASC = ActorInfo ? ActorInfo->AbilitySystemComponent.Get() : nullptr;
	if (!ASC) return false;

	if (!ASC->HasAttributeSetForAttribute(UStatAttributeSet::GetStaminaAttribute())
		|| !ASC->HasAttributeSetForAttribute(UStatAttributeSet::GetStaminaCostAttribute())) return false;

	// 시전자의 현재 스테미너 값
	const float CurrentStamina = ASC->GetNumericAttribute(UStatAttributeSet::GetStaminaAttribute());

	// 필요 소모량을 알기 위해서 Spec 생성
	const FGameplayEffectContextHandle ContextHandle = MakeEffectContext(Handle, ActorInfo);
	const float AbilityLevel = GetAbilityLevel(Handle, ActorInfo);
	FGameplayEffectSpec Spec(CostGE, ContextHandle, AbilityLevel);
	Spec.CalculateModifierMagnitudes();

	// GE에서 StaminaCost 추출
	float StaminaCost = .0f;
	bool bFoundStaminaModifier = false;
	for (int32 ModIndex = 0; ModIndex < Spec.Modifiers.Num(); ModIndex++)
	{
		if (Spec.Def && Spec.Def->Modifiers.IsValidIndex(ModIndex))
		{
			const FGameplayModifierInfo& ModDef = Spec.Def->Modifiers[ModIndex];
			if (ModDef.Attribute == UStatAttributeSet::GetStaminaCostAttribute())
			{
				const FModifierSpec& ModSpec = Spec.Modifiers[ModIndex];
				StaminaCost += ModSpec.GetEvaluatedMagnitude();
				bFoundStaminaModifier = true;
			}
		}
	}

	// GE에 StaminaCost가 없으면 기본 로직
	if (!bFoundStaminaModifier)
	{
		return Super::CheckCost(Handle, ActorInfo, OptionalRelevantTags);
	}

	if (StaminaCost <= CurrentStamina)
	{
		return true;
	}

	// 스테미너가 없어서 실패했다고 CostTag 추가
	const FGameplayTag& CostTag = UAbilitySystemGlobals::Get().ActivateFailCostTag;
	if (OptionalRelevantTags && CostTag.IsValid())
	{
		OptionalRelevantTags->AddTag(CostTag);
	}

	return false;
}
```


<br>


## 3. UAbilityTask
비동기 명령처리를 위한 기능. 버튼 입력, 몽타주 재생 끝나는 시점 등
```cpp
//UAbilityTask_ 시리즈가 엄청 많음
if (bToggleMode)
	{
		// 비동기 태스크, 키 입력되면 델리게이트에 추가된 함수가 실행
		UAbilityTask_WaitInputPress* WaitPressTask = UAbilityTask_WaitInputPress::WaitInputPress(this);
		if (WaitPressTask)
		{
			// 바인딩 한 뒤에 Ready를 해줘야 함.
			WaitPressTask->OnPress.AddDynamic(this, &UGameplayAbility_Sprint::OnWaitInputPressCallback);
			// 실제 실행
			WaitPressTask->ReadyForActivation();
		}
	}
	else
	{
		// 비동기 태스크, 키 떼지면 델리게이트에 추가된 함수가 실행
		UAbilityTask_WaitInputRelease* WaitReleaseTask = UAbilityTask_WaitInputRelease::WaitInputRelease(this);
		if (WaitReleaseTask)
		{
			WaitReleaseTask->OnRelease.AddDynamic(this, &UGameplayAbility_Sprint::OnWaitInputReleaseCallback);
			WaitReleaseTask->ReadyForActivation();
		}
	}
```

```cpp
//AbilityLocalInputPresse/Release를 통해서  WaitInputPress/Release Task가 이벤트를 받도록 할 수 있다.
//함수를 호출할 때 ID를 넘기는데이는 GiveAbility시 스펙에 넣어준 ID와 매칭되어 해당 어빌리티로 이어진다.
void ATestPlayerCharacter::OnSprintInputStart()
{
	if (AbilitySystemComponent)
	{
		AbilitySystemComponent->AbilityLocalInputPressed(SprintInputID);
	}
}

void ATestPlayerCharacter::OnSprintInputCompleted()
{
	if (AbilitySystemComponent)
	{
		AbilitySystemComponent->AbilityLocalInputReleased(SprintInputID);
	}
}
```


<br>


## 4. 미세팁
- 절대 어빌리티의 생성자에서는 정책을 결정해
- PossessedBy는 여러번 실행될 수 있음
- 여러 어빌리티를 사용할 때는 ID를 맞춰서 사용하자.


<br>

<br>

## 1. 지난시간 실습
- 우리가 수동으로 넣어 준 Tag는 **Loose Gameplay Tag**
	- `AddLooseGameplayTag()` / `RemoveLooseGameplayTag()`로 직접 관리
	- Gameplay Effect가 부여하는 태그와 달리 수명 주기를 코드에서 직접 관리해야 함


<br>


## 2. GameplayCue
GameplayCue는 Gameplay Effect의 결과를 **사운드, 파티클, 카메라 셰이크 같은 시각·청각 연출**로 표현하는 기능이다.


![gas_0922_cue_overview](/assets/img/unreal/gas/gas_0922_cue_overview.webp)


### GameplayCueNotify 종류
- `GameplayCueNotify_Actor`
	- 액터로 인스턴스화되므로 상태를 유지할 수 있음
	- 루핑, 지연 처리, 커스텀 로직 등에 사용
	- 버프·디버프처럼 일정 시간 유지되는 효과에 적합
- `GameplayCueNotify_Static`
	- 인스턴스화하지 않고 CDO를 재사용
	- 상태를 유지할 수 없음
	- 피격 이펙트, 총구 화염처럼 한 번 실행되는 효과에 적합


![gas_0922_cue_types](/assets/img/unreal/gas/gas_0922_cue_types.webp)


### 주요 설정
- `Default Spawn Condition`
	- 확률이나 로컬 컨트롤 여부 등 Cue가 생성될 조건을 설정
- `Default Placement Info`
	- Cue의 위치와 회전, 대상 액터나 소켓에 붙일지를 설정
	- Hit Impact처럼 충돌 지점에 표시할 때는 보통 소켓에 부착하지 않음
- `GameplayCueTag`
	- Gameplay Effect의 Gameplay Cue 태그와 연결되는 값
	- Cue를 어디에 등록하고 그런게 아니라 태그만 맞춰주면 알아서 실행해줌줌
	- `GameplayCue` 아래의 하위 태그만 지정 가능
- `Require Modifier Success to Trigger Cues`
	- Modifier가 실제 Attribute 값을 변경하는 데 성공했을 때만 Cue 실행


![gas_0922_cue_settings](/assets/img/unreal/gas/gas_0922_cue_settings.webp)


### 이번 실습에서 만든 Cue
- `GameplayCue.Test.Hit`
	- `GE_Test04_Damage`에서 사용
	- `GCNS_Test04_Hit` 정적 Cue로 연결
	- Niagara Burst와 Camera Shake처럼 단발성 피격 연출 담당
- `GameplayCue.Test.Debuff`
	- `GE_Test04_Debuff`에서 사용
	- `GENA_Test04_Dot` 액터 Cue로 연결
	- Duration GE가 유지되는 동안 Looping Niagara 연출 담당

즉 Gameplay Effect는 게임플레이 결과를 처리하고, GameplayCue는 그 결과를 화면과 소리로 표현한다.


<br>


## 3. GameplayCue 적용 실습

### 3-1. 범위 안의 후보 탐색
`SphereOverlapActors()`로 반경 안에 있는 액터를 먼저 수집한다.

```cpp
TArray<TEnumAsByte<EObjectTypeQuery>> ObjectTypes;
ObjectTypes.Add(UEngineTypes::ConvertToObjectType(ECC_Pawn));
ObjectTypes.Add(UEngineTypes::ConvertToObjectType(ECC_WorldDynamic));

TArray<AActor*> IgnoreActors;
IgnoreActors.Add(this);
if (GetInstigator())
{
	IgnoreActors.Add(GetInstigator());
}

TArray<AActor*> OverlappingActors;
UKismetSystemLibrary::SphereOverlapActors(
	World,
	GetActorLocation(),
	Radius,
	ObjectTypes,
	AActor::StaticClass(),
	IgnoreActors,
	OverlappingActors
);
```

- Object Type으로 `Pawn`, `WorldDynamic`만 검색
- 자기 자신과 Instigator는 검색 대상에서 제외
- Overlap은 최종 피격 판정이 아니라 **검사할 후보를 좁히는 단계**

### 3-2. Line Trace로 시야 확인
Overlap된 후보까지 Line Trace를 발사하여 중간에 장애물이 있는지 확인한다.

```cpp
FHitResult HitResult;
const bool bHit = World->LineTraceSingleByChannel(
	HitResult,
	Origin,
	TargetLocation,
	ECC_Camera,
	TraceParams
);

const bool bConfirmed =
	bHit && HitResult.GetActor() == OverlappedActor;
```

- Trace에 맞은 액터가 처음 Overlap으로 찾은 액터와 같아야 최종 대상
- 장애물에 먼저 맞았다면 공격 대상에서 제외
- 성공한 선은 초록색, 실패한 선은 빨간색으로 그려 판정을 확인

### 3-3. 대상의 ASC 찾기
대상이 GAS를 사용하는 액터인지 `UAbilitySystemBlueprintLibrary`로 확인한다.

```cpp
UAbilitySystemComponent* TargetASC =
	UAbilitySystemBlueprintLibrary::GetAbilitySystemComponent(OverlappedActor);

if (!TargetASC)
{
	continue;
}
```

- ASC가 없는 액터에는 Gameplay Effect를 적용하지 않음
- 대상 클래스에 직접 강하게 의존하지 않고 ASC 보유 여부로 처리 가능

### 3-4. EffectContext에 충돌 정보 전달
GameplayCue가 실제 충돌 위치와 방향을 사용하려면 `FHitResult`를 EffectContext에 넣어야 한다.

```cpp
FGameplayEffectContextHandle EffectContextHandle =
	TargetASC->MakeEffectContext();

EffectContextHandle.AddSourceObject(this);
EffectContextHandle.AddInstigator(this, this);
EffectContextHandle.AddHitResult(HitResult, true);
```

- `AddSourceObject()` : 효과를 발생시킨 오브젝트 기록
- `AddInstigator()` : 효과의 가해자 기록
- `AddHitResult()` : Impact Point, Impact Normal 등 충돌 정보 전달
- 두 번째 인자 `true`는 HitResult를 새 값으로 교체하면서 복사

> Hit Cue를 정확한 충돌 지점에 생성하려면 `AddHitResult()`가 핵심이다. 이 정보가 없으면 Cue가 대상 액터의 피벗 위치 등을 기준으로 실행될 수 있다.

### 3-5. Gameplay Effect Spec 생성 및 적용

```cpp
FGameplayEffectSpecHandle SpecHandle = TargetASC->MakeOutgoingSpec(
	HitEffectClass,
	EffectLevel,
	EffectContextHandle
);

if (SpecHandle.IsValid())
{
	TargetASC->ApplyGameplayEffectSpecToSelf(*SpecHandle.Data.Get());
}
```

처리 순서는 다음과 같다.

1. EffectContext 생성
2. Context에 Source, Instigator, HitResult 기록
3. Effect Class와 Level로 Spec 생성
4. Spec 유효성 확인
5. 대상 ASC에 Gameplay Effect 적용
6. GE에 등록된 GameplayCue 태그에 대응하는 Cue 실행

### 3-6. Debuff 적용
`TestDebuff()`는 지정한 `Target`에 Duration Gameplay Effect를 적용한다.

- 단순 대상 지정이므로 Line Trace의 HitResult는 사용하지 않음
- `GE_Test04_Debuff`가 유지되는 동안 `GameplayCue.Test.Debuff` 실행
- Actor형 Cue인 `GENA_Test04_Dot`가 루핑 이펙트의 생성과 제거를 담당


<br>


## 4. 미세팁
- Overlap과 Trace의 역할을 분리
	- Overlap으로 넓게 후보 수집
	- Trace로 장애물과 실제 도달 여부 확인
- Cue용 태그는 `GameplayCue.*` 계층 아래에 만들어야 함


<br>
