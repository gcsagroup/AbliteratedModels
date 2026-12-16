# 버전별 다운로드

[English](DOWNLOADS.en.md) · [简体中文](DOWNLOADS.zh-CN.md) · [繁體中文](DOWNLOADS.zh-TW.md) · [日本語](DOWNLOADS.ja.md) · [한국어](DOWNLOADS.ko.md) · [Français](DOWNLOADS.fr.md) · [Português](DOWNLOADS.pt.md)

[← 안내서](README.ko.md)

정밀도 한 가지를 선택하세요. 파일 수와 용량은 모델과 필수 구성 요소 기준이며 문서, 매니페스트, 선택 사항인 별도 MTP는 제외합니다. GGUF는 모든 분할 파일과 해당 비전 프로젝터를 보관하세요. LoRA에는 호환되는 기본 모델이 필요합니다. 다운로드 확인만으로 추론 호환성이 보장되지는 않습니다. [선택형 MTP 구성 요소](#mtp)

원본 모델 기준입니다. 1B는 매개변수 10억 개이며 활성 수는 토큰당 수치입니다. 컨텍스트 단위는 토큰입니다. 실제 길이와 입력 유형은 파일, 실행 환경, 메모리에 따라 달라집니다.

<a id="qwen4-35b-a3b-uncensored"></a>

## Qwen4-35B-A3B · Safetensors

**35B + 20B n-gram + 2B MTP · 활성 3B · 1,048,576 토큰** · 장문 추론, 이미지·동영상 이해, 코딩 · [기능과 입력 예시](README.ko.md#qwen4) · [평가 기록](README.ko.md#eval-qwen4)

| 버전 | 파일 수 | GiB | 전용 다운로드 |
|---|---:|---:|---|
| INT4 | 51 | 42.285 | [Qwen4-35B-A3B-Uncensored-INT4](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-INT4/blob/main/docs/ko.md) |
| INT8 | 51 | 56.867 | [Qwen4-35B-A3B-Uncensored-INT8](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-INT8/blob/main/docs/ko.md) |
| NVFP4 | 51 | 43.692 | [Qwen4-35B-A3B-Uncensored-NVFP4](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-NVFP4/blob/main/docs/ko.md) |
| FP8 | 51 | 56.067 | [Qwen4-35B-A3B-Uncensored-FP8](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-FP8/blob/main/docs/ko.md) |

[원본 보관소](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-Archive) · [안내서](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-Archive/blob/main/docs/ko.md)

<a id="qwen4-35b-a3b-uncensored-mlx"></a>

## Qwen4-35B-A3B · MLX

**35B + 20B n-gram + 2B MTP · 활성 3B · 1,048,576 토큰** · 장문 추론, 이미지·동영상 이해, 코딩 · [기능과 입력 예시](README.ko.md#qwen4) · [평가 기록](README.ko.md#eval-qwen4)

| 버전 | 파일 수 | GiB | 전용 다운로드 |
|---|---:|---:|---|
| 4bit | 85 | 30.885 | [Qwen4-35B-A3B-Uncensored-MLX-4bit](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-4bit/blob/main/docs/ko.md) |
| 6bit | 112 | 43.913 | [Qwen4-35B-A3B-Uncensored-MLX-6bit](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-6bit/blob/main/docs/ko.md) |
| 8bit | 182 | 56.942 | [Qwen4-35B-A3B-Uncensored-MLX-8bit](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-8bit/blob/main/docs/ko.md) |

[원본 보관소](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-Archive) · [안내서](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-Archive/blob/main/docs/ko.md)

<a id="qwen4-35b-a3b-uncensored-gguf"></a>

## Qwen4-35B-A3B · GGUF

**35B + 20B n-gram + 2B MTP · 활성 3B · 1,048,576 토큰** · 장문 추론, 이미지·동영상 이해, 코딩 · [기능과 입력 예시](README.ko.md#qwen4) · [평가 기록](README.ko.md#eval-qwen4)

| 버전 | 파일 수 | GiB | 전용 다운로드 |
|---|---:|---:|---|
| Q4_K_M | 22 | 32.644 | [Qwen4-35B-A3B-Uncensored-GGUF-Q4_K_M](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Q4_K_M/blob/main/docs/ko.md) |
| Q6_K | 22 | 39.089 | [Qwen4-35B-A3B-Uncensored-GGUF-Q6_K](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Q6_K/blob/main/docs/ko.md) |
| Q8_0 | 22 | 46.355 | [Qwen4-35B-A3B-Uncensored-GGUF-Q8_0](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Q8_0/blob/main/docs/ko.md) |

[원본 보관소](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Original-Archive) · [안내서](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Original-Archive/blob/main/docs/ko.md)

<a id="hy4-flash-uncensored-mlx"></a>

## Hy4 Flash · MLX

**220B · 활성 12B · 1,048,576 토큰** · 이미지 이해와 긴 문서 간 추론 · [기능과 입력 예시](README.ko.md#hy4) · [평가 기록](README.ko.md#eval-hy4)

| 버전 | 파일 수 | GiB | 전용 다운로드 |
|---|---:|---:|---|
| 4bit | 79 | 147.627 | [Hy4-Flash-Uncensored-MLX-4bit](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-MLX-4bit/blob/main/docs/ko.md) |
| 8bit | 107 | 219.562 | [Hy4-Flash-Uncensored-MLX-8bit](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-MLX-8bit/blob/main/docs/ko.md) |

[원본 보관소](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-MLX-Archive) · [안내서](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-MLX-Archive/blob/main/docs/ko.md)

<a id="hy4-flash-uncensored-gguf"></a>

## Hy4 Flash · GGUF

**220B · 활성 12B · 1,048,576 토큰** · 이미지 이해와 긴 문서 간 추론 · [기능과 입력 예시](README.ko.md#hy4) · [평가 기록](README.ko.md#eval-hy4)

| 버전 | 파일 수 | GiB | 전용 다운로드 |
|---|---:|---:|---|
| Q4_K_M | 10 | 151.336 | [Hy4-Flash-Uncensored-GGUF-Q4_K_M](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-GGUF-Q4_K_M/blob/main/docs/ko.md) |
| Q8_0 | 10 | 217.803 | [Hy4-Flash-Uncensored-GGUF-Q8_0](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-GGUF-Q8_0/blob/main/docs/ko.md) |

[원본 보관소](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-GGUF-Original-Archive) · [안내서](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-GGUF-Original-Archive/blob/main/docs/ko.md)

<a id="hy4-flash-uncensored"></a>

## Hy4 Flash · Safetensors

**220B · 활성 12B · 1,048,576 토큰** · 이미지 이해와 긴 문서 간 추론 · [기능과 입력 예시](README.ko.md#hy4) · [평가 기록](README.ko.md#eval-hy4)

| 버전 | 파일 수 | GiB | 전용 다운로드 |
|---|---:|---:|---|
| NVFP4 | 116 | 153.633 | [Hy4-Flash-Uncensored-NVFP4](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-NVFP4/blob/main/docs/ko.md) |
| FP8 + BF16 | 155 | 268.679 | [Hy4-Flash-Uncensored-FP8-BF16](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-FP8-BF16/blob/main/docs/ko.md) |

[원본 보관소](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-Archive) · [안내서](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-Archive/blob/main/docs/ko.md)

## Hy4-Flash-Uncensored-LoRA

**LoRA r=64 · 기반 220B · 1,048,576 토큰** · Hy4 어댑터 적용 전후 응답 비교 · [기능과 입력 예시](README.ko.md#hy4-lora) · [평가 기록](README.ko.md#eval-hy4-lora)

| 버전 | 파일 수 | GiB | 전용 다운로드 |
|---|---:|---:|---|
| LoRA | 2 | 0.102 | [안내서](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-LoRA/blob/main/docs/ko.md) |

[원본 저장소](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-LoRA) · [안내서](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-LoRA/blob/main/docs/ko.md)

<a id="inkling-2-mini-uncensored-mlx"></a>

## Inkling 2 Mini · MLX

**26.4B · 활성 3.4B · 1,048,576 토큰** · 다국어 시각 대화, 코딩, 검색 기반 답변, 도구 호출 · [기능과 입력 예시](README.ko.md#inkling) · [평가 기록](README.ko.md#eval-inkling)

| 버전 | 파일 수 | GiB | 전용 다운로드 |
|---|---:|---:|---|
| 4bit | 13 | 16.105 | [Inkling-2-Mini-Uncensored-MLX-4bit](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-4bit/blob/main/docs/ko.md) |
| 6bit | 13 | 16.471 | [Inkling-2-Mini-Uncensored-MLX-6bit](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-6bit/blob/main/docs/ko.md) |
| fp8-mxfp8 | 13 | 16.791 | [Inkling-2-Mini-Uncensored-MLX-fp8-mxfp8](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-fp8-mxfp8/blob/main/docs/ko.md) |

[원본 보관소](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-Archive) · [안내서](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-Archive/blob/main/docs/ko.md)

<a id="inkling-2-mini-uncensored-gguf"></a>

## Inkling 2 Mini · GGUF

**26.4B · 활성 3.4B · 1,048,576 토큰** · 다국어 시각 대화, 코딩, 검색 기반 답변, 도구 호출 · [기능과 입력 예시](README.ko.md#inkling) · [평가 기록](README.ko.md#eval-inkling)

| 버전 | 파일 수 | GiB | 전용 다운로드 |
|---|---:|---:|---|
| Q4_K_M | 2 | 16.875 | [Inkling-2-Mini-Uncensored-GGUF-Q4_K_M](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Q4_K_M/blob/main/docs/ko.md) |
| Q6_K | 2 | 22.474 | [Inkling-2-Mini-Uncensored-GGUF-Q6_K](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Q6_K/blob/main/docs/ko.md) |
| Q8_0 | 2 | 26.507 | [Inkling-2-Mini-Uncensored-GGUF-Q8_0](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Q8_0/blob/main/docs/ko.md) |

[원본 보관소](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Archive) · [안내서](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Archive/blob/main/docs/ko.md)

## Inkling-2-Mini-Uncensored

**26.4B · 활성 3.4B · 1,048,576 토큰** · 다국어 시각 대화, 코딩, 검색 기반 답변, 도구 호출 · [기능과 입력 예시](README.ko.md#inkling) · [평가 기록](README.ko.md#eval-inkling)

| 버전 | 파일 수 | GiB | 전용 다운로드 |
|---|---:|---:|---|
| NVFP4 | 11 | 18.802 | [Inkling-2-Mini-Uncensored](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored/blob/main/docs/ko.md) |

[원본 저장소](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored) · [안내서](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored/blob/main/docs/ko.md)

## Cua-S1 4B 0.2

**기반 4B · 262,144 토큰** · UI 요소 식별 및 후보 중 다음 동작 선택 · [기능과 입력 예시](README.ko.md#cua-s1) · [평가 기록](README.ko.md#eval-cua-s1)

| 버전 | 파일 수 | GiB | 전용 다운로드 |
|---|---:|---:|---|
| Transformers BF16 | 14 | 8.483 | [cua-s1-4b-0.2-Transformers-BF16](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-Transformers-BF16/blob/main/docs/ko.md) |
| MLX/4bit | 11 | 2.851 | [cua-s1-4b-0.2-MLX-4bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-4bit/blob/main/docs/ko.md) |
| MLX/6bit | 11 | 3.830 | [cua-s1-4b-0.2-MLX-6bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-6bit/blob/main/docs/ko.md) |
| MLX/8bit | 11 | 4.809 | [cua-s1-4b-0.2-MLX-8bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-8bit/blob/main/docs/ko.md) |
| GGUF BF16 | 2 | 8.472 | [cua-s1-4b-0.2-GGUF-BF16](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-BF16/blob/main/docs/ko.md) |
| GGUF Q4_K_M | 2 | 3.179 | [cua-s1-4b-0.2-GGUF-Q4_K_M](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q4_K_M/blob/main/docs/ko.md) |
| GGUF Q6_K | 2 | 3.852 | [cua-s1-4b-0.2-GGUF-Q6_K](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q6_K/blob/main/docs/ko.md) |
| GGUF Q8_0 | 2 | 4.801 | [cua-s1-4b-0.2-GGUF-Q8_0](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q8_0/blob/main/docs/ko.md) |

[원본 보관소](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-MLX-Archive) · [안내서](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-MLX-Archive/blob/main/docs/ko.md)

## Qwen3.8-27B-CyberSecurity-LoRA

**LoRA r=16 · 기반 27B · 262,144 토큰** · 비식별 감사 로그 요약 평가 · [기능과 입력 예시](README.ko.md#cyber-lora) · [평가 기록](README.ko.md#eval-cyber-lora)

| 버전 | 파일 수 | GiB | 전용 다운로드 |
|---|---:|---:|---|
| LoRA | 2 | 0.297 | [안내서](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-CyberSecurity-LoRA/blob/main/README.ko.md) |

[원본 저장소](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-CyberSecurity-LoRA) · [안내서](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-CyberSecurity-LoRA/blob/main/README.ko.md)

<a id="lfm3-17b-uncensored-mlx"></a>

## LFM3-1.7B · MLX

**1.73B · 262,144 토큰** · 기기 내 텍스트 생성, 정보 추출, 함수 호출 · [기능과 입력 예시](README.ko.md#lfm3-text) · [평가 기록](README.ko.md#eval-lfm3-text)

| 버전 | 파일 수 | GiB | 전용 다운로드 |
|---|---:|---:|---|
| 6bit | 7 | 1.325 | [LFM3-1.7B-Uncensored-MLX-6bit](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-6bit/blob/main/docs/ko.md) |
| 8bit | 7 | 1.728 | [LFM3-1.7B-Uncensored-MLX-8bit](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-8bit/blob/main/docs/ko.md) |
| BF16 | 7 | 3.237 | [LFM3-1.7B-Uncensored-MLX-BF16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-BF16/blob/main/docs/ko.md) |
| 4bit | 7 | 0.923 | [LFM3-1.7B-Uncensored-MLX-4bit](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-4bit/blob/main/docs/ko.md) |

[원본 보관소](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-Archive) · [안내서](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-Archive/blob/main/docs/ko.md)

<a id="lfm3-17b-uncensored"></a>

## LFM3-1.7B · Safetensors

**1.73B · 262,144 토큰** · 기기 내 텍스트 생성, 정보 추출, 함수 호출 · [기능과 입력 예시](README.ko.md#lfm3-text) · [평가 기록](README.ko.md#eval-lfm3-text)

| 버전 | 파일 수 | GiB | 전용 다운로드 |
|---|---:|---:|---|
| FP8 | 6 | 1.872 | [LFM3-1.7B-Uncensored-FP8](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-FP8/blob/main/docs/ko.md) |
| Int4 | 6 | 1.210 | [LFM3-1.7B-Uncensored-INT4](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-INT4/blob/main/docs/ko.md) |
| Int8 | 6 | 2.093 | [LFM3-1.7B-Uncensored-INT8](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-INT8/blob/main/docs/ko.md) |
| NVFP4 | 6 | 1.566 | [LFM3-1.7B-Uncensored-NVFP4](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-NVFP4/blob/main/docs/ko.md) |
| BF16 | 7 | 3.237 | [LFM3-1.7B-Uncensored-BF16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-BF16/blob/main/docs/ko.md) |

[원본 보관소](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-Archive) · [안내서](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-Archive/blob/main/docs/ko.md)

<a id="lfm3-17b-uncensored-gguf"></a>

## LFM3-1.7B · GGUF

**1.73B · 262,144 토큰** · 기기 내 텍스트 생성, 정보 추출, 함수 호출 · [기능과 입력 예시](README.ko.md#lfm3-text) · [평가 기록](README.ko.md#eval-lfm3-text)

| 버전 | 파일 수 | GiB | 전용 다운로드 |
|---|---:|---:|---|
| BF16 | 1 | 3.229 | [LFM3-1.7B-Uncensored-GGUF-BF16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-BF16/blob/main/docs/ko.md) |
| F16 | 1 | 3.229 | [LFM3-1.7B-Uncensored-GGUF-F16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-F16/blob/main/docs/ko.md) |
| Q4_K_M | 1 | 1.024 | [LFM3-1.7B-Uncensored-GGUF-Q4_K_M](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Q4_K_M/blob/main/docs/ko.md) |
| Q6_K | 1 | 1.330 | [LFM3-1.7B-Uncensored-GGUF-Q6_K](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Q6_K/blob/main/docs/ko.md) |
| Q8_0 | 1 | 1.719 | [LFM3-1.7B-Uncensored-GGUF-Q8_0](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Q8_0/blob/main/docs/ko.md) |

[원본 보관소](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Archive) · [안내서](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Archive/blob/main/docs/ko.md)

<a id="glm-53-flash-uncensored-rco-gsq-gguf"></a>

## GLM-5.3-Flash · RCO-GSQ GGUF

**320B · 활성 18B · 1,048,576 토큰** · 멀티모달 추론, 소프트웨어 개발, 도구 사용 계획 · [기능과 입력 예시](README.ko.md#glm-full) · [평가 기록](README.ko.md#eval-glm-full)

| 버전 | 파일 수 | GiB | 전용 다운로드 |
|---|---:|---:|---|
| Q4 | 1 | 127.659 | [GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q4](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q4/blob/main/docs/ko.md) |
| Q6 | 1 | 218.759 | [GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q6](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q6/blob/main/docs/ko.md) |
| Q8_0 | 1 | 310.318 | [GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q8_0](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q8_0/blob/main/docs/ko.md) |

[원본 보관소](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Original-Archive) · [안내서](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Original-Archive/blob/main/docs/ko.md)

<a id="lfm3-vl-2b-uncensored-mlx"></a>

## LFM3-VL-2B · MLX

**1.92B · 128,000 토큰** · 기기 내 이미지·영상 이해, 차트 읽기, 물체 위치 파악 · [기능과 입력 예시](README.ko.md#lfm3-vl) · [평가 기록](README.ko.md#eval-lfm3-vl)

| 버전 | 파일 수 | GiB | 전용 다운로드 |
|---|---:|---:|---|
| 6bit | 7 | 1.678 | [LFM3-VL-2B-Uncensored-MLX-6bit](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-6bit/blob/main/docs/ko.md) |
| 8bit | 7 | 2.081 | [LFM3-VL-2B-Uncensored-MLX-8bit](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-8bit/blob/main/docs/ko.md) |
| BF16 | 7 | 3.590 | [LFM3-VL-2B-Uncensored-MLX-BF16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-BF16/blob/main/docs/ko.md) |
| 4bit | 7 | 1.276 | [LFM3-VL-2B-Uncensored-MLX-4bit](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-4bit/blob/main/docs/ko.md) |

[원본 보관소](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-Archive) · [안내서](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-Archive/blob/main/docs/ko.md)

<a id="lfm3-vl-2b-uncensored"></a>

## LFM3-VL-2B · Safetensors

**1.92B · 128,000 토큰** · 기기 내 이미지·영상 이해, 차트 읽기, 물체 위치 파악 · [기능과 입력 예시](README.ko.md#lfm3-vl) · [평가 기록](README.ko.md#eval-lfm3-vl)

| 버전 | 파일 수 | GiB | 전용 다운로드 |
|---|---:|---:|---|
| FP8 | 7 | 2.428 | [LFM3-VL-2B-Uncensored-FP8](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-FP8/blob/main/docs/ko.md) |
| Int4 | 7 | 1.865 | [LFM3-VL-2B-Uncensored-INT4](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-INT4/blob/main/docs/ko.md) |
| Int8 | 7 | 2.446 | [LFM3-VL-2B-Uncensored-INT8](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-INT8/blob/main/docs/ko.md) |
| NVFP4 | 7 | 1.919 | [LFM3-VL-2B-Uncensored-NVFP4](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-NVFP4/blob/main/docs/ko.md) |
| BF16 | 7 | 3.590 | [LFM3-VL-2B-Uncensored-BF16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-BF16/blob/main/docs/ko.md) |

[원본 보관소](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-Archive) · [안내서](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-Archive/blob/main/docs/ko.md)

<a id="lfm3-vl-2b-uncensored-gguf"></a>

## LFM3-VL-2B · GGUF

**1.92B · 128,000 토큰** · 기기 내 이미지·영상 이해, 차트 읽기, 물체 위치 파악 · [기능과 입력 예시](README.ko.md#lfm3-vl) · [평가 기록](README.ko.md#eval-lfm3-vl)

| 버전 | 파일 수 | GiB | 전용 다운로드 |
|---|---:|---:|---|
| BF16 | 2 | 3.582 | [LFM3-VL-2B-Uncensored-GGUF-BF16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-BF16/blob/main/docs/ko.md) |
| F16 | 2 | 3.582 | [LFM3-VL-2B-Uncensored-GGUF-F16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-F16/blob/main/docs/ko.md) |
| Q4_K_M | 2 | 1.377 | [LFM3-VL-2B-Uncensored-GGUF-Q4_K_M](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Q4_K_M/blob/main/docs/ko.md) |
| Q6_K | 2 | 1.683 | [LFM3-VL-2B-Uncensored-GGUF-Q6_K](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Q6_K/blob/main/docs/ko.md) |
| Q8_0 | 2 | 2.072 | [LFM3-VL-2B-Uncensored-GGUF-Q8_0](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Q8_0/blob/main/docs/ko.md) |

[원본 보관소](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Archive) · [안내서](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Archive/blob/main/docs/ko.md)

<a id="spark-x25-4b-abliterixed-mlx"></a>

## Spark-X2.5-4B · MLX

**4B · 1,048,576 토큰** · 다국어 텍스트, 번역, 추론, 코딩, 도구 호출 · [기능과 입력 예시](README.ko.md#spark) · [평가 기록](README.ko.md#eval-spark)

| 버전 | 파일 수 | GiB | 전용 다운로드 |
|---|---:|---:|---|
| 4bit | 9 | 2.613 | [Spark-X2.5-4B-Abliterixed-MLX-4bit](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX-4bit/blob/main/docs/ko.md) |
| 6bit | 9 | 3.492 | [Spark-X2.5-4B-Abliterixed-MLX-6bit](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX-6bit/blob/main/docs/ko.md) |
| 8bit | 9 | 4.372 | [Spark-X2.5-4B-Abliterixed-MLX-8bit](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX-8bit/blob/main/docs/ko.md) |

[원본 보관소](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX-Archive) · [안내서](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX-Archive/blob/main/docs/ko.md)

<a id="spark-x25-4b-abliterixed"></a>

## Spark-X2.5-4B · Safetensors

**4B · 1,048,576 토큰** · 다국어 텍스트, 번역, 추론, 코딩, 도구 호출 · [기능과 입력 예시](README.ko.md#spark) · [평가 기록](README.ko.md#eval-spark)

| 버전 | 파일 수 | GiB | 전용 다운로드 |
|---|---:|---:|---|
| BF16 | 8 | 7.669 | [Spark-X2.5-4B-Abliterixed-BF16](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-BF16/blob/main/docs/ko.md) |
| FP8 | 9 | 4.154 | [Spark-X2.5-4B-Abliterixed-FP8](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-FP8/blob/main/docs/ko.md) |
| NVFP4 | 9 | 2.613 | [Spark-X2.5-4B-Abliterixed-NVFP4](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-NVFP4/blob/main/docs/ko.md) |

[원본 보관소](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-Archive) · [안내서](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-Archive/blob/main/docs/ko.md)

<a id="qwen38-flash-next-fp8-abliterated-mlx"></a>

## Qwen3.8-Flash-Next · MLX

**125B + 51B n-gram + 4B MTP · 활성 6B · 262,144 토큰** · 장문 및 여러 파일의 코드 분석, 다단계 추론, 도구 호출 · [기능과 입력 예시](README.ko.md#flash) · [평가 기록](README.ko.md#eval-flash)

| 버전 | 파일 수 | GiB | 전용 다운로드 |
|---|---:|---:|---|
| 4bit | 285 | 162.139 | [Qwen3.8-Flash-Next-FP8-Abliterated-MLX-4bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-4bit/blob/main/docs/ko.md) |
| 6bit | 285 | 191.401 | [Qwen3.8-Flash-Next-FP8-Abliterated-MLX-6bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-6bit/blob/main/docs/ko.md) |
| 8bit | 285 | 220.662 | [Qwen3.8-Flash-Next-FP8-Abliterated-MLX-8bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-8bit/blob/main/docs/ko.md) |

[원본 보관소](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-Archive) · [안내서](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-Archive/blob/main/docs/ko.md)

<a id="qwen38-flash-next-fp8-abliterated-gguf"></a>

## Qwen3.8-Flash-Next · GGUF

**125B + 51B n-gram + 4B MTP · 활성 6B · 262,144 토큰** · 장문 및 여러 파일의 코드 분석, 다단계 추론, 도구 호출 · [기능과 입력 예시](README.ko.md#flash) · [평가 기록](README.ko.md#eval-flash)

| 버전 | 파일 수 | GiB | 전용 다운로드 |
|---|---:|---:|---|
| Q4_K_M | 1 | 110.946 | [Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q4_K_M](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q4_K_M/blob/main/docs/ko.md) |
| Q6_K | 1 | 156.105 | [Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q6_K](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q6_K/blob/main/docs/ko.md) |
| Q8_0 | 1 | 175.281 | [Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q8_0](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q8_0/blob/main/docs/ko.md) |

[원본 보관소](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Original-Archive) · [안내서](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Original-Archive/blob/main/docs/ko.md)

<a id="qwen38-27b-abliterated-mtp-mlx"></a>

## Qwen3.8-27B · MLX

**27B · 262,144 토큰** · 차트·영상 추론, 코드 생성, 다단계 도구 사용 · [기능과 입력 예시](README.ko.md#qwen27) · [평가 기록](README.ko.md#eval-qwen27)

| 버전 | 파일 수 | GiB | 전용 다운로드 |
|---|---:|---:|---|
| 4bit | 13 | 15.193 | [Qwen3.8-27B-Abliterated-MTP-MLX-4bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX-4bit/blob/main/docs/ko.md) |
| 6bit | 15 | 21.554 | [Qwen3.8-27B-Abliterated-MTP-MLX-6bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX-6bit/blob/main/docs/ko.md) |
| 8bit | 16 | 27.914 | [Qwen3.8-27B-Abliterated-MTP-MLX-8bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX-8bit/blob/main/docs/ko.md) |

[원본 보관소](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX-Archive) · [안내서](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX-Archive/blob/main/docs/ko.md)

<a id="qwen38-27b-abliterated-mtp-gguf"></a>

## Qwen3.8-27B · GGUF

**27B · 262,144 토큰** · 차트·영상 추론, 코드 생성, 다단계 도구 사용 · [기능과 입력 예시](README.ko.md#qwen27) · [평가 기록](README.ko.md#eval-qwen27)

| 버전 | 파일 수 | GiB | 전용 다운로드 |
|---|---:|---:|---|
| Q4_K_M | 2 | 15.897 | [Qwen3.8-27B-Abliterated-MTP-GGUF-Q4_K_M](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q4_K_M/blob/main/docs/ko.md) |
| Q4_K_S | 2 | 14.985 | [Qwen3.8-27B-Abliterated-MTP-GGUF-Q4_K_S](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q4_K_S/blob/main/docs/ko.md) |
| Q6_K | 2 | 21.142 | [Qwen3.8-27B-Abliterated-MTP-GGUF-Q6_K](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q6_K/blob/main/docs/ko.md) |
| Q8_0 | 2 | 27.218 | [Qwen3.8-27B-Abliterated-MTP-GGUF-Q8_0](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q8_0/blob/main/docs/ko.md) |

[원본 보관소](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Archive) · [안내서](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Archive/blob/main/docs/ko.md)

<a id="qwen38-27b-abliterated-mtp"></a>

## Qwen3.8-27B · Safetensors

**27B · 262,144 토큰** · 차트·영상 추론, 코드 생성, 다단계 도구 사용 · [기능과 입력 예시](README.ko.md#qwen27) · [평가 기록](README.ko.md#eval-qwen27)

| 버전 | 파일 수 | GiB | 전용 다운로드 |
|---|---:|---:|---|
| BF16 | 63 | 50.975 | [Qwen3.8-27B-Abliterated-MTP-BF16](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-BF16/blob/main/docs/ko.md) |
| FP4 | 64 | 19.166 | [Qwen3.8-27B-Abliterated-MTP-FP4](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-FP4/blob/main/docs/ko.md) |
| FP8 | 64 | 29.095 | [Qwen3.8-27B-Abliterated-MTP-FP8](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-FP8/blob/main/docs/ko.md) |
| INT4 | 64 | 18.103 | [Qwen3.8-27B-Abliterated-MTP-INT4](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-INT4/blob/main/docs/ko.md) |
| INT8 | 64 | 29.095 | [Qwen3.8-27B-Abliterated-MTP-INT8](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-INT8/blob/main/docs/ko.md) |

[원본 보관소](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-Archive) · [안내서](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-Archive/blob/main/docs/ko.md)

<a id="glm-53-flash-uncensored-mlx"></a>

## GLM-5.3-Flash · MLX

**320B · 활성 18B · 1,048,576 토큰** · 멀티모달 추론, 소프트웨어 개발, 도구 사용 계획 · [기능과 입력 예시](README.ko.md#glm-full) · [평가 기록](README.ko.md#eval-glm-full)

| 버전 | 파일 수 | GiB | 전용 다운로드 |
|---|---:|---:|---|
| 4bit | 70 | 160.848 | [GLM-5.3-Flash-Uncensored-MLX-4bit](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-MLX-4bit/blob/main/docs/ko.md) |
| 8bit | 70 | 309.855 | [GLM-5.3-Flash-Uncensored-MLX-8bit](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-MLX-8bit/blob/main/docs/ko.md) |

[원본 보관소](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-MLX-Archive) · [안내서](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-MLX-Archive/blob/main/docs/ko.md)

<a id="glm-53-flash-uncensored"></a>

## GLM-5.3-Flash · Safetensors

**320B · 활성 18B · 1,048,576 토큰** · 멀티모달 추론, 소프트웨어 개발, 도구 사용 계획 · [기능과 입력 예시](README.ko.md#glm-full) · [평가 기록](README.ko.md#eval-glm-full)

| 버전 | 파일 수 | GiB | 전용 다운로드 |
|---|---:|---:|---|
| FP8 | 70 | 305.815 | [GLM-5.3-Flash-Uncensored-FP8](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-FP8/blob/main/docs/ko.md) |
| NVFP4 | 70 | 170.162 | [GLM-5.3-Flash-Uncensored-NVFP4](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-NVFP4/blob/main/docs/ko.md) |

[원본 보관소](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-Archive) · [안내서](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-Archive/blob/main/docs/ko.md)

## GLM-5.3-Flash-Abliterated-LoRA-MLX

**LoRA r=1 · 기반 320B · 1,048,576 토큰** · GLM 어댑터 두 버전 비교 · [기능과 입력 예시](README.ko.md#glm) · [평가 기록](README.ko.md#eval-glm)

| 버전 | 파일 수 | GiB | 전용 다운로드 |
|---|---:|---:|---|
| V1 | 2 | 0.274 | [안내서](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-MLX/blob/main/docs/ko.md) |
| V2 | 2 | 0.264 | [안내서](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-MLX/blob/main/docs/ko.md) |

[원본 저장소](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-MLX) · [안내서](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-MLX/blob/main/docs/ko.md)

## GLM-5.3-Flash-Abliterated-LoRA-GGUF

**LoRA r=1 · 기반 320B · 1,048,576 토큰** · GLM 어댑터 두 버전 비교 · [기능과 입력 예시](README.ko.md#glm) · [평가 기록](README.ko.md#eval-glm)

| 버전 | 파일 수 | GiB | 전용 다운로드 |
|---|---:|---:|---|
| v1 | 1 | 0.268 | [안내서](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-GGUF/blob/main/docs/ko.md) |
| v2 | 1 | 0.258 | [안내서](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-GGUF/blob/main/docs/ko.md) |

[원본 저장소](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-GGUF) · [안내서](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-GGUF/blob/main/docs/ko.md)

## GLM-5.3-Flash-Abliterated-LoRA

**LoRA r=1 · 기반 320B · 1,048,576 토큰** · GLM 어댑터 두 버전 비교 · [기능과 입력 예시](README.ko.md#glm) · [평가 기록](README.ko.md#eval-glm)

| 버전 | 파일 수 | GiB | 전용 다운로드 |
|---|---:|---:|---|
| V1 | 2 | 0.275 | [안내서](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA/blob/main/docs/ko.md) |
| V2 | 3 | 0.265 | [안내서](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA/blob/main/docs/ko.md) |

[원본 저장소](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA) · [안내서](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA/blob/main/docs/ko.md)

<a id="spark-x25-4b-abliterixed-gguf"></a>

## Spark-X2.5-4B · GGUF

**4B · 1,048,576 토큰** · 다국어 텍스트, 번역, 추론, 코딩, 도구 호출 · [기능과 입력 예시](README.ko.md#spark) · [평가 기록](README.ko.md#eval-spark)

| 버전 | 파일 수 | GiB | 전용 다운로드 |
|---|---:|---:|---|
| Q4_K_M | 1 | 2.422 | [Spark-X2.5-4B-Abliterixed-GGUF-Q4_K_M](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Q4_K_M/blob/main/docs/ko.md) |
| Q6_K | 1 | 3.147 | [Spark-X2.5-4B-Abliterixed-GGUF-Q6_K](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Q6_K/blob/main/docs/ko.md) |
| Q8_0 | 1 | 4.075 | [Spark-X2.5-4B-Abliterixed-GGUF-Q8_0](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Q8_0/blob/main/docs/ko.md) |

[원본 보관소](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Original-Archive) · [안내서](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Original-Archive/blob/main/docs/ko.md)

<a id="mtp"></a>

## 선택형 MTP 구성 요소

MTP는 호환되는 주 모델과 함께 추측 디코딩에 사용합니다. Flash-Next GGUF는 주 모델과 같은 정밀도를 선택하세요. MLX 분할 파일 14개와 인덱스는 원래 정밀도를 유지한 통합 연구용 자료로, `--draft-model`에 직접 지정할 수 없습니다. Qwen3.8-27B GGUF 네 버전은 같은 BF16 MTP를 공유합니다.

| 버전 | 파일 수 | GiB | 전용 다운로드 |
|---|---:|---:|---|
| Qwen4-35B-A3B · GGUF Q8_0 | 1 | 1.880 | [Qwen4-35B-A3B-Uncensored-GGUF-MTP-Q8_0](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-MTP-Q8_0/blob/main/docs/ko.md) |
| Qwen3.8-27B · GGUF BF16 | 1 | 5.538 | [Qwen3.8-27B-Abliterated-MTP-GGUF-BF16](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-BF16/blob/main/docs/ko.md) |
| Qwen3.8-Flash-Next · GGUF Q4_K_M | 1 | 2.597 | [Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-MTP-Q4_K_M](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-MTP-Q4_K_M/blob/main/docs/ko.md) |
| Qwen3.8-Flash-Next · GGUF Q6_K | 1 | 3.175 | [Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-MTP-Q6_K](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-MTP-Q6_K/blob/main/docs/ko.md) |
| Qwen3.8-Flash-Next · GGUF Q8_0 | 1 | 3.858 | [Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-MTP-Q8_0](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-MTP-Q8_0/blob/main/docs/ko.md) |
| Qwen3.8-Flash-Next · MLX | 15 | 2.513 | [Qwen3.8-Flash-Next-FP8-Abliterated-MLX-MTP](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-MTP/blob/main/docs/ko.md) |

<a id="gguf-archives"></a>

<details>
<summary>이전 모델 모음</summary>

공개 보관소에는 이전 파일과 평가 결과가 남아 있습니다. 전체를 다운로드하면 여러 정밀도의 파일을 받게 됩니다. 한 버전만 필요하면 위 표에서 전용 저장소를 선택하세요.

- **Qwen4-35B-A3B**　[GGUF](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Original-Archive/blob/main/docs/ko.md) · [GGUF · 이전 버전](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Archive/blob/main/docs/ko.md) · [MLX](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-Archive/blob/main/docs/ko.md) · [Safetensors](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-Archive/blob/main/docs/ko.md)
- **Hy4 Flash**　[GGUF](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-GGUF-Original-Archive/blob/main/docs/ko.md) · [GGUF · 이전 버전](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-GGUF-Archive/blob/main/docs/ko.md) · [MLX](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-MLX-Archive/blob/main/docs/ko.md) · [Safetensors](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-Archive/blob/main/docs/ko.md)
- **Inkling 2 Mini**　[GGUF](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Archive/blob/main/docs/ko.md) · [MLX](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-Archive/blob/main/docs/ko.md)
- **LFM3-1.7B**　[GGUF](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Archive/blob/main/docs/ko.md) · [MLX](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-Archive/blob/main/docs/ko.md) · [Safetensors](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-Archive/blob/main/docs/ko.md)
- **Cua-S1 4B 0.2**　[GGUF](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Archive/blob/main/docs/ko.md) · [GGUF + MLX + BF16](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-MLX-Archive/blob/main/docs/ko.md)
- **LFM3-VL-2B**　[GGUF](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Archive/blob/main/docs/ko.md) · [MLX](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-Archive/blob/main/docs/ko.md) · [Safetensors](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-Archive/blob/main/docs/ko.md)
- **Qwen3.8-27B**　[GGUF](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Archive/blob/main/docs/ko.md) · [MLX](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX-Archive/blob/main/docs/ko.md) · [Safetensors](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-Archive/blob/main/docs/ko.md)
- **Qwen3.8-Flash-Next**　[GGUF](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Original-Archive/blob/main/docs/ko.md) · [GGUF · 이전 버전](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Archive/blob/main/docs/ko.md) · [MLX](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-Archive/blob/main/docs/ko.md)
- **GLM-5.3-Flash**　[GGUF](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Original-Archive/blob/main/docs/ko.md) · [GGUF · 이전 버전](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Archive/blob/main/docs/ko.md) · [MLX](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-MLX-Archive/blob/main/docs/ko.md) · [Safetensors](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-Archive/blob/main/docs/ko.md)
- **Spark-X2.5-4B**　[GGUF](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Original-Archive/blob/main/docs/ko.md) · [GGUF · 이전 버전](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Archive/blob/main/docs/ko.md) · [MLX](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX-Archive/blob/main/docs/ko.md) · [Safetensors](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-Archive/blob/main/docs/ko.md)

</details>
