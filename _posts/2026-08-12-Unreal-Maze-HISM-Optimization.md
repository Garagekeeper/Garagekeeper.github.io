---
title: "UE5 미로 생성 알고리즘(Wilson's Algorithm)과 ISM / HISM"
date: 2026-08-12 18:53:10 +0900
last_modified_at: 2026-11-27 10:15:00 +0900
description: ""
categories: [Unreal Engine, Optimization] #[upper, lower]
tags: [cpp, unreal, algorithm, maze, ism, hism, optimization] #must be lower
math: true
mermaid: true
---

<br>

> 이 글은 **2026-08-11 ~ 2026-08-12**에 개인 Obsidian 학습 노트로 작성한 내용을 **2026-11-27**에 그대로 옮겨 게시한 글입니다.  
> 원본 작성 커밋: [0811수업(Maze 생성하기) (2026-08-11) (`fb258f5`)](https://github.com/Garagekeeper/UnrealWikiObsidian/commit/fb258f53cff192e8f852b612811992ca555ffdc6) · [0812_수업 / HISM (2026-08-12) (`6ea6ac5`)](https://github.com/Garagekeeper/UnrealWikiObsidian/commit/6ea6ac50a6b15d76c8ae4eb9432bff07ee206114)
{: .prompt-info }

<br>
## 1.  미로 알고리즘
maze의 종류중 perfect maze가 있다. perfect maze란 사이클이 없고 모든 지점에 도달 가능한 미로를 말한다. 하지만 이런 미로는 게임에서 적절하지 않다, 걷는시간이 길어지기 때문에 지루할 수 있다. 그래서 Perfect maze에서 벽을 몇개 없에서 괜찮은 형태를 만들기도 한다.

### Recursive Backtracking
- 재귀 백트래킹
- 복도가 긴 형태
- 콜스택, 메모리 주의

### Eller's Algorithm
- 메모리에 최적화
- 한 줄씩 만들어서 메모리를 적게 먹음
- 위쪽 정보만 있으면 돼서 스트리밍이 가능
	- 무한맵 이런거

### Wilson Algorithm
- 편향이 적은 미로
	- 수학적으로 모든 미로가 나올 확률이 동등함
- 리소스를 많이 먹긴함
- 작동 원리
	- 미로를 구성된 셀 중 하나를 선택해서 미로에 포함
	- 남은 셀 중 하나를 선택에서 Start로 선택
	- Start에서 미로 포함 셀까지 도달할때까지 RandWork
		- 미로에 포함되지 않은 경로인데 이미 방문 했다면 그 경로까지의 기록을 날림
	- 미로에 포함된 셀에 도착하면 여태까지의 경로를 미로에 포함시킨다.


```cpp
#pragma once

#include "CoreMinimal.h"
#include "Math/MathFwd.h"

// 방향을 나타내는 Enum
UENUM(BlueprintType, meta = (Bitflags, UseEnumValuesAsMaskValuesInEditor = "true"))
enum class EDirType : uint8
{
	None = 0		UMETA(Hidden),
	North = 1 << 0	UMETA(DisplayName = "North"),
	East = 1 << 1	UMETA(DisplayName = "East"),
	South = 1 << 2	UMETA(DisplayName = "South"),
	West = 1 << 3	UMETA(DisplayName = "West"),
};


//Enum을 bitflags로 사용하려면 비트연산을 오버로딩 해야하는데
// 매크로를 통해서 쉽게 구현 가능
ENUM_CLASS_FLAGS(EDirType);

/**
 * 
 */
 
 //격자 Grid의 한칸(Cell)에 대한 정의를 하는 구조체
struct UNREAL_CPP_API FCellData
{
public:
	// 셀의 좌표를 가져오는 함수
	inline FIntPoint GetLocation() const { return FIntPoint(PosX, PosY); }
	inline void AddPath(EDirType InAddedPath) { PathCanGo |= InAddedPath; }
	inline bool IsPath(EDirType InCheck) { return (PathCanGo & InCheck) == InCheck; }
	//inline bool IsPath(EDirType InCheck) { return EnumHasAnyFlags(PathCanGo, InCheck); }
	inline bool IsWall(EDirType InCheck) { return !IsPath(InCheck); }

public:
	uint8 PosX = 0;
	uint8 PosY = 0;

	// 이 셀에서 진행 가능한 방향 (Bitflag)
	EDirType PathCanGo = EDirType::None;

	// 미로 생성 과정에서 이 셀이 미로에 포함되어 있는지 
	bool bInMaze = false;

	// 미로 생성 과정에서 다음셀을 기록하기 위한 변수
	FCellData* NextCell = nullptr;
};
```

```cpp


#pragma once

#include "CoreMinimal.h"
#include "Maze/CellData.h"

struct FCellData;

 //미로와 관련한 속성과 기능을 묶어놓은 클래스스
class UNREAL_CPP_API FMazeData
{
public:
	~FMazeData();

	//미로 생성
	void MakeMaze(uint8 InWidth, uint8 InHeight, int32 InSeed = RandomSeed);

	//미로 제거
	void ClearMaze();

	inline const TArray <FCellData>& GetMaze() { return Cells; }

private:
	// 윌슨 알고리즘을 실행
	void WillsonAlgorithmExecute();

	// 특정 위치 셀 가져오기
	FCellData* GetCell(uint8 InX, uint8 InY);

	// 벽 부수기
	void ConnectCells(FCellData* InFrom, FCellData* InTo);

	// Direction에서 정의된 방향중 랜덤하게 하나를 선택해서 해당 방향의 Cell을 가져오기
	FCellData* GetRandomNeighborCell(const FCellData& InCell);

	// 배열 섞기
	void ShuffleArray(TArray<FCellData*>& InOutArray);

	inline uint16 Locatoin2Index(uint8 InX, uint8 InY) const { return InX + InY * Width; }
	inline bool IsValidLocation(uint8 InX, uint8 InY) const { return InX < Width && InY < Height; }


private:
	static constexpr int32 RandomSeed = -1;
	// Rand walk가 가능한 방향의 수
	static constexpr uint8 DirectionCnt = 4;

	uint8 Width = 0;
	uint8 Height = 0;

	//TArray of All Cells in Maze
	TArray<FCellData> Cells;

	// Stream for Randon Number
	FRandomStream RandomStream;
	//(U R D L)
	static const FIntPoint Direction[DirectionCnt];
};
```


```cpp
#include "Maze/MazeData.h"
#include "Maze/CellData.h"
#include "Maze/MazeActor.h"

// 이동 가능한 방향 정의
const FIntPoint  FMazeData::Direction[DirectionCnt] =
{
	FIntPoint(0,1),
	FIntPoint(1,0),
	FIntPoint(0,-1),
	FIntPoint(-1,0),
};

FMazeData::~FMazeData()
{
	// 안전장치
	ClearMaze();
}

//Maze 생성
void FMazeData::MakeMaze(uint8 InWidth, uint8 InHeight, int32 InSeed)
{
	if (InSeed == RandomSeed)
	{
		// 랜덤하게 시드값 설정
		RandomStream.GenerateNewSeed();
	}
	else
	{
		// 정해진 값으로 시드값 설정
		RandomStream.Initialize(InSeed);
	}

	ClearMaze();
	//용량 확보만
	//Cells.Reserve(Width * Height);

	Width = InWidth;
	Height = InHeight;
	
	//용향 확보하고 실제 만들기까지
	Cells.SetNum(Width * Height);

	WillsonAlgorithmExecute();
}

void FMazeData::ClearMaze()
{
	Width = 0;
	Height = 0;
	//Empty와 같지만 allocation을 지우지는 않는다(메모리는 남겨둠)
	//Cells.Reset();
	Cells.Empty();
}

// 윌슨 알고리즘
void FMazeData::WillsonAlgorithmExecute()
{
	// 기본 초기화
	// 미로에 포함되지 않은 Cell들을 담을 TArray
	TArray<FCellData*> NotInMazeCells;
	NotInMazeCells.Reserve(Width * Height);
	
	// Initialize에서 만들 Cell들을 초기화시키면서 NotInMazeCells에 추가
	for (int32 y = 0; y < Height; y++)
	{
		for (int32 x = 0; x < Width; x++)
		{
			// 셀 초기화랑
			// 미로에 포함되지 않은 셀을 추가하는 걸 같이 수행
			FCellData* Cell = GetCell(x, y);
			Cell->PosX = x;
			Cell->PosY = y;
			NotInMazeCells.Add(Cell);
		}
	}

	// 미로에 포함되지 않은 셀들을 섞기
	ShuffleArray(NotInMazeCells);

	
	// 윌슨 알고리즘 시작
	// 미로가 아닌 셀 중 하나를 초기 셀로 지정하고 셀 목록에서 제거
	FCellData* InitCell = NotInMazeCells.Pop(); 
	InitCell->bInMaze = true;

	while (NotInMazeCells.Num() > 0)
	{
		// 미로가 아닌 셀 중 하나를 랜덤으로 선택
		FCellData* StartCell = NotInMazeCells.Pop();
		// 이미 미로에 있는 경우 건너뛰기
		if (StartCell->bInMaze) continue;

		// 현재셀 기록
		FCellData* CurrentCell = StartCell;
		do
		{
			// 랜덤 워크 진행
			FCellData* NeighborCell = GetRandomNeighborCell(*CurrentCell);
			// 이전에 방문했던 경로를 재방문하면 값이 덮어 써져서 경로가 바뀜
			CurrentCell->NextCell = NeighborCell;
			CurrentCell = NeighborCell;
		} while (!CurrentCell -> bInMaze);

		// 경로를 미로에 포함시키기
		FCellData* Path = StartCell;
		while (Path != CurrentCell)
		{
			Path->bInMaze = true;
			ConnectCells(Path, Path->NextCell);
			Path = Path->NextCell;
		}
	}
}

FCellData* FMazeData::GetCell(uint8 InX, uint8 InY)
{
	if(!IsValidLocation(InX, InY))	return nullptr;

	return &Cells[Locatoin2Index(InX, InY)];
}

void FMazeData::ConnectCells(FCellData* InFrom, FCellData* InTo)
{
	if (!InFrom || !InTo || (InFrom == InTo)) return;

	if (InFrom->PosX < InTo->PosX)
	{
		// To가 From의 R방향
		InFrom->AddPath(EDirType::East);
		InTo->AddPath(EDirType::West);
	}
	else if (InFrom->PosX > InTo->PosX)
	{
		InFrom->AddPath(EDirType::West);
		InTo->AddPath(EDirType::East);
	}
	else if (InFrom->PosY < InTo->PosY)
	{
		InFrom->AddPath(EDirType::South);
		InTo->AddPath(EDirType::North);
	}
	else if (InFrom->PosY > InTo->PosY)
	{
		InFrom->AddPath(EDirType::North);
		InTo->AddPath(EDirType::South);
	}
}

FCellData* FMazeData::GetRandomNeighborCell(const FCellData& InCell)
{
	FIntPoint NeighborLocation;
	do
	{
		int32 Index = RandomStream.RandRange(0, DirectionCnt - 1);
		NeighborLocation = InCell.GetLocation() + Direction[Index];
	} while (!IsValidLocation(NeighborLocation.X, NeighborLocation.Y));

	return GetCell(static_cast<uint8>(NeighborLocation.X), static_cast<uint8>(NeighborLocation.Y));
}

void FMazeData::ShuffleArray(TArray<FCellData*>& InOutArray)
{
	for (int i = InOutArray.Num() - 1; i > 0; i--)
	{
		int32 Index = RandomStream.RandRange(0, i);
		InOutArray.Swap(i, Index);
	}
}
```

## 3 기타 팁
- 상속이 될 여지가 있는 일반 cpp 클래스의 경우는 소멸자를 반드시 virtual을 붙여야함
- 그냥 const는 런타임 상수, constexpr은 컴파일타임 상수
- CallInEditor는 뭐지요
	- 에디터에서 버튼이 생겨가지고 바로 함수 테스트를 할 수 있는 것인 것인데 너무 좋은 것이야
	```cpp
	UFUNCTION(CallInEditor, Category = "Maze")
	void GenerateMaze();

	UFUNCTION(CallInEditor, Category = "Maze")
	void ClearMaze();
	```
	
![maze_callineditor](/assets/img/unreal/maze-hism/maze_callineditor.webp)

	
- this->SetCanBeDamaged(false); // TakeDamage의 대상에서도 뺀다

<br>

## 1.  지난시간 실습풀이
### MazeActor를 통한 Maze생성


- 반환값은 복사가 아닌지 : 컴파일러단에서 최적화해줌 NRVO 
-  MakeUnique도 복사해서 주는게 아닌지 : 이동 대입 연산자
-  유니크 포인터를 매개변수로 넘겨도 되는지 : 소유권이 이전되지 않는다는 점에 유의하고 사용하자
	- 소유권은 객체의 메모리를 해제할 유일한 권한을 의미 하는듯.
```cpp
TUniquePtr<FMazeData> AMazeActor::MakeMazeData()
{
	TUniquePtr<FMazeData> Maze = MakeUnique<FMazeData>();
	Maze->MakeMaze(Width, Height, Seed);

	return Maze;
}
void AMazeActor::SpawnCells(FMazeData* InMaze)
{
	if (!CellUnitActor) return;
	SpawnedCellActors.Reserve(Width * Height);
}


```

런타임에 NavMesh를 설정하기 위해서 해당 옵션을 수정

![maze_navmesh_dynamic](/assets/img/unreal/maze-hism/maze_navmesh_dynamic.webp)

- Static : 런타임 수정 불가
- Dynamic : 런타임 수정 가능
- Dynamic Mod only: 가중치 수정만 런타임 반영

그런데 현재 방식은 런타임에 CellActor를 하나씩 스폰 하는데 이때마다 네브매시 수정하면 낭비니까는 끝나면 한번에 하자

```cpp
void AMazeActor::OnPreMazeGenerate()
{

	//월드상에 있는 네비게이션 시스템을 받아옴
	// NavMesh 자동 업데이트 막기
	UNavigationSystemV1* NavSystem = FNavigationSystem::GetCurrent<UNavigationSystemV1>(GetWorld());
	if (NavSystem)
	{
		UNavigationSystemV1::SetNavigationAutoUpdateEnabled(false, NavSystem);
	}
}

void AMazeActor::OnPostMazeGenerate()
{

	//월드상에 있는 네비게이션 시스템을 받아옴
	// NavMesh 자동 업데이트 재개
	UNavigationSystemV1* NavSystem = FNavigationSystem::GetCurrent<UNavigationSystemV1>(GetWorld());
	if (NavSystem)
	{
		NavSystem->Build();
		UNavigationSystemV1::SetNavigationAutoUpdateEnabled(true, NavSystem);
	}
}
```

지금 구조는 Cell Actor가 너무 많은 매시를 들고 있다.
이를 ISM을 통해서 해결 근데 이거는 안보이는 것도 다 그려버림, 그래서 조금 더 나아간게
HISM 인데 이건 안보이는건 안그린다.
```
상세 비교 (HISM vs ISM)

1. ISM (Instanced Static Mesh)

- **작동 방식**: 모든 인스턴스를 하나의 거대한 메쉬처럼 묶어 렌더링합니다.
- **LOD 적용**: 하나의 인스턴스만 멀어져도 전체 그룹의 LOD가 변하지 않고, 그룹 전체가 멀어져야 LOD가 바뀝니다.
- **컬링 방식**: 화면에 인스턴스가 단 하나라도 보이면 그룹 전체를 렌더링합니다.
- **추천 대상**: 좁은 구역에 모여 있는 동일 오브젝트(예: 체스판의 말, 조립식 건물의 벽면 패널).

2. HISM (Hierarchical Instanced Static Mesh)

- **작동 방식**: 인스턴스들을 트리(Tree) 구조의 계층으로 나누어 관리합니다.
- **LOD 적용**: 카메라 거리에 따라 각 인스턴스가 개별적으로 LOD 단계를 전환합니다.
- **컬링 방식**: 화면 밖에 있거나 멀리 있는 인스턴스는 개별적으로 화면에서 지워집니다(오클루전 컬링).
- **추천 대상**: 넓은 맵에 흩어져 있는 자연물(예: 거대한 숲의 나무, 잔디, 넓게 퍼진 바위).

선택 가이드

- 오브젝트가 **좁은 지역**에 모여 있고 **LOD가 필요 없다면** ➡️ **ISM**이 메모리 효율상 유리합니다.
- 오브젝트가 **넓은 지역**에 퍼져 있고 **LOD와 거리 컬링이 필수라면** ➡️ **HISM**을 선택해야 합니다.

구현하시려는 콘텐츠의 특징을 알려주시면 어떤 컴포넌트가 더 적합할지 추천해 드릴 수 있습니다.

- 배치하려는 **오브젝트의 종류**(예: 잔디, 건물, 군중 애니메이션 등)
- 대략적인 **배치 수량**(예: 수백 개, 수만 개 이상)
```

```cpp
	/*--------------------------
	*  HISM
	---------------------------*/
	UPROPERTY(VisibleAnywhere, BlueprintReadOnly, Category = "Maze|Components")
	TObjectPtr<UHierarchicalInstancedStaticMeshComponent> FloorHISM = nullptr;

	UPROPERTY(VisibleAnywhere, BlueprintReadOnly, Category = "Maze|Components")
	TObjectPtr<UHierarchicalInstancedStaticMeshComponent> WallHISM = nullptr;

	UPROPERTY(VisibleAnywhere, BlueprintReadOnly, Category = "Maze|Components")
	TObjectPtr<UHierarchicalInstancedStaticMeshComponent> GateHISM = nullptr;
	
	
for (uint8 y = 0; y < Height; y++)
{
	for (uint8 x = 0; x < Width; x++)
	{
		FCellData* Cell = InMaze->GetCell(x, y);
		if (!Cell) continue;

		FVector CellLocation = StartLoc + FVector(-y * CellSize, x * CellSize, 0.0f);
		MakeCellHISM(Cell, CellLocation);
	}
}

void AMazeActor::MakeCellHISM(const FCellData* InCell, const FVector& InLocation)
{
	if (!InCell) return;


	// 바닥 추가
	FloorHISM->AddInstance(FTransform(FRotator::ZeroRotator, InLocation));

	//벽 추가
	FVector Locattion;
	FRotator Rot;

	Locattion = InLocation + FVector::ForwardVector * CellHalfSize;
	Rot = FRotator::ZeroRotator;
	WallHISM->AddInstance(FTransform(Rot, Locattion));
	// 문 추가
	if (InCell->IsWall(EDirType::North))
	{
		GateHISM->AddInstance(FTransform(Rot, Locattion));
	}

	Locattion = InLocation + FVector::LeftVector * CellHalfSize;
	Rot = FRotator(0.0f, -90.0f, 0.0f);
	WallHISM->AddInstance(FTransform(Rot, Locattion));
	// 문 추가
	if (InCell->IsWall(EDirType::West))
	{
		GateHISM->AddInstance(FTransform(Rot, Locattion));
	}

	if (InCell->PosX == Width - 1)
	{
		Locattion = InLocation + FVector::RightVector * CellHalfSize;
		Rot = FRotator(0.0f, 90.0f, 0.0f);
		WallHISM->AddInstance(FTransform(Rot, Locattion));
		GateHISM->AddInstance(FTransform(Rot, Locattion));	// 동쪽 끝은 막혀 있는게 확정
	}
	if (InCell->PosY == Height - 1)
	{
		Locattion = InLocation + FVector::BackwardVector * CellHalfSize;
		Rot = FRotator(0.0f, 180.0f, 0.0f);
		WallHISM->AddInstance(FTransform(Rot, Locattion));
		GateHISM->AddInstance(FTransform(Rot, Locattion)); // 남쪽 끝은 막혀 있는게 확정
	}
```


## 3 기타 팁
- NavMesh경우는 기본적으로 런타임에 수정이 안됨
- Draw call batching, 같은 머터리얼을 사용하는 스태틱매시는 한번의 DrawCall
	- 사실 이 용어는 Unity에서 많이 쓰는 것 같고
	- GPU Instancing을 위해서 Dynamic Instancing을 지원하는 것인데. 의미는 동일한 것 같다.

<br>

## [ISM(Instanced Static Mesh Component)](https://dev.epicgames.com/documentation/unreal-engine/instanced-static-mesh-component-in-unreal-engine)
UE에서 StaticMesh의 최적화를 위해서 제공하는 컴포넌트로 반복되는 Static mesh의 최적화를 담당해준다. 조금 더 정확히 말하면 동일한 스태틱 메시의 Draw Call을 하나로 합쳐준다(원문에 따르면 하나의 액터에서 중복되는 스태틱 메시를 최적화 해준다.) 
사용하는 방법은 액터에 ISM을 추가하고 반복될 메시를 등록한 다음,  `AddInstance`를 통해서 원하는 회전과 위치에 원하는 만큼 배치할 수 있다. 또한 LOD, Culling과 관련한 설정도 가능하다.

ISM은 Culling과 관련한 단점이 있는데, 바로 내부 Instance중에서 하나라도 보이면(뷰 영역에 들어가면) 내부의 모든 인스턴스를 그려야하는 문제! (Dracall은 하나지만 위치와 같은 정보를 넘겨주니까는 비효율적)
또한 LOD도 개별로는 적용되지 않는다.

주로 좁은 구역에 반복되는 메시가 많을때 사용한다.

<br>

## [HISM(Hierarchical Instanced Static Mesh)](https://dev.epicgames.com/documentation/unreal-engine/instanced-static-mesh-component-in-unreal-engine)

ISM의 Culling 문제를 해결하기 위해서 도입. 인스턴스를 클러스터(공간 기준)로 나누어 계층 구조로 관리한다. 따라서 카메라 밖에 있는 클러스터는 Culling해 조금 더 효율적으로 사용할 수 있게 되었다. LOD또한 인스턴스 단위로 적용이 가능해졌다. 넓은 구역에 퍼진 메시 (숲, 바위 등)

![hism_cluster](/assets/img/unreal/maze-hism/hism_cluster.webp)


```cpp
	UPROPERTY(VisibleAnywhere, BlueprintReadOnly, Category = "Maze|Components")
	TObjectPtr<UHierarchicalInstancedStaticMeshComponent> FloorHISM = nullptr;
	
	//원하는 회전값과 위치에 매시를 배치
	FloorHISM->AddInstance(FTransform(FRotator::ZeroRotator, InLocation));
```


![hism_before](/assets/img/unreal/maze-hism/hism_before.webp)

![hism_after](/assets/img/unreal/maze-hism/hism_after.webp)

사용 전후의 극명한 차이

<br>

## ENUM_CLASS_FLAGS()
해당 열거형을 위한 비트연산을 정의해준다. (편하다)

```cpp
#define ENUM_CLASS_FLAGS(Enum) \
	inline constexpr Enum& operator|=(Enum& Lhs, Enum Rhs) { return Lhs = (Enum)((__underlying_type(Enum))Lhs | (__underlying_type(Enum))Rhs); } \
	inline constexpr Enum& operator&=(Enum& Lhs, Enum Rhs) { return Lhs = (Enum)((__underlying_type(Enum))Lhs & (__underlying_type(Enum))Rhs); } \
	inline constexpr Enum& operator^=(Enum& Lhs, Enum Rhs) { return Lhs = (Enum)((__underlying_type(Enum))Lhs ^ (__underlying_type(Enum))Rhs); } \
	inline constexpr Enum  operator| (Enum  Lhs, Enum Rhs) { return (Enum)((__underlying_type(Enum))Lhs | (__underlying_type(Enum))Rhs); } \
	inline constexpr Enum  operator& (Enum  Lhs, Enum Rhs) { return (Enum)((__underlying_type(Enum))Lhs & (__underlying_type(Enum))Rhs); } \
	inline constexpr Enum  operator^ (Enum  Lhs, Enum Rhs) { return (Enum)((__underlying_type(Enum))Lhs ^ (__underlying_type(Enum))Rhs); } \
	inline constexpr bool  operator! (Enum  E)             { return !(__underlying_type(Enum))E; } \
	inline constexpr Enum  operator~ (Enum  E)             { return (Enum)~(__underlying_type(Enum))E; }
```

<br>

## RandomStream
Native, BP에서 반복적으로 난수를 생성할 수 있는 함수. `RandRange`등 다양한 형태의 난수를 지원 해준다.
`RandomStream.GenerateNewSeed()`을 통해서 새로운 시드를 생성할 수있고`RandomStream.Initialize(InSeed)`를 통해서 원하는 시드를 직접 지정해 줄 수도 있다.
