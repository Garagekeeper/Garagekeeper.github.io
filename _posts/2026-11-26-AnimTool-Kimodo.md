---
title: "AnimTool : Kimodo로 UE5 애니메이션 만들기"
date: 2026-11-26 12:00:00 +0900
description: "NVIDIA Kimodo를 UE 5.8 에디터 패널에 붙인 과정, 16GB 텍스트 인코더를 줄인 기록, 현재 상태와 다음 방향"
categories: [Unreal Engine, Plugin] #[upper, lower]
tags: [cpp, unreal, python, editor_plugin, ai, kimodo, llm, memory, animation] #must be lower
math: true
mermaid: true
---

<br>

## 개요

### UE_Kimodo_AnimPlugin

![Panel](/assets/img/kimodo/Kimodo_Panel.png)

텍스트 한 줄로 동작을 만들어 내 캐릭터의 `AnimSequence`로 저장하는 UE 5.8 에디터 플러그인이다.

* 저장소 : [Garagekeeper/UE_Kimodo_AnimPlugin](https://github.com/Garagekeeper/UE_Kimodo_AnimPlugin)
* 기간 : 2026-11-23 ~ 11-26, 커밋 29개, 릴리스 4번(1.0.0 / 1.1.0 / 1.1.1 / 1.2.0)


<br>

### 만들게 된 계기

게임을 만들다 보면 걷기, 뛰기 같은 기본 동작 말고도 자잘한 애니메이션이 계속 필요해진다. 물건 줍기, 손 흔들기, 깜짝 놀라기, 지쳐서 숨 고르기 같은 것들이다.

하나하나는 몇 초짜리인데, 찾는 데 드는 시간은 그렇지 않았다. 에셋 스토어나 무료 모션 사이트를 뒤져서 비슷한 걸 찾는다. 그 다음에는 받아서 프로젝트에 넣고, 내 캐릭터에 맞게 리타게팅한다. 막상 재생해 보면 원하던 느낌이 아니라서 다시 찾는다

이걸 동작 하나마다 반복하는 게 귀찮았다. 그래서 "손을 흔든다" 한 줄을 쓰면 쓸만한 애니메이션이 나오는 도구가 있으면 좋겠다는 생각으로 시작하게 되었다.

<br>



## 1. Kimodo란

[Kimodo](https://github.com/nv-tlabs/kimodo)는 NVIDIA가 공개한 텍스트 → 모션 확산(diffusion) 모델이다.

* `A person walks forward four steps.` 같은 문장을 넣으면 사람 골격의 동작을 만든다
* 출력은 SOMA라는 휴머노이드 골격 기준의 모션 (BVH, npz)
* 학습 데이터는 [BONES-SEED](https://huggingface.co/datasets/bones-studio/seed)
  * 이동(걷기, 뛰기, 점프), 제스처, 일상 동작, 물건 다루기, 게임식 전투, 춤
  * tired, angry, drunk, old 같은 상태·스타일

아까 내가 말한 목적에 맞는 모델이었다. 텍스트를 입력하면 애니메이션을 만들어준다!

<br>

### 구조

```mermaid
flowchart LR
  P["프롬프트"] --> E["텍스트 인코더<br/>LLM2Vec-Llama-3-8B<br/>→ 4096차원 벡터"]
  E --> M["모션 확산 모델<br/>(디노이징 N 스텝)"]
  M --> O["SOMA 골격 모션"]
  C["(선택) 제약<br/>손·발·골반 위치"] --> M
```

* 텍스트 인코더 : Llama 3 8B에 LoRA 어댑터 두 개를 붙인 LLM2Vec. 문장 하나를 4096차원 벡터 하나로 만든다
  * bf16 가중치만 약 16GB. 공식 문서에 따르면 전부 GPU로 돌릴 때 VRAM 약 17GB가 필요하다
* 모션 모델 : 이 벡터를 조건으로 확산 샘플링해서 동작을 만든다
  * 같은 문장이어도 시드가 다르면 다른 동작이 나온다
  * 손·발·골반(end-effector) 위치나 경로를 제약으로 줄 수 있다

<br>

### 한계 (공식 문서 기준)

* 한 프롬프트로 만드는 동작은 최대 10초
* 한 문장에 동작을 많이 넣을수록 의도가 흐려진다
* 학습 데이터에 없는 동작(특정 스포츠 기술 등)은 품질이 크게 떨어진다
* 원본 출력에 발 미끄러짐(foot skating)이 남을 수 있다

<br>
<br>

## 2. 플러그인에서 Kimodo를 쓰는 방식

### 흐름

```mermaid
flowchart LR
  A["C++ Slate 패널<br/>UI, 3D 미리보기"] -- "dispatch(JSON, Base64)" --> B["UE Python<br/>panel.py"]
  B -- "상태(반환값)" --> A
  B -- "stdin JSON" --> W["상주 워커<br/>kimodo_worker.py<br/>(별도 venv)"]
  W -- "BVH / npz" --> B
  B -- "glTF 가져오기<br/>+ IK 리타게팅" --> D["AnimSequence"]
```

1. 패널에 프롬프트, 길이, 시드를 넣고 Generate 버튼을 누른다
2. 별도 venv의 상주 워커가 Kimodo로 SOMA 모션을 만들어 BVH로 저장한다.
3. BVH → glb 변환 → Interchange로 언리얼 엔진으로 가져온다.
4. `retarget.py`가 IK Rig / Retargeter를 자동으로 만들어 대상 메시(예: `SKM_Manny_Simple`)에 리타게팅한다.
5. 패널 미리보기에서 재생하고, 마음에 들면 Save버튼을 통해서 정리한다.

찾고, 받고, 리타게팅하던 과정이 패널 안에서 한 번에 끝날 수 있도록 구성했다.

<br>

### 패널에서 조절할 수 있는 Kimodo관련 변수와 기능

| Kimodo 기능 | 패널 |
|---|---|
| 프롬프트 + 길이 | Prompt, Duration |
| 시드 | Seed 입력, `Use selected` / `Clear` |
| 여러 시드 비교 | Generate ×N (×1 / ×3 / ×5 / ×10) → Takes 목록에서 비교 |
| 확산 스텝 수 | `Advanced > Steps` (1~1000, 기본 100) |
| end-effector 제약 | Body keys : 손·발·골반을 특정 시각에 원하는 위치로 |

보통은 ×N으로 여러 개 뽑아서 하나를 고르고, 그 시드를 고정한 뒤 Revise나 Body keys로 다듬는다.

<br>

## 3. 문제들

### 3-1. 패널 UI 다듬기
초기 패널에서 불편한 점, 필요한 것들을 계속 수정하고, 추가하면서 다듬어갔다. 실제 사용자의 입장에서 생각해보니 불편한 부분들이 꽤나 존재했다.

아래의 표는 직접 쓰면서 나온 주요 요구사항들이다.

| 요청 | 반영 |
|---|---|
| 같은 결과를 다시 내고 싶다 | Seed 입력 + `Use selected` / `Clear` |
| 버튼에 한글과 영어가 섞여 있다 | 전부 영어로 통일 |
| 프롬프트를 복사하고 싶다 | 읽기 전용 텍스트 상자로 바꿔 드래그 선택, Ctrl+C |
| 재생하면 카메라가 따라가서 정신없다 / 재생 중 회전이 안 된다 | Follow 토글(기본 꺼짐) |
| 메시, IK Rig, Retargeter가 뭔지 안 보인다 | 썸네일 표시 |
| 세 칸이 한 줄씩 차지한다 | 한 줄로 배치 |
| 프롬프트 표시를 탭처럼 | 접을 수 있는 Input prompt 영역 (`SExpandableArea`) |
| 저장 폴더를 고르고 싶다 | Save folder + Content Browser 폴더 선택 (`CreatePathPicker`) |
| 인코더 설정을 패널에서 | Text encoder 드롭다운 |
| Body keys를 쉽게 변경하고 싶다. | preview 화면에서 Gizmo를 통해 조절 |
|타깃과 저장 폴더를 매번 다시 고른다 |	마지막 선택을 기억하고, 저장 이름도 자동으로 제안 |
|프롬프트 입력이 위에 있어서 Generate 버튼과 멀다	|Prompt·Duration·Advanced를 Generate 바로 위의 하단 바로 이동|
|마우스 없이 바로 돌리고 싶다	|Ctrl+Enter 생성, Enter Revise|
|생성이 끝났는지 모른다	|끝나면 에디터 알림|
|같은 프롬프트로 여러 개 뽑아 고르고 싶다	|Generate ×1 / ×3 / ×5 / ×10|
|테이크를 고를 때마다 다시 임포트·리타게팅해서 느리다 |	테이크 미리보기를 에셋으로 캐시|
|에디터를 다시 열면 테이크가 사라진다	| Restore last session|
|마음에 드는 테이크가 20개 제한에 밀려 지워진다 |	별표 테이크는 제한에서 제외 |
|루트 모션이 어디로 움직이는지 안 보인다	| 미리보기 바닥에 루트 경로 표시 | 
|Body keys를 숫자로 입력하기 번거롭다	 | 엔진 이동 기즈모로 조절, 키 타임라인에서 시각 변경, K로 재생 위치에 키 추가|

AI에 익숙치 않기도하고, Plugin을 처음 만들다보니 자잘한 수정으로 토큰을 너무 많이 낭비했다. 프로젝트에 들어가서 무작정 해줘! 하는것 보다는 이 프로젝트를 위해서는 어떤 것들이 필요하고 어떤 관례들이 있는지를 먼저 조사 및 기록한 후에 이 과정을 진행했으면 훨씬 더 적은 토큰과 시간으로 해결했을 거 같은 아쉬움이 있다. 현재는 

<br>

### 3-2 너무 많은 메모리 사용
앞서 말했듯 메모리를 너무 많이 사용하는 문제점이 있었다. 로컬로 모델을 돌리려면 어쩔 수 없는 현상이기도 하다. Nvidia에서 제공하는 Kimodo에서도 애초에 메모리 많이 사용한다고 안내한다.

> Kimodo requires ~17GB of VRAM to generate locally entirely on GPU, due primarily to the size of the text embedding model. If you have a smaller card, set TEXT_ENCODER_DEVICE=cpu when running Kimodo commands to force text encoding to the CPU. This is slightly slower but reduces VRAM usage to <3 GB.

해당 모델을 전부 GPU에서 동작시킬 경우 최대 17GB의 VRAM이 필요하고, CPU에게 텍스트 인코딩을 시키면 VRAM이 3GB 이하로 줄어든다고 한다. 근데 이건 VRAM 시점이지, 결국 VRAM에 올라가던 내용이 RAM에올라가는 것이라 메모리를 16GB정도를 사용한다. 애니메이션 에셋을 찾고 적용하는게 귀찮아서 시작한 프로젝트인데, 메모리를 이렇게 먹으면 가정용 컴퓨터에서는 에디터랑 같이 켜는것도 힘들듯했다. 그래서 일단 구조를 살펴 봤다.


#### 16GB 텍스트 인코더
16GB 가량의 메모리는 텍스트 인코더로 사용하는 모델이 사용했다. [LLM2Vec-Llama-3-8B](https://huggingface.co/meta-llama/Meta-Llama-3-8B-Instruct)가 텍스트 인코더로 사용되었고 이를 기반으로 여러 생각들을 해봤다.

1. 텍스트 인코더를 더 가벼운 모델로 변경한다
    - 불가능했다. Kimodo는 Meta-Llama-3-8B-Instruct이 출력하는 4096차원 벡터에 맞춰서 학습되어 있어. 다른 모델을 사용할 수 없었다.
2. 클라우드 서비스를 활용한다
    - 가능하지만, 당연히 돈이 문제다. 실제로 Kimodo를 사용하여 애니메이션을 생성하는 서비스가 있는 것으로 안다. 하지만 나는 무료를 원했다.
3. 텍스트 인코딩을 나눈다.
    - 사실 AI가 어느정도 힌트를 줬다.
    - 해당 모델은 텍스트를 32개의 층을 거쳐서 4096차원의 벡터로 변환한다. 32개층의 가중치를 모두 메모리에 올리면 16GB를 차지한다.
    - 그렇다면 각 층을 따로따로 계산하면 메모리를 줄일 수 있지 않을까? 라는 아이디어가 이미 존재했다. 


#### Layer offloading
VRAM에 다 들어가지 않는 레이어들을 RAM에 올려두고 실제 계산할 때 VRAM에서 하는 방식이다. 그런데 내 경우에는 그리 좋은 옵션은 아니다...! (언리얼 에디터만 켜도 빌빌 거리는 나의 그래픽카드..)
물론 VRAM이 짱짱한 그래픽카드가 있으면 거기서 계산하는게 제일 빠르다! 그렇지 않은 경우 이 방안이 최선책이 될 수 있다.

#### 최종 해결책
사실 이 방식을 뭐라고 할지 잘 모르겠다. LLM에 대해서 잘 알지도 못하고, AI마다 물어봐도 여러 상반된 답들을 내놓았다. 여튼 나는 1개의 층을 메모리에 올리고 계산이 끝나면 바로 버리는 방식의 옵션을 추가 하는 것으로 해결했다. 물론 full gpu 등의 옵션도 제공한다. 하지만 나는 저사양 PC 사용자고 일단 돌아가기를 원한다....! 그래서 입력된 프롬프트를 메모리에 올라온 레이어에 통과시키고, 다음 레이어를 올린다. 이렇게 진행하다 마지막 레이어를 통과하면 이를 Kimodo에 전달한다. (Kimodo는 VRAM에서 동작) 이러면 가장 큰 문제 2개가 해결된다. VRAM, RAM 둘다 사용량이 줄어든다.

Llama는 32개의 디코더 층을 차례로 통과한다.
짧은 문장 하나를 인코딩하는 계산량은 아주 작으니, 한 층씩 디스크에서 읽어 계산하고 바로 버리면 메모리는 한 층(약 0.4GB) 수준으로 줄어든다.

```mermaid
flowchart LR
  T["토큰"] --> E["임베딩<br/>(필요한 행만 읽음)"]
  E --> L0["Layer 0<br/>읽기 → 계산 → 해제"]
  L0 --> L1["Layer 1<br/>읽기 → 계산 → 해제"]
  L1 --> D["..."]
  D --> L31["Layer 31<br/>읽기 → 계산 → 해제"]
  L31 --> P["평균 풀링 → 4096차원"]
```

* `accelerate.init_empty_weights()`로 가중치 없는 모델 껍데기(meta 텐서)를 만든다
  * Kimodo가 쓰는 `LlamaBiModel`(양방향 어텐션)과 `LLM2Vec`의 토크나이징, 풀링 코드는 그대로 재사용한다
* 각 층의 `forward_pre_hook`에서 실행 직전에 safetensors에서 그 층의 텐서만 읽어 채운다
* `forward_hook`에서 실행이 끝나면 가중치를 다시 meta로 돌려 메모리를 반납한다
* 임베딩 테이블(128256 × 4096, 약 1GB)도 통째로 올리지 않고 문장에 나온 토큰 행만 읽는다
* 결과 벡터(16KB)는 프롬프트별로 캐시한다. 시드만 바꿔서 다시 생성하면 인코더를 아예 돌리지 않는다


```python
def _make_loader(self, index):
    def load(layer, args):
        prefix = f"model.layers.{index}."
        for name, _ in list(layer.named_parameters(recurse=True)):
            module_name, _, param = name.rpartition(".")
            module = layer.get_submodule(module_name)
            weight = self._base_tensor(prefix + name)   # 이 층의 텐서만 읽는다
            ...
            self._assign(module, param, weight)
    return load

def _make_unloader(self):
    def unload(layer, args, output):
        for name, param in list(layer.named_parameters(recurse=True)):
            module_name, _, attr = name.rpartition(".")
            module = layer.get_submodule(module_name)
            # 다시 meta 텐서로 → 메모리 반납
            module._parameters[attr] = nn.Parameter(torch.empty(param.shape, dtype=DTYPE, device="meta"), requires_grad=False)
        return output
    return unload
```

Kimodo 코드는 건드리지 않았다. 생성 스크립트를 감싸는 `kimodo_generate.py`가 Kimodo의 텍스트 인코더 선택 함수만 바꿔 끼운다.


하지만 이렇게 되면 부작용이 따르기 마련이다. 가장 큰 부작용은 매우 느리다는 것이다. 일단 IO에서 한 번 막히고 CPU계산에서 또 막혀서 Full GPU와 비교하면 너무 느리다. 그 다음으로는 결과물이 Full GPU와 동일하다는 보장이 없다고 한다..? (이 항목은 좀 공부해야할 필요가 있을 것 같다.)

<br>

#### 측정

같은 프롬프트, 시드, 길이(2초)로 각 방식을 실행하면서 메모리를 기록했다. 캐시는 매번 비우고 시작했다(마지막 열만 캐시 사용).

* 측정 PC : AMD 12스레드, RAM 31GB, RTX 5060 8GB, NVMe SSD
* RAM은 생성 프로세스 전체(Kimodo 모션 모델, PyTorch 포함)의 최대값
* VRAM은 실행 전 대기 상태 대비 GPU 전체 사용량 증가분의 최대값 (Windows에서는 프로세스별 VRAM이 정확히 안 잡힌다)

| | 전부 GPU (공식 기본, 8GB 카드라 VRAM 부족) | 개선 전 : Full model on CPU | Low memory (fast) | fast, 캐시 사용 |
|---|---|---|---|---|
| 최대 RAM | 14.50GB | 15.46GB | **2.62GB** |  2.75GB |
| VRAM 증가 | 6.58GB | 1.44GB | 1.30GB |  1.26GB |
| 인코더 준비(로딩) | 42.7초 | 25.7초 |  1.2초 | - |
| 프롬프트 인코딩 | 2.5초 | 5.8초 | 23.1초 | 0초 |
| 생성 1회 | 256.8초 | 52.1초 | 42.4초 | 17.8초 |
| 결과 (CPU 방식 대비) | 관절 평균 0.33cm 차이 | 기준 | 관절 평균 0.46cm 차이 |  fast와 동일 |

* 전부 GPU 결과도 CPU 결과와 평균 0.33cm 다르다. fast의 0.46cm가 장치만 바꿔도 생기는 차이와 같은 크기라는 근거다
* Low memory의 VRAM 1.3GB는 Kimodo 모션 모델과 CUDA 컨텍스트 몫이다. 텍스트 인코더는 GPU를 쓰지 않는다
* 전부 GPU가 가장 느린 건 GPU가 느려서가 아니라 VRAM이 모자라서다. 16GB짜리 인코더를 8GB 카드에 올리니 VRAM이 꽉 찼고(대기 1.0GB + 증가 6.6GB), 넘친 부분은 드라이버가 시스템 RAM(공유 GPU 메모리)으로 받아 줬다. 인코더는 생성이 끝날 때까지 GPU에 남아 있어서, 모션 모델의 디노이징 100스텝이 다른 방식에서는 약 3초인데 여기서는 176초(스텝당 1.76초)가 걸렸다. 프롬프트 인코딩 자체는 2.5초로 가장 빠르다. VRAM이 16GB 이상인 카드라면 이 열이 가장 빠를 것이다(이 PC로는 잴 수 없었다)


![Memory](/assets/img/kimodo/Kimodo_Memory_Timeline.svg)
![VRAM](/assets/img/kimodo/Kimodo_VRAM_Timeline.svg)
![TaskManager](/assets/img/kimodo/Kimodo_TaskManager_Before.png)
![TaskManager](/assets/img/kimodo/Kimodo_TaskManager_After.png)


#### 선택지

패널의 `Advanced > Text encoder` 드롭다운에서 고른다. 각 컴퓨터 사양에 따라서 맞는 옵션을 고르면 된다. VRAM이 충분한 컴퓨터라면 Full GPU가 제일 빠르다

| 옵션 | 특징 |
|---|---|
| Low memory (fast), 기본값 | RAM 적게, 원래와 미세한 차이 |
| Full model on CPU | 원래 방식(공식 권장 방식), RAM 약 15GB |
| Full model on GPU / Auto | VRAM 16GB 이상 필요 |

![EncoderMenu](/assets/img/kimodo/Kimodo_EncoderMenu.png)

<br>


### 3-3. 배포

* Blueprint 프로젝트 : 소스 zip은 Visual Studio가 있어야 빌드된다. 1.1.0부터 빌드된 DLL이 든 `-Win64-UE5.8` zip을 따로 올리는데, BuildId가 맞는 UE 5.8에서만 열린다

<br>
<br>

## 4. 현재 상태

### 릴리스된 버전 : 1.2.0 (2026-11-26)

| 영역 | 내용 |
|---|---|
| 생성 | 프롬프트 → Kimodo → 리타게팅된 `AnimSequence`. 선택적으로 CLI 에이전트가 프롬프트 해석 |
| 메모리 | Low memory 인코더 기본(RAM 약 2.6GB), 임베딩 캐시, 상주 워커 |
| 패널 | 왼쪽 미리보기 / 오른쪽 Target · Takes · Save / 아래 Prompt와 Generate ×N |
| 테이크 | 최대 20개(별표 제외), `Saved/Kimodo/TakeAssets`에 에셋으로 캐시, 에디터를 다시 열어도 `Restore last session`으로 복원 |
| 루트 모션 | 켜기/끄기, 미리보기에서 이동과 경로 표시 |
| 키 | Steps, Body keys(손·발·골반 위치 지정), 시퀀서식 키 타임라인과 엔진 이동 기즈모 |
| 설치 | `Install Kimodo` 버튼 하나(venv, PyTorch, 휠, 모델 다운로드). 설치 후 생성은 오프라인 |
| 배포 | 소스 zip + 빌드된 Win64 UE5.8 zip |
| 테스트 | `Tests/` unit(약 1초), 워커 integration, 헤드리스 에디터 테스트 |

![Takes](/assets/img/kimodo/Kimodo_Takes.png)

<br>

### 아직 안 되는 것

* 휴머노이드만 된다. 손가락은 대략적인 수준
* 한 번에 한 작업만 실행
* Duration은 10초를 넘겨도 받는다(Kimodo 한계는 10초)
* Kimodo 후처리(발 미끄러짐 감소)를 끄고 생성한다
* 여러 프롬프트를 이어 붙이는 타임라인과 경로 제약은 아직 패널에 없다

<br>

## 5. 발전 방향

### 가까운 것

* 키 편집 UI 테스트 보강. 1.2.0의 카메라 버그처럼 Slate UI 문제는 헤드리스 테스트로 잡히지 않는다
* Duration이 10초를 넘으면 경고
* 후처리(발 미끄러짐 감소)를 켜고 끄는 옵션
* 새 PC에서 Install부터 첫 생성까지 처음부터 검증
* 플러그인 아이콘
- **텍스트 인코더 4bit 양자화 버전 적용하고 테스트 해보기** (이 글을 쓰다가 이런게 있는지 처음 알았음)

<br>

### 그다음

* 경로 제약 : Kimodo는 루트 경로도 제약으로 받는다. 바닥에 경로를 그리면 그 길을 따라 걷는 동작을 만들 수 있다
* 여러 프롬프트 이어 붙이기 : "걷다가 멈추고 손을 흔든다"를 한 클립으로. 지금은 테이크를 따로 만들어 시퀀서나 몽타주에서 블렌딩해야 한다
* 10초보다 긴 동작 : 앞 클립의 마지막 포즈를 다음 생성의 제약으로 넘기는 방식
* 배포 범위 : UE 5.8 핫픽스마다 빌드된 zip, 다른 엔진 버전

<br>
<br>

## 정리

* 자잘한 애니메이션을 찾고 리타게팅하는 게 귀찮아서 시작했고, 지금은 패널에서 한 줄 쓰고 몇 초 기다리면 내 캐릭터용 클립이 나온다
* 에디터 안에서 쓰려면 메모리, 로딩 시간, 루트 모션, 리타게팅, 배포를 하나씩 풀어야 했다. 그중 가장 큰 변화는 텍스트 인코더 메모리(15.5GB → 2.6GB)였다
* 첫 버전 코드에는 버그가 거의 없었는데, 써 보니 멈춤, 로그 도배, 진행 표시 같은 문제가 줄줄이 나왔다
* 프롬프트만으로는 세밀하게 조절하기 어려워서 1.2.0에 손·발·골반 키를 넣었다. 다음은 경로로 동작을 지정하는 쪽이다
