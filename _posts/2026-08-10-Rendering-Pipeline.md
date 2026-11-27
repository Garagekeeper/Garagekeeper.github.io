---
title: "Rendering Pipeline 정리: 3D 좌표가 화면 픽셀이 되기까지 (Forward vs Deferred)"
date: 2026-08-10 19:41:33 +0900
last_modified_at: 2026-11-27 09:55:00 +0900
description: "Application부터 Geometry, Rasterization, Vulkan 기준 파이프라인 단계, 그리고 Forward Rendering과 Deferred Rendering의 차이까지 정리"
categories: [Computer Science, Graphics] #[upper, lower]
tags: [graphics, rendering, pipeline, deferred_rendering, unreal] #must be lower
math: true
mermaid: true
---

<br>

> 이 글은 **2026-08-10**에 개인 Obsidian 학습 노트로 작성한 내용을 **2026-11-27**에 블로그 양식으로 다듬어 옮긴 글입니다.  
> 원본 작성 커밋: [랜더링 파이프라인 (2026-08-10) (`4561639`)](https://github.com/Garagekeeper/UnrealWikiObsidian/commit/45616391fea7de98cb9b75bc6e2b776ffd4fe71a)
{: .prompt-info }

# 개요

**Rendering Pipeline(Graphics Pipeline)**은 3차원 공간의 오브젝트 데이터를 2차원 모니터 화면의 픽셀로 변환해 그려주는 일련의 과정이다.
개념적으로는 크게 **Application → Geometry → Rasterization** 단계로 나눌 수 있고, 실제 GPU/그래픽스 API(Vulkan, DirectX 등)에서는 이를 더 세분화된 파이프라인 스테이지로 처리한다.

<br>

# 1. 개념적 렌더링 파이프라인

## Application

CPU에서 실행되는 단계다. 충돌 처리, 물리, 애니메이션, 게임 로직 등을 수행해 이번 프레임에 화면에 그릴 오브젝트 목록을 결정하고 GPU로 넘긴다.

* 이 단계에서 [Frustum Culling]({% post_url 2026-02-18-Frustum-Culling %}) 등을 수행해 불필요한 **Draw Call 자체를 줄이는 최적화**가 이루어진다.

<br>

## Geometry

폴리곤의 정점(Vertex) 좌표와 관련된 기하 연산을 처리하는 단계다. 월드 좌표계의 오브젝트를 최종적으로 화면에 그릴 2D 좌표로 변환한다.

### 1) Model & Camera Transformations

* 3D 씬의 오브젝트들은 각자의 로컬 좌표에서 월드 좌표계로 배치된다.
* 이를 카메라가 바라보는 기준의 **카메라 좌표계(View Space)**로 변환한다. 가상의 카메라를 원점(모니터 중앙)에 고정하고, 반대로 씬 전체를 이동·회전시킨다고 생각하면 이해하기 쉽다.

![World to Camera Space](/assets/img/unreal/render_camera_space.webp)

### 2) Projection (투영)

카메라의 가시 영역(View Frustum)을 정규화된 정육면체(NDC)로 변환하는 과정이다. 크게 두 가지 방식이 있다.

* **원근 투영 (Perspective Projection)**: 멀리 있는 물체는 작게, 가까이 있는 물체는 크게 그려 원근감을 만든다.
* **직교 투영 (Orthographic Projection)**: 거리에 관계없이 크기를 동일하게 유지한다.

원근 투영에서는 카메라의 시야 영역인 절두체(Frustum)를 정육면체로 펴는 과정에서 삼각형의 닮음비를 이용해 비율이 변한다. 카메라와 가까운 평면은 확대되고 먼 평면은 축소되면서 자연스럽게 원근감이 생긴다.

![Perspective Projection 1](/assets/img/unreal/render_projection_1.webp)
![Perspective Projection 2](/assets/img/unreal/render_projection_2.webp)

### 3) Lighting

광원 정보를 바탕으로 표면의 밝기와 색상을 계산한다.

* **Gouraud Shading**: 각 정점마다 빛을 계산하고, 정점 사이의 픽셀 색상은 보간으로 채운다.
* **Phong Shading**: 정점의 법선 벡터를 보간한 뒤 픽셀(프래그먼트) 단위로 빛을 계산해 더 정밀한 하이라이트를 표현한다.

### 4) Clipping

정육면체로 변환된 View 영역 바깥에 있는 정점과 폴리곤은 화면에 보이지 않으므로 잘라낸다.

![Clipping](/assets/img/unreal/render_clipping.webp)

### 5) Viewport Transformations

클리핑이 끝난 정규화 좌표를 실제 디스플레이(Viewport) 해상도에 맞는 화면 좌표로 변환한다. 이 단계가 끝나면 어떤 삼각형이 화면의 어느 위치에 그려질지 확정된다.

> 현대 GPU 파이프라인에서는 이러한 기하 변환의 대부분이 프로그래밍 가능한 **Vertex Shader** 단계에서 처리된다.

<br>

## Rasterization (래스터화)

변환된 삼각형 좌표를 바탕으로 **실제 화면의 어떤 픽셀(프래그먼트)을 칠해야 하는지 결정**하는 단계다.

![Rasterization 1](/assets/img/unreal/render_raster_1.webp)
![Rasterization 2](/assets/img/unreal/render_raster_2.webp)

연속적인 기하 도형(삼각형)을 이산적인 픽셀 격자로 변환하며, 선분을 그리거나 영역을 채울 때 [DDA]({% post_url 2026-05-21-DDA-Digital-Differential-Analyzer %}) 같은 알고리즘이 활용된다.

<br>

# 2. 그래픽스 API 기준 파이프라인 단계

실제 그래픽스 API(Vulkan 기준)에서는 렌더링 파이프라인이 아래처럼 세분화되어 동작한다. DirectX나 OpenGL도 큰 틀은 동일하다.

![Vulkan Graphics Pipeline](/assets/img/unreal/render_vulkan_pipeline.webp)

## 1) Input Assembler

Application 단계에서 전달된 정점 데이터를 읽어 Vertex Shader에서 사용할 형식으로 조립한다. `D3D_PRIMITIVE_TOPOLOGY` 같은 설정으로 점·선·삼각형 등 기본 도형(Primitive)을 지정한다.

여기서 **Index Buffer**가 중요하게 쓰인다. 사각형을 삼각형 2개로 그릴 때 정점을 그대로 나열하면 6개가 필요하지만, 공유하는 정점에 인덱스를 부여하면 **4개의 정점 데이터와 인덱스 목록**만으로 표현할 수 있어 메모리와 중복 연산을 크게 줄인다.

![Index Buffer](/assets/img/unreal/render_index_buffer.webp)

## 2) Vertex Shader

조립된 각 정점에 대해 좌표 변환(Model → View → Projection → Clip Space)을 수행한다. 이후 하드웨어가 원근 나눗셈(Perspective Divide)을 통해 Clip Space를 NDC(Normalized Device Coordinates)로 변환한다.

## 3) Tessellation (선택)

도형을 더 잘게 쪼개 정점을 촘촘하게 만드는 단계다. 주로 LOD(Level of Detail)와 결합해 카메라와 가까운 표면은 세밀하게 분할하고, 먼 표면은 단순하게 유지해 최적화한다.

![Tessellation 1](/assets/img/unreal/render_tessellation_1.webp)
![Tessellation 2](/assets/img/unreal/render_tessellation_2.webp)

## 4) Geometry Shader (선택)

기본 도형 단위로 정점을 추가하거나 삭제할 수 있는 셰이더다. Tessellation보다 유연하지만, 대부분의 현대 GPU 아키텍처에서는 병렬 처리 효율이 떨어져 실무에서는 잘 사용하지 않는다.

## 5) Rasterization

도형을 픽셀 후보인 **Fragment**로 이산화하는 단계다. 화면 밖의 영역은 잘라내고(Clipping), **Depth Buffer(Z-Buffer)**를 이용해 다른 물체 뒤에 가려진 프래그먼트를 걸러낸다.

## 6) Fragment Shader (Pixel Shader)

래스터화 단계에서 살아남은 각 프래그먼트의 최종 색상을 계산한다. 텍스처 샘플링, 노멀 맵 적용, 라이팅 연산 등이 주로 여기서 수행된다.

## 7) Color Blending

최종 계산된 색상을 기존 프레임버퍼의 색상과 합치는 단계다. Alpha Blending(반투명 처리)이나 MSAA Resolve 같은 연산이 이루어진다.

<br>

# 3. Forward Rendering vs Deferred Rendering

## Forward Rendering

전통적인 방식으로, 오브젝트를 그릴 때마다 씬의 광원들을 순회하며 바로 라이팅을 계산한다.
구조가 단순하고 반투명 처리가 자연스럽지만, **오브젝트 수 × 광원 수**만큼 계산량과 드로우 콜 부담이 급격히 늘어난다는 단점이 있다.

## Deferred Rendering

라이팅 계산을 뒤로 미루는(Deferred) 방식이며, **언리얼 엔진의 기본 렌더링 방식**이다.

![Deferred Rendering 1](/assets/img/unreal/render_deferred_1.webp)
![Deferred Rendering 2](/assets/img/unreal/render_deferred_2.webp)

1. **Geometry Pass**: 먼저 모든 불투명 오브젝트를 그리면서 최종 색상 대신 라이팅 계산에 필요한 표면 정보(**Normal, Albedo, Depth, Roughness 등**)를 **G-Buffer**에 기록한다.
2. **Lighting Pass**: 화면에 최종적으로 보이는 픽셀들에 대해서만 G-Buffer 정보를 읽어 한 번에 라이팅을 계산한다.

### 장단점 비교

| 구분 | Forward Rendering | Deferred Rendering |
|---|---|---|
| 다중 광원 처리 | 광원이 늘어날수록 비용 급증 | 화면 픽셀 수에 비례하므로 **다수 광원에 유리** |
| 메모리 대역폭 | 상대적으로 낮음 | 여러 G-Buffer를 읽고 써야 하므로 **대역폭 요구량 높음** |
| 반투명 처리 | 자연스럽게 처리 가능 | 픽셀당 하나의 표면 정보만 기록하므로 **반투명 처리 곤란** |

실제 엔진에서는 이 한계를 보완하기 위해 **불투명(Opaque) 객체는 Deferred Rendering으로 먼저 그린 뒤, 반투명(Translucent) 객체는 별도의 Forward Pass로 덧그리는 하이브리드 방식**을 사용한다.

<br>

# 정리

* 렌더링 파이프라인은 CPU의 오브젝트 선별(Application) → 정점 좌표 변환(Geometry / Vertex Shader) → 픽셀화(Rasterization) → 색상 계산 및 합성(Fragment Shader / Color Blending) 순서로 흐른다.
* 실시간 게임에서 수많은 동적 광원을 처리하기 위해 언리얼 엔진은 기본적으로 G-Buffer를 활용하는 **Deferred Rendering**을 채택하고 있으며, 반투명 오브젝트는 Forward Pass로 보완한다.
