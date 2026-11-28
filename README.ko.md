# GCSA Abliterated Models

[문서 홈](README.md) · [English](README.en.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Français](README.fr.md) · [Português](README.pt.md)

Hugging Face에 공개된 모델 저장소 24개를 모았습니다. 형식을 선택하면 한국어 모델 카드와 다운로드 안내를 볼 수 있습니다.

## 모델 목록

| 모델 | 소개 | Hugging Face 사용 안내 |
| --- | --- | --- |
| [Inkling 2 Mini](#inkling) | 텍스트와 이미지를 입력받는 희소 전문가 혼합 모델 | [Safetensors](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored/blob/main/docs/ko.md) · [GGUF](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF/blob/main/docs/ko.md) · [MLX](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX/blob/main/docs/ko.md) |
| [LFM3-1.7B](#lfm3-text) | 1.7B 텍스트 생성 모델 | [BF16 / FP8 / Int8 / Int4 / NVFP4](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored/blob/main/docs/ko.md) · [GGUF](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF/blob/main/docs/ko.md) · [MLX](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX/blob/main/docs/ko.md) |
| [Cua-S1 4B 0.2](#cua-s1) | Qwen3.5-4B에 Cua-S1 멀티모달 어댑터를 병합한 모델 | [BF16 / GGUF / MLX](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-MLX/blob/main/docs/ko.md) |
| [LFM3-VL-2B](#lfm3-vl) | 이미지와 텍스트 입력 지원 | [BF16 / FP8 / Int8 / Int4 / NVFP4](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored/blob/main/docs/ko.md) · [GGUF](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF/blob/main/docs/ko.md) · [MLX](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX/blob/main/docs/ko.md) |
| Qwen3.8-27B | 27B 시각 언어 모델, MTP는 선택 사항 | [Safetensors](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP/blob/main/docs/ko.md) · [GGUF](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF/blob/main/docs/ko.md) · [MLX](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX/blob/main/docs/ko.md) |
| Qwen3.8-Flash-Next | FP8 멀티모달 MoE 기반 실험 버전 | [GGUF](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF/blob/main/docs/ko.md) · [MLX](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX/blob/main/docs/ko.md) |
| [GLM-5.3-Flash Uncensored](#glm-full) | LoRA v2를 병합한 전체 모델 | [FP8 / NVFP4](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored/blob/main/docs/ko.md) · [GGUF](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF/blob/main/docs/ko.md) · [MLX](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-MLX/blob/main/docs/ko.md) |
| GLM-5.3-Flash LoRA | 랭크 1 어댑터, 호환 기반 모델 필요 | [PEFT](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA/blob/main/docs/ko.md) · [GGUF](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-GGUF/blob/main/docs/ko.md) · [MLX](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-MLX/blob/main/docs/ko.md) |
| Spark-X2.5-4B | 사용자 정의 아키텍처를 사용하는 4B 텍스트 생성 모델 | [Safetensors](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed/blob/main/docs/ko.md) · [GGUF](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF/blob/main/docs/ko.md) · [MLX](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX/blob/main/docs/ko.md) |

모델 아키텍처와 선택한 형식을 명시적으로 지원하는 런타임을 사용하세요. 모델 카드의 라이선스를 확인하고 사용 목적에 맞게 출력 품질과 안전장치를 평가하세요. 가중치 변경은 응답 거부 동작에 영향을 줄 수 있습니다. 모델 파일은 Hugging Face에서 다운로드합니다.

<a id="inkling"></a>

## Inkling 2 Mini

Inkling은 텍스트와 이미지를 입력받아 텍스트를 생성합니다. llama.cpp에서 이미지를 처리하려면 `inkling2_loop`와 `inkling2v`를 지원하는 빌드를 사용하세요. 아래 예시는 Q4_K_M 모델과 BF16 시각 프로젝터를 함께 내려받습니다. MLX의 `4bit/`, `6bit/`, `fp8-mxfp8/`에는 각각 완전한 모델이 있으며 전문가 가중치는 원본의 혼합 정밀도를 유지합니다.

```bash
hf download GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF \
  Inkling-2-Mini-Uncensored-Q4_K_M.gguf \
  mmproj-Inkling-2-Mini-BF16.gguf \
  --local-dir ./models/inkling-gguf
```

<a id="lfm3-text"></a>

## LFM3-1.7B

텍스트 생성용 모델입니다. LFM3를 지원하는 llama.cpp에서는 GGUF 파일 하나를 선택해 불러옵니다. 아래 예시는 Q4_K_M을 사용합니다. Safetensors 저장소에는 BF16과 여러 압축 형식이 있고, MLX 저장소의 최상위 디렉터리에는 4비트 가중치가 있습니다.

```bash
hf download GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF \
  LFM3-Q4_K_M.gguf \
  --local-dir ./models/lfm3-text-gguf
```

<a id="cua-s1"></a>

## Cua-S1 4B 0.2

GCSA-AiLab은 Cua-S1의 멀티모달 LoRA를 Qwen3.5-4B에 병합한 뒤 각 형식으로 변환했습니다. Transformers 모델은 `HF/merged-bf16/`에, MLX 모델은 `MLX/4bit/`, `MLX/6bit/`, `MLX/8bit/`에 있습니다. llama.cpp에서 스크린샷을 처리하려면 언어 모델 GGUF와 병합된 시각 가중치로 만든 전용 프로젝터를 함께 내려받으세요.

```bash
hf download GCSA-AiLab/cua-s1-4b-0.2-GGUF-MLX \
  GGUF/cua-s1-4b-0.2-multimodal-Q4_K_M.gguf \
  GGUF/mmproj-cua-s1-4b-0.2-multimodal-F16.gguf \
  --local-dir ./models/cua-s1
```

<a id="lfm3-vl"></a>

## LFM3-VL-2B Uncensored

[LiquidAI/LFM3-VL-2B](https://huggingface.co/LiquidAI/LFM3-VL-2B) 기반의 커뮤니티 파생 모델이며 이미지와 텍스트를 입력할 수 있습니다. Safetensors 루트는 BF16이며, 나머지는 `FP8/`, `Int8/`, `Int4/`, `NVFP4/`에 있습니다. MLX 루트는 4비트이며 `6bit/`, `8bit/`, `BF16/`도 제공됩니다.

이미지를 처리하려면 LFM3-VL 이미지 입력을 지원하는 llama.cpp에서 언어 GGUF 하나와 `mmproj-LFM3-VL-F16.gguf`를 함께 불러오세요. Q4_K_M과 시각 파일 다운로드 예시:

```bash
hf download GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF \
  LFM3-VL-Q4_K_M.gguf mmproj-LFM3-VL-F16.gguf \
  --local-dir ./models/lfm3-vl-gguf
```

Apple Silicon에서는 LFM3-VL을 지원하는 MLX-VLM을 사용하세요. 모델 카드에는 CPU 무결성 검사만 기록되어 있으며 Apple 기기 추론은 기록되지 않았습니다. 평가는 원본 BF16 체크포인트에만 해당합니다.

<a id="glm-full"></a>

## GLM-5.3-Flash Uncensored · GGUF

`Q4/` · `Q6/` · `Q8/`

[Q6](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF/tree/main/Q6) 또는 Q8_0을 사용하려면 `Q6/GLM-5.3-Flash-Uncensored-GSQ-RCO-Q6.gguf` 또는 `Q8/GLM-5.3-Flash-Uncensored-Q8_0.gguf`을 다운로드하고 해당 로컬 경로를 지정하세요. LoRA 어댑터를 따로 불러오지 마세요.
