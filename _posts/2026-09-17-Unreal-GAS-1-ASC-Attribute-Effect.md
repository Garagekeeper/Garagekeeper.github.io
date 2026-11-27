---
title: "UE5 GAS 정리 - 1 (개념, Attribute, Debug, GameplayEffect, Meta Attribute)"
date: 2026-09-17 19:53:31 +0900
last_modified_at: 2026-11-27 10:15:00 +0900
description: ""
categories: [Unreal Engine, GAS] #[upper, lower]
tags: [cpp, unreal, gas, attribute_set, gameplay_effect, gameplay_tag] #must be lower
math: true
mermaid: true
---

<br>

> 이 글은 **2026-09-15 ~ 2026-09-17**에 개인 Obsidian 학습 노트로 작성한 내용을 **2026-11-27**에 그대로 옮겨 게시한 글입니다.  
> 원본 작성 커밋: [0917_수업 (2026-09-17) (`9da4de1`)](https://github.com/Garagekeeper/UnrealWikiObsidian/commit/9da4de1f56c883f139a03ca83ad8538ae4189898)
{: .prompt-info }

<br>
## 1.  GAS(Game Ability System)의 개념
게임의 스킬 능력과 관련한 플러그인 포트나이트에서 사용하던걸 플러그인으로 도입 버프/디버프 스탯등을 편리하게. 데이터 기반이기 때문에 편하고 멀티플레이도 완벽 지원.
단점이라면 배울게 좀 많다?

게임플레이 태그를 사용해서 데이터를 사용. 계층적으로 데이터를 사용가능
Game.Buff.Heal 이런식인데 문자열이라 실수하기가 쉬움

- Ability System Component (ASC) (GAS를 관리하고 구동)
	- Admin
	- 편리한 디버깅을 위해서는 Pawn 이상부터 넣기
- Game Play Ability(Gameplay Ability)
	- Skill
- AttributeSet
	- Character Attribute (Status)
	- Effect와 엮임
- GamePlay Effect
	- Buff/Debuff
- GamePlay Tag
	- 식별하기 위한 용도 (주로 상태나 조건)
- GamePlay Cue
	- 시청각 효과


<br>

## 2. GAS의 사용 예제

```cpp
#include "AbilitySystemInterface.h"
#include "TestCharacter.generated.h"

class UStatAttributeSet;
class UTestStatWidget;

UCLASS()
class GAS_STUDY_API ATestCharacter : public ACharacter, public IAbilitySystemInterface
{
	GENERATED_BODY()

public:
	// Sets default values for this character's properties
	ATestCharacter();
	virtual UAbilitySystemComponent* GetAbilitySystemComponent() const override { return AbilitySystemComponent; }

	UStatAttributeSet* GetStatAttributeSet() const;
protected:
	// Called when the game starts or when spawned
	virtual void BeginPlay() override;
	virtual void EndPlay(const EEndPlayReason::Type EndPlayReason) override;

	// Called every frame
	virtual void Tick(float DeltaTime) override;

	// Called to bind functionality to input
	virtual void SetupPlayerInputComponent(class UInputComponent* PlayerInputComponent) override;

	virtual void OnHealthChanged(const FOnAttributeChangeData& InData);

	virtual void OnSteminaChanged(const FOnAttributeChangeData& InData);

protected:
	UPROPERTY(VisibleAnywhere, BlueprintReadOnly, Category = "GAS")
	TObjectPtr<UAbilitySystemComponent> AbilitySystemComponent;

	UPROPERTY(VisibleAnywhere, BlueprintReadOnly, Category = "GAS")
	TObjectPtr<UStatAttributeSet> StatAttributeSet;
```

```cpp
#include "Test/TestBaseActor.h"

// Sets default values
ATestBaseActor::ATestBaseActor()
{
 	// Set this actor to call Tick() every frame.  You can turn this off to improve performance if you don't need it.
	PrimaryActorTick.bCanEverTick = true;

	AbilitySystemComponent = CreateDefaultSubobject<UAbilitySystemComponent>(TEXT("ASC"));
	// 이렇게 만들어도 에디터상에서 보이지 않는다.
	// 별도의 디버그 방법이 있음
	StatAttributeStat = CreateDefaultSubobject<UStatAttributeSet>(TEXT("Stat"));

	GetMesh()->SetRelativeLocation(FVector(.0f, .0f, -88.f));
	GetMesh()->SetRelativeRotation(FRotator(.0f, -90.f, 0.f));
}

// Called when the game starts or when spawned
void ATestBaseActor::BeginPlay()
{
	Super::BeginPlay();
	
	if (IsValid(AbilitySystemComponent))
	{
		// 이 초기화 이후에 ASC에 바인딩을 해야 유효함
		// OwnerActor : 이 컴포넌트를 가지고 있는 액터 (랜타디의 플레이어)
		// AvatarActor : 이 컴포넌트에 의해 영향을 받는(물리적인) 액터 (랜타디의 타워)
		// 네트워크 파트에서 좀 더 자세한 내용을 다룬다.
		AbilitySystemComponent->InitAbilityActorInfo(this, this);
		
		// 값이 변화했을 때 호출될 함수 바인딩
		FOnGameplayAttributeValueChange& OnHealthChange = AbilitySystemComponent->GetGameplayAttributeValueChangeDelegate(UStatAttributeSet::GetHealthAttribute());
		
	FOnGameplayAttributeValueChange& OnSteminaChange = AbilitySystemComponent->GetGameplayAttributeValueChangeDelegate(UStatAttributeSet::GetSteminaAttribute());
	
	OnHealthChange.AddUObject(this, &ATestCharacter::OnHealthChanged);
	OnSteminaChange.AddUObject(this, &ATestCharacter::OnSteminaChanged);
	}
}

// Called every frame
void ATestBaseActor::Tick(float DeltaTime)
{
	Super::Tick(DeltaTime);
}

void ATestCharacter::OnHealthChanged(const FOnAttributeChangeData& InData)
{
	if (IsValid(StatWidget) && IsValid(StatAttributeSet))
	{
		StatWidget->SetHealth(InData.NewValue, StatAttributeSet->GetMaxHealth());
	}
}

void ATestCharacter::OnSteminaChanged(const FOnAttributeChangeData& InData)
{
	if (IsValid(StatWidget) && IsValid(StatAttributeSet))
	{
		StatWidget->SetStemina(InData.NewValue, StatAttributeSet->GetMaxStemina());
	}
}
```


```cpp
#pragma once

#include "CoreMinimal.h"
#include "AttributeSet.h"
#include "AbilitySystemComponent.h"
#include "StatAttributeSet.generated.h"

/**
 * 
 */
UCLASS()
class GAS_STUDY_API UStatAttributeSet : public UAttributeSet
{
	GENERATED_BODY()
	UStatAttributeSet();
	
public:
	UPROPERTY(BlueprintReadOnly, Category = "Base Stat")
	FGameplayAttributeData Health;
	// 이 매크로를 통해서 프로퍼티 게터, 벨류 세터/게터/이니셜라이져 만들어짐
	ATTRIBUTE_ACCESSORS_BASIC(UStatAttributeSet, Health);

	UPROPERTY(BlueprintReadOnly, Category = "Base Stat")
	FGameplayAttributeData Stamina;
	// 이 매크로를 통해서 프로퍼티 게터, 벨류 세터/게터/이니셜라이져 만들어짐
	ATTRIBUTE_ACCESSORS_BASIC(UStatAttributeSet, Stamina);

	/*
	* #define ATTRIBUTE_ACCESSORS_BASIC(ClassName, PropertyName) \
	GAMEPLAYATTRIBUTE_PROPERTY_GETTER(ClassName, PropertyName) \
	GAMEPLAYATTRIBUTE_VALUE_GETTER(PropertyName) \
	GAMEPLAYATTRIBUTE_VALUE_SETTER(PropertyName) \
	GAMEPLAYATTRIBUTE_VALUE_INITTER(PropertyName)

	이걸 거치면 아래의 함수들이 만들어짐. Set은 앵간하면 건들지 말자
	보통은 이펙트를 통해서 값을 변경하는게 정석
	InitHealth();
	GetHealth();
	GetHealthAttribute();
	InitHealth();
	SetHealth(); (직접적인 사용은 비권장)
	*/
};
```

```cpp
#include "GAS/StatAttributeSet.h"

UStatAttributeSet::UStatAttributeSet()
{
	InitHealth(100.f);
	InitStamina(100.f);
}
```


<br>


## 3. GAS Debug
### 1. `'` 
작은 따옴표(어퍼스트로피)를 누르면 다음과 같은 화면이 나온다. 여기서 넘버 패드의 3을 누르면 GAS와 관련한 디버깅을 할 수 있다.(근데 넘버 패드 없으면 어캄? `showdebug abilitysystem` 쓰셈) 단 이 방법은 Pawn이상만 (컨트롤러가 있는 애들만) 잡아줌. 한 놈만 자세히 볼 때

![gas_0915_debug_1](/assets/img/unreal/gas/gas_0915_debug_1.webp)

![gas_0915_debug_2](/assets/img/unreal/gas/gas_0915_debug_2.webp)


### 2. `AbilitySystem.DebugAttribute [AttributeName] [AttributeName] ... `

특정 특성을 계속 보고 싶을 때

![gas_0915_debug_attr](/assets/img/unreal/gas/gas_0915_debug_attr.webp)


### 3. ShowDebug AbilitySystem
PageUp/Down으로 대상 변경 가능. 캐릭터를 쉽게 돌아가며서 보고 싶을 때

![gas_0915_showdebug](/assets/img/unreal/gas/gas_0915_showdebug.webp)


<br>

## 4. FGameplayAttributeData
- BaseValue : 버프가 꺼지면 돌아갈 기본 값 (순수 기본 스탯, 영구적인 변화)
- CurrentValue : 각종 버프같은게 최종 적용된 값

<br>

## 2. GAS Effect

### 2.1 생성법

![gas_0916_ge_create_1](/assets/img/unreal/gas/gas_0916_ge_create_1.webp)

![gas_0916_ge_create_2](/assets/img/unreal/gas/gas_0916_ge_create_2.webp)


### 2.2 설정창


![gas_0916_ge_panel](/assets/img/unreal/gas/gas_0916_ge_panel.webp)


- Duration Policy

![gas_0916_ge_duration](/assets/img/unreal/gas/gas_0916_ge_duration.webp)


* Modifier
	* 추가하면 수많은 옵션이 보임
	* 게임 내 모든 어트리뷰트가 보임

![gas_0916_ge_modifier](/assets/img/unreal/gas/gas_0916_ge_modifier.webp)


### 2.3 이펙트 적용
```cpp
void ATest02_1::ApplyGameplayEffect()
{
	if (!Target) return;
	if (!GameplayEffectClass) return;

	UAbilitySystemComponent* TargetASC = Target->GetAbilitySystemComponent();
	if (!TargetASC) return;

	// 컨택스트 설정(이펙트의 정보들을 설정)
	// 남의 ASC를 가져다쓰기 때문에 인스티게이터를 지정해줘야함
	FGameplayEffectContextHandle EffectContext = TargetASC->MakeEffectContext();
	EffectContext.AddSourceObject(this);
	EffectContext.AddInstigator(GetInstigator(), this);

	// 이팩트 스팩 설정
	FGameplayEffectSpecHandle SpecHandle = TargetASC->MakeOutgoingSpec(GameplayEffectClass, EffectLevel, EffectContext);
	if (!SpecHandle.IsValid()) return;

	// TargetASC가 자기자신에게 스팩 적용
	FActiveGameplayEffectHandle ActiveEffectHandle = TargetASC->ApplyGameplayEffectSpecToSelf(*SpecHandle.Data.Get());
	//if (ActiveEffectHandle.WasSuccessfullyApplied())
	//{
	//	// 성공
	//}
	//else
	//{
	//	// 실패
	//}

	// 이펙트 개별 제거는 아래와 같이
	//TargetASC->RemoveActiveGameplayEffect(ActiveEffectHandle);
}
```


<br>


## 3. Meta Attribute
영구적으로 저장되는 어트리뷰트가 아니고 연산 중간에 임시로 값을 가지는 어트리뷰트를 의미한다. 가장 대표적인 예시로 Damge가 있다. 이 경우의 장점은 Damage의 계산과 실제 Health 변경이 분리되고, 모든 피해를 한 곳에서 처리할 수 있다. 이 두가지가 합쳐져서 생기는 장점은 내 생각에에 일단 계산식의 유지보수 및 기획 변경이 간편해지는 것 같다.
```cpp
void UStatAttributeSet::PostGameplayEffectExecute(const FGameplayEffectModCallbackData& Data)
{
	Super::PostGameplayEffectExecute(Data);

	//if (Data.EvaluatedData.Attribute == GetHealthAttribute())
	//{
	//	// 이팩트로 인해 변경된 어트리뷰트가 Health다
	//}

	if (Data.EvaluatedData.Attribute == GetDamageAttribute())
	{
		const float LocalDamage = GetDamage();
		SetDamage(0.0f);

		if (LocalDamage > 0)
		{
			float FinalDamage = LocalDamage - GetArmor();	// 각 종 계산 추가(방어력, 최소대미지보장, 쉴드, 피해 증가 등등)
			FinalDamage = FMath::Max(1.0f, FinalDamage);

			const float NewHealth = FMath::Clamp(GetHealth() - FinalDamage, 0.0f, GetMaxHealth());
			SetHealth(NewHealth);

			//값에 따른 추가 처리 
		}
	}
	else if (Data.EvaluatedData.Attribute == GetStaminaCostAttribute())
	{
		const float LocalCost = GetStaminaCost();
		SetStaminaCost(0.0f);

		if (LocalCost > 0)
		{
			float FinalCost = LocalCost;	// 각 종 계산 추가(방어력, 최소대미지보장, 쉴드, 피해 증가 등등)
			FinalCost = FMath::Max(1.0f, FinalCost);

			const float NewStamina = FMath::Clamp(GetStamina() - FinalCost, 0.0f, GetMaxStamina());
			SetStamina(NewStamina);

			//값에 따른 추가 처리
		}
	}
}
```

<br>

## 2. Effect 탐구하기
### 2.1 커브 테이블

![gas_0917_curve_1](/assets/img/unreal/gas/gas_0917_curve_1.webp)


![gas_0917_curve_2](/assets/img/unreal/gas/gas_0917_curve_2.webp)

- 리니어
	- 유체화 같은거 구현할 때 좋은 친구
	
![gas_0917_curve_linear](/assets/img/unreal/gas/gas_0917_curve_linear.webp)


- 컨스턴트
	- 레벨당 기본 공격력 같은거거
	
![gas_0917_curve_constant](/assets/img/unreal/gas/gas_0917_curve_constant.webp)


- 큐빅

- 컴포짓
	- 여러 커브 테이블을 하나로 합칠 수 있음
	- 동일한 커브는 나중에 들어온 값을 덮어씌움
	
![gas_0917_curve_composite](/assets/img/unreal/gas/gas_0917_curve_composite.webp)

### 2.2 Duration
 - Periodic Inhibition Policy
	 - 태그, 요구 조건 등의 이유로 Periodic GE Inhibited 상태가 되었다가 해제될 때
		 - NeverReset : 그냥 하던대로
		 - ResetPeriod : 해제 시점부터 다시 이펙트 시작
		 - Execute and Reset Period : 받는 시점에 데미지 주고 다시 시작
	 
![gas_0917_periodic_inhibition](/assets/img/unreal/gas/gas_0917_periodic_inhibition.webp)


 - Max Duration Magnitude
	 - GE가 가질 수 있는 최대 지속시간
### 2.3 Component
GE의 적용 조건을 검사하는 모든 Component가 허용해야 GameplayEffect 전체가 적용된다. 하나라도 `CanGameplayEffectApply()`에서 `false`를 반환하면 GE 적용이 차단된다.
- Immunity
	- 어떤 대상을 변경하는 이펙트를 무시할 수 있음(면역)
	- 아래의 경우 Damage를 변경하는 이펙트를 무시함
	
![gas_0917_immunity](/assets/img/unreal/gas/gas_0917_immunity.webp)


- Chance to apply effect
	- 해당 게임 이펙트 전체가 대상에게 적용될 확률
	
![gas_0917_chance](/assets/img/unreal/gas/gas_0917_chance.webp)


### 2.4 Modifier
- Attribute Based
	- 특정 어트리뷰트를 기반으로 타겟 어트리뷰트 변경
	- 아래의 예시는 공격력 어트리뷰트의 1.5배를 Damage 어트리뷰트에 적용
	- Snapshot을 켜는 경우, 해당 이펙트가 생성되는 시점의 값을 캡쳐쳐
		
![gas_0917_attr_based](/assets/img/unreal/gas/gas_0917_attr_based.webp)


- Custom Calculate
	- 별도의 클래스를 만들어서 Magnitude 산출
	- 아래의 코드처럼 사용하는게 국룰
	
![gas_0917_mmc](/assets/img/unreal/gas/gas_0917_mmc.webp)


	```cpp
	#include "GAS/MMC/MMC_Damage.h"
#include "GAS/StatAttributeSet.h"
#include "GameplayEffectExecutionCalculation.h"

//-----------------------------------------------------
struct FDamageStatics
{
	DECLARE_ATTRIBUTE_CAPTUREDEF(AttackPower);
	DECLARE_ATTRIBUTE_CAPTUREDEF(Armor);
	FDamageStatics()
	{
		// 소스의 공격력을 생성시점 기준 (snap==true)로 캡쳐
		DEFINE_ATTRIBUTE_CAPTUREDEF(UStatAttributeSet, AttackPower, Source, true);

		// 대상의 방어력을 피격시점기준 (snap==false)로 캡쳐
		DEFINE_ATTRIBUTE_CAPTUREDEF(UStatAttributeSet, Armor, Target, false);
	}
};

static const FDamageStatics& DamageStatics()
{
	static FDamageStatics DStatics;
	return DStatics;
}
//-----------------------------------------------------

UMMC_Damage::UMMC_Damage()
{
	// 어떤 어트리뷰트를 캡쳐할 것인지 지정
	RelevantAttributesToCapture.Add(DamageStatics().AttackPowerDef);
	RelevantAttributesToCapture.Add(DamageStatics().ArmorDef);
}

float UMMC_Damage::CalculateBaseMagnitude_Implementation(const FGameplayEffectSpec & Spec) const
{
	FAggregatorEvaluateParameters EvalParams;

	float Attack = 0.0f;
	GetCapturedAttributeMagnitude(DamageStatics().AttackPowerDef, Spec, EvalParams, Attack);

	float Defence = 0.0f;
	GetCapturedAttributeMagnitude(DamageStatics().ArmorDef, Spec, EvalParams, Defence);

	UE_LOG(LogTemp, Display, TEXT("%f, %f"), Attack, Defence);

	float Damage = FMath::Max(1.0f, Attack - Defence);

	return Damage;
}
	```


- SetByCaller
	- GE에서 지정한 태그를 키로 사용하여 Magnitude 주입

![gas_0917_setbycaller](/assets/img/unreal/gas/gas_0917_setbycaller.webp)


```cpp
void ATest02_3::ApplyGameplayEffect()
{
	if (!Target) return;
	if (!GameplayEffectClass) return;
	if (!ASC) return;

	UAbilitySystemComponent* TargetASC = Target->GetAbilitySystemComponent();
	if (!TargetASC) return;

	// 컨택스트 설정(이펙트의 정보들을 설정)
	FGameplayEffectContextHandle EffectContext = ASC->MakeEffectContext();
	EffectContext.AddSourceObject(this);

	// 이팩트 스팩 설정
	FGameplayEffectSpecHandle SpecHandle = ASC->MakeOutgoingSpec(GameplayEffectClass, EffectLevel, EffectContext);
	if (!SpecHandle.IsValid()) return;

	// 테그 확인
	if (!SetByCallerTag.IsValid())
	{
		SetByCallerTag = FGameplayTag::RequestGameplayTag(FName("GAS.Test.SetByCaller"), false);
	}
	// SetByCaller를 이용해 값 주입
	if (SetByCallerTag.IsValid())
	{
		SpecHandle.Data->SetSetByCallerMagnitude(SetByCallerTag, SetByCallerMagnitude);
	}

	//Source ASC가 TargetASC에 스펙을 적용
	FActiveGameplayEffectHandle ActiveEffectHandle = ASC->ApplyGameplayEffectSpecToTarget(*SpecHandle.Data.Get(), TargetASC);


}
```


<br>


## 3. GamePlayTag

계층적으로 사용가능한 태그, 나중에 배우면 엄청 유용할 것이라고 함.
프로젝트 세팅 -> GameplayTag -> Add new Gameplay tag source를 통해서 새로운 소스 이름.ini 파일을 만들어 구분해서 사용가능
Manage Gameplay Tags에서 소스를 선택하고 X.Y.Z형태로 태그를 추가 가능함.

![gas_0917_tag_1](/assets/img/unreal/gas/gas_0917_tag_1.webp)


![gas_0917_tag_2](/assets/img/unreal/gas/gas_0917_tag_2.webp)


<br>

## 4. 미세 팁
`GetInstigator()`는 인스티게이터를 지정해주지 않으면 nullptr 반환
