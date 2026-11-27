---
title: "UE5 절차적 미로 생성(Wilson's Algorithm)과 ISM / HISM 렌더링 최적화"
date: 2026-08-12 18:53:10 +0900
last_modified_at: 2026-11-27 09:55:00 +0900
description: "Wilson's Algorithm과 비트플래그(ENUM_CLASS_FLAGS)로 편향 없는 미로를 만들고, Dynamic NavMesh 일괄 갱신 및 HISM으로 렌더링을 최적화한 정리"
categories: [Unreal Engine, Optimization] #[upper, lower]
tags: [cpp, unreal, algorithm, maze, ism, hism, optimization] #must be lower
math: true
mermaid: true
---

<br>

> 이 글은 **2026-08-11 ~ 2026-08-12**에 개인 Obsidian 학습 노트로 작성한 내용을 **2026-11-27**에 블로그 양식으로 다듬어 옮긴 글입니다.  
> 원본 작성 커밋: [0811수업(Maze 생성하기) (2026-08-11) (`fb258f5`)](https://github.com/Garagekeeper/UnrealWikiObsidian/commit/fb258f53cff192e8f852b612811992ca555ffdc6) · [0812_수업 / HISM (2026-08-12) (`6ea6ac5`)](https://github.com/Garagekeeper/UnrealWikiObsidian/commit/6ea6ac50a6b15d76c8ae4eb9432bff07ee206114)
{: .prompt-info }

# 개요

절차적으로 미로를 생성하고 언리얼 월드에 배치하다 보면 크게 두 가지 문제를 만나게 된다.

1. **알고리즘**: 편향 없이 모든 칸에 도달 가능한 미로 데이터를 어떻게 만들 것인가?
2. **성능 최적화**: 수백~수천 개의 바닥·벽·문 액터를 일일이 스폰하면 드로우 콜과 NavMesh 갱신 비용이 폭발한다. 이를 어떻게 줄일 것인가?

이 글에서는 **Wilson's Algorithm**으로 미로를 생성하고, **NavMesh 일괄 빌드**와 **HISM(Hierarchical Instanced Static Mesh)**으로 최적화한 과정을 정리한다.

<br>

# 1. 미로 생성 알고리즘 비교

사이클이 없고 모든 지점에 도달 가능한 미로를 **Perfect Maze**라고 한다. (실제 게임에서는 너무 긴 외길이 지루할 수 있어 Perfect Maze를 만든 뒤 벽을 일부 허물어 변형하기도 한다.)

| 알고리즘 | 특징 | 장단점 |
|---|---|---|
| **Recursive Backtracking** | DFS 기반 재귀 탐색 | 구현이 쉽고 복도가 긴 형태. 큰 맵에서 콜스택/메모리 주의 |
| **Eller's Algorithm** | 한 행(Row)씩 순차 생성 | 메모리 효율이 매우 좋고 위쪽 행 정보만 필요해 **무한 스트리밍 맵**에 유리 |
| **Wilson's Algorithm** | Loop-Erased Random Walk | **수학적으로 모든 가능한 미로가 동일한 확률(무편향)**로 생성. 대신 초반 랜덤 워크 비용이 큼 |

## Wilson's Algorithm 동작 원리

```mermaid
flowchart LR
  A["임의의 셀 1개를 미로에 포함"] --> B["미포함 셀 중 하나를 Start로 선택"]
  B --> C["미로 포함 셀에 닿을 때까지 Random Walk"]
  C -- "루프 발생 시" --> D["루프 구간 기록 덮어쓰기(제거)"]
  D --> C
  C -- "미로 셀 도달" --> E["Start부터 현재 셀까지 경로를 미로에 편입"]
  E -- "미포함 셀 남음" --> B
```

1. 전체 셀 중 임의의 셀 하나를 선택해 미로(`bInMaze = true`)에 포함시킨다.
2. 미로에 포함되지 않은 셀 중 하나를 `StartCell`로 선택한다.
3. `CurrentCell`에서 미로에 포함된 셀을 만날 때까지 랜덤하게 이웃 셀로 이동하며 `CurrentCell->NextCell = NeighborCell`을 기록한다.
   * 이미 걸어온 경로를 다시 밟으면 `NextCell`이 새 방향으로 덮어씌워지면서 **자연스럽게 루프가 지워진다(Loop-Erased).**
4. 미로에 포함된 셀에 도달하면 `StartCell`부터 `NextCell`을 따라가며 모든 셀을 미로에 편입하고 벽을 뚫는다.

<br>

# 2. UE C++ 구현 (`ENUM_CLASS_FLAGS`, `FRandomStream`)

## 방향 비트플래그와 `FCellData`

각 셀이 어느 방향으로 뚫려 있는지 표현할 때 `ENUM_CLASS_FLAGS()` 매크로를 사용하면 `enum class`에 `|`, `&`, `|=`, `&=` 같은 비트 연산자를 자동으로 정의해 준다.

```cpp
// CellData.h
UENUM(BlueprintType, meta = (Bitflags, UseEnumValuesAsMaskValuesInEditor = "true"))
enum class EDirType : uint8
{
	None  = 0       UMETA(Hidden),
	North = 1 << 0  UMETA(DisplayName = "North"),
	East  = 1 << 1  UMETA(DisplayName = "East"),
	South = 1 << 2  UMETA(DisplayName = "South"),
	West  = 1 << 3  UMETA(DisplayName = "West"),
};

ENUM_CLASS_FLAGS(EDirType);

struct UNREAL_CPP_API FCellData
{
public:
	inline FIntPoint GetLocation() const { return FIntPoint(PosX, PosY); }
	inline void AddPath(EDirType InAddedPath) { PathCanGo |= InAddedPath; }
	inline bool IsPath(EDirType InCheck) const { return (PathCanGo & InCheck) == InCheck; }
	inline bool IsWall(EDirType InCheck) const { return !IsPath(InCheck); }

public:
	uint8 PosX = 0;
	uint8 PosY = 0;
	EDirType PathCanGo = EDirType::None;
	bool bInMaze = false;
	FCellData* NextCell = nullptr;
};
```

## Wilson's Algorithm 핵심 코드 (`FMazeData`)

시드 재현이 가능하도록 언리얼의 `FRandomStream`(`GenerateNewSeed()` / `Initialize(InSeed)`)을 사용한다.

```cpp
// MazeData.cpp
void FMazeData::WilsonAlgorithmExecute()
{
	TArray<FCellData*> NotInMazeCells;
	NotInMazeCells.Reserve(Width * Height);

	for (int32 y = 0; y < Height; ++y)
	{
		for (int32 x = 0; x < Width; ++x)
		{
			FCellData* Cell = GetCell(x, y);
			Cell->PosX = x;
			Cell->PosY = y;
			NotInMazeCells.Add(Cell);
		}
	}

	ShuffleArray(NotInMazeCells);

	// 1. 초기 셀 하나를 미로에 편입
	FCellData* InitCell = NotInMazeCells.Pop();
	InitCell->bInMaze = true;

	while (NotInMazeCells.Num() > 0)
	{
		FCellData* StartCell = NotInMazeCells.Pop();
		if (StartCell->bInMaze) continue;

		// 2. Loop-Erased Random Walk
		FCellData* CurrentCell = StartCell;
		do
		{
			FCellData* NeighborCell = GetRandomNeighborCell(*CurrentCell);
			// 재방문 시 NextCell이 덮어씌워지며 루프가 자동 제거됨
			CurrentCell->NextCell = NeighborCell;
			CurrentCell = NeighborCell;
		} while (!CurrentCell->bInMaze);

		// 3. 확정된 경로를 미로에 연결
		FCellData* Path = StartCell;
		while (Path != CurrentCell)
		{
			Path->bInMaze = true;
			ConnectCells(Path, Path->NextCell);
			Path = Path->NextCell;
		}
	}
}
```

### 에디터에서 바로 테스트하기: `CallInEditor`

`UFUNCTION(CallInEditor, Category = "Maze")`를 붙이면 에디터 디테일 패널에 버튼이 생겨 플레이(PIE)를 누르지 않고도 미로 생성/초기화를 즉시 테스트할 수 있다.

```cpp
UFUNCTION(CallInEditor, Category = "Maze")
void GenerateMaze();

UFUNCTION(CallInEditor, Category = "Maze")
void ClearMaze();
```

![CallInEditor 버튼](/assets/img/unreal/maze_callineditor.webp)

<br>

# 3. 런타임 NavMesh 일괄 갱신

절차적 미로에서 AI가 길을 찾으려면 프로젝트 세팅의 Navigation Mesh `Runtime Generation`을 **`Dynamic`**으로 설정해야 한다.

* `Static`: 런타임 수정 불가
* `Dynamic`: 런타임 수정 가능
* `Dynamic Modifiers Only`: 가중치(Modifier) 변경만 런타임 반영

![NavMesh Runtime Generation](/assets/img/unreal/maze_navmesh_dynamic.webp)

하지만 미로 셀을 하나씩 생성할 때마다 NavMesh가 매번 재계산되면 심각한 낭비가 발생한다. 생성 직전에 자동 업데이트를 끄고, 미로 배치가 전부 끝난 뒤 한 번에 `Build()`를 호출하는 것이 정석이다.

```cpp
void AMazeActor::OnPreMazeGenerate()
{
	if (UNavigationSystemV1* NavSystem = FNavigationSystem::GetCurrent<UNavigationSystemV1>(GetWorld()))
	{
		UNavigationSystemV1::SetNavigationAutoUpdateEnabled(false, NavSystem);
	}
}

void AMazeActor::OnPostMazeGenerate()
{
	if (UNavigationSystemV1* NavSystem = FNavigationSystem::GetCurrent<UNavigationSystemV1>(GetWorld()))
	{
		NavSystem->Build();
		UNavigationSystemV1::SetNavigationAutoUpdateEnabled(true, NavSystem);
	}
}
```

<br>

# 4. 렌더링 최적화: ISM vs HISM

미로의 모든 칸을 개별 `AActor` / `StaticMeshComponent`로 스폰하면 액터 수와 드로우 콜이 미로 면적에 비례해 폭증한다. 반복되는 정적 메시를 묶어 그리기 위해 언리얼은 **ISM**과 **HISM**을 제공한다.

| 구분 | ISM (`UInstancedStaticMeshComponent`) | HISM (`UHierarchicalInstancedStaticMeshComponent`) |
|---|---|---|
| **구조** | 모든 인스턴스를 하나의 그룹으로 묶어 단일 Draw Call 처리 | 인스턴스를 **공간 기준 클러스터 트리(계층 구조)**로 분할 관리 |
| **Culling** | 인스턴스 중 **단 하나라도 보이면 전체 인스턴스를 렌더링** | 카메라 밖에 있는 클러스터는 **개별 Culling** 가능 |
| **LOD** | 전체 그룹이 동일한 LOD 사용 | 거리별로 **인스턴스/클러스터 단위 LOD** 적용 |
| **추천 대상** | 좁은 구역에 모여 있는 동일 메시 (체스 말, 소규모 구조물) | 넓은 공간에 퍼진 반복 메시 (숲, 바위, 대형 미로) |

![HISM 클러스터 계층 구조](/assets/img/unreal/hism_cluster.webp)

## HISM으로 미로 배치하기

바닥(`FloorHISM`), 벽(`WallHISM`), 문(`GateHISM`)을 각각 HISM 컴포넌트로 두고 `AddInstance()`로 트랜스폼만 추가한다.

```cpp
// MazeActor.h
UPROPERTY(VisibleAnywhere, BlueprintReadOnly, Category = "Maze|Components")
TObjectPtr<UHierarchicalInstancedStaticMeshComponent> FloorHISM = nullptr;

UPROPERTY(VisibleAnywhere, BlueprintReadOnly, Category = "Maze|Components")
TObjectPtr<UHierarchicalInstancedStaticMeshComponent> WallHISM = nullptr;

UPROPERTY(VisibleAnywhere, BlueprintReadOnly, Category = "Maze|Components")
TObjectPtr<UHierarchicalInstancedStaticMeshComponent> GateHISM = nullptr;
```

```cpp
// MazeActor.cpp
void AMazeActor::MakeCellHISM(const FCellData* InCell, const FVector& InLocation)
{
	if (!InCell) return;

	// 바닥 추가
	FloorHISM->AddInstance(FTransform(FRotator::ZeroRotator, InLocation));

	// 북쪽 벽/문
	FVector Location = InLocation + FVector::ForwardVector * CellHalfSize;
	FRotator Rot = FRotator::ZeroRotator;
	WallHISM->AddInstance(FTransform(Rot, Location));
	if (InCell->IsWall(EDirType::North))
	{
		GateHISM->AddInstance(FTransform(Rot, Location));
	}

	// 서쪽 벽/문
	Location = InLocation + FVector::LeftVector * CellHalfSize;
	Rot = FRotator(0.0f, -90.0f, 0.0f);
	WallHISM->AddInstance(FTransform(Rot, Location));
	if (InCell->IsWall(EDirType::West))
	{
		GateHISM->AddInstance(FTransform(Rot, Location));
	}

	// 동쪽·남쪽 외곽 마감
	if (InCell->PosX == Width - 1)
	{
		Location = InLocation + FVector::RightVector * CellHalfSize;
		Rot = FRotator(0.0f, 90.0f, 0.0f);
		WallHISM->AddInstance(FTransform(Rot, Location));
		GateHISM->AddInstance(FTransform(Rot, Location));
	}
	if (InCell->PosY == Height - 1)
	{
		Location = InLocation + FVector::BackwardVector * CellHalfSize;
		Rot = FRotator(0.0f, 180.0f, 0.0f);
		WallHISM->AddInstance(FTransform(Rot, Location));
		GateHISM->AddInstance(FTransform(Rot, Location));
	}
}
```

## 적용 전후 비교

개별 액터 스폰 방식과 HISM 적용 후의 렌더링 통계를 비교해 보면 차이가 극명하다.

![HISM 적용 전](/assets/img/unreal/hism_before.webp)
![HISM 적용 후](/assets/img/unreal/hism_after.webp)

<br>

# 정리

* **Wilson's Algorithm**은 `NextCell` 덮어쓰기를 이용한 Loop-Erased Random Walk로 수학적 편향 없는 미로를 생성한다.
* `ENUM_CLASS_FLAGS()`와 `FRandomStream`을 활용하면 비트플래그와 시드 재현 미로 데이터를 깔끔하게 구현할 수 있다.
* 런타임 미로 생성 시에는 NavMesh 자동 업데이트를 잠시 껐다가 생성 완료 후 `Build()`로 한 번에 갱신하고, 넓은 공간의 반복 메시는 **HISM**을 사용해 드로우 콜과 컬링 효율을 동시에 챙길 수 있다.
