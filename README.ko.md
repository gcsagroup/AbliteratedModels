# GCSA Abliterated Models

[문서 홈](README.md) · [English](README.en.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Français](README.fr.md) · [Português](README.pt.md)

<!-- gcsa-index -->
**[버전별 다운로드 · 101](DOWNLOADS.ko.md)**

oMLX에서 전체 저장소 ID로 검색하고 이름 끝의 형식과 정밀도를 확인하세요. Cua-S1은 MLX 3개와 GGUF 4개의 정밀도별 저장소를 제공합니다. 원본 저장소는 출처를 확인할 때 참고하세요. 전체를 받으면 여러 버전이 함께 다운로드됩니다.

## 모델 목록

| 모델 | 소개 | 정밀도 및 형식 |
| --- | --- | --- |
| [Qwen4-35B-A3B](#qwen4) | Qwen4-35B-A3B-FP8 기반 병합 모델 | [Safetensors](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored/blob/main/docs/ko.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Q4_K_M/blob/main/docs/ko.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Q6_K/blob/main/docs/ko.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Q8_0/blob/main/docs/ko.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-4bit/blob/main/docs/ko.md) · [6bit](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-6bit/blob/main/docs/ko.md) · [8bit](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-8bit/blob/main/docs/ko.md) |
| [Hy4 Flash](#hy4) | Tencent Hy4 Flash에 어댑터를 병합한 모델 | [Safetensors](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored/blob/main/docs/ko.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-GGUF-Q4_K_M/blob/main/docs/ko.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-GGUF-Q8_0/blob/main/docs/ko.md)<br>[MLX](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-MLX/blob/main/docs/ko.md)<br>[PEFT LoRA](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-LoRA/blob/main/docs/ko.md) |
| [Inkling 2 Mini](#inkling) | 텍스트와 이미지를 입력받는 희소 전문가 혼합 모델 | [Safetensors](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored/blob/main/docs/ko.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Q4_K_M/blob/main/docs/ko.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Q6_K/blob/main/docs/ko.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Q8_0/blob/main/docs/ko.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-4bit/blob/main/docs/ko.md) · [6bit](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-6bit/blob/main/docs/ko.md) · [fp8-mxfp8](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-fp8-mxfp8/blob/main/docs/ko.md) |
| [LFM3-1.7B](#lfm3-text) | 1.7B 텍스트 생성 모델 | [BF16 / FP8 / Int8 / Int4 / NVFP4](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored/blob/main/docs/ko.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Q4_K_M/blob/main/docs/ko.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Q6_K/blob/main/docs/ko.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Q8_0/blob/main/docs/ko.md) · [F16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-F16/blob/main/docs/ko.md) · [BF16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-BF16/blob/main/docs/ko.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-4bit/blob/main/docs/ko.md) · [6bit](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-6bit/blob/main/docs/ko.md) · [8bit](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-8bit/blob/main/docs/ko.md) · [BF16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-BF16/blob/main/docs/ko.md) |
| [Cua-S1 4B 0.2](#cua-s1) | Qwen3.5-4B에 Cua-S1 멀티모달 어댑터를 병합한 모델 | **MLX** [4bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-4bit/blob/main/docs/ko.md) · [6bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-6bit/blob/main/docs/ko.md) · [8bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-8bit/blob/main/docs/ko.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q4_K_M/blob/main/docs/ko.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q6_K/blob/main/docs/ko.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q8_0/blob/main/docs/ko.md) · [BF16](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-BF16/blob/main/docs/ko.md)<br>[Transformers BF16](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-MLX/tree/main/HF/merged-bf16) |
| [LFM3-VL-2B](#lfm3-vl) | 이미지와 텍스트 입력 지원 | [BF16 / FP8 / Int8 / Int4 / NVFP4](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored/blob/main/docs/ko.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Q4_K_M/blob/main/docs/ko.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Q6_K/blob/main/docs/ko.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Q8_0/blob/main/docs/ko.md) · [F16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-F16/blob/main/docs/ko.md) · [BF16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-BF16/blob/main/docs/ko.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-4bit/blob/main/docs/ko.md) · [6bit](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-6bit/blob/main/docs/ko.md) · [8bit](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-8bit/blob/main/docs/ko.md) · [BF16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-BF16/blob/main/docs/ko.md) |
| Qwen3.8-27B | 27B 시각 언어 모델, MTP는 선택 사항 | [Safetensors](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP/blob/main/docs/ko.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q4_K_M/blob/main/docs/ko.md) · [Q4_K_S](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q4_K_S/blob/main/docs/ko.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q6_K/blob/main/docs/ko.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q8_0/blob/main/docs/ko.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX-4bit/blob/main/docs/ko.md) · [6bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX-6bit/blob/main/docs/ko.md) · [8bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX-8bit/blob/main/docs/ko.md) |
| Qwen3.8-27B CyberSecurity LoRA | 호환되는 Qwen3.8-27B 기반 모델용 PEFT 어댑터 | [PEFT LoRA](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-CyberSecurity-LoRA/blob/main/README.ko.md) |
| Qwen3.8-Flash-Next | FP8 멀티모달 MoE 기반 실험 버전 | **GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q4_K_M/blob/main/docs/ko.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q6_K/blob/main/docs/ko.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q8_0/blob/main/docs/ko.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-4bit/blob/main/docs/ko.md) · [6bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-6bit/blob/main/docs/ko.md) · [8bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-8bit/blob/main/docs/ko.md) |
| [GLM-5.3-Flash Uncensored](#glm-full) | LoRA v2를 병합한 전체 모델 | [FP8 / NVFP4](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored/blob/main/docs/ko.md)<br>**GGUF** [Q4](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q4/blob/main/docs/ko.md) · [Q6](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q6/blob/main/docs/ko.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q8_0/blob/main/docs/ko.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-MLX-4bit/blob/main/docs/ko.md) · [8bit](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-MLX-8bit/blob/main/docs/ko.md) |
| GLM-5.3-Flash LoRA | 랭크 1 어댑터, 호환 기반 모델 필요 | [PEFT](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA/blob/main/docs/ko.md)<br>[GGUF](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-GGUF/blob/main/docs/ko.md)<br>[MLX](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-MLX/blob/main/docs/ko.md) |
| Spark-X2.5-4B | 사용자 정의 아키텍처를 사용하는 4B 텍스트 생성 모델 | [Safetensors](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed/blob/main/docs/ko.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Q4_K_M/blob/main/docs/ko.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Q6_K/blob/main/docs/ko.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Q8_0/blob/main/docs/ko.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX-4bit/blob/main/docs/ko.md) · [6bit](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX-6bit/blob/main/docs/ko.md) · [8bit](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX-8bit/blob/main/docs/ko.md) |

<a id="pilot-downloads"></a>

## oMLX 선택 예시

[Qwen4 MLX 4-bit](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-4bit/blob/main/docs/ko.md) · [Cua-S1 MLX 4-bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-4bit/blob/main/docs/ko.md) · [Cua-S1 GGUF Q4_K_M](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q4_K_M/blob/main/docs/ko.md)

GGUF 검색 결과에는 이전 모음 저장소도 포함됩니다. oMLX에서 Q4_K_M을 찾으려면 `gcsa cua q4`, Q4, Q6, Q8을 비교하려면 `gcsa cua gguf-q`, BF16을 찾으려면 `gcsa cua gguf bf16`을 검색하세요.

각 GGUF 전용 저장소에는 한 가지 정밀도의 모델만 있습니다. 모든 분할 파일과 포함된 비전 프로젝터를 한 폴더에 저장하세요. 선택 사항인 별도 MTP 파일은 원본 저장소에서 같은 정밀도로 받으세요.

모델 아키텍처와 선택한 형식을 명시적으로 지원하는 런타임을 사용하세요. 모델 카드의 라이선스를 확인하고 사용 목적에 맞게 출력 품질과 안전장치를 평가하세요. 가중치 변경은 응답 거부 동작에 영향을 줄 수 있습니다. 모델 파일은 Hugging Face에서 다운로드합니다.

## 디렉터리마다 한 버전 받기

먼저 `--dry-run`으로 확인하세요. 패턴마다 `--include`를 따로 쓰거나 정확한 파일명을 나열하세요. 최상위 버전은 다른 양자화 디렉터리만 제외하고 모델 코드, 토크나이저, 프로세서, 인덱스가 참조하는 분할 파일과 필요한 하위 디렉터리를 보관하세요. Qwen4에는 `tokenizer-compat/`와 `tiktoken.model`이 필요합니다. LFM3의 최상위 BF16 또는 MLX 4비트 버전을 받을 때는 다른 버전의 하위 디렉터리만 제외합니다. 미리 보기에 필요한 파일만 표시되면 `--dry-run`을 빼고 내려받으세요.

Flash-Next GGUF는 정밀도마다 주 파일이 하나이므로 텍스트 생성에는 그 파일만 받으면 됩니다. MTP를 쓰려면 원본 저장소의 해당 정밀도 폴더에서 `mtp-*.gguf`를 추가하세요. MLX의 선택 사항인 `MTP/`는 원본 저장소의 최상위에 있고 인덱스와 분할 파일 14개가 들어 있습니다. Qwen3.8-27B GGUF는 정밀도에 맞는 시각 프로젝터를 사용하고 추측 디코딩 시에만 독립 BF16 MTP를 추가합니다. 네이티브 INT4, INT8, FP8, FP4에서는 인덱스가 참조하는 MTP 가중치가 필요합니다. Inkling 원본에는 별도 `mtp.safetensors`도 포함됩니다.

<a id="hy4"></a>

## Hy4 Flash

Hy4 원본 저장소의 최상위 디렉터리에는 FP8/BF16 혼합 가중치가 있습니다. NVFP4는 `NVFP4/` 전체를 받고 인덱스가 참조하는 모든 분할 파일을 보관하세요. MLX는 `4bit/` 또는 `8bit/` 전체를 선택하고 `engram-*.bin` 4개(총 61.47 GiB), `hy4_mlx/`, `dfly.safetensors`, `dfly_head.safetensors`, `vision.safetensors`를 포함하세요. Hy4를 지원하는 런타임이 필요합니다.

Hy4 GGUF는 한 정밀도의 분할 파일 9개를 모두 선택합니다. 이미지에는 `hy4_trial22_mmproj.gguf`도 필요합니다. 자동 연결하려면 프로젝터와 분할 파일을 같은 로컬 디렉터리에 두세요. 이번 검증에는 이미지 추론이 포함되지 않았습니다. 독립 PEFT LoRA에는 호환되는 `tencent/Hy4-flash-FP8` 기반 모델을 명시해야 합니다.

```bash
hf download GCSA-AiLab/Hy4-Flash-Uncensored-GGUF-Q4_K_M \
  --local-dir ./models/hy4-gguf --dry-run
```

<a id="qwen4"></a>

## Qwen4-35B-A3B Uncensored

Apple Silicon Mac의 oMLX에서는 **MLX 4비트** 전용 저장소를 선택하세요. 약 **30.41 GiB**이며 분할 파일 69개와 인덱스, 기본 토크나이저를 함께 저장해야 합니다. 실행 환경에서 Qwen4를 지원하는지 먼저 확인하세요.

```bash
hf download GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-4bit \
  --local-dir ./models/qwen4-mlx-4bit
```

oMLX 0.8.6rc2 내장 다운로더에서 원본 저장소의 파일 목록을 정확히 지정해 MLX 4비트 버전을 받았습니다. 해시와 인덱스 확인을 통과했고 oMLX가 모델을 인식했습니다. 텍스트 추론에서는 `2+3`만 입력해 `5`를 확인했습니다. 벤치마크와 이미지 테스트는 진행하지 않았습니다. oMLX는 기본적으로 사용자 지정 코드 로드를 차단합니다. Qwen4 테스트에서는 격리된 프로세스에서만 `trust_remote_code`를 켰습니다. 코드를 검토한 뒤 신뢰할 수 있는 모델에만 이 옵션을 사용하세요.

다른 실행 환경에서는 아래 명령으로 다운로드 대상을 미리 확인하세요. 선택한 명령에서만 `--dry-run`을 제거하세요.

기존 Safetensors 저장소의 루트에는 FP8이 있고 INT4, INT8, NVFP4는 각각 별도 폴더에 있습니다. INT4는 약 **42.29 GiB**입니다.

```bash
hf download GCSA-AiLab/Qwen4-35B-A3B-Uncensored \
  --include "INT4/*" \
  --local-dir ./models/qwen4-int4 --dry-run
```

Q4_K_M은 분할 파일 21개와 비전 프로젝터를 포함해 총 **32.64 GiB**입니다. `qwen4exp`, 기본 토크나이저, PLE IQ4_NL 및 HC를 지원하는 빌드에서 첫 번째 파일을 로드하세요. MTP는 선택 사항입니다.

```bash
hf download GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Q4_K_M \
  --local-dir ./models/qwen4-gguf --dry-run
```

<a id="inkling"></a>

## Inkling 2 Mini

Inkling은 텍스트와 이미지를 입력받아 텍스트를 생성합니다. llama.cpp에서 이미지를 처리하려면 `inkling2_loop`와 `inkling2v`를 지원하는 빌드를 사용하세요. 아래 예시는 Q4_K_M 모델과 BF16 시각 프로젝터를 함께 내려받습니다. MLX의 `4bit/`, `6bit/`, `fp8-mxfp8/`에는 각각 완전한 모델이 있으며 전문가 가중치는 원본의 혼합 정밀도를 유지합니다.

```bash
hf download GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Q4_K_M \
  --local-dir ./models/inkling-gguf
```

<a id="lfm3-text"></a>

## LFM3-1.7B

텍스트 생성용 모델입니다. LFM3를 지원하는 llama.cpp에서는 GGUF 파일 하나를 선택해 불러옵니다. 아래 예시는 Q4_K_M을 사용합니다. Safetensors 저장소에는 BF16과 여러 압축 형식이 있고, MLX 저장소의 최상위 디렉터리에는 4비트 가중치가 있습니다.

```bash
hf download GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Q4_K_M \
  --local-dir ./models/lfm3-text-gguf
```

<a id="cua-s1"></a>

## Cua-S1 4B 0.2

GCSA-AiLab은 Cua-S1의 멀티모달 LoRA를 Qwen3.5-4B에 병합한 뒤 각 형식으로 변환했습니다. [Transformers BF16](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-MLX/tree/main/HF/merged-bf16)

**MLX** [4bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-4bit/blob/main/docs/ko.md) · [6bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-6bit/blob/main/docs/ko.md) · [8bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-8bit/blob/main/docs/ko.md)

**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q4_K_M/blob/main/docs/ko.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q6_K/blob/main/docs/ko.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q8_0/blob/main/docs/ko.md) · [BF16](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-BF16/blob/main/docs/ko.md)

MLX 4비트 버전은 프로세서와 BF16 비전 구성 요소를 포함해 약 **2.85 GiB**입니다.

```bash
hf download GCSA-AiLab/cua-s1-4b-0.2-MLX-4bit \
  --local-dir ./models/cua-s1-mlx-4bit
```

oMLX 0.8.6rc2 내장 다운로더에서 원본 저장소의 파일 목록을 정확히 지정해 MLX 4비트 버전을 받았습니다. 해시와 인덱스 확인을 통과했고 oMLX가 모델을 인식했습니다. 텍스트 추론에서는 `2+3`만 입력해 `5`를 확인했습니다. 벤치마크와 이미지 테스트는 진행하지 않았습니다.

GGUF로 스크린샷을 처리하려면 Q4_K_M과 F16 비전 프로젝터를 같은 폴더에 저장하세요. 두 파일을 합하면 **3.18 GiB**입니다.

```bash
hf download GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q4_K_M \
  --local-dir ./models/cua-s1-gguf
```

oMLX 0.8.6rc2 내장 다운로더에서 파일명을 지정해 원본 저장소의 Q4_K_M과 F16 비전 프로젝터를 받았습니다. 해시 검증과 스캔 시 자동 연결을 확인했습니다. 추론에는 호환 백엔드가 필요합니다. 테스트 기기에 Splash가 없어 GGUF 추론은 하지 않았습니다.

<a id="lfm3-vl"></a>

## LFM3-VL-2B Uncensored

[LiquidAI/LFM3-VL-2B](https://huggingface.co/LiquidAI/LFM3-VL-2B) 기반의 커뮤니티 파생 모델이며 이미지와 텍스트를 입력할 수 있습니다. Safetensors 루트는 BF16이며, 나머지는 `FP8/`, `Int8/`, `Int4/`, `NVFP4/`에 있습니다. MLX 루트는 4비트이며 `6bit/`, `8bit/`, `BF16/`도 제공됩니다.

이미지를 처리하려면 LFM3-VL 이미지 입력을 지원하는 llama.cpp에서 언어 GGUF 하나와 `mmproj-LFM3-VL-F16.gguf`를 함께 불러오세요. Q4_K_M과 시각 파일 다운로드 예시:

```bash
hf download GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Q4_K_M \
  --local-dir ./models/lfm3-vl-gguf
```

Apple Silicon에서는 LFM3-VL을 지원하는 MLX-VLM을 사용하세요. 모델 카드에는 CPU 무결성 검사만 기록되어 있으며 Apple 기기 추론은 기록되지 않았습니다. 평가는 원본 BF16 체크포인트에만 해당합니다.

<a id="glm-full"></a>

## GLM-5.3-Flash Uncensored · GGUF

**GGUF** [Q4](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q4/blob/main/docs/ko.md) · [Q6](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q6/blob/main/docs/ko.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q8_0/blob/main/docs/ko.md)

[Q6](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q6/blob/main/docs/ko.md) 또는 [Q8_0](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q8_0/blob/main/docs/ko.md)을 사용하려면 `GLM-5.3-Flash-Uncensored-GSQ-RCO-Q6.gguf` 또는 `GLM-5.3-Flash-Uncensored-Q8_0.gguf`을 다운로드하고 해당 로컬 경로를 지정하세요. LoRA 어댑터를 따로 불러오지 마세요.
