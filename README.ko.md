# GCSA Abliterated Models

[문서 홈](README.md) · [English](README.en.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Français](README.fr.md) · [Português](README.pt.md)

<!-- gcsa-index -->
**[버전별 다운로드 · 101](DOWNLOADS.ko.md)**

oMLX에서 전체 저장소 ID로 검색하고 이름 끝의 형식과 정밀도를 확인하세요. Cua-S1은 MLX 3개와 GGUF 4개의 정밀도별 저장소를 제공합니다. 원본 저장소는 출처를 확인할 때 참고하세요. 전체를 받으면 여러 버전이 함께 다운로드됩니다.

## 모델 목록

아래 프롬프트는 예시입니다. 이미지, 동영상, 도구 호출 지원 여부는 선택한 버전의 파일과 실행 환경에 따라 달라집니다.

| 모델 | 활용 예시 | 정밀도 및 형식 |
| --- | --- | --- |
| [Qwen4-35B-A3B](#qwen4) | 화면과 코드로 UI 문제를 분석하고 테스트 작성 | [Safetensors](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored/blob/main/docs/ko.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Q4_K_M/blob/main/docs/ko.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Q6_K/blob/main/docs/ko.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Q8_0/blob/main/docs/ko.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-4bit/blob/main/docs/ko.md) · [6bit](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-6bit/blob/main/docs/ko.md) · [8bit](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-8bit/blob/main/docs/ko.md) |
| [Hy4 Flash](#hy4) | 긴 문서에서 버전별 변경 사항과 근거 찾기 | [Safetensors](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored/blob/main/docs/ko.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-GGUF-Q4_K_M/blob/main/docs/ko.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-GGUF-Q8_0/blob/main/docs/ko.md)<br>[MLX](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-MLX/blob/main/docs/ko.md) |
| [Hy4 Flash LoRA](#hy4-lora) | Hy4 기반 모델에 어댑터를 적용하기 전후의 응답 비교 | [PEFT LoRA](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-LoRA/blob/main/docs/ko.md) |
| [Inkling 2 Mini](#inkling) | 화이트보드 스케치를 순서도 코드로 변환 | [Safetensors](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored/blob/main/docs/ko.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Q4_K_M/blob/main/docs/ko.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Q6_K/blob/main/docs/ko.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Q8_0/blob/main/docs/ko.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-4bit/blob/main/docs/ko.md) · [6bit](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-6bit/blob/main/docs/ko.md) · [fp8-mxfp8](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-fp8-mxfp8/blob/main/docs/ko.md) |
| [LFM3-1.7B](#lfm3-text) | 로컬에서 텍스트를 JSON이나 도구 인수로 변환 | [BF16 / FP8 / Int8 / Int4 / NVFP4](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored/blob/main/docs/ko.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Q4_K_M/blob/main/docs/ko.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Q6_K/blob/main/docs/ko.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Q8_0/blob/main/docs/ko.md) · [F16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-F16/blob/main/docs/ko.md) · [BF16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-BF16/blob/main/docs/ko.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-4bit/blob/main/docs/ko.md) · [6bit](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-6bit/blob/main/docs/ko.md) · [8bit](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-8bit/blob/main/docs/ko.md) · [BF16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-BF16/blob/main/docs/ko.md) |
| [Cua-S1 4B 0.2](#cua-s1) | 화면과 목표에 맞춰 후보 중 다음 동작 선택 | **MLX** [4bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-4bit/blob/main/docs/ko.md) · [6bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-6bit/blob/main/docs/ko.md) · [8bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-8bit/blob/main/docs/ko.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q4_K_M/blob/main/docs/ko.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q6_K/blob/main/docs/ko.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q8_0/blob/main/docs/ko.md) · [BF16](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-BF16/blob/main/docs/ko.md)<br>[Transformers BF16](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-MLX/tree/main/HF/merged-bf16) |
| [LFM3-VL-2B](#lfm3-vl) | 기기에서 영수증, 차트, 화면 캡처 읽기 | [BF16 / FP8 / Int8 / Int4 / NVFP4](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored/blob/main/docs/ko.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Q4_K_M/blob/main/docs/ko.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Q6_K/blob/main/docs/ko.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Q8_0/blob/main/docs/ko.md) · [F16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-F16/blob/main/docs/ko.md) · [BF16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-BF16/blob/main/docs/ko.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-4bit/blob/main/docs/ko.md) · [6bit](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-6bit/blob/main/docs/ko.md) · [8bit](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-8bit/blob/main/docs/ko.md) · [BF16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-BF16/blob/main/docs/ko.md) |
| [Qwen3.8-27B](#qwen27) | 보고서와 차트 대조, 선택적 MTP 추측 디코딩 | [Safetensors](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP/blob/main/docs/ko.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q4_K_M/blob/main/docs/ko.md) · [Q4_K_S](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q4_K_S/blob/main/docs/ko.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q6_K/blob/main/docs/ko.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q8_0/blob/main/docs/ko.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX-4bit/blob/main/docs/ko.md) · [6bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX-6bit/blob/main/docs/ko.md) · [8bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX-8bit/blob/main/docs/ko.md) |
| [Qwen3.8-27B CyberSecurity LoRA](#cyber-lora) | 호환 기반 모델에서 비식별 감사 로그 요약 비교 | [PEFT LoRA](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-CyberSecurity-LoRA/blob/main/README.ko.md) |
| [Qwen3.8-Flash-Next](#flash) | 문서와 코드에서 API 변경 영향을 추적하고 이전 계획 수립 | **GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q4_K_M/blob/main/docs/ko.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q6_K/blob/main/docs/ko.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q8_0/blob/main/docs/ko.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-4bit/blob/main/docs/ko.md) · [6bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-6bit/blob/main/docs/ko.md) · [8bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-8bit/blob/main/docs/ko.md) |
| [GLM-5.3-Flash Uncensored](#glm-full) | 코드와 로그로 오류를 추적하고 회귀 테스트 작성 | [FP8 / NVFP4](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored/blob/main/docs/ko.md)<br>**GGUF** [Q4](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q4/blob/main/docs/ko.md) · [Q6](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q6/blob/main/docs/ko.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q8_0/blob/main/docs/ko.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-MLX-4bit/blob/main/docs/ko.md) · [8bit](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-MLX-8bit/blob/main/docs/ko.md) |
| [GLM-5.3-Flash LoRA](#glm) | 동일한 GLM 기반 모델에서 V1과 V2의 응답 비교 | [PEFT](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA/blob/main/docs/ko.md)<br>[GGUF](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-GGUF/blob/main/docs/ko.md)<br>[MLX](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-MLX/blob/main/docs/ko.md) |
| [Spark-X2.5-4B](#spark) | 다국어 대화, UI 문구 번역, 짧은 코드 설명 | [Safetensors](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed/blob/main/docs/ko.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Q4_K_M/blob/main/docs/ko.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Q6_K/blob/main/docs/ko.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Q8_0/blob/main/docs/ko.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX-4bit/blob/main/docs/ko.md) · [6bit](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX-6bit/blob/main/docs/ko.md) · [8bit](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX-8bit/blob/main/docs/ko.md) |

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

Hy4 Flash는 긴 문서와 이미지를 함께 읽고 질문에 답합니다. 여러 버전의 제품 설명서와 개정 이력, 부록을 대조해 조항별 변경 사항과 모순되는 내용을 정리할 수 있습니다.

**프롬프트 예시**

> 버전별 보증 기간을 비교해 주세요. 변경 전후의 조항을 버전 번호 및 페이지 번호와 함께 인용하고 부록에 예전 보증 기간이 남아 있는 부분을 표시해 주세요.

**사용 시 참고 사항** 텐센트가 명시한 기본 모델의 최대 문맥 길이는 약 100만 토큰입니다. 실제 길이는 실행 환경과 메모리에 따라 달라집니다. 이미지 입력에는 시각 처리 기능이 필요하며 GGUF에서는 해당 mmproj 파일도 필요합니다.

[원본 모델](https://huggingface.co/tencent/Hy4-flash-FP8)

Hy4 원본 저장소의 최상위 디렉터리에는 FP8/BF16 혼합 가중치가 있습니다. NVFP4는 `NVFP4/` 전체를 받고 인덱스가 참조하는 모든 분할 파일을 보관하세요. MLX는 `4bit/` 또는 `8bit/` 전체를 선택하고 `engram-*.bin` 4개(총 61.47 GiB), `hy4_mlx/`, `dfly.safetensors`, `dfly_head.safetensors`, `vision.safetensors`를 포함하세요. Hy4를 지원하는 런타임이 필요합니다.

Hy4 GGUF는 한 정밀도의 분할 파일 9개를 모두 선택합니다. 이미지에는 `hy4_trial22_mmproj.gguf`도 필요합니다. 자동 연결하려면 프로젝터와 분할 파일을 같은 로컬 디렉터리에 두세요. 이번 검증에는 이미지 추론이 포함되지 않았습니다. 독립 PEFT LoRA에는 호환되는 `tencent/Hy4-flash-FP8` 기반 모델을 명시해야 합니다.

```bash
hf download GCSA-AiLab/Hy4-Flash-Uncensored-GGUF-Q4_K_M \
  --local-dir ./models/hy4-gguf --dry-run
```

<a id="qwen4"></a>

## Qwen4-35B-A3B Uncensored

이 범용 혼합 전문가 모델은 긴 글을 읽고 단계적으로 추론해 설명, 코드, 테스트를 작성할 수 있습니다. 비전 기능을 지원하는 환경에서는 이미지와 동영상도 해석할 수 있어 화면 캡처로 레이아웃 문제를 분석하는 데 쓸 수 있습니다.

**프롬프트 예시**

> 휴대폰 화면 캡처와 이 CSS를 비교해 결제 버튼이 가려지는 원인을 찾아 줘. 최소한의 수정안과 화면 폭이 좁을 때 쓸 테스트 한 가지를 제안해 줘.

**사용 시 참고 사항** A3B는 언어 모델이 토큰당 약 30억 개의 매개변수를 활성화한다는 뜻입니다. 메모리를 계산할 때는 나머지 전문가 가중치, n-gram 임베딩, 문맥 캐시도 포함하세요.

[원본 모델](https://huggingface.co/Qwen/Qwen4-35B-A3B-FP8)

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

Inkling 2 Mini는 희소 전문가 혼합 모델로, 이미지와 텍스트를 함께 읽어 설명이나 코드를 생성합니다. 손으로 그린 초안을 편집 가능한 순서도로 바꾸는 데 활용할 수 있습니다.

**프롬프트 예시**

> 화이트보드에 그린 반품 절차를 Mermaid 코드로 변환해 주세요. 나가는 화살표가 하나뿐인 판단 노드를 나열하고 빠진 분기는 임의로 추가하지 마세요.

**사용 시 참고 사항** 흐릿한 화살표의 방향은 원본과 대조해 확인하세요. 모델이 미리보기를 생성하려면 앱에서 렌더링 도구를 제공하고 실행 환경에서 Inkling의 도구 호출을 지원해야 합니다.

[원본 모델](https://huggingface.co/thinkingmachines/Inkling-2-Mini)

Inkling은 텍스트와 이미지를 입력받아 텍스트를 생성합니다. llama.cpp에서 이미지를 처리하려면 `inkling2_loop`와 `inkling2v`를 지원하는 빌드를 사용하세요. 아래 예시는 Q4_K_M 모델과 BF16 시각 프로젝터를 함께 내려받습니다. MLX의 `4bit/`, `6bit/`, `fp8-mxfp8/`에는 각각 완전한 모델이 있으며 전문가 가중치는 원본의 혼합 정밀도를 유지합니다.

```bash
hf download GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Q4_K_M \
  --local-dir ./models/inkling-gguf
```

<a id="lfm3-text"></a>

## LFM3-1.7B

LFM3-1.7B는 로컬 도우미용 경량 텍스트 모델입니다. 메시지에서 항목을 추출해 구조화된 데이터를 만들고 도구 정의에 따라 호출 인수를 채울 수 있습니다.

**프롬프트 예시**

> 민지는 금요일까지 포스터를 교정하고 준호는 인쇄를 맡아요. 담당자, 작업, 마감일을 JSON으로 정리하고 빠진 값은 null로 채워 주세요.

**사용 시 참고 사항** 전문 지식이 필요한 작업에는 참고 자료를 함께 제공하세요. 복잡한 다단계 추론이나 자율 코딩은 이 소형 모델의 권장 용도를 벗어납니다.

[원본 모델](https://huggingface.co/LiquidAI/LFM3-1.7B)

텍스트 생성용 모델입니다. LFM3를 지원하는 llama.cpp에서는 GGUF 파일 하나를 선택해 불러옵니다. 아래 예시는 Q4_K_M을 사용합니다. Safetensors 저장소에는 BF16과 여러 압축 형식이 있고, MLX 저장소의 최상위 디렉터리에는 4비트 가중치가 있습니다.

```bash
hf download GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Q4_K_M \
  --local-dir ./models/lfm3-text-gguf
```

<a id="cua-s1"></a>

## Cua-S1 4B 0.2

Cua-S1은 화면 캡처와 작업 목표를 바탕으로 후보 목록에서 다음에 조작할 화면 요소나 수행할 동작을 고릅니다. 데스크톱 도우미가 화면에서 다음 단계를 결정할 때 유용합니다.

**프롬프트 예시**

> 달력을 월간 보기에서 주간 보기로 바꾸려고 해요. 화면을 보고 클릭할 버튼의 번호만 알려 주세요.

**사용 시 참고 사항** 화면 요소에 번호를 붙이고 클릭을 실행한 뒤 새 화면을 보내는 일은 앱이 담당합니다. 화면이 바뀔 때마다 후보 목록을 갱신하세요.

[원본 모델](https://huggingface.co/cua-ai/cua-s1-4b-0.2)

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

LFM3-VL-2B는 기기에서 이미지를 읽고 텍스트로 입력한 질문에 답합니다. 영수증 항목 추출, 그래프 해석, 앱 화면에서 버튼 위치 찾기에 활용할 수 있습니다.

**프롬프트 예시**

> 이 전력 사용량 막대그래프에서 사용량이 가장 많은 두 달과 각각의 수치를 알려 주세요. 세로축의 단위를 유지하고 추정치는 따로 표시해 주세요.

**사용 시 참고 사항** 이미지에 관해 한 번에 하나씩 구체적으로 질문하세요. 글자가 작거나 눈금이 촘촘하면 범례와 축을 남기고 필요한 부분을 잘라서 보내세요.

[원본 모델](https://huggingface.co/LiquidAI/LFM3-VL-2B)

[LiquidAI/LFM3-VL-2B](https://huggingface.co/LiquidAI/LFM3-VL-2B) 기반의 커뮤니티 파생 모델이며 이미지와 텍스트를 입력할 수 있습니다. Safetensors 루트는 BF16이며, 나머지는 `FP8/`, `Int8/`, `Int4/`, `NVFP4/`에 있습니다. MLX 루트는 4비트이며 `6bit/`, `8bit/`, `BF16/`도 제공됩니다.

이미지를 처리하려면 LFM3-VL 이미지 입력을 지원하는 llama.cpp에서 언어 GGUF 하나와 `mmproj-LFM3-VL-F16.gguf`를 함께 불러오세요. Q4_K_M과 시각 파일 다운로드 예시:

```bash
hf download GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Q4_K_M \
  --local-dir ./models/lfm3-vl-gguf
```

Apple Silicon에서는 LFM3-VL을 지원하는 MLX-VLM을 사용하세요. 모델 카드에는 CPU 무결성 검사만 기록되어 있으며 Apple 기기 추론은 기록되지 않았습니다. 평가는 원본 BF16 체크포인트에만 해당합니다.

<a id="glm-full"></a>

## GLM-5.3-Flash Uncensored · GGUF

GLM-5.3-Flash는 요구 사항, 코드, 테스트 로그를 함께 검토해 오류를 분석하는 데 적합합니다. 여러 파일에 걸친 호출 경로를 추적하고 수정안과 회귀 테스트 초안을 작성할 수 있습니다.

**프롬프트 예시**

> 이 주문 처리 코드와 실패 로그를 보고 재시도할 때 재고가 두 번 차감되는 경로를 찾아 주세요. 최소한의 수정안을 제시하고 문제를 재현하는 테스트를 작성해 주세요.

**사용 시 참고 사항** 전체 모델에는 LoRA V2가 이미 병합돼 있습니다. 원본 모델은 이미지 입력을 지원하지만 이 GGUF 배포본에는 별도 시각 프로젝터가 없어 텍스트 작업을 권장합니다. 작성된 테스트는 실제 프로젝트에서 실행하세요.

[원본 모델](https://huggingface.co/zai-org/GLM-5.3-Flash)

**GGUF** [Q4](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q4/blob/main/docs/ko.md) · [Q6](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q6/blob/main/docs/ko.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q8_0/blob/main/docs/ko.md)

[Q6](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q6/blob/main/docs/ko.md) 또는 [Q8_0](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q8_0/blob/main/docs/ko.md)을 사용하려면 `GLM-5.3-Flash-Uncensored-GSQ-RCO-Q6.gguf` 또는 `GLM-5.3-Flash-Uncensored-Q8_0.gguf`을 다운로드하고 해당 로컬 경로를 지정하세요. LoRA 어댑터를 따로 불러오지 마세요.

<a id="hy4-lora"></a>

## Hy4 Flash LoRA

이 랭크 64 PEFT 어댑터는 Hy4 Flash가 답변을 거절하는 방식을 조정합니다. 기본 모델과 어댑터를 적용한 모델에 같은 대화를 입력해 답변이 요점에 맞는지, 빠진 내용이 있는지 비교할 수 있습니다.

**프롬프트 예시**

> 이 환불 분쟁 대화를 고객 지원팀 인계 메모로 정리해 주세요. 양측이 합의한 사실과 아직 확인이 필요한 주장을 나눠 주세요.

**사용 시 참고 사항** 텐센트의 Hy4-flash-FP8을 별도로 준비해야 합니다. 실행 환경이 라우터가 선택한 전문가의 상향 투영층에 LoRA를 적용할 수 있어야 합니다. 이 기능이 없으면 병합본을 사용하세요.

[원본 모델](https://huggingface.co/tencent/Hy4-flash-FP8)

[모델 안내](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-LoRA/blob/main/docs/ko.md)

<a id="qwen27"></a>

## Qwen3.8-27B

밀집형 멀티모달 기반 모델은 텍스트, 이미지, 동영상을 이해하며 추론 깊이를 조절할 수 있습니다. 답변이나 코드, 앱이 실행할 도구 호출 요청을 생성할 수 있습니다. 예를 들어 보고서 본문과 그래프의 수치가 일치하는지 확인할 수 있습니다.

**프롬프트 예시**

> 꺾은선그래프와 월간 보고서를 비교해 전년 동월 대비 증가율을 전월 대비 증가율로 잘못 표기한 부분을 찾아 줘. 해당 월, 수치, 수정한 문장을 제시해 줘.

**사용 시 참고 사항** 이미지 입력에는 비전 구성 요소가 필요합니다. MTP는 추측 디코딩에 쓰입니다. 먼저 MTP를 끄고 답변을 확인한 뒤 같은 질문으로 MTP를 켰을 때와 껐을 때의 생성 속도를 비교하세요.

[원본 모델](https://huggingface.co/Qwen/Qwen3.8-27B)

[모델 안내](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP/blob/main/docs/ko.md)

<a id="cyber-lora"></a>

## Qwen3.8-27B CyberSecurity LoRA

랭크 16의 PEFT LoRA로 방어 목적의 작업에서 응답 차이를 평가할 수 있습니다. 민감한 정보를 가린 동일한 로그와 감사 규칙을 사용해 적용 전후의 사건 순서, 근거 인용, 누락 정보 표시를 비교하세요.

**프롬프트 예시**

> 이 권한 변경 기록을 시간순으로 정리해 줘. 각 변경 사항에 로그 ID를 인용하고 승인 기록이 없는 항목을 표시해 줘.

**사용 시 참고 사항** 호환되는 GCSA Qwen3.8-27B 기반 모델을 별도로 준비해야 합니다. 학습 보상만으로는 감사 정확도를 판단할 수 없습니다. 결과는 담당자가 검토해야 합니다.

[원본 모델](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP)

[모델 안내](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-CyberSecurity-LoRA/blob/main/README.ko.md)

<a id="flash"></a>

## Qwen3.8-Flash-Next

희소 어텐션으로 긴 글을 처리하는 실험적 혼합 전문가 모델입니다. 단계별로 추론하고 코드나 도구 호출 요청을 생성할 수 있습니다. 여러 문서와 코드를 대조해 API 변경의 영향을 파악하고 마이그레이션 계획을 세우는 데 적합합니다.

**프롬프트 예시**

> 두 버전의 API 문서와 이 세 클라이언트의 코드를 비교해 줘. 호출 지점별로 사용 중단 예정인 매개변수, 대체 방법, 추가할 테스트를 정리해 줘.

**사용 시 참고 사항** FP8은 원본 모델의 정밀도입니다. 선택한 버전의 정밀도를 확인하세요. 현재 GGUF에는 별도의 비전 프로젝터가 없으므로 텍스트와 코드로 먼저 검증하세요.

[원본 모델](https://huggingface.co/Qwen/Qwen3.8-Flash-Next-FP8)

[모델 안내](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q4_K_M/blob/main/docs/ko.md)

<a id="glm"></a>

## GLM-5.3-Flash LoRA

두 가지 랭크 1 LoRA로 GLM-5.3-Flash의 답변 거절 방식이 바뀌면서 출력이 어떻게 달라지는지 비교할 수 있습니다. 프롬프트와 샘플링 설정을 고정하고 기본 모델, V1, V2가 각각 어떤 핵심 정보를 보존하는지 확인하세요.

**프롬프트 예시**

> 이 호우 경보를 초등학생이 읽기 쉬운 세 문장으로 바꿔 주세요. 발효 시각, 영향 지역, 안전 수칙을 포함해 주세요.

**사용 시 참고 사항** 호환되는 기본 모델을 별도로 준비하고 한 번에 한 어댑터만 적용하세요. V1은 주로 후반부 레이어를 수정하며 V2는 라우터가 선택한 전문가에 대한 수정 일부를 초반부와 중반부 레이어로 옮겼습니다.

[원본 모델](https://huggingface.co/zai-org/GLM-5.3-Flash)

[모델 안내](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA/blob/main/docs/ko.md)

<a id="spark"></a>

## Spark-X2.5-4B

Spark-X2.5-4B는 매개변수 40억 개의 텍스트 모델로 다국어 대화, 번역, 문장 다듬기, 짧은 코드 설명에 적합합니다. 소프트웨어 현지화 작업에서는 화면 문구와 용어집을 함께 주고 원래 형식대로 번역을 요청할 수 있습니다.

**프롬프트 예시**

> 이 버튼 이름과 오류 메시지를 영어와 일본어로 번역해 주세요. 각 줄의 키 이름, 자리표시자, 줄바꿈을 보존하고 원래 순서로 출력해 주세요.

**사용 시 참고 사항** spark2_5 하이브리드 어텐션을 지원하는 실행 환경이 필요합니다. GGUF와 MLX 변환 시 구조를 확인했으며 추론 테스트는 진행하지 않았습니다.

[원본 모델](https://huggingface.co/XHToken/Spark-X2.5-4B)

[모델 안내](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed/blob/main/docs/ko.md)
