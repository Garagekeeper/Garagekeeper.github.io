---
title: "Unreal C++ 리플렉션: UHT, UPROPERTY, UFUNCTION, USTRUCT"
date: 2026-07-21 20:20:37 +0900
last_modified_at: 2026-11-27 10:15:00 +0900
description: ""
categories: [Unreal Engine, Reflection] #[upper, lower]
tags: [cpp, unreal, reflection, uht, uproperty, ufunction, ustruct] #must be lower
math: true
mermaid: true
---

<br>

> 이 글은 **2026-07-21 (USTRUCT: 2026-08-19)**에 개인 Obsidian 학습 노트로 작성한 내용을 **2026-11-27**에 그대로 옮겨 게시한 글입니다.  
> 원본 작성 커밋: [UFUNCTION 정리2 (2026-07-21) (`f93887b`)](https://github.com/Garagekeeper/UnrealWikiObsidian/commit/f93887bf74ea0595ec2a53bf18a3550f46e75fea) · [0819_수업 / USTRUCT (2026-08-19) (`a1ed351`)](https://github.com/Garagekeeper/UnrealWikiObsidian/commit/a1ed351b68a1be4688a1e03c54a56fdc27d1023a)
{: .prompt-info }

<br>
## UHT (Unreal Header Tool)
UHT는 UObject 시스템을 위해서 코드를 파싱/생성하는 툴이다. 활용되는 과정은 다음과 같다.
* UBT(Unreal Build Tool)이 UHT를 부르면 UHT는 헤더 파일을 돌면서 UCLASS() 같이 UObject와 관련한 메타데이터를 파싱하고 이와 관련된 구현 코드/매크로들을 생성해준다.
* 그 뒤 UBT가 C++ 컴파일러를 호출해 실제 컴파일을 진행한다.

![uht_pipeline](/assets/img/unreal/reflection/uht_pipeline.webp)


UHT가 생성한 코드들은 ~.generated.h 에 들어있다. AActor.h 등에서 에서 정의로 이동해서 파일 내용을 볼 수 있고, 사용자가 생성한 Uobject 상속 클래스는 빌드하면 `C:\UnrealCpp\Intermediate\Build\Win64\UnrealEditor\Inc\Unreal_Cpp\UHT\FloatingActor.generated.h` 이런식으로 Intermediate에 생성된다.


![uht_generated_h](/assets/img/unreal/reflection/uht_generated_h.png)

(실제 생성된 generated.h)


![uht_gen_cpp](/assets/img/unreal/reflection/uht_gen_cpp.png)

(실제 생성된 gen.cpp일부)

<br>

## UPROPERTY
UPROPERTY는 변수를 UObject시스템에 등록하기 위한(Reflection System) 매크로다. 프로젝트가 컴파일 될 때 UHT(Unreal Header Tool)가 이 매크로를 파싱해서 이 속성에 필요한 코드들을 생성해준다. 이 과정에서 UPROPERTY 자체는 공백으로 비워지지만 `.gen.cpp` 파일에서 구조체로 변수들을 저장하고 `.generated.h`에서 실제 클래스를 생성할 때 구조체를 넘긴다.

```cpp
// int 변수의 UPROPERTY 예시
const UECodeGen_Private::FIntPropertyParams Z_Construct_UClass_ATestActor_Statics::NewProp_Data2_1 = { "Data2_1", // 변수 이름
nullptr, //Display Name
(EPropertyFlags)0x0020080000020001, // Keyword Flag
UECodeGen_Private::EPropertyGenFlags::Int, // 자료형
RF_Public|RF_Transient|RF_MarkAsNative, // 오브젝트 플래그, (외부 접근, 일회성, C++ native 표시)
nullptr, // 잘 모름
nullptr, // 잘 모름 둘 다 확장 부가 기능 포인터 (RepNotify 함수 이름) 같은거 라고 하긴함
1, // 배열의 크기
STRUCT_OFFSET(ATestActor, Data2_1), //메모리 오프셋 ATestActor 기준으로
METADATA_PARAMS(UE_ARRAY_COUNT(NewProp_Data2_1_MetaData), NewProp_Data2_1_MetaData) }; // 메타데이터 파라미터
```

```cpp
// 실제 클래스 생성시 위에서 만든 //Z_Construct_UClass_ATestActor_Statics를 사용해서 생성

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

* KeyWord
	* **VisibleAnywhere**: 모든 속성창에 표시
	* **VisibleDefaultOnly**: 클래스 디폴드에서만 표시
	* **VisibleInstanceOnly**: 맵에 배치된 액터의 디테일 창에서만
	* **EditAnywhere**: 어디서나 수정
	* **EditDefaultsOnly**: 클래스 디폴트에서만 수정
	* **EditInstanceOnly**: 배치된 액터의 디테일에서만 수정
	* **BlueprintReadOnly**: BP에서 읽기만
	* **BlueprintReadWrite**: BP에서 읽기 쓰기 다 가능


![uproperty_code](/assets/img/unreal/reflection/uproperty_code.png)


![uproperty_defaults](/assets/img/unreal/reflection/uproperty_defaults.png)

(VisibleAnywhere, VisibleDefaultOnly, EditAnywhere, EditDefaultsOnly 가 적용된 모습, VisibleInstanceOnly 와 EditInstanceOnly가 적용된 변수는 보이지 않음)


![uproperty_instance](/assets/img/unreal/reflection/uproperty_instance.png)

(VisibleAnywhere, VisibleInstanceOnly, EditAnywhere, EditInstanceOnly 가 적용된 모습, VisibleDefaultOnly 와 EditDefaultsOnly 적용된 변수는 보이지 않음)

<br>

## UFUNCTION
UFUNCTION은 함수를 Reflection System에 등록하기 위한 매크로다.
프고젝트가 컴파일 될 때 UHT(Unreal Header Tool)가 이 매크로를 파싱해서 이 함수에 필요한 코드들을 생성해준다. 이후에 UFUNCTION 자체는 비워지지만 `.generated.h`에 함수의 Specifier에 따라 `DECLARE_FUNCTION(execXXX)`, RPC 함수, 이벤트 함수 등의 코드가 생성된다.

```cpp

#define FID_Ju_UEProjects_UnrealCpp_Source_Unreal_Cpp_Public_TestActor_h_12_RPC_WRAPPERS_NO_PURE_DECLS \

//BlueprintNativeEvent에서 호출될 기본 함수
//BP에서 오버라이드 안하면 이게 호출된다.
virtual void Test_NativeEnventFunc_Implementation(); \
//BlueprintNativeEvent를 위한 BP용 execTest 생성
DECLARE_FUNCTION(execTest_NativeEnventFunc); \
// Reflection System이 호출하는 exec 함수 생성 
// Blueprint에서도 이 exec 함수를 통해 호출된다.
DECLARE_FUNCTION(execTest_UFunction);

//BlueprintImplementableEvent의 경우는 .gen.cpp에서 구현부를 알아서 작성
//ProcessEvent를 이용해서 연결해줌
```

### Keyword
* **BlueprintCallable**: cpp에서 작성한 코드를 BP에서 호출 가능
* **BlueprintImplementableEvent**: cpp에서 선언만, BP에서 구현
	* 커스텀 이벤트로 만들면 안되고 반드시 오버라이드에서 뽑아 써야함
	*  .gen.cpp에서 구현해주는 형태
* **BlueprintNativeEvent**: cpp에서 선언 및 구현 가능, BP에서 재정의 가능
		* cpp에서 함수 이름 뒤에 \_Implementation을 붙여서 구현 해야함.
		* 커스텀 이벤트로 만들면 안되고 반드시 오버라이드에서 뽑아 써야함
* **BlueprintPure**: 실행핀 없이 호출되는 함수(순서에 상관 없이)(BP에서 녹색으로 표시되는 노드들)
	* Get 계열 함수에 적합
		
```cpp
	UFUNCTION(BlueprintNativeEvent)
	void Attack();
		  
	void APlayer::Attack_Implementation() { }
```

<br>


### UHT가 UFUNCTION의 정보를 저장 하는 법

```cpp
//BlueprintImplementableEvent 키워드 함수의 생성코드
//구현을 BP에서하는데, 그렇다고 없으면 링크 에러가 나니까 끼워넣은 것
//cpp에서 이걸 호출하면 리플렉션 시스템에서 해당 함수를 찾아서 실행해줌
static FName NAME_ATestActor_Test_ImplementableFunc = FName(TEXT("Test_ImplementableFunc"));

void ATestActor::Test_ImplementableFunc()
{
// 함수의 이름(FName)을 통해서 UFunction 포인터를 가져옴
    UFunction* Func = FindFunctionChecked(NAME_ATestActor_Test_ImplementableFunc);
    //ProcessEvent를 통해서 UFunction호출
    ProcessEvent(Func,NULL);
}

// 해당 UFUNCTION의 정보를 담는 구조체
struct Z_Construct_UFunction_ATestActor_Test_ImplementableFunc_Statics
{
#if WITH_METADATA
    static constexpr UECodeGen_Private::FMetaDataPairParam Function_MetaDataParams[] = {

        { "ModuleRelativePath", "Public/TestActor.h" },
    };

#endif // WITH_METADATA
	// 여기에 함수들이 파라미터로 저장됨
    static const UECodeGen_Private::FFunctionParams FuncParams;
};

```

<br>

```cpp
// 함수들을 구조체로 만들어서 등록
const UECodeGen_Private::FFunctionParams Z_Construct_UFunction_ATestActor_Test_ImplementableFunc_Statics::FuncParams = 
{ 
	{   (UObject*(*)())Z_Construct_UClass_ATestActor,
		nullptr,
		"Test_ImplementableFunc",
		nullptr,
		0,
		0,
		RF_Public|RF_Transient|RF_MarkAsNative,
		(EFunctionFlags)0x08080800,
		0,
		0, 
		METADATA_PARAMS(UE_ARRAY_COUNT(Z_Construct_UFunction_ATestActor_Test_ImplementableFunc_Statics::Function_MetaDataParams), 
		Z_Construct_UFunction_ATestActor_Test_ImplementableFunc_Statics::Function_MetaDataParams)
	},  
};

//여기서 실제 UFunction이 만들어진다.
//Uobjcet를 상속받은 클래스가 만들어지면서 호출되는듯
UFunction* Z_Construct_UFunction_ATestActor_Test_ImplementableFunc()
{
    static UFunction* ReturnFunction = nullptr;
    if (!ReturnFunction)
    {
        UECodeGen_Private::ConstructUFunction(&ReturnFunction, Z_Construct_UFunction_ATestActor_Test_ImplementableFunc_Statics::FuncParams);
    }
    return ReturnFunction;
}

//Z_Construct_UClass_ATestActor_Statics의 일부
//이렇게 함수들의 정보를 링크 인포로 저장, 나중에 Z_Construct_UClass_ATestActor가 호출되면 순차적으로 호출됨
static constexpr FClassFunctionLinkInfo FuncInfo[] = {
	{ &Z_Construct_UFunction_ATestActor_Test_ImplementableFunc, "Test_ImplementableFunc" }, // 3451430316
	{ &Z_Construct_UFunction_ATestActor_Test_NativeEnventFunc, "Test_NativeEnventFunc" }, // 3696412700
	{ &Z_Construct_UFunction_ATestActor_Test_UFunction, "Test_UFunction" }, // 964030761
};

//이 함수가 호출되면 UCLASS가 반환된다.
//내부에서 ConstructUClass를 통해 UCLASS를 생성한다.
UClass* Z_Construct_UClass_ATestActor()
{
	if (!Z_Registration_Info_UClass_ATestActor.OuterSingleton)
	{
		UECodeGen_Private::ConstructUClass(Z_Registration_Info_UClass_ATestActor.OuterSingleton, Z_Construct_UClass_ATestActor_Statics::ClassParams);
	}
	return Z_Registration_Info_UClass_ATestActor.OuterSingleton;
}

```

<br>


```cpp
// ********** Begin Registration *******************************************************************
struct Z_CompiledInDeferFile_FID_Ju_UEProjects_UnrealCpp_Source_Unreal_Cpp_Public_TestActor_h__Script_Unreal_Cpp_Statics
{
	static constexpr FClassRegisterCompiledInInfo ClassInfo[] = {
		{ 
			Z_Construct_UClass_ATestActor, 
			ATestActor::StaticClass, TEXT("ATestActor"), 
			&Z_Registration_Info_UClass_ATestActor, 
			CONSTRUCT_RELOAD_VERSION_INFO(FClassReloadVersionInfo, 
			sizeof(ATestActor), 
			2310442574U) 
		},
	};
}; // Z_CompiledInDeferFile_FID_Ju_UEProjects_UnrealCpp_Source_Unreal_Cpp_Public_TestActor_h__Script_Unreal_Cpp_Statics 

// 이 전역 구조체가 생성되면서 Deffered Registry에 등록
static FRegisterCompiledInInfo Z_CompiledInDeferFile_FID_Ju_UEProjects_UnrealCpp_Source_Unreal_Cpp_Public_TestActor_h__Script_Unreal_Cpp_1416214363{
	TEXT("/Script/Unreal_Cpp"),
	Z_CompiledInDeferFile_FID_Ju_UEProjects_UnrealCpp_Source_Unreal_Cpp_Public_TestActor_h__Script_Unreal_Cpp_Statics::ClassInfo,
	UE_ARRAY_COUNT(Z_CompiledInDeferFile_FID_Ju_UEProjects_UnrealCpp_Source_Unreal_Cpp_Public_TestActor_h__Script_Unreal_Cpp_Statics::ClassInfo),
	nullptr, 
	0,
	nullptr, 
	0,
};
```


<br>

```cpp
#if !UE_WITH_CONSTINIT_UOBJECT 
/**
 * Helper class to perform registration of object information.  It blindly forwards a call to RegisterCompiledInInfo
 */
struct FRegisterCompiledInInfo
{
	template <typename... ArgTypes>
	FRegisterCompiledInInfo(ArgTypes&&... Args)
	{
		RegisterCompiledInInfo(Forward<ArgTypes>(Args)...);
	}
};
#endif // !UE_WITH_CONSTINIT_UOBJECT
```

<br>

```cpp
// Multiple registrations
void RegisterCompiledInInfo(const TCHAR* PackageName, const FClassRegisterCompiledInInfo* ClassInfo, size_t NumClassInfo, const FStructRegisterCompiledInInfo* StructInfo, size_t NumStructInfo, const FEnumRegisterCompiledInInfo* EnumInfo, size_t NumEnumInfo)
{
	LLM_SCOPE(ELLMTag::UObject);
	LLM_SCOPE_BYTAG(UObject_UObjectBase);

	for (size_t Index = 0; Index < NumClassInfo; ++Index)
	{
		const FClassRegisterCompiledInInfo& Info = ClassInfo[Index];
		RegisterCompiledInInfo(Info.OuterRegister, Info.InnerRegister, PackageName, Info.Name, *Info.Info, Info.VersionInfo);
	}

	for (size_t Index = 0; Index < NumStructInfo; ++Index)
	{
		const FStructRegisterCompiledInInfo& Info = StructInfo[Index];
		RegisterCompiledInInfo(Info.OuterRegister, PackageName, Info.Name, *Info.Info, Info.VersionInfo);
		if (Info.CreateCppStructOps != nullptr)
		{
			UScriptStruct::DeferCppStructOps(FTopLevelAssetPath(FName(PackageName), FName(Info.Name)), (UScriptStruct::ICppStructOps*)Info.CreateCppStructOps());
		}
	}

	for (size_t Index = 0; Index < NumEnumInfo; ++Index)
	{
		const FEnumRegisterCompiledInInfo& Info = EnumInfo[Index];
		RegisterCompiledInInfo(Info.OuterRegister, PackageName, Info.Name, *Info.Info, Info.VersionInfo);
	}
}
```

<br>

```cpp
#if !UE_WITH_CONSTINIT_UOBJECT
void RegisterCompiledInInfo(class UClass* (*InOuterRegister)(), class UClass* (*InInnerRegister)(), const TCHAR* InPackageName, const TCHAR* InName, FClassRegistrationInfo& InInfo, const FClassReloadVersionInfo& InVersionInfo)
{
	check(InOuterRegister);
	check(InInnerRegister);
	FClassDeferredRegistry::AddResult result = FClassDeferredRegistry::Get().AddRegistration(InOuterRegister, InInnerRegister, InPackageName, InName, InInfo, InVersionInfo);
#if WITH_RELOAD
	if (result == FClassDeferredRegistry::AddResult::ExistingChanged && !IsReloadActive())
	{
		// Class exists, this can only happen during hot-reload or live coding
		UE_LOG(LogUObjectBase, Fatal, TEXT("Trying to recreate changed class '%s' outside of hot reload and live coding!"), InName);
	}
#endif
	FString NoPrefix(UObjectBase::RemoveClassPrefix(InName));
	NotifyRegistrationEvent(InPackageName, *NoPrefix, ENotifyRegistrationType::NRT_Class, ENotifyRegistrationPhase::NRP_Added, (UObject * (*)())(InOuterRegister), false);
	NotifyRegistrationEvent(InPackageName, *(FString(DEFAULT_OBJECT_PREFIX) + NoPrefix), ENotifyRegistrationType::NRT_ClassCDO, ENotifyRegistrationPhase::NRP_Added, (UObject * (*)())(InOuterRegister), false);
}
```

<br>


<br>

```cpp
//여기에 저장된 놈들이 reflection시스템에 등록되어 사용
// 사실 어떤 의미인지 잘 모르겠음
using FClassDeferredRegistry = TDeferredRegistry<FClassRegistrationInfo>;
using FEnumDeferredRegistry = TDeferredRegistry<FEnumRegistrationInfo>;
using FStructDeferredRegistry = TDeferredRegistry<FStructRegistrationInfo>;
using FPackageDeferredRegistry = TDeferredRegistry<FPackageRegistrationInfo>;
// ********** End Registration *********************************************************************
```


<br>

### 실제 UFUCTION을 만드는 과정

```cpp
UClass* Z_Construct_UClass_ATestActor()
{
	if (!Z_Registration_Info_UClass_ATestActor.OuterSingleton)
	{
		UECodeGen_Private::ConstructUClass(Z_Registration_Info_UClass_ATestActor.OuterSingleton, Z_Construct_UClass_ATestActor_Statics::ClassParams);
	}
	return Z_Registration_Info_UClass_ATestActor.OuterSingleton;
}
```
<br>


```cpp
void ConstructUClass(UClass*& OutClass, const FClassParams& Params)
	{
		ConstructUClassHelper<UClass>(OutClass, Params, [](UClass*, const FClassParams&) {});
	}
```

<br>

```cpp
template<typename UClassClass, typename ClassParams, typename PostNewFn>
void ConstructUClassHelper(UClass*& OutClass, const ClassParams& Params, PostNewFn&& InPostNewFn)
{
	~
	
	NewClass->CreateLinkAndAddChildFunctionsToMap(Params.FunctionLinkArray, Params.NumFunctions);
	
	~
}
```
<br>


```cpp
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

<br>

```cpp
struct FClassFunctionLinkInfo
{
	UFunction* (*CreateFuncPtr)();
	const char* FuncNameUTF8;
};
```

<br>

```cpp
UFunction* Z_Construct_UFunction_ATestActor_Test_ImplementableFunc()
{
	static UFunction* ReturnFunction = nullptr;
	if (!ReturnFunction)
	{
		UECodeGen_Private::ConstructUFunction(&ReturnFunction, Z_Construct_UFunction_ATestActor_Test_ImplementableFunc_Statics::FuncParams);
	}
	return ReturnFunction;
}
```
<br>


```cpp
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


### 요약
`UFUNCTION`은 **함수를 Unreal Reflection System에 등록하기 위한 매크로**이다.

컴파일 전에 UHT가 `UFUNCTION`을 분석하여 `generated.h`와 `gen.cpp`를 생성한다.

- **`generated.h`** : `GENERATED_BODY()`를 확장하고 Reflection에 필요한 선언을 생성한다.
- **`gen.cpp`** : `Z_Construct_UFunction_*`, `Z_Construct_UClass_*` 등 Reflection 객체를 생성하는 코드와 등록 정보를 생성한다.

 `Z_Construct_UFunction_*()`가 호출되면 `UFunction` 객체가 생성되어 등록된다.

이렇게 등록된 `UFunction`은 `ProcessEvent()`, Blueprint 호출, 네트워크 RPC 등 Unreal의 Reflection 기능에서 사용된다.

<br>

## USTRUCT
UE에서 구조체를 리플렉션 시스템에 등록시키기 위한 매크로. UHT(Unreal Header Tool)에 의해서 파싱되어 코드가 생성된다. 이코드들을 기반으로 리플렉션시스템에 구조체를 등록한다. 이때 리플렉션 시스템에 등록되는 것은 구조체 자체가 아니라 해당 구조체를 표현하는 UScripStruct이다. UScripStruct는 구조체의 크기, 프로퍼티, 메타데이터 등의 정보를 가지고 cpp 구조체 타입을 리플렉션 시스템에서 표현한다.

따라서 구조체와 이를 표현하는 UScripStruct는 연관되어 있지만 서로 다른 객체다. 구조체는 실제 데이터를 저장하는 cpp 구조체이고, UScripStruct는 그 구조체를 표현하는 객체일뿐 데이터에 접근할 수 없다. USTRUCT()는 구조체를 UObject로 변환하거나 UObject를 상속시키는 매크로가 아니다. 여전히 일반 구조체이기 때문에 UObject를 대상으로하는 UnrealGC, 오브젝트 포인터 타입을 사용할 수 없다.


```cpp
struct Z_Construct_UScriptStruct_FInventorySlot_Statics;
#define FID_Ju_UEProjects_UnrealCpp_Source_Unreal_Cpp_Public_Component_InventoryComponent_h_18_GENERATED_BODY \
	friend struct ::Z_Construct_UScriptStruct_FInventorySlot_Statics; \
	UNREAL_CPP_API static class UScriptStruct* StaticStruct();


struct FInventorySlot;
```

```cpp
struct Z_Construct_UScriptStruct_FInventorySlot_Statics
{
	static inline consteval int32 GetStructSize() { return sizeof(FInventorySlot); }
	static inline consteval int16 GetStructAlignment() { return alignof(FInventorySlot); }
#if WITH_METADATA
	static constexpr UECodeGen_Private::FMetaDataPairParam Struct_MetaDataParams[] = {
		{ "BlueprintType", "true" },
		{ "ModuleRelativePath", "Public/Component/InventoryComponent.h" },
	};
	static constexpr UECodeGen_Private::FMetaDataPairParam NewProp_ItemData_MetaData[] = {
		{ "Category", "Slot" },
		{ "ModuleRelativePath", "Public/Component/InventoryComponent.h" },
		{ "NativeConstTemplateArg", "" },
	};
	static constexpr UECodeGen_Private::FMetaDataPairParam NewProp_StackCnt_MetaData[] = {
		{ "Category", "Slot" },
		{ "ModuleRelativePath", "Public/Component/InventoryComponent.h" },
	};
#endif // WITH_METADATA

// ********** Begin ScriptStruct FInventorySlot constinit property declarations ********************
	static const UECodeGen_Private::FObjectPropertyParams NewProp_ItemData;
	static const UECodeGen_Private::FIntPropertyParams NewProp_StackCnt;
	static const UECodeGen_Private::FPropertyParamsBase* const PropPointers[];
// ********** End ScriptStruct FInventorySlot constinit property declarations **********************
	static void* NewStructOps()
	{
		return (UScriptStruct::ICppStructOps*)new UScriptStruct::TCppStructOps<FInventorySlot>();
	}
	static const UECodeGen_Private::FStructParams StructParams;
}; // struct Z_Construct_UScriptStruct_FInventorySlot_Statics
static FStructRegistrationInfo Z_Registration_Info_UScriptStruct_FInventorySlot;
class UScriptStruct* FInventorySlot::StaticStruct()
{
	if (!Z_Registration_Info_UScriptStruct_FInventorySlot.OuterSingleton)
	{
		Z_Registration_Info_UScriptStruct_FInventorySlot.OuterSingleton = GetStaticStruct(Z_Construct_UScriptStruct_FInventorySlot, (UObject*)Z_Construct_UPackage__Script_Unreal_Cpp(), TEXT("InventorySlot"));
	}
	return Z_Registration_Info_UScriptStruct_FInventorySlot.OuterSingleton;
	}

// ********** Begin ScriptStruct FInventorySlot Property Definitions *******************************
const UECodeGen_Private::FObjectPropertyParams Z_Construct_UScriptStruct_FInventorySlot_Statics::NewProp_ItemData = { "ItemData", 
nullptr, 
(EPropertyFlags)0x0114000000000015, 
UECodeGen_Private::EPropertyGenFlags::Object | UECodeGen_Private::EPropertyGenFlags::ObjectPtr, RF_Public|RF_Transient|RF_MarkAsNative, 
nullptr, 
nullptr, 
1, 
STRUCT_OFFSET(FInventorySlot, ItemData), 
Z_Construct_UClass_UItemDataAsset_NoRegister,
METADATA_PARAMS(UE_ARRAY_COUNT(NewProp_ItemData_MetaData), 
NewProp_ItemData_MetaData) };

const UECodeGen_Private::FIntPropertyParams Z_Construct_UScriptStruct_FInventorySlot_Statics::NewProp_StackCnt = { 
"StackCnt", 
nullptr, 
(EPropertyFlags)0x0020080000000015, 
UECodeGen_Private::EPropertyGenFlags::Int, 
RF_Public|RF_Transient|RF_MarkAsNative, 
nullptr, 
nullptr, 
1, 
STRUCT_OFFSET(FInventorySlot, StackCnt), 
METADATA_PARAMS(UE_ARRAY_COUNT(NewProp_StackCnt_MetaData), 
NewProp_StackCnt_MetaData) };

const UECodeGen_Private::FPropertyParamsBase* const Z_Construct_UScriptStruct_FInventorySlot_Statics::PropPointers[] = {
	(const UECodeGen_Private::FPropertyParamsBase*)&Z_Construct_UScriptStruct_FInventorySlot_Statics::NewProp_ItemData,
	(const UECodeGen_Private::FPropertyParamsBase*)&Z_Construct_UScriptStruct_FInventorySlot_Statics::NewProp_StackCnt,
};
static_assert(UE_ARRAY_COUNT(Z_Construct_UScriptStruct_FInventorySlot_Statics::PropPointers) < 2048);
// ********** End ScriptStruct FInventorySlot Property Definitions *********************************
const UECodeGen_Private::FStructParams Z_Construct_UScriptStruct_FInventorySlot_Statics::StructParams = {
	(UObject* (*)())Z_Construct_UPackage__Script_Unreal_Cpp,
	nullptr,
	&NewStructOps,
	"InventorySlot",
	Z_Construct_UScriptStruct_FInventorySlot_Statics::PropPointers,
	UE_ARRAY_COUNT(Z_Construct_UScriptStruct_FInventorySlot_Statics::PropPointers),
	sizeof(FInventorySlot),
	alignof(FInventorySlot),
	RF_Public|RF_Transient|RF_MarkAsNative,
	EStructFlags(0x00000001),
	METADATA_PARAMS(UE_ARRAY_COUNT(Z_Construct_UScriptStruct_FInventorySlot_Statics::Struct_MetaDataParams), Z_Construct_UScriptStruct_FInventorySlot_Statics::Struct_MetaDataParams)
};
UScriptStruct* Z_Construct_UScriptStruct_FInventorySlot()
{
	if (!Z_Registration_Info_UScriptStruct_FInventorySlot.InnerSingleton)
	{
		UECodeGen_Private::ConstructUScriptStruct(Z_Registration_Info_UScriptStruct_FInventorySlot.InnerSingleton, Z_Construct_UScriptStruct_FInventorySlot_Statics::StructParams);
	}
	return CastChecked<UScriptStruct>(Z_Registration_Info_UScriptStruct_FInventorySlot.InnerSingleton);
}
// ********** End ScriptStruct FInventorySlot ******************************************************

```

<br>

## StaticClass()


<br>

Uclass* 를 반환하는 함수. 컴파일 타임에 결정되는 클래스의 Uclass를 가져온다. 컴파일 타임에 결정되기 때문에 인스턴스 없이도 호출이 가능하다.
`MyActor::StaticClass()` 형태로 사용가능. 대상 클래스로 고정된 Uclass를 반환한다. 상속을 받던 말던 원본을 반환한다.

클래스의 정보를 미리 알아야할 때(Spawn) wnfh tkdyd

<br>

## GetClass()


<br>

Uclass* 를 반환하는 함수. 런타임에 생성된 인스턴스의 Uclass* 를 반환
`MyActor->GetClass()` 형태로 사용가능. 런타임의 **실제 클래스**를 반환.  포인터가 변경되는 다른 값이 나올 수 있다!

런타임에 객체의 타입을 확인할 때 사용한다. (캐스팅 전에 IsChidOf() 같은거 할 때)
