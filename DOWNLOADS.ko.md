# 버전별 다운로드

[English](DOWNLOADS.en.md) · [简体中文](DOWNLOADS.zh-CN.md) · [繁體中文](DOWNLOADS.zh-TW.md) · [日本語](DOWNLOADS.ja.md) · [한국어](DOWNLOADS.ko.md) · [Français](DOWNLOADS.fr.md) · [Português](DOWNLOADS.pt.md)

[← 안내서](README.ko.md)

MLX는 정밀도별 저장소 하나를, GGUF는 정밀도 하나를 선택하세요. 모든 분할 파일과 해당 비전 프로젝터를 함께 저장하세요. 별도 MTP, 어댑터, 기본 형식 및 Hy4 MLX는 원본 안내서를 참고하세요. 용량에는 표시된 필수 파일이 포함되며 선택 사항인 별도 MTP는 제외됩니다. 다운로드 검증만으로 추론 호환성이 보장되지는 않습니다.

원본 모델 기준입니다. 1B는 매개변수 10억 개이며 활성 수는 토큰당 수치입니다. 컨텍스트 단위는 토큰입니다. 실제 길이와 입력 유형은 파일, 실행 환경, 메모리에 따라 달라집니다.

## Qwen4-35B-A3B-Uncensored

**35B + 20B n-gram + 2B MTP · 활성 3B · 1,048,576 토큰** · 장문 추론, 이미지·동영상 이해, 코딩 · [기능과 입력 예시](README.ko.md#qwen4) · [평가 기록](README.ko.md#eval-qwen4)

[원본 저장소](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored) · [안내서](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored/blob/main/docs/ko.md)

| 버전 | 원본 저장소 · 파일 수 | 원본 저장소 · GiB | 전용 다운로드 |
|---|---:|---:|---|
| INT4 | 60 | 42.285 | [안내서](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored/blob/main/docs/ko.md) |
| INT8 | 60 | 56.867 | [안내서](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored/blob/main/docs/ko.md) |
| NVFP4 | 60 | 43.692 | [안내서](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored/blob/main/docs/ko.md) |
| FP8 | 60 | 56.067 | [안내서](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored/blob/main/docs/ko.md) |

## Qwen4-35B-A3B-Uncensored-MLX

**35B + 20B n-gram + 2B MTP · 활성 3B · 1,048,576 토큰** · 장문 추론, 이미지·동영상 이해, 코딩 · [기능과 입력 예시](README.ko.md#qwen4) · [평가 기록](README.ko.md#eval-qwen4)

| 버전 | 원본 저장소 · 파일 수 | 원본 저장소 · GiB | 전용 다운로드 |
|---|---:|---:|---|
| 4bit | 89 | 30.885 | [Qwen4-35B-A3B-Uncensored-MLX-4bit](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-4bit/blob/main/docs/ko.md) |
| 6bit | 116 | 43.913 | [Qwen4-35B-A3B-Uncensored-MLX-6bit](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-6bit/blob/main/docs/ko.md) |
| 8bit | 186 | 56.942 | [Qwen4-35B-A3B-Uncensored-MLX-8bit](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-8bit/blob/main/docs/ko.md) |

[원본 저장소](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX) · [안내서](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX/blob/main/docs/ko.md)

## Qwen4-35B-A3B-Uncensored-GGUF

**35B + 20B n-gram + 2B MTP · 활성 3B · 1,048,576 토큰** · 장문 추론, 이미지·동영상 이해, 코딩 · [기능과 입력 예시](README.ko.md#qwen4) · [평가 기록](README.ko.md#eval-qwen4)

| 버전 | 원본 저장소 · 파일 수 | 원본 저장소 · GiB | 전용 다운로드 |
|---|---:|---:|---|
| Q4_K_M | 22 | 32.644 | [Qwen4-35B-A3B-Uncensored-GGUF-Q4_K_M](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Q4_K_M/blob/main/docs/ko.md) |
| Q6_K | 22 | 39.089 | [Qwen4-35B-A3B-Uncensored-GGUF-Q6_K](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Q6_K/blob/main/docs/ko.md) |
| Q8_0 | 22 | 46.355 | [Qwen4-35B-A3B-Uncensored-GGUF-Q8_0](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Q8_0/blob/main/docs/ko.md) |

[원본 저장소](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF) · [안내서](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF/blob/main/docs/ko.md)

## Hy4-Flash-Uncensored-MLX

**220B · 활성 12B · 1,048,576 토큰** · 이미지 이해와 긴 문서 간 추론 · [기능과 입력 예시](README.ko.md#hy4) · [평가 기록](README.ko.md#eval-hy4)

[원본 저장소](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-MLX) · [안내서](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-MLX/blob/main/docs/ko.md)

| 버전 | 원본 저장소 · 파일 수 | 원본 저장소 · GiB | 전용 다운로드 |
|---|---:|---:|---|
| 4bit | 81 | 147.627 | [안내서](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-MLX/blob/main/docs/ko.md) |
| 8bit | 109 | 219.562 | [안내서](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-MLX/blob/main/docs/ko.md) |

## Hy4-Flash-Uncensored-GGUF

**220B · 활성 12B · 1,048,576 토큰** · 이미지 이해와 긴 문서 간 추론 · [기능과 입력 예시](README.ko.md#hy4) · [평가 기록](README.ko.md#eval-hy4)

| 버전 | 원본 저장소 · 파일 수 | 원본 저장소 · GiB | 전용 다운로드 |
|---|---:|---:|---|
| Q4_K_M | 10 | 151.336 | [Hy4-Flash-Uncensored-GGUF-Q4_K_M](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-GGUF-Q4_K_M/blob/main/docs/ko.md) |
| Q8_0 | 10 | 217.803 | [Hy4-Flash-Uncensored-GGUF-Q8_0](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-GGUF-Q8_0/blob/main/docs/ko.md) |

[원본 저장소](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-GGUF) · [안내서](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-GGUF/blob/main/docs/ko.md)

## Hy4-Flash-Uncensored

**220B · 활성 12B · 1,048,576 토큰** · 이미지 이해와 긴 문서 간 추론 · [기능과 입력 예시](README.ko.md#hy4) · [평가 기록](README.ko.md#eval-hy4)

[원본 저장소](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored) · [안내서](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored/blob/main/docs/ko.md)

| 버전 | 원본 저장소 · 파일 수 | 원본 저장소 · GiB | 전용 다운로드 |
|---|---:|---:|---|
| NVFP4 | 118 | 153.633 | [안내서](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored/blob/main/docs/ko.md) |
| FP8 + BF16 | 160 | 268.679 | [안내서](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored/blob/main/docs/ko.md) |

## Hy4-Flash-Uncensored-LoRA

**LoRA r=64 · 기반 220B · 1,048,576 토큰** · Hy4 어댑터 적용 전후 응답 비교 · [기능과 입력 예시](README.ko.md#hy4-lora) · [평가 기록](README.ko.md#eval-hy4-lora)

[원본 저장소](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-LoRA) · [안내서](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-LoRA/blob/main/docs/ko.md)

| 버전 | 원본 저장소 · 파일 수 | 원본 저장소 · GiB | 전용 다운로드 |
|---|---:|---:|---|
| LoRA | 5 | 0.102 | [안내서](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-LoRA/blob/main/docs/ko.md) |

## Inkling-2-Mini-Uncensored-MLX

**26.4B · 활성 3.4B · 1,048,576 토큰** · 다국어 시각 대화, 코딩, 검색 기반 답변, 도구 호출 · [기능과 입력 예시](README.ko.md#inkling) · [평가 기록](README.ko.md#eval-inkling)

| 버전 | 원본 저장소 · 파일 수 | 원본 저장소 · GiB | 전용 다운로드 |
|---|---:|---:|---|
| 4bit | 13 | 16.105 | [Inkling-2-Mini-Uncensored-MLX-4bit](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-4bit/blob/main/docs/ko.md) |
| 6bit | 13 | 16.471 | [Inkling-2-Mini-Uncensored-MLX-6bit](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-6bit/blob/main/docs/ko.md) |
| fp8-mxfp8 | 13 | 16.791 | [Inkling-2-Mini-Uncensored-MLX-fp8-mxfp8](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-fp8-mxfp8/blob/main/docs/ko.md) |

[원본 저장소](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX) · [안내서](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX/blob/main/docs/ko.md)

## Inkling-2-Mini-Uncensored-GGUF

**26.4B · 활성 3.4B · 1,048,576 토큰** · 다국어 시각 대화, 코딩, 검색 기반 답변, 도구 호출 · [기능과 입력 예시](README.ko.md#inkling) · [평가 기록](README.ko.md#eval-inkling)

| 버전 | 원본 저장소 · 파일 수 | 원본 저장소 · GiB | 전용 다운로드 |
|---|---:|---:|---|
| Q4_K_M | 2 | 16.875 | [Inkling-2-Mini-Uncensored-GGUF-Q4_K_M](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Q4_K_M/blob/main/docs/ko.md) |
| Q6_K | 2 | 22.474 | [Inkling-2-Mini-Uncensored-GGUF-Q6_K](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Q6_K/blob/main/docs/ko.md) |
| Q8_0 | 2 | 26.507 | [Inkling-2-Mini-Uncensored-GGUF-Q8_0](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Q8_0/blob/main/docs/ko.md) |

[원본 저장소](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF) · [안내서](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF/blob/main/docs/ko.md)

## Inkling-2-Mini-Uncensored

**26.4B · 활성 3.4B · 1,048,576 토큰** · 다국어 시각 대화, 코딩, 검색 기반 답변, 도구 호출 · [기능과 입력 예시](README.ko.md#inkling) · [평가 기록](README.ko.md#eval-inkling)

[원본 저장소](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored) · [안내서](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored/blob/main/docs/ko.md)

| 버전 | 원본 저장소 · 파일 수 | 원본 저장소 · GiB | 전용 다운로드 |
|---|---:|---:|---|
| NVFP4 | 23 | 18.802 | [안내서](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored/blob/main/docs/ko.md) |

## Cua-S1 4B 0.2

**기반 4B · 262,144 토큰** · UI 요소 식별 및 후보 중 다음 동작 선택 · [기능과 입력 예시](README.ko.md#cua-s1) · [평가 기록](README.ko.md#eval-cua-s1)

| 버전 | 원본 저장소 · 파일 수 | 원본 저장소 · GiB | 전용 다운로드 |
|---|---:|---:|---|
| Transformers BF16 | 17 | 8.483 | [HF/merged-bf16](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-MLX/tree/main/HF/merged-bf16) |
| MLX/4bit | 12 | 2.851 | [cua-s1-4b-0.2-MLX-4bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-4bit/blob/main/docs/ko.md) |
| MLX/6bit | 12 | 3.830 | [cua-s1-4b-0.2-MLX-6bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-6bit/blob/main/docs/ko.md) |
| MLX/8bit | 12 | 4.809 | [cua-s1-4b-0.2-MLX-8bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-8bit/blob/main/docs/ko.md) |
| GGUF BF16 | 2 | 8.472 | [cua-s1-4b-0.2-GGUF-BF16](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-BF16/blob/main/docs/ko.md) |
| GGUF Q4_K_M | 2 | 3.179 | [cua-s1-4b-0.2-GGUF-Q4_K_M](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q4_K_M/blob/main/docs/ko.md) |
| GGUF Q6_K | 2 | 3.852 | [cua-s1-4b-0.2-GGUF-Q6_K](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q6_K/blob/main/docs/ko.md) |
| GGUF Q8_0 | 2 | 4.801 | [cua-s1-4b-0.2-GGUF-Q8_0](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q8_0/blob/main/docs/ko.md) |

[원본 저장소](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-MLX) · [안내서](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-MLX/blob/main/docs/ko.md)

## Qwen3.8-27B-CyberSecurity-LoRA

**LoRA r=16 · 기반 27B · 262,144 토큰** · 비식별 감사 로그 요약 평가 · [기능과 입력 예시](README.ko.md#cyber-lora) · [평가 기록](README.ko.md#eval-cyber-lora)

[원본 저장소](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-CyberSecurity-LoRA) · [안내서](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-CyberSecurity-LoRA/blob/main/README.ko.md)

| 버전 | 원본 저장소 · 파일 수 | 원본 저장소 · GiB | 전용 다운로드 |
|---|---:|---:|---|
| LoRA | 11 | 0.297 | [안내서](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-CyberSecurity-LoRA/blob/main/README.ko.md) |

## LFM3-1.7B-Uncensored-MLX

**1.73B · 262,144 토큰** · 기기 내 텍스트 생성, 정보 추출, 함수 호출 · [기능과 입력 예시](README.ko.md#lfm3-text) · [평가 기록](README.ko.md#eval-lfm3-text)

| 버전 | 원본 저장소 · 파일 수 | 원본 저장소 · GiB | 전용 다운로드 |
|---|---:|---:|---|
| 6bit | 8 | 1.325 | [LFM3-1.7B-Uncensored-MLX-6bit](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-6bit/blob/main/docs/ko.md) |
| 8bit | 8 | 1.728 | [LFM3-1.7B-Uncensored-MLX-8bit](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-8bit/blob/main/docs/ko.md) |
| BF16 | 8 | 3.237 | [LFM3-1.7B-Uncensored-MLX-BF16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-BF16/blob/main/docs/ko.md) |
| 4bit | 19 | 0.923 | [LFM3-1.7B-Uncensored-MLX-4bit](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-4bit/blob/main/docs/ko.md) |

[원본 저장소](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX) · [안내서](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX/blob/main/docs/ko.md)

## LFM3-1.7B-Uncensored

**1.73B · 262,144 토큰** · 기기 내 텍스트 생성, 정보 추출, 함수 호출 · [기능과 입력 예시](README.ko.md#lfm3-text) · [평가 기록](README.ko.md#eval-lfm3-text)

[원본 저장소](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored) · [안내서](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored/blob/main/docs/ko.md)

| 버전 | 원본 저장소 · 파일 수 | 원본 저장소 · GiB | 전용 다운로드 |
|---|---:|---:|---|
| FP8 | 7 | 1.872 | [안내서](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored/blob/main/docs/ko.md) |
| Int4 | 7 | 1.210 | [안내서](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored/blob/main/docs/ko.md) |
| Int8 | 7 | 2.093 | [안내서](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored/blob/main/docs/ko.md) |
| NVFP4 | 7 | 1.566 | [안내서](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored/blob/main/docs/ko.md) |
| BF16 | 19 | 3.237 | [안내서](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored/blob/main/docs/ko.md) |

## LFM3-1.7B-Uncensored-GGUF

**1.73B · 262,144 토큰** · 기기 내 텍스트 생성, 정보 추출, 함수 호출 · [기능과 입력 예시](README.ko.md#lfm3-text) · [평가 기록](README.ko.md#eval-lfm3-text)

| 버전 | 원본 저장소 · 파일 수 | 원본 저장소 · GiB | 전용 다운로드 |
|---|---:|---:|---|
| BF16 | 1 | 3.229 | [LFM3-1.7B-Uncensored-GGUF-BF16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-BF16/blob/main/docs/ko.md) |
| F16 | 1 | 3.229 | [LFM3-1.7B-Uncensored-GGUF-F16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-F16/blob/main/docs/ko.md) |
| Q4_K_M | 1 | 1.024 | [LFM3-1.7B-Uncensored-GGUF-Q4_K_M](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Q4_K_M/blob/main/docs/ko.md) |
| Q6_K | 1 | 1.330 | [LFM3-1.7B-Uncensored-GGUF-Q6_K](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Q6_K/blob/main/docs/ko.md) |
| Q8_0 | 1 | 1.719 | [LFM3-1.7B-Uncensored-GGUF-Q8_0](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Q8_0/blob/main/docs/ko.md) |

[원본 저장소](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF) · [안내서](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF/blob/main/docs/ko.md)

## GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF

**320B · 활성 18B · 1,048,576 토큰** · 멀티모달 추론, 소프트웨어 개발, 도구 사용 계획 · [기능과 입력 예시](README.ko.md#glm-full) · [평가 기록](README.ko.md#eval-glm-full)

| 버전 | 원본 저장소 · 파일 수 | 원본 저장소 · GiB | 전용 다운로드 |
|---|---:|---:|---|
| Q4 | 1 | 127.659 | [GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q4](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q4/blob/main/docs/ko.md) |
| Q6 | 1 | 218.759 | [GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q6](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q6/blob/main/docs/ko.md) |
| Q8_0 | 1 | 310.318 | [GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q8_0](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q8_0/blob/main/docs/ko.md) |

[원본 저장소](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF) · [안내서](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF/blob/main/docs/ko.md)

## LFM3-VL-2B-Uncensored-MLX

**1.92B · 128,000 토큰** · 기기 내 이미지·영상 이해, 차트 읽기, 물체 위치 파악 · [기능과 입력 예시](README.ko.md#lfm3-vl) · [평가 기록](README.ko.md#eval-lfm3-vl)

| 버전 | 원본 저장소 · 파일 수 | 원본 저장소 · GiB | 전용 다운로드 |
|---|---:|---:|---|
| 6bit | 8 | 1.678 | [LFM3-VL-2B-Uncensored-MLX-6bit](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-6bit/blob/main/docs/ko.md) |
| 8bit | 8 | 2.081 | [LFM3-VL-2B-Uncensored-MLX-8bit](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-8bit/blob/main/docs/ko.md) |
| BF16 | 8 | 3.590 | [LFM3-VL-2B-Uncensored-MLX-BF16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-BF16/blob/main/docs/ko.md) |
| 4bit | 19 | 1.276 | [LFM3-VL-2B-Uncensored-MLX-4bit](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-4bit/blob/main/docs/ko.md) |

[원본 저장소](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX) · [안내서](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX/blob/main/docs/ko.md)

## LFM3-VL-2B-Uncensored

**1.92B · 128,000 토큰** · 기기 내 이미지·영상 이해, 차트 읽기, 물체 위치 파악 · [기능과 입력 예시](README.ko.md#lfm3-vl) · [평가 기록](README.ko.md#eval-lfm3-vl)

[원본 저장소](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored) · [안내서](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored/blob/main/docs/ko.md)

| 버전 | 원본 저장소 · 파일 수 | 원본 저장소 · GiB | 전용 다운로드 |
|---|---:|---:|---|
| FP8 | 8 | 2.428 | [안내서](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored/blob/main/docs/ko.md) |
| Int4 | 8 | 1.865 | [안내서](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored/blob/main/docs/ko.md) |
| Int8 | 8 | 2.446 | [안내서](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored/blob/main/docs/ko.md) |
| NVFP4 | 8 | 1.919 | [안내서](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored/blob/main/docs/ko.md) |
| BF16 | 19 | 3.590 | [안내서](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored/blob/main/docs/ko.md) |

## LFM3-VL-2B-Uncensored-GGUF

**1.92B · 128,000 토큰** · 기기 내 이미지·영상 이해, 차트 읽기, 물체 위치 파악 · [기능과 입력 예시](README.ko.md#lfm3-vl) · [평가 기록](README.ko.md#eval-lfm3-vl)

| 버전 | 원본 저장소 · 파일 수 | 원본 저장소 · GiB | 전용 다운로드 |
|---|---:|---:|---|
| BF16 | 2 | 3.582 | [LFM3-VL-2B-Uncensored-GGUF-BF16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-BF16/blob/main/docs/ko.md) |
| F16 | 2 | 3.582 | [LFM3-VL-2B-Uncensored-GGUF-F16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-F16/blob/main/docs/ko.md) |
| Q4_K_M | 2 | 1.377 | [LFM3-VL-2B-Uncensored-GGUF-Q4_K_M](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Q4_K_M/blob/main/docs/ko.md) |
| Q6_K | 2 | 1.683 | [LFM3-VL-2B-Uncensored-GGUF-Q6_K](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Q6_K/blob/main/docs/ko.md) |
| Q8_0 | 2 | 2.072 | [LFM3-VL-2B-Uncensored-GGUF-Q8_0](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Q8_0/blob/main/docs/ko.md) |

[원본 저장소](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF) · [안내서](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF/blob/main/docs/ko.md)

## Spark-X2.5-4B-Abliterixed-MLX

**4B · 1,048,576 토큰** · 다국어 텍스트, 번역, 추론, 코딩, 도구 호출 · [기능과 입력 예시](README.ko.md#spark) · [평가 기록](README.ko.md#eval-spark)

| 버전 | 원본 저장소 · 파일 수 | 원본 저장소 · GiB | 전용 다운로드 |
|---|---:|---:|---|
| 4bit | 16 | 2.613 | [Spark-X2.5-4B-Abliterixed-MLX-4bit](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX-4bit/blob/main/docs/ko.md) |
| 6bit | 16 | 3.493 | [Spark-X2.5-4B-Abliterixed-MLX-6bit](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX-6bit/blob/main/docs/ko.md) |
| 8bit | 16 | 4.372 | [Spark-X2.5-4B-Abliterixed-MLX-8bit](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX-8bit/blob/main/docs/ko.md) |

[원본 저장소](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX) · [안내서](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX/blob/main/docs/ko.md)

## Spark-X2.5-4B-Abliterixed

**4B · 1,048,576 토큰** · 다국어 텍스트, 번역, 추론, 코딩, 도구 호출 · [기능과 입력 예시](README.ko.md#spark) · [평가 기록](README.ko.md#eval-spark)

[원본 저장소](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed) · [안내서](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed/blob/main/docs/ko.md)

| 버전 | 원본 저장소 · 파일 수 | 원본 저장소 · GiB | 전용 다운로드 |
|---|---:|---:|---|
| BF16 | 14 | 7.669 | [안내서](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed/blob/main/docs/ko.md) |
| FP8 | 16 | 4.154 | [안내서](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed/blob/main/docs/ko.md) |
| NVFP4 | 16 | 2.613 | [안내서](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed/blob/main/docs/ko.md) |

## Qwen3.8-Flash-Next-FP8-Abliterated-MLX

**125B + 51B n-gram + 4B MTP · 활성 6B · 262,144 토큰** · 장문 및 여러 파일의 코드 분석, 다단계 추론, 도구 호출 · [기능과 입력 예시](README.ko.md#flash) · [평가 기록](README.ko.md#eval-flash)

| 버전 | 원본 저장소 · 파일 수 | 원본 저장소 · GiB | 전용 다운로드 |
|---|---:|---:|---|
| 4bit | 286 | 162.139 | [Qwen3.8-Flash-Next-FP8-Abliterated-MLX-4bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-4bit/blob/main/docs/ko.md) |
| 6bit | 285 | 191.401 | [Qwen3.8-Flash-Next-FP8-Abliterated-MLX-6bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-6bit/blob/main/docs/ko.md) |
| 8bit | 286 | 220.662 | [Qwen3.8-Flash-Next-FP8-Abliterated-MLX-8bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-8bit/blob/main/docs/ko.md) |

[원본 저장소](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX) · [안내서](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX/blob/main/docs/ko.md)

## Qwen3.8-Flash-Next-FP8-Abliterated-GGUF

**125B + 51B n-gram + 4B MTP · 활성 6B · 262,144 토큰** · 장문 및 여러 파일의 코드 분석, 다단계 추론, 도구 호출 · [기능과 입력 예시](README.ko.md#flash) · [평가 기록](README.ko.md#eval-flash)

| 버전 | 원본 저장소 · 파일 수 | 원본 저장소 · GiB | 전용 다운로드 |
|---|---:|---:|---|
| Q4_K_M | 1 | 110.946 | [Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q4_K_M](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q4_K_M/blob/main/docs/ko.md) |
| Q6_K | 1 | 156.105 | [Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q6_K](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q6_K/blob/main/docs/ko.md) |
| Q8_0 | 1 | 175.281 | [Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q8_0](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q8_0/blob/main/docs/ko.md) |

[원본 저장소](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF) · [안내서](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF/blob/main/docs/ko.md)

## Qwen3.8-27B-Abliterated-MTP-MLX

**27B · 262,144 토큰** · 차트·영상 추론, 코드 생성, 다단계 도구 사용 · [기능과 입력 예시](README.ko.md#qwen27) · [평가 기록](README.ko.md#eval-qwen27)

| 버전 | 원본 저장소 · 파일 수 | 원본 저장소 · GiB | 전용 다운로드 |
|---|---:|---:|---|
| 4bit | 14 | 15.193 | [Qwen3.8-27B-Abliterated-MTP-MLX-4bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX-4bit/blob/main/docs/ko.md) |
| 6bit | 16 | 21.554 | [Qwen3.8-27B-Abliterated-MTP-MLX-6bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX-6bit/blob/main/docs/ko.md) |
| 8bit | 17 | 27.914 | [Qwen3.8-27B-Abliterated-MTP-MLX-8bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX-8bit/blob/main/docs/ko.md) |

[원본 저장소](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX) · [안내서](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX/blob/main/docs/ko.md)

## Qwen3.8-27B-Abliterated-MTP-GGUF

**27B · 262,144 토큰** · 차트·영상 추론, 코드 생성, 다단계 도구 사용 · [기능과 입력 예시](README.ko.md#qwen27) · [평가 기록](README.ko.md#eval-qwen27)

| 버전 | 원본 저장소 · 파일 수 | 원본 저장소 · GiB | 전용 다운로드 |
|---|---:|---:|---|
| Q4_K_M | 2 | 15.897 | [Qwen3.8-27B-Abliterated-MTP-GGUF-Q4_K_M](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q4_K_M/blob/main/docs/ko.md) |
| Q4_K_S | 2 | 14.985 | [Qwen3.8-27B-Abliterated-MTP-GGUF-Q4_K_S](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q4_K_S/blob/main/docs/ko.md) |
| Q6_K | 2 | 21.142 | [Qwen3.8-27B-Abliterated-MTP-GGUF-Q6_K](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q6_K/blob/main/docs/ko.md) |
| Q8_0 | 2 | 27.218 | [Qwen3.8-27B-Abliterated-MTP-GGUF-Q8_0](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q8_0/blob/main/docs/ko.md) |

[원본 저장소](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF) · [안내서](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF/blob/main/docs/ko.md)

## Qwen3.8-27B-Abliterated-MTP

**27B · 262,144 토큰** · 차트·영상 추론, 코드 생성, 다단계 도구 사용 · [기능과 입력 예시](README.ko.md#qwen27) · [평가 기록](README.ko.md#eval-qwen27)

[원본 저장소](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP) · [안내서](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP/blob/main/docs/ko.md)

| 버전 | 원본 저장소 · 파일 수 | 원본 저장소 · GiB | 전용 다운로드 |
|---|---:|---:|---|
| BF16 | 63 | 50.975 | [안내서](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP/blob/main/docs/ko.md) |
| FP4 | 64 | 19.166 | [안내서](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP/blob/main/docs/ko.md) |
| FP8 | 64 | 29.095 | [안내서](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP/blob/main/docs/ko.md) |
| INT4 | 64 | 18.103 | [안내서](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP/blob/main/docs/ko.md) |
| INT8 | 64 | 29.095 | [안내서](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP/blob/main/docs/ko.md) |

## GLM-5.3-Flash-Uncensored-MLX

**320B · 활성 18B · 1,048,576 토큰** · 멀티모달 추론, 소프트웨어 개발, 도구 사용 계획 · [기능과 입력 예시](README.ko.md#glm-full) · [평가 기록](README.ko.md#eval-glm-full)

| 버전 | 원본 저장소 · 파일 수 | 원본 저장소 · GiB | 전용 다운로드 |
|---|---:|---:|---|
| 4bit | 77 | 160.848 | [GLM-5.3-Flash-Uncensored-MLX-4bit](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-MLX-4bit/blob/main/docs/ko.md) |
| 8bit | 77 | 309.855 | [GLM-5.3-Flash-Uncensored-MLX-8bit](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-MLX-8bit/blob/main/docs/ko.md) |

[원본 저장소](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-MLX) · [안내서](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-MLX/blob/main/docs/ko.md)

## GLM-5.3-Flash-Uncensored

**320B · 활성 18B · 1,048,576 토큰** · 멀티모달 추론, 소프트웨어 개발, 도구 사용 계획 · [기능과 입력 예시](README.ko.md#glm-full) · [평가 기록](README.ko.md#eval-glm-full)

[원본 저장소](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored) · [안내서](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored/blob/main/docs/ko.md)

| 버전 | 원본 저장소 · 파일 수 | 원본 저장소 · GiB | 전용 다운로드 |
|---|---:|---:|---|
| FP8 | 76 | 305.815 | [안내서](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored/blob/main/docs/ko.md) |
| NVFP4 | 76 | 170.162 | [안내서](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored/blob/main/docs/ko.md) |

## GLM-5.3-Flash-Abliterated-LoRA-MLX

**LoRA r=1 · 기반 320B · 1,048,576 토큰** · GLM 어댑터 두 버전 비교 · [기능과 입력 예시](README.ko.md#glm) · [평가 기록](README.ko.md#eval-glm)

[원본 저장소](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-MLX) · [안내서](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-MLX/blob/main/docs/ko.md)

| 버전 | 원본 저장소 · 파일 수 | 원본 저장소 · GiB | 전용 다운로드 |
|---|---:|---:|---|
| V1 | 2 | 0.274 | [안내서](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-MLX/blob/main/docs/ko.md) |
| V2 | 2 | 0.264 | [안내서](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-MLX/blob/main/docs/ko.md) |

## GLM-5.3-Flash-Abliterated-LoRA-GGUF

**LoRA r=1 · 기반 320B · 1,048,576 토큰** · GLM 어댑터 두 버전 비교 · [기능과 입력 예시](README.ko.md#glm) · [평가 기록](README.ko.md#eval-glm)

[원본 저장소](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-GGUF) · [안내서](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-GGUF/blob/main/docs/ko.md)

| 버전 | 원본 저장소 · 파일 수 | 원본 저장소 · GiB | 전용 다운로드 |
|---|---:|---:|---|
| v1 | 1 | 0.268 | [안내서](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-GGUF/blob/main/docs/ko.md) |
| v2 | 1 | 0.258 | [안내서](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-GGUF/blob/main/docs/ko.md) |

## GLM-5.3-Flash-Abliterated-LoRA

**LoRA r=1 · 기반 320B · 1,048,576 토큰** · GLM 어댑터 두 버전 비교 · [기능과 입력 예시](README.ko.md#glm) · [평가 기록](README.ko.md#eval-glm)

[원본 저장소](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA) · [안내서](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA/blob/main/docs/ko.md)

| 버전 | 원본 저장소 · 파일 수 | 원본 저장소 · GiB | 전용 다운로드 |
|---|---:|---:|---|
| V1 | 2 | 0.275 | [안내서](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA/blob/main/docs/ko.md) |
| V2 | 3 | 0.265 | [안내서](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA/blob/main/docs/ko.md) |

## Spark-X2.5-4B-Abliterixed-GGUF

**4B · 1,048,576 토큰** · 다국어 텍스트, 번역, 추론, 코딩, 도구 호출 · [기능과 입력 예시](README.ko.md#spark) · [평가 기록](README.ko.md#eval-spark)

| 버전 | 원본 저장소 · 파일 수 | 원본 저장소 · GiB | 전용 다운로드 |
|---|---:|---:|---|
| Q4_K_M | 1 | 2.422 | [Spark-X2.5-4B-Abliterixed-GGUF-Q4_K_M](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Q4_K_M/blob/main/docs/ko.md) |
| Q6_K | 1 | 3.147 | [Spark-X2.5-4B-Abliterixed-GGUF-Q6_K](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Q6_K/blob/main/docs/ko.md) |
| Q8_0 | 1 | 4.075 | [Spark-X2.5-4B-Abliterixed-GGUF-Q8_0](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Q8_0/blob/main/docs/ko.md) |

[원본 저장소](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF) · [안내서](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF/blob/main/docs/ko.md)

<a id="gguf-archives"></a>

<details>
<summary>GGUF 보관용 저장소</summary>

각 보관용 저장소에는 여러 양자화 버전이 있습니다. 저장소 전체를 다운로드하면 모든 버전을 받게 됩니다. 한 가지 버전만 필요하면 위 표에서 해당 버전의 전용 저장소를 선택하세요.

[Qwen4-35B-A3B](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Archive/blob/main/docs/ko.md) · [Hy4 Flash](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-GGUF-Archive/blob/main/docs/ko.md) · [Qwen3.8-Flash-Next](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Archive/blob/main/docs/ko.md) · [GLM-5.3-Flash Uncensored](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Archive/blob/main/docs/ko.md) · [Spark-X2.5-4B](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Archive/blob/main/docs/ko.md)

</details>
