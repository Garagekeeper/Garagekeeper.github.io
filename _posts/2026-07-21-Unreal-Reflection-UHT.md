---
title: "Unreal C++ 리플렉션 내부 동작: UHT, UPROPERTY, UFUNCTION, USTRUCT"
date: 2026-07-21 20:20:37 +0900
last_modified_at: 2026-11-27 09:55:00 +0900
description: "UHT가 .generated.h와 .gen.cpp를 만들어 UPROPERTY, UFUNCTION, USTRUCT를 리플렉션 시스템에 등록하는 과정을 엔진 코드로 추적한 정리"
categories: [Unreal Engine, Reflection] #[upper, lower]
tags: [cpp, unreal, reflection, uht, uproperty, ufunction, ustruct] #must be lower
math: true
mermaid: true
---

<br>

> 이 글은 **2026-07-21 (USTRUCT 보강: 2026-08-19)**에 개인 Obsidian 학습 노트로 작성한 내용을 **2026-11-27**에 블로그 양식으로 다듬어 옮긴 글입니다.  
> 원본 작성 커밋: [UFUNCTION 정리2 (2026-07-21) (`f93887b`)](https://github.com/Garagekeeper/UnrealWikiObsidian/commit/f93887bf74ea0595ec2a53bf18a3550f46e75fea) · [0819_수업 / USTRUCT (2026-08-19) (`a1ed351`)](https://github.com/Garagekeeper/UnrealWikiObsidian/commit/a1ed351b68a1be4688a1e03c54a56fdc27d1023a)
{: .prompt-info }

# 개요

일반 C++ 코드를 쓰다 보면 매크로를 거의 쓰지 않게 되는데, 언리얼 C++에서는 액터 하나만 만들어도 `UCLASS()`, `PROJECT_API`, `GENERATED_BODY()`, `UPROPERTY()`, `UFUNCTION()` 같은 매크로가 줄줄이 붙는다.

단순히 "에디터나 블루프린트에 노출하기 위해 붙인다" 정도로만 알고 넘어가기 아쉬워서, **UHT(Unreal Header Tool)**가 실제로 생성하는 `.generated.h`와 `.gen.cpp`, 그리고 엔진 내부 등록 코드를 직접 따라가며 정리했다.

<br>

# 1. UHT (Unreal Header Tool)

C++ 자체는 C#처럼 런타임 리플렉션을 기본 제공하지 않는다. 언리얼 엔진은 이를 해결하기 위해 컴파일 전에 **UHT**를 먼저 돌린다.

```mermaid
flowchart LR
  UBT["UBT (Unreal Build Tool)"] --> UHT["UHT (Unreal Header Tool)<br/>헤더의 UCLASS / UPROPERTY / UFUNCTION 파싱"]
  UHT --> GEN[".generated.h & .gen.cpp 생성"]
  GEN --> CPP["C++ 컴파일러 빌드"]
```

* UBT가 UHT를 호출하면, UHT는 헤더 파일을 순회하며 `UCLASS()`, `UPROPERTY()`, `UFUNCTION()`, `USTRUCT()` 같은 메타데이터 매크로를 파싱한다.
* 파싱 결과를 바탕으로 `Intermediate/Build/.../Inc/<Module>/UHT/` 경로에 `*.generated.h`와 `*.gen.cpp`를 생성한다.
* 이후 UBT가 C++ 컴파일러를 호출해 실제 컴파일을 진행한다. 이 시점에 원래 헤더에 있던 `UPROPERTY()`나 `UFUNCTION()` 매크로 자체는 빈 값으로 치환된다.

![UHT Pipeline](/assets/img/unreal/uht_pipeline.webp)

실제로 UHT가 생성한 `.generated.h`와 `.gen.cpp`의 모습은 아래와 같다.

![Generated Header](/assets/img/unreal/uht_generated_h.png)
![Generated Cpp](/assets/img/unreal/uht_gen_cpp.png)

<br>

## 생성 코드에서 자주 보이는 매크로

`.generated.h`를 열어보면 처음엔 낯선 매크로가 많이 보인다. 핵심만 정리하면 다음과 같다.

| 매크로 | 역할 |
|---|---|
| `CURRENT_FILE_ID` | UHT가 생성하는 파일 경로 식별자 (예: `FID_..._TestActor_h`) |
| `__LINE__` | 현재 매크로가 위치한 줄 번호 정수 |
| `BODY_MACRO_COMBINE(A,B,C,D)` | `CURRENT_FILE_ID`와 `__LINE__` 등을 결합해 클래스별 고유 `GENERATED_BODY()` 매크로 이름으로 합침 |
| `DECLARE_CLASS2` | `UClass` 관련 기본 선언(생성자, `StaticClass` 등)을 확장 |
| `DECLARE_FUNCTION(func)` | `static void func(UObject* Context, FFrame& Stack, RESULT_DECL)` 형태로 리플렉션/BP 호출용 `exec` 함수 선언 |
| `PROJECT_API` | 모듈 외부에서 심볼을 export/import 하기 위한 가시성 매크로 |

<br>

# 2. UPROPERTY

`UPROPERTY`는 멤버 변수를 언리얼 리플렉션 시스템(UObject 시스템)에 등록하기 위한 매크로다. 여기에 등록되어야 에디터 디테일 패널 노출, 블루프린트 접근, 직렬화, **언리얼 GC(Garbage Collection) 추적**이 가능해진다.

`.gen.cpp`에는 각 프로퍼티의 이름, 플래그, 자료형, 그리고 **클래스 기준 메모리 오프셋(`STRUCT_OFFSET`)**이 구조체로 생성된다.

```cpp
// ATestActor.gen.cpp - int 변수의 UPROPERTY 생성 예시
const UECodeGen_Private::FIntPropertyParams Z_Construct_UClass_ATestActor_Statics::NewProp_Data2_1 = {
	"Data2_1",                                              // 변수 이름
	nullptr,                                                // Display Name
	(EPropertyFlags)0x0020080000020001,                     // Keyword Flag
	UECodeGen_Private::EPropertyGenFlags::Int,              // 자료형
	RF_Public | RF_Transient | RF_MarkAsNative,             // 오브젝트 플래그 (외부 접근, 일회성, C++ 네이티브)
	nullptr,                                                // RepNotify 등 부가 기능 포인터
	nullptr,
	1,                                                      // 배열 크기
	STRUCT_OFFSET(ATestActor, Data2_1),                     // ATestActor 기준 메모리 오프셋
	METADATA_PARAMS(UE_ARRAY_COUNT(NewProp_Data2_1_MetaData), NewProp_Data2_1_MetaData)
};
```

그리고 `.generated.h`에서는 `Z_Construct_UClass_ATestActor_Statics`를 `friend`로 선언하고 클래스를 등록할 때 이 구조체들을 함께 넘긴다.

```cpp
// ATestActor.generated.h
#define FID_Ju_UEProjects_UnrealCpp_Source_Unreal_Cpp_Public_TestActor_h_12_INCLASS_NO_PURE_DECLS \
private: \
	static void StaticRegisterNativesATestActor(); \
	friend struct ::Z_Construct_UClass_ATestActor_Statics; \
	static UClass* GetPrivateStaticClass(); \
	friend UNREAL_CPP_API UClass* ::Z_Construct_UClass_ATestActor_NoRegister(); \
public: \
	DECLARE_CLASS2(ATestActor, AActor, COMPILED_IN_FLAGS(0 | CLASS_Config), CASTCLASS_None, TEXT("/Script/Unreal_Cpp"), Z_Construct_UClass_ATestActor_NoRegister) \
	DECLARE_SERIALIZER(ATestActor)
```

<br>

## 주요 UPROPERTY 지정자

| 지정자 | 설명 |
|---|---|
| `VisibleAnywhere` | 클래스 디폴트와 레벨 인스턴스 디테일 창 모두에 표시 (수정 불가) |
| `VisibleDefaultsOnly` | 클래스 디폴트에서만 표시 |
| `VisibleInstanceOnly` | 맵에 배치된 액터의 디테일 창에서만 표시 |
| `EditAnywhere` | 클래스 디폴트와 레벨 인스턴스 모두에서 수정 가능 |
| `EditDefaultsOnly` | 클래스 디폴트에서만 수정 가능 |
| `EditInstanceOnly` | 맵에 배치된 액터의 디테일 창에서만 수정 가능 |
| `BlueprintReadOnly` | 블루프린트에서 읽기만 가능 |
| `BlueprintReadWrite` | 블루프린트에서 읽기/쓰기 모두 가능 |

![UPROPERTY 선언 예시](/assets/img/unreal/uproperty_code.png)

* **클래스 디폴트 창**: `VisibleAnywhere`, `VisibleDefaultsOnly`, `EditAnywhere`, `EditDefaultsOnly`만 표시된다. (`InstanceOnly` 계열은 보이지 않는다.)

![Class Defaults](/assets/img/unreal/uproperty_defaults.png)

* **배치된 인스턴스 디테일 창**: `VisibleAnywhere`, `VisibleInstanceOnly`, `EditAnywhere`, `EditInstanceOnly`만 표시된다. (`DefaultsOnly` 계열은 보이지 않는다.)

![Instance Details](/assets/img/unreal/uproperty_instance.png)

<br>

# 3. UFUNCTION

`UFUNCTION`은 멤버 함수를 리플렉션 시스템에 등록하는 매크로다. 지정자에 따라 `.generated.h`에 `DECLARE_FUNCTION(execXXX)`, RPC 래퍼, 이벤트 구현부 등이 자동 생성된다.

```cpp
// ATestActor.generated.h
#define FID_Ju_UEProjects_UnrealCpp_Source_Unreal_Cpp_Public_TestActor_h_12_RPC_WRAPPERS_NO_PURE_DECLS \
	/* BlueprintNativeEvent에서 호출될 기본 함수 (BP에서 오버라이드하지 않으면 호출) */ \
	virtual void Test_NativeEventFunc_Implementation(); \
	/* BlueprintNativeEvent용 exec 함수 */ \
	DECLARE_FUNCTION(execTest_NativeEventFunc); \
	/* Reflection System과 Blueprint가 호출하는 exec 함수 */ \
	DECLARE_FUNCTION(execTest_UFunction);
```

## 주요 UFUNCTION 지정자

* **`BlueprintCallable`**: C++에서 작성한 함수를 블루프린트에서 호출 가능
* **`BlueprintImplementableEvent`**: C++에서는 선언만 하고 구현은 블루프린트에서 작성
  * 커스텀 이벤트가 아니라 함수 오버라이드로 구현해야 한다.
  * C++에서 구현부를 작성하지 않아도 링크 에러가 나지 않도록 `.gen.cpp`가 `ProcessEvent()` 호출 코드를 자동 생성해 준다.
* **`BlueprintNativeEvent`**: C++에 기본 구현을 두고 블루프린트에서 재정의 가능
  * C++ 구현부는 함수 이름 뒤에 `_Implementation`을 붙여서 작성한다.
* **`BlueprintPure`**: 실행 핀 없이 호출되는 함수 (BP에서 녹색 노드, Getter 계열에 적합)

```cpp
// BlueprintNativeEvent 예시
UFUNCTION(BlueprintNativeEvent)
void Attack();

void APlayer::Attack_Implementation()
{
	// 기본 C++ 구현
}
```

<br>

## UFUNCTION이 엔진에 등록되고 생성되는 과정

UHT가 만들어낸 `.gen.cpp`부터 엔진 내부 코드까지 따라가 보면 전체 흐름은 아래와 같다.

```mermaid
flowchart TD
  A["전역 변수 FRegisterCompiledInInfo 생성<br/>(프로그램/모듈 로드 시점)"] --> B["RegisterCompiledInInfo()"]
  B --> C["FClassDeferredRegistry에 클래스 등록 정보 저장"]
  C --> D["Z_Construct_UClass_ATestActor() 호출"]
  D --> E["UECodeGen_Private::ConstructUClass()"]
  E --> F["UClass::CreateLinkAndAddChildFunctionsToMap()"]
  F --> G["Z_Construct_UFunction_*() → ConstructUFunction()"]
  G --> H["UFunction 객체 생성 및 UClass FunctionMap에 등록"]
```

### 1) `BlueprintImplementableEvent`의 자동 생성 본문과 `FFunctionParams`

`BlueprintImplementableEvent`는 C++ 쪽 구현이 없으므로, `.gen.cpp`가 이름(`FName`)으로 `UFunction`을 찾아 `ProcessEvent()`로 넘기는 본문을 자동으로 끼워 넣는다.

```cpp
// TestActor.gen.cpp
static FName NAME_ATestActor_Test_ImplementableFunc = FName(TEXT("Test_ImplementableFunc"));

void ATestActor::Test_ImplementableFunc()
{
	// 함수 이름(FName)으로 UFunction 포인터를 찾고 ProcessEvent로 실행
	UFunction* Func = FindFunctionChecked(NAME_ATestActor_Test_ImplementableFunc);
	ProcessEvent(Func, NULL);
}

// UFunction의 메타데이터와 파라미터 정보를 담는 구조체
const UECodeGen_Private::FFunctionParams Z_Construct_UFunction_ATestActor_Test_ImplementableFunc_Statics::FuncParams =
{
	{
		(UObject*(*)())Z_Construct_UClass_ATestActor,
		nullptr,
		"Test_ImplementableFunc",
		nullptr,
		0,
		0,
		RF_Public | RF_Transient | RF_MarkAsNative,
		(EFunctionFlags)0x08080800,
		0,
		0,
		METADATA_PARAMS(
			UE_ARRAY_COUNT(Z_Construct_UFunction_ATestActor_Test_ImplementableFunc_Statics::Function_MetaDataParams),
			Z_Construct_UFunction_ATestActor_Test_ImplementableFunc_Statics::Function_MetaDataParams
		)
	},
};

// 실제 UFunction 싱글톤을 생성하는 함수
UFunction* Z_Construct_UFunction_ATestActor_Test_ImplementableFunc()
{
	static UFunction* ReturnFunction = nullptr;
	if (!ReturnFunction)
	{
		UECodeGen_Private::ConstructUFunction(
			&ReturnFunction,
			Z_Construct_UFunction_ATestActor_Test_ImplementableFunc_Statics::FuncParams
		);
	}
	return ReturnFunction;
}
```

이 함수 생성 포인터들은 클래스의 `FClassFunctionLinkInfo` 배열에 묶여 있다.

```cpp
static constexpr FClassFunctionLinkInfo FuncInfo[] = {
	{ &Z_Construct_UFunction_ATestActor_Test_ImplementableFunc, "Test_ImplementableFunc" },
	{ &Z_Construct_UFunction_ATestActor_Test_NativeEventFunc,   "Test_NativeEventFunc" },
	{ &Z_Construct_UFunction_ATestActor_Test_UFunction,         "Test_UFunction" },
};
```

### 2) Deferred Registry 등록 (모듈 로드 시점)

`.gen.cpp` 하단에는 전역 `static FRegisterCompiledInInfo` 객체가 선언되어 있다. 모듈이 로드될 때 이 전역 객체의 생성자가 실행되면서 `RegisterCompiledInInfo()`를 호출하고, 클래스 정보를 `FClassDeferredRegistry`에 등록한다.

```cpp
// TestActor.gen.cpp
static FRegisterCompiledInInfo Z_CompiledInDeferFile_...{
	TEXT("/Script/Unreal_Cpp"),
	Z_CompiledInDeferFile_..._Statics::ClassInfo,
	UE_ARRAY_COUNT(Z_CompiledInDeferFile_..._Statics::ClassInfo),
	nullptr, 0,
	nullptr, 0,
};
```

```cpp
// UObjectGlobals.cpp
void RegisterCompiledInInfo(
	class UClass* (*InOuterRegister)(),
	class UClass* (*InInnerRegister)(),
	const TCHAR* InPackageName,
	const TCHAR* InName,
	FClassRegistrationInfo& InInfo,
	const FClassReloadVersionInfo& InVersionInfo)
{
	check(InOuterRegister);
	check(InInnerRegister);
	FClassDeferredRegistry::AddResult result =
		FClassDeferredRegistry::Get().AddRegistration(InOuterRegister, InInnerRegister, InPackageName, InName, InInfo, InVersionInfo);
	...
}
```

### 3) 실제 `UClass` 및 `UFunction` 생성

이후 리플렉션 초기화 단계에서 `Z_Construct_UClass_ATestActor()`가 호출되면 `ConstructUClass()` → `ConstructUClassHelper()`로 이어지고, 여기서 `UClass::CreateLinkAndAddChildFunctionsToMap()`이 `FuncInfo` 배열을 순회하며 각각의 `UFunction`을 생성해 `Children` 링크드 리스트와 `FunctionMap`에 등록한다.

```cpp
// Class.cpp
void UClass::CreateLinkAndAddChildFunctionsToMap(const FClassFunctionLinkInfo* Functions, uint32 NumFunctions)
{
	for (; NumFunctions; --NumFunctions, ++Functions)
	{
		const char* FuncNameUTF8 = Functions->FuncNameUTF8;
		UFunction*  Func         = Functions->CreateFuncPtr();

		Func->Next = Children;
		Children = Func;

		AddFunctionToFunctionMap(Func, FName((const UTF8CHAR*)FuncNameUTF8));
	}
}
```

```cpp
// UObjectGlobals.cpp
void ConstructUFunction(UFunction** SingletonPtr, const FFunctionParams& Params)
{
	ConstructUFunctionHelper<UFunction>(*SingletonPtr, Params, SingletonPtr,
		[](UObject* Outer, UFunction* Super, FName FuncName, const FFunctionParams& Params) -> UFunction*
		{
			return new (EC_InternalUseOnlyConstructor, Outer, FuncName, Params.ObjectFlags) UFunction(
				FObjectInitializer(),
				Super,
				Params.FunctionFlags,
				Params.StructureSize
			);
		});
}
```

이렇게 등록된 `UFunction` 객체 덕분에 `ProcessEvent()`, 블루프린트 호출, 델리게이트 바인딩, 네트워크 RPC 등이 런타임에 동작할 수 있다.

<br>

# 4. USTRUCT

`USTRUCT`는 C++ 구조체를 리플렉션 시스템에 등록하기 위한 매크로다. 여기서 중요한 점은 **구조체 자체가 UObject로 바뀌는 것이 아니라는 것**이다.

* UHT는 해당 구조체의 크기, 정렬(`alignof`), 프로퍼티 오프셋, 메타데이터를 담는 **`UScriptStruct`** 객체를 생성해 리플렉션 시스템에 등록한다.
* 실제 데이터를 들고 있는 C++ 구조체와, 그 타입 정보를 표현하는 `UScriptStruct`는 서로 다른 객체다.
* `USTRUCT`는 여전히 일반 C++ 구조체이므로 `UObject`를 상속받지 않으며, 단독으로 언리얼 GC의 직접 관리 대상이 되지 않는다. (단, `UObject` 내부의 `UPROPERTY`로 선언된 `USTRUCT` 안에 `UPROPERTY()` `UObject*` 포인터가 들어있다면 리플렉션 정보를 통해 GC가 참조를 추적할 수 있다.)

```cpp
// InventoryComponent.generated.h
struct Z_Construct_UScriptStruct_FInventorySlot_Statics;
#define FID_..._InventoryComponent_h_18_GENERATED_BODY \
	friend struct ::Z_Construct_UScriptStruct_FInventorySlot_Statics; \
	UNREAL_CPP_API static class UScriptStruct* StaticStruct();
```

`.gen.cpp`에서도 `UClass`와 유사하게 `FStructParams`와 `Z_Construct_UScriptStruct_*` 함수가 생성되며, `sizeof`/`alignof` 및 각 멤버의 `STRUCT_OFFSET` 정보가 등록된다.

```cpp
// InventoryComponent.gen.cpp (요약)
const UECodeGen_Private::FStructParams Z_Construct_UScriptStruct_FInventorySlot_Statics::StructParams = {
	(UObject* (*)())Z_Construct_UPackage__Script_Unreal_Cpp,
	nullptr,
	&NewStructOps,
	"InventorySlot",
	Z_Construct_UScriptStruct_FInventorySlot_Statics::PropPointers,
	UE_ARRAY_COUNT(Z_Construct_UScriptStruct_FInventorySlot_Statics::PropPointers),
	sizeof(FInventorySlot),
	alignof(FInventorySlot),
	RF_Public | RF_Transient | RF_MarkAsNative,
	EStructFlags(0x00000001),
	METADATA_PARAMS(...)
};

UScriptStruct* Z_Construct_UScriptStruct_FInventorySlot()
{
	if (!Z_Registration_Info_UScriptStruct_FInventorySlot.InnerSingleton)
	{
		UECodeGen_Private::ConstructUScriptStruct(
			Z_Registration_Info_UScriptStruct_FInventorySlot.InnerSingleton,
			Z_Construct_UScriptStruct_FInventorySlot_Statics::StructParams
		);
	}
	return CastChecked<UScriptStruct>(Z_Registration_Info_UScriptStruct_FInventorySlot.InnerSingleton);
}
```

<br>

# 5. StaticClass() vs GetClass()

리플렉션으로 등록된 `UClass*`를 가져오는 대표적인 두 함수의 차이는 **결정 시점**이다.

| 구분 | `StaticClass()` | `GetClass()` |
|---|---|---|
| 호출 방식 | `AMyActor::StaticClass()` | `MyActor->GetClass()` |
| 결정 시점 | **컴파일 타임** (인스턴스 불필요) | **런타임** (인스턴스 필요) |
| 반환 대상 | 호출한 클래스 자체의 고정된 `UClass*` | 포인터가 실제로 가리키는 **파생 클래스의 `UClass*`** |
| 주요 용도 | `SpawnActor`, 인터페이스/타입 지정 등 클래스 정보 전달 | 런타임 실제 타입 확인 (`IsChildOf()`, 캐스팅 전 검사) |

<br>

# 정리

* 언리얼 리플렉션은 C++ 컴파일 전 단계에서 **UHT**가 `.generated.h`와 `.gen.cpp`를 생성하면서 시작된다.
* `.gen.cpp`의 전역 `FRegisterCompiledInInfo`가 모듈 로드 시점에 타입 정보를 `DeferredRegistry`에 등록하고, 초기화 과정에서 `UClass` / `UFunction` / `UScriptStruct` 싱글톤을 생성한다.
* `UPROPERTY`는 `STRUCT_OFFSET`과 플래그로 멤버 정보를 기록하고, `UFUNCTION`은 `exec` 함수와 `UFunction`을 `FunctionMap`에 등록하며, `USTRUCT`는 구조체를 UObject로 바꾸는 대신 타입 메타데이터인 `UScriptStruct`를 생성한다.
