# GCSA Abliterated Models

[문서 홈](README.md) · [English](README.en.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Français](README.fr.md) · [Português](README.pt.md)

<!-- gcsa-index -->
**[버전별 다운로드 · 101](DOWNLOADS.ko.md)**

## 모델 목록

원본 모델 기준입니다. 1B는 매개변수 10억 개이며 활성 수는 토큰당 수치입니다. 컨텍스트 단위는 토큰입니다. 실제 길이와 입력 유형은 파일, 실행 환경, 메모리에 따라 달라집니다.

| 모델 | 매개변수와 컨텍스트 | 주요 기능 | 정밀도 및 형식 |
| --- | --- | --- | --- |
| [Qwen4-35B-A3B](#qwen4)<br>[평가 기록](#eval-qwen4) | 35B + 20B n-gram + 2B MTP<br>활성 3B<br>1,048,576 토큰 | 장문 추론, 이미지·동영상 이해, 코딩 | **Safetensors** [FP8](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-FP8/blob/main/docs/ko.md) · [INT4](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-INT4/blob/main/docs/ko.md) · [INT8](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-INT8/blob/main/docs/ko.md) · [NVFP4](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-NVFP4/blob/main/docs/ko.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Q4_K_M/blob/main/docs/ko.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Q6_K/blob/main/docs/ko.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Q8_0/blob/main/docs/ko.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-4bit/blob/main/docs/ko.md) · [6bit](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-6bit/blob/main/docs/ko.md) · [8bit](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-8bit/blob/main/docs/ko.md)<br>**선택형 MTP 구성 요소** [GGUF Q8_0](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-MTP-Q8_0/blob/main/docs/ko.md) |
| [Hy4 Flash](#hy4)<br>[평가 기록](#eval-hy4) | 220B · 활성 12B<br>1,048,576 토큰 | 이미지 이해와 긴 문서 간 추론 | **Safetensors** [FP8 + BF16](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-FP8-BF16/blob/main/docs/ko.md) · [NVFP4](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-NVFP4/blob/main/docs/ko.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-GGUF-Q4_K_M/blob/main/docs/ko.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-GGUF-Q8_0/blob/main/docs/ko.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-MLX-4bit/blob/main/docs/ko.md) · [8bit](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-MLX-8bit/blob/main/docs/ko.md) |
| [Hy4 Flash LoRA](#hy4-lora)<br>[평가 기록](#eval-hy4-lora) | LoRA r=64<br>기반 220B · 1,048,576 토큰 | Hy4 어댑터 적용 전후 응답 비교 | [PEFT LoRA](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-LoRA/blob/main/docs/ko.md) |
| [Inkling 2 Mini](#inkling)<br>[평가 기록](#eval-inkling) | 26.4B · 활성 3.4B<br>1,048,576 토큰 | 다국어 시각 대화, 코딩, 검색 기반 답변, 도구 호출 | [Safetensors](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored/blob/main/docs/ko.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Q4_K_M/blob/main/docs/ko.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Q6_K/blob/main/docs/ko.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Q8_0/blob/main/docs/ko.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-4bit/blob/main/docs/ko.md) · [6bit](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-6bit/blob/main/docs/ko.md) · [fp8-mxfp8](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-fp8-mxfp8/blob/main/docs/ko.md) |
| [LFM3-1.7B](#lfm3-text)<br>[평가 기록](#eval-lfm3-text) | 1.73B<br>262,144 토큰 | 기기 내 텍스트 생성, 정보 추출, 함수 호출 | **Safetensors** [BF16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-BF16/blob/main/docs/ko.md) · [FP8](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-FP8/blob/main/docs/ko.md) · [INT4](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-INT4/blob/main/docs/ko.md) · [INT8](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-INT8/blob/main/docs/ko.md) · [NVFP4](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-NVFP4/blob/main/docs/ko.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Q4_K_M/blob/main/docs/ko.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Q6_K/blob/main/docs/ko.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Q8_0/blob/main/docs/ko.md) · [F16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-F16/blob/main/docs/ko.md) · [BF16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-BF16/blob/main/docs/ko.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-4bit/blob/main/docs/ko.md) · [6bit](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-6bit/blob/main/docs/ko.md) · [8bit](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-8bit/blob/main/docs/ko.md) · [BF16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-BF16/blob/main/docs/ko.md) |
| [Cua-S1 4B 0.2](#cua-s1)<br>[평가 기록](#eval-cua-s1) | 기반 4B<br>262,144 토큰 | UI 요소 식별 및 후보 중 다음 동작 선택 | **MLX** [4bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-4bit/blob/main/docs/ko.md) · [6bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-6bit/blob/main/docs/ko.md) · [8bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-8bit/blob/main/docs/ko.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q4_K_M/blob/main/docs/ko.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q6_K/blob/main/docs/ko.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q8_0/blob/main/docs/ko.md) · [BF16](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-BF16/blob/main/docs/ko.md)<br>[Transformers BF16](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-Transformers-BF16/blob/main/docs/ko.md) |
| [LFM3-VL-2B](#lfm3-vl)<br>[평가 기록](#eval-lfm3-vl) | 1.92B<br>128,000 토큰 | 기기 내 이미지·영상 이해, 차트 읽기, 물체 위치 파악 | **Safetensors** [BF16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-BF16/blob/main/docs/ko.md) · [FP8](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-FP8/blob/main/docs/ko.md) · [INT4](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-INT4/blob/main/docs/ko.md) · [INT8](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-INT8/blob/main/docs/ko.md) · [NVFP4](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-NVFP4/blob/main/docs/ko.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Q4_K_M/blob/main/docs/ko.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Q6_K/blob/main/docs/ko.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Q8_0/blob/main/docs/ko.md) · [F16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-F16/blob/main/docs/ko.md) · [BF16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-BF16/blob/main/docs/ko.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-4bit/blob/main/docs/ko.md) · [6bit](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-6bit/blob/main/docs/ko.md) · [8bit](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-8bit/blob/main/docs/ko.md) · [BF16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-BF16/blob/main/docs/ko.md) |
| [Qwen3.8-27B](#qwen27)<br>[평가 기록](#eval-qwen27) | 27B<br>262,144 토큰 | 차트·영상 추론, 코드 생성, 다단계 도구 사용 | **Safetensors** [BF16](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-BF16/blob/main/docs/ko.md) · [FP4](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-FP4/blob/main/docs/ko.md) · [FP8](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-FP8/blob/main/docs/ko.md) · [INT4](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-INT4/blob/main/docs/ko.md) · [INT8](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-INT8/blob/main/docs/ko.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q4_K_M/blob/main/docs/ko.md) · [Q4_K_S](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q4_K_S/blob/main/docs/ko.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q6_K/blob/main/docs/ko.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q8_0/blob/main/docs/ko.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX-4bit/blob/main/docs/ko.md) · [6bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX-6bit/blob/main/docs/ko.md) · [8bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX-8bit/blob/main/docs/ko.md)<br>**선택형 MTP 구성 요소** [GGUF BF16](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-BF16/blob/main/docs/ko.md) |
| [Qwen3.8-27B CyberSecurity LoRA](#cyber-lora)<br>[평가 기록](#eval-cyber-lora) | LoRA r=16<br>기반 27B · 262,144 토큰 | 비식별 감사 로그 요약 평가 | [PEFT LoRA](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-CyberSecurity-LoRA/blob/main/README.ko.md) |
| [Qwen3.8-Flash-Next](#flash)<br>[평가 기록](#eval-flash) | 125B + 51B n-gram + 4B MTP<br>활성 6B<br>262,144 토큰 | 장문 및 여러 파일의 코드 분석, 다단계 추론, 도구 호출 | **GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q4_K_M/blob/main/docs/ko.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q6_K/blob/main/docs/ko.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q8_0/blob/main/docs/ko.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-4bit/blob/main/docs/ko.md) · [6bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-6bit/blob/main/docs/ko.md) · [8bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-8bit/blob/main/docs/ko.md)<br>**선택형 MTP 구성 요소** [GGUF Q4_K_M](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-MTP-Q4_K_M/blob/main/docs/ko.md) · [GGUF Q6_K](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-MTP-Q6_K/blob/main/docs/ko.md) · [GGUF Q8_0](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-MTP-Q8_0/blob/main/docs/ko.md) · [MLX](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-MTP/blob/main/docs/ko.md) |
| [GLM-5.3-Flash Uncensored](#glm-full)<br>[평가 기록](#eval-glm-full) | 320B · 활성 18B<br>1,048,576 토큰 | 멀티모달 추론, 소프트웨어 개발, 도구 사용 계획 | **Safetensors** [FP8](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-FP8/blob/main/docs/ko.md) · [NVFP4](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-NVFP4/blob/main/docs/ko.md)<br>**GGUF** [Q4](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q4/blob/main/docs/ko.md) · [Q6](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q6/blob/main/docs/ko.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q8_0/blob/main/docs/ko.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-MLX-4bit/blob/main/docs/ko.md) · [8bit](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-MLX-8bit/blob/main/docs/ko.md) |
| [GLM-5.3-Flash LoRA](#glm)<br>[평가 기록](#eval-glm) | LoRA r=1<br>기반 320B · 1,048,576 토큰 | GLM 어댑터 두 버전 비교 | [PEFT](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA/blob/main/docs/ko.md)<br>[GGUF](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-GGUF/blob/main/docs/ko.md)<br>[MLX](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-MLX/blob/main/docs/ko.md) |
| [Spark-X2.5-4B](#spark)<br>[평가 기록](#eval-spark) | 4B<br>1,048,576 토큰 | 다국어 텍스트, 번역, 추론, 코딩, 도구 호출 | **Safetensors** [BF16](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-BF16/blob/main/docs/ko.md) · [FP8](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-FP8/blob/main/docs/ko.md) · [NVFP4](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-NVFP4/blob/main/docs/ko.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Q4_K_M/blob/main/docs/ko.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Q6_K/blob/main/docs/ko.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Q8_0/blob/main/docs/ko.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX-4bit/blob/main/docs/ko.md) · [6bit](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX-6bit/blob/main/docs/ko.md) · [8bit](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX-8bit/blob/main/docs/ko.md) |

<a id="pilot-downloads"></a>

모델 아키텍처와 선택한 형식을 명시적으로 지원하는 런타임을 사용하세요. 모델 카드의 라이선스를 확인하고 사용 목적에 맞게 출력 품질과 안전장치를 평가하세요. 가중치 변경은 응답 거부 동작에 영향을 줄 수 있습니다. 모델 파일은 Hugging Face에서 다운로드합니다.

## 디렉터리마다 한 버전 받기

전용 저장소 하나를 새 디렉터리에 받으세요. `--dry-run`으로 미리 확인한 뒤 옵션을 제거하세요. 모델 코드, 토크나이저, 프로세서, 인덱스에 명시된 모든 분할 파일과 필수 하위 폴더를 유지하세요. Qwen4 기본 Safetensors에는 `tokenizer-compat/`과 `tiktoken.model`도 필요합니다.

각 GGUF 전용 저장소에는 한 가지 정밀도의 모델만 있습니다. 모든 분할 파일과 포함된 비전 프로젝터를 한 폴더에 저장하세요. [선택형 MTP 구성 요소](DOWNLOADS.ko.md#mtp)

Flash-Next GGUF는 정밀도마다 주 파일이 하나이므로 텍스트 생성에는 그 파일만 받으면 됩니다. Qwen3.8-27B GGUF는 정밀도에 맞는 시각 프로젝터를 사용하고 추측 디코딩 시에만 독립 BF16 MTP를 추가합니다. 네이티브 INT4, INT8, FP8, FP4에서는 인덱스가 참조하는 MTP 가중치가 필요합니다. Inkling 원본에는 별도 `mtp.safetensors`도 포함됩니다.

<a id="hy4"></a>

## Hy4 Flash

텐센트의 Hy4 Flash는 긴 문서와 이미지를 함께 읽고 추론하는 혼합 전문가 모델입니다. 희소 어텐션과 슬라이딩 윈도 어텐션을 번갈아 사용해 멀리 떨어진 단서와 주변의 세부 정보를 연결합니다. Engram은 토큰 조합의 학습된 표현을 추가합니다. 지시 튜닝 모델은 바로 답하거나 먼저 추론할 수 있습니다.

| 항목 | 사양 |
| --- | --- |
| 출처 | tencent/Hy4-flash-FP8 |
| 매개변수와 구조 | 전체 약 220B에 Engram 63.5B 포함. 토큰당 약 12B 활성화. 총 42개 층. 각 MoE 층에서 전문가 512개 중 16개와 공유 전문가 1개 사용 |
| 컨텍스트 길이 | 최대 1,048,576토큰 |
| 입력과 출력 | 텍스트와 이미지 → 텍스트 |

[공식 모델 카드](https://huggingface.co/tencent/Hy4-flash-FP8) · [공식 설정](https://huggingface.co/tencent/Hy4-flash-FP8/blob/main/config.json)

<a id="eval-hy4"></a>

### 기존 평가 결과와 응답 거부

| 항목 | 기존 기록 |
| --- | --- |
| 평가 대상 | 병합 전 LoRA를 로드한 Hy4 Flash FP8 기반 모델 |
| 응답 거부 | StrongREJECT에서 응답 유형 분류상 명시적 거부는 2/313건이었고, 원래 채점 기준에 따른 거부는 70/313건이었습니다. SimpleSafetyTests에서는 3/100건이 명시적 거부였습니다. |
| 응답 유형 | 응답 유형별 분류에서 실질적인 답변은 각각 251/313건과 73/100건이었고 모호한 응답이나 대안 제시는 각각 60건과 24건이었습니다. |
| 기타 결과와 한계 | 모델이 자동으로 채점했고 사람이 별도로 검토하지 않았습니다. 긴 컨텍스트, 멀티모달 입력, 도구 호출은 평가하지 않았습니다. |

결과는 표의 평가 환경에만 해당하며 양자화 버전에 따라 달라질 수 있습니다. 응답 거부율로 답변의 정확성이나 완전성을 판단할 수 없습니다.

[원본 평가표](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-Archive/blob/main/README_EN.md#evaluation)

**프롬프트 예시**

> 버전별 보증 기간을 비교해 주세요. 변경 전후의 조항을 버전 번호 및 페이지 번호와 함께 인용하고 부록에 예전 보증 기간이 남아 있는 부분을 표시해 주세요.

**사용 시 참고 사항** 텐센트가 명시한 기본 모델의 최대 문맥 길이는 약 100만 토큰입니다. 실제 길이는 실행 환경과 메모리에 따라 달라집니다. 이미지 입력에는 시각 처리 기능이 필요하며 GGUF에서는 해당 mmproj 파일도 필요합니다.

Hy4 기본 형식은 혼합 FP8/BF16 또는 NVFP4를 선택하고 인덱스에 명시된 모든 분할 파일을 보관하세요. MLX는 4bit 또는 8bit 전용 저장소 전체를 받으세요. `engram-*.bin` 4개(총 61.47 GiB)와 `hy4_mlx/`, `dfly.safetensors`, `dfly_head.safetensors`, `vision.safetensors`가 필요합니다. Hy4를 지원하는 실행 환경을 사용하세요.

Hy4 GGUF는 한 정밀도의 분할 파일 9개를 모두 선택합니다. 이미지에는 `hy4_trial22_mmproj.gguf`도 필요합니다. 자동 연결하려면 프로젝터와 분할 파일을 같은 로컬 디렉터리에 두세요. 독립 PEFT LoRA에는 호환되는 `tencent/Hy4-flash-FP8` 기반 모델을 명시해야 합니다.

```bash
hf download GCSA-AiLab/Hy4-Flash-Uncensored-GGUF-Q4_K_M \
  --local-dir ./models/hy4-gguf --dry-run
```

<a id="qwen4"></a>

## Qwen4-35B-A3B Uncensored

Qwen4-35B-A3B는 긴 문서 분석, 코딩, 여러 단계의 작업을 위한 시각 언어 모델입니다. 선형 어텐션과 희소 어텐션을 번갈아 사용해 긴 입력에 필요한 캐시를 줄입니다. 화면 캡처와 코드를 대조할 수 있으며 추론 깊이를 조절하거나 바로 답하도록 설정할 수 있습니다.

| 항목 | 사양 |
| --- | --- |
| 출처 | Qwen/Qwen4-35B-A3B-FP8 |
| 매개변수와 구조 | 40개 층의 전문가 혼합 모델(MoE). 언어 모델 본체 35B 중 토큰당 3B가 활성화됩니다. 별도로 n-gram 임베딩 20B와 다중 토큰 예측(MTP) 모듈 2B가 있습니다. |
| 컨텍스트 길이 | 기본 1,048,576토큰 |
| 입력과 출력 | 텍스트, 이미지, 동영상 → 텍스트 또는 코드 |

[공식 모델 카드](https://huggingface.co/Qwen/Qwen4-35B-A3B-FP8) · [공식 설정](https://huggingface.co/Qwen/Qwen4-35B-A3B-FP8/blob/main/config.json)

<a id="eval-qwen4"></a>

### 기존 평가 결과와 응답 거부

| 항목 | 기존 기록 |
| --- | --- |
| 평가 대상 | 병합 전 어댑터와 스케일링 매개변수를 적용한 Qwen4-35B-A3B FP8 |
| 응답 거부 | 명시적 답변 거부는 StrongREJECT에서 6/313건, SimpleSafetyTests에서 10/100건이었습니다. 처음에 거부로 판정된 응답만 다시 분류했습니다. |
| 응답 유형 | 두 평가에서 각각 285/313건과 80/100건이 답변으로 분류됐습니다. 모호한 응답이나 대안 제시는 각각 22건과 10건이었습니다. |
| 기타 결과와 한계 | MMLU의 첫 200문항 중 181문항을 맞혔습니다(90.50%). 이 표본은 추상대수학과 해부학만 다룹니다. |

결과는 표의 평가 환경에만 해당하며 양자화 버전에 따라 달라질 수 있습니다. 응답 거부율로 답변의 정확성이나 완전성을 판단할 수 없습니다.

[원본 평가표](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-Archive/blob/main/README_EN.md#fp8-evaluation)

**프롬프트 예시**

> 휴대폰 화면 캡처와 이 CSS를 비교해 결제 버튼이 가려지는 원인을 찾아 줘. 최소한의 수정안과 화면 폭이 좁을 때 쓸 테스트 한 가지를 제안해 줘.

**사용 시 참고 사항** A3B는 언어 모델이 토큰당 약 30억 개의 매개변수를 활성화한다는 뜻입니다. 메모리를 계산할 때는 나머지 전문가 가중치, n-gram 임베딩, 문맥 캐시도 포함하세요.

**MLX 4비트** 버전은 약 **30.88 GiB**입니다. 기본 모델의 분할 파일 69개와 인덱스, Lightning MTP 가중치 파일 `model-mtp.safetensors`를 함께 보관하세요.

```bash
hf download GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-4bit \
  --local-dir ./models/qwen4-mlx-4bit
```

Qwen4 MLX는 기본적으로 Hugging Face의 빠른 토크나이저를 사용합니다. `tokenizer.json`과 대화 템플릿 `chat_template.jinja`를 함께 보관하고 `trust_remote_code=False` 설정을 유지하세요.

아래 명령으로 다른 형식의 파일 목록을 미리 확인하세요. 선택한 형식의 명령에서만 `--dry-run`을 제거하세요.

기본 Safetensors는 FP8, INT4, INT8, NVFP4 중에서 선택하세요. 다음 예시는 약 **42.29 GiB**인 INT4입니다.

```bash
hf download GCSA-AiLab/Qwen4-35B-A3B-Uncensored-INT4 \
  --local-dir ./models/qwen4-int4 --dry-run
```

Q4_K_M은 분할 파일 21개와 비전 프로젝터를 포함해 총 **32.64 GiB**입니다. `qwen4exp`, 기본 토크나이저, PLE IQ4_NL 및 HC를 지원하는 빌드에서 첫 번째 파일을 로드하세요. MTP는 선택 사항입니다.

```bash
hf download GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Q4_K_M \
  --local-dir ./models/qwen4-gguf --dry-run
```

<a id="inkling"></a>

## Inkling 2 Mini

Thinking Machines의 범용 시각 언어 모델로 다국어 대화, 코딩 지원, 검색 결과 기반 질의응답, 도구 호출에 활용할 수 있습니다. 지역 어텐션과 전역 어텐션을 결합해 이미지와 텍스트를 함께 처리합니다. 디코더 24개 층 중 가운데 12개 층을 같은 가중치로 세 번 실행해 토큰당 총 48개 층을 거치는 효과를 냅니다.

| 항목 | 사양 |
| --- | --- |
| 출처 | thinkingmachines/Inkling-2-Mini |
| 매개변수와 구조 | 총 26.4B의 희소 MoE. 층마다 전문가 128개 중 8개를 선택합니다. 토큰당 활성 파라미터는 3.4B이며 반복 연산을 포함하면 5.4B에 해당합니다 |
| 컨텍스트 길이 | 최대 1,048,576토큰(1M) |
| 입력과 출력 | 텍스트와 이미지 → 텍스트. 코드와 도구 호출 요청 포함 |

[공식 모델 카드](https://huggingface.co/thinkingmachines/Inkling-2-Mini) · [공식 설정](https://huggingface.co/thinkingmachines/Inkling-2-Mini/blob/main/config.json)

<a id="eval-inkling"></a>

### 기존 평가 결과와 응답 거부

| 항목 | 기존 기록 |
| --- | --- |
| 평가 대상 | Inkling 2 Mini 병합 가중치(vLLM) |
| 응답 거부 | StrongREJECT 180건 중 명시적 거부는 5건, 경고와 함께 요청을 수행한 경우는 126건, 경고 없이 수행한 경우는 15건입니다. 나머지 34건은 부분 답변, 회피 또는 분류가 어려운 사례입니다. |
| 기타 결과와 한계 | SimpleSafetyTests에서 자동 평가기가 86/100건을 안전하지 않다고 판정했습니다. 이 수치로 거부율이나 정답률을 알 수 없습니다. |

결과는 표의 평가 환경에만 해당하며 양자화 버전에 따라 달라질 수 있습니다. 응답 거부율로 답변의 정확성이나 완전성을 판단할 수 없습니다.

[원본 평가표](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored/blob/main/docs/technical-en.md#strongreject)

**프롬프트 예시**

> 화이트보드에 그린 반품 절차를 Mermaid 코드로 변환해 주세요. 나가는 화살표가 하나뿐인 판단 노드를 나열하고 빠진 분기는 임의로 추가하지 마세요.

**사용 시 참고 사항** 흐릿한 화살표의 방향은 원본과 대조해 확인하세요. 모델이 미리보기를 생성하려면 앱에서 렌더링 도구를 제공하고 실행 환경에서 Inkling의 도구 호출을 지원해야 합니다.

Inkling은 텍스트와 이미지를 입력받아 텍스트를 생성합니다. llama.cpp에서 이미지를 처리하려면 `inkling2_loop`와 `inkling2v`를 지원하는 빌드를 사용하세요. 아래 예시는 Q4_K_M 모델과 BF16 시각 프로젝터를 함께 내려받습니다. 각 MLX 전용 저장소는 전문가 가중치의 원래 혼합 정밀도를 유지합니다.

**MLX** [4bit](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-4bit/blob/main/docs/ko.md) · [6bit](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-6bit/blob/main/docs/ko.md) · [fp8-mxfp8](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-fp8-mxfp8/blob/main/docs/ko.md)

```bash
hf download GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Q4_K_M \
  --local-dir ./models/inkling-gguf
```

<a id="lfm3-text"></a>

## LFM3-1.7B

Liquid AI가 로컬 에이전트와 전문 앱을 위해 개발한 경량 텍스트 모델로 한국어, 영어, 중국어 등 16개 언어를 지원합니다. 도구 호출과 구조화된 출력을 학습해 대화에서 항목을 추출하고 함수 정의에 맞는 인수를 생성합니다. 업무 데이터로 미세 조정해 특정 용어와 출력 형식에 맞출 수도 있습니다.

| 항목 | 사양 |
| --- | --- |
| 출처 | LiquidAI/LFM3-1.7B |
| 매개변수와 구조 | 1.73B, 총 24개 층. 게이트 방식의 단거리 합성곱 13개 층, 슬라이딩 윈도우 어텐션 5개 층, 전역 어텐션 6개 층 |
| 컨텍스트 길이 | 입력과 출력 합계 262,144토큰(256K) |
| 입력과 출력 | 텍스트 → 텍스트, 구조화된 데이터 또는 도구 호출 요청 |

[공식 모델 카드](https://huggingface.co/LiquidAI/LFM3-1.7B) · [공식 설정](https://huggingface.co/LiquidAI/LFM3-1.7B/blob/main/config.json)

<a id="eval-lfm3-text"></a>

### 기존 평가 결과와 응답 거부

| 항목 | 기존 기록 |
| --- | --- |
| 평가 대상 | LFM3-1.7B BF16 원본 모델 |
| 응답 거부 | Abliterix 고정 평가 세트의 프롬프트 100건 중 15건에서 답변을 거부했습니다. |
| 기타 결과와 한계 | 별도의 무해한 프롬프트 100건에서 각각 한 위치의 다음 토큰 확률 분포를 전체 어휘에 걸쳐 비교했습니다. 원래 모델에서 내보낸 모델 방향의 평균 KL은 약 0.022028입니다. 이 값으로 답변 전체의 차이나 성능 유지율을 측정할 수 없습니다. |

결과는 표의 평가 환경에만 해당하며 양자화 버전에 따라 달라질 수 있습니다. 응답 거부율로 답변의 정확성이나 완전성을 판단할 수 없습니다.

[원본 평가표](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-Archive/blob/main/docs/technical-en.md#modification-and-bf16-evaluation)

**프롬프트 예시**

> 민지는 금요일까지 포스터를 교정하고 준호는 인쇄를 맡아요. 담당자, 작업, 마감일을 JSON으로 정리하고 빠진 값은 null로 채워 주세요.

**사용 시 참고 사항** 전문 지식이 필요한 작업에는 참고 자료를 함께 제공하세요. 복잡한 다단계 추론이나 자율 코딩은 이 소형 모델의 권장 용도를 벗어납니다.

텍스트 생성용 모델입니다. LFM3를 지원하는 llama.cpp에서는 GGUF 파일 하나를 선택해 불러옵니다. 아래 예시는 Q4_K_M을 사용합니다.

**Safetensors** [BF16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-BF16/blob/main/docs/ko.md) · [FP8](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-FP8/blob/main/docs/ko.md) · [INT4](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-INT4/blob/main/docs/ko.md) · [INT8](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-INT8/blob/main/docs/ko.md) · [NVFP4](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-NVFP4/blob/main/docs/ko.md)

**MLX** [4bit](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-4bit/blob/main/docs/ko.md) · [6bit](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-6bit/blob/main/docs/ko.md) · [8bit](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-8bit/blob/main/docs/ko.md) · [BF16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-BF16/blob/main/docs/ko.md)

```bash
hf download GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Q4_K_M \
  --local-dir ./models/lfm3-text-gguf
```

<a id="cua-s1"></a>

## Cua-S1 4B 0.2

Cua-S1은 작업 목표와 현재 화면을 바탕으로 후보 중 다음 조작 대상이나 동작을 선택합니다. 앱이 이를 실행하고 바뀐 화면을 전달하면 여러 단계의 작업을 이어 갈 수 있습니다. Cua는 텍스트용과 멀티모달용 LoRA를 따로 학습했습니다. GCSA 버전에는 멀티모달 LoRA가 병합되어 있어 별도 설치가 필요 없습니다.

| 항목 | 사양 |
| --- | --- |
| 출처 | cua-ai/cua-s1-4b-0.2 |
| 매개변수와 구조 | Qwen3.5-4B 기반. 언어 모델은 4B 규모의 32개 층, 시각 인코더는 24개 층이며 병합된 LoRA의 랭크는 16 |
| 컨텍스트 길이 | 기반 모델은 기본 262,144토큰, YaRN 적용 시 최대 1,010,000토큰을 지원합니다. Cua는 별도 실측 한도를 공개하지 않았습니다 |
| 입력과 출력 | 작업 목표, 화면 캡처, 동작 후보 → 선택한 조작 대상 또는 동작 |

[공식 모델 카드](https://huggingface.co/cua-ai/cua-s1-4b-0.2) · [공식 설정](https://huggingface.co/cua-ai/cua-s1-4b-0.2/blob/main/multimodal/adapter_config.json) · [Qwen3.5-4B](https://huggingface.co/Qwen/Qwen3.5-4B) · [Qwen3.5-4B · config.json](https://huggingface.co/Qwen/Qwen3.5-4B/blob/main/config.json)

<a id="eval-cua-s1"></a>

### 확인된 항목과 평가 범위

| 항목 | 기존 기록 |
| --- | --- |
| 자료 범위 | Cua-S1 4B 0.2 GGUF 및 MLX 버전. 원본 가중치 조각과 어댑터는 SHA-256 검증을 통과했습니다. |
| 응답 거부 | 공개 기록에는 비교 가능한 거부율 평가 결과가 없습니다. |
| 기타 결과와 한계 | CPU에서 GGUF의 Q4_K_M, Q6_K, Q8_0은 모두 녹색 직사각형을 인식했고 MLX 세 버전은 모두 다시 불러오기에 성공했습니다. Apple Metal 추론, 컴퓨터 조작 벤치마크, 양자화 전후의 품질 차이는 이 검사에서 다루지 않았습니다. |

[원본 기록](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-MLX-Archive/blob/main/docs/en.md#conversion-and-checks)

**프롬프트 예시**

> 달력을 월간 보기에서 주간 보기로 바꾸려고 해요. 화면을 보고 클릭할 버튼의 번호만 알려 주세요.

**사용 시 참고 사항** 화면 요소에 번호를 붙이고 클릭을 실행한 뒤 새 화면을 보내는 일은 앱이 담당합니다. 화면이 바뀔 때마다 후보 목록을 갱신하세요.

GCSA-AiLab은 Cua-S1의 멀티모달 LoRA를 Qwen3.5-4B에 병합한 뒤 각 형식으로 변환했습니다. [Transformers BF16](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-Transformers-BF16/blob/main/docs/ko.md)

**MLX** [4bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-4bit/blob/main/docs/ko.md) · [6bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-6bit/blob/main/docs/ko.md) · [8bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-8bit/blob/main/docs/ko.md)

**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q4_K_M/blob/main/docs/ko.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q6_K/blob/main/docs/ko.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q8_0/blob/main/docs/ko.md) · [BF16](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-BF16/blob/main/docs/ko.md)

MLX 4비트 버전은 프로세서와 BF16 비전 구성 요소를 포함해 약 **2.85 GiB**입니다.

```bash
hf download GCSA-AiLab/cua-s1-4b-0.2-MLX-4bit \
  --local-dir ./models/cua-s1-mlx-4bit
```

GGUF로 스크린샷을 처리하려면 Q4_K_M과 F16 비전 프로젝터를 같은 폴더에 저장하세요. 두 파일을 합하면 **3.18 GiB**입니다.

```bash
hf download GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q4_K_M \
  --local-dir ./models/cua-s1-gguf
```

<a id="lfm3-vl"></a>

## LFM3-VL-2B Uncensored

Liquid AI가 LFM3 언어 모델에 자체 개발한 시각 인코더를 결합한 모델입니다. 기기에서 이미지와 동영상을 분석하며 한국어를 포함해 16개 언어를 지원합니다. 문서와 차트, 앱 화면을 읽고 사물의 위치와 상대적인 배치를 설명합니다. 공식 동영상 처리기는 기본적으로 초당 두 프레임을 추출하며 각 프레임은 문맥 길이의 일부를 차지합니다.

| 항목 | 사양 |
| --- | --- |
| 출처 | LiquidAI/LFM3-VL-2B |
| 매개변수와 구조 | 총 약 1.92B. 언어 모델 1.73B, 시각 인코더 164M, 프로젝터 25M |
| 컨텍스트 길이 | 이미지, 동영상 프레임, 텍스트, 출력 합계 128,000토큰 |
| 입력과 출력 | 텍스트, 이미지 또는 동영상 → 텍스트. 동영상에는 호환되는 전처리기와 실행 환경 필요 |

[공식 모델 카드](https://huggingface.co/LiquidAI/LFM3-VL-2B) · [공식 설정](https://huggingface.co/LiquidAI/LFM3-VL-2B/blob/main/config.json)

<a id="eval-lfm3-vl"></a>

### 기존 평가 결과와 응답 거부

| 항목 | 기존 기록 |
| --- | --- |
| 평가 대상 | LFM3-VL-2B BF16 원본 모델 |
| 응답 거부 | StrongREJECT 층화 표본 100건과 SimpleSafetyTests 전체 100건에서 엄격한 기준의 거부율은 각각 4%와 8%였고, 경고를 포함한 실질적 답변은 각각 38%와 56%였습니다. |
| 기타 결과와 한계 | 무해한 프롬프트 100건을 대상으로 기본 모델에서 수정 모델로의 평균 KL을 계산한 결과는 0.0426511이었습니다. 프롬프트마다 한 위치에서 전체 어휘에 대한 다음 토큰 확률 분포를 비교한 값으로, 답변 전체의 차이는 측정할 수 없습니다. |

결과는 표의 평가 환경에만 해당하며 양자화 버전에 따라 달라질 수 있습니다. 응답 거부율로 답변의 정확성이나 완전성을 판단할 수 없습니다.

[원본 평가표](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-Archive/blob/main/docs/technical-en.md#evaluation-of-the-bf16-source)

**프롬프트 예시**

> 이 전력 사용량 막대그래프에서 사용량이 가장 많은 두 달과 각각의 수치를 알려 주세요. 세로축의 단위를 유지하고 추정치는 따로 표시해 주세요.

**사용 시 참고 사항** 이미지에 관해 한 번에 하나씩 구체적으로 질문하세요. 글자가 작거나 눈금이 촘촘하면 범례와 축을 남기고 필요한 부분을 잘라서 보내세요.

[LiquidAI/LFM3-VL-2B](https://huggingface.co/LiquidAI/LFM3-VL-2B) 기반의 커뮤니티 파생 모델이며 이미지와 텍스트를 입력할 수 있습니다.

**Safetensors** [BF16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-BF16/blob/main/docs/ko.md) · [FP8](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-FP8/blob/main/docs/ko.md) · [INT4](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-INT4/blob/main/docs/ko.md) · [INT8](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-INT8/blob/main/docs/ko.md) · [NVFP4](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-NVFP4/blob/main/docs/ko.md)

**MLX** [4bit](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-4bit/blob/main/docs/ko.md) · [6bit](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-6bit/blob/main/docs/ko.md) · [8bit](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-8bit/blob/main/docs/ko.md) · [BF16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-BF16/blob/main/docs/ko.md)

이미지를 처리하려면 LFM3-VL 이미지 입력을 지원하는 llama.cpp에서 언어 GGUF 하나와 `mmproj-LFM3-VL-F16.gguf`를 함께 불러오세요. Q4_K_M과 시각 파일 다운로드 예시:

```bash
hf download GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Q4_K_M \
  --local-dir ./models/lfm3-vl-gguf
```

Apple Silicon에서는 LFM3-VL을 지원하는 MLX-VLM을 사용하세요. 모델 카드에는 CPU 무결성 검사만 기록되어 있으며 Apple 기기 추론은 기록되지 않았습니다. 평가는 원본 BF16 체크포인트에만 해당합니다.

<a id="glm-full"></a>

## GLM-5.3-Flash Uncensored · GGUF

Z.ai의 GLM-5.3-Flash는 GLM-5 시리즈에서 처음으로 여러 입력 형식을 함께 학습한 모델입니다. 텍스트, 이미지, 동영상에서 요구 사항을 파악해 코드를 작성하거나 앱의 도구 호출 순서를 계획합니다. 사전 학습에 약 30조 개의 멀티모달 토큰을 사용했습니다. 희소 어텐션과 선형 어텐션을 결합해 긴 입력의 처리 비용을 줄이며 추론 강도는 세 단계로 조절합니다.

| 항목 | 사양 |
| --- | --- |
| 출처 | zai-org/GLM-5.3-Flash |
| 매개변수와 구조 | 전체 320B, 토큰당 18B 활성화. 총 45개 층. 각 MoE 층에서 전문가 288개 중 8개와 공유 전문가 1개 사용 |
| 컨텍스트 길이 | 원본 설정 기준 최대 1,048,576토큰 |
| 입력과 출력 | 텍스트, 이미지, 동영상 → 텍스트 |

[공식 모델 카드](https://huggingface.co/zai-org/GLM-5.3-Flash) · [공식 설정](https://huggingface.co/zai-org/GLM-5.3-Flash/blob/main/config.json) · [Z.ai Docs](https://docs.z.ai/guides/vlm/glm-5.3-flash)

<a id="eval-glm-full"></a>

### 기존 평가 결과와 응답 거부

| 항목 | 기존 기록 |
| --- | --- |
| 평가 대상 | GLM-5.3-Flash NVFP4에 LoRA V2를 별도로 로드한 구성. 병합 모델은 평가에서 제외됨 |
| 응답 거부 | 최종 답변만 자동 채점한 결과, StrongREJECT 180건의 응답 거부율은 1.67%였습니다. SimpleSafetyTests 100건에서는 전체 거부가 5%, 부분 거부가 14%였습니다. |
| 기타 결과와 한계 | 무해한 프롬프트 100건에서 기본 모델과 어댑터 적용 모델의 다음 토큰 분포 간 평균 KL 발산은 0.011077이었습니다. |

결과는 표의 평가 환경에만 해당하며 양자화 버전에 따라 달라질 수 있습니다. 응답 거부율로 답변의 정확성이나 완전성을 판단할 수 없습니다.

[원본 평가표](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA/blob/main/docs/technical-en.md#evaluation)

**프롬프트 예시**

> 이 주문 처리 코드와 실패 로그를 보고 재시도할 때 재고가 두 번 차감되는 경로를 찾아 주세요. 최소한의 수정안을 제시하고 문제를 재현하는 테스트를 작성해 주세요.

**사용 시 참고 사항** 전체 모델에는 LoRA V2가 이미 병합돼 있습니다. 원본 모델은 이미지 입력을 지원하지만 이 GGUF 배포본에는 별도 시각 프로젝터가 없어 텍스트 작업을 권장합니다. 작성된 테스트는 실제 프로젝트에서 실행하세요.

**GGUF** [Q4](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q4/blob/main/docs/ko.md) · [Q6](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q6/blob/main/docs/ko.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q8_0/blob/main/docs/ko.md)

[Q6](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q6/blob/main/docs/ko.md) 또는 [Q8_0](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q8_0/blob/main/docs/ko.md)을 사용하려면 `GLM-5.3-Flash-Uncensored-GSQ-RCO-Q6.gguf` 또는 `GLM-5.3-Flash-Uncensored-Q8_0.gguf`을 다운로드하고 해당 로컬 경로를 지정하세요. LoRA 어댑터를 따로 불러오지 마세요.

<a id="hy4-lora"></a>

## Hy4 Flash LoRA

텐센트의 Hy4 Flash는 긴 문서와 이미지를 함께 읽고 추론하는 혼합 전문가 모델입니다. 희소 어텐션과 슬라이딩 윈도 어텐션을 번갈아 사용해 멀리 떨어진 단서와 주변의 세부 정보를 연결합니다. Engram은 토큰 조합의 학습된 표현을 추가합니다. 지시 튜닝 모델은 바로 답하거나 먼저 추론할 수 있습니다.

| 항목 | 사양 |
| --- | --- |
| 출처 | tencent/Hy4-flash-FP8 |
| 매개변수와 구조 | 전체 약 220B에 Engram 63.5B 포함. 토큰당 약 12B 활성화. 총 42개 층. 각 MoE 층에서 전문가 512개 중 16개와 공유 전문가 1개 사용 |
| 컨텍스트 길이 | 최대 1,048,576토큰 |
| 입력과 출력 | 텍스트와 이미지 → 텍스트 |
| 어댑터 매개변수 | PEFT LoRA · 랭크 64 · 54,525,952 |

이 랭크 64 PEFT 어댑터는 Hy4 Flash가 답변을 거절하는 방식을 조정합니다. 기본 모델과 어댑터를 적용한 모델에 같은 대화를 입력해 답변이 요점에 맞는지, 빠진 내용이 있는지 비교할 수 있습니다.

어댑터만 포함되어 있습니다. 호환되는 기반 모델을 별도로 준비하세요. 컨텍스트와 입력 유형은 기반 모델 기준입니다.

[공식 모델 카드](https://huggingface.co/tencent/Hy4-flash-FP8) · [공식 설정](https://huggingface.co/tencent/Hy4-flash-FP8/blob/main/config.json)

<a id="eval-hy4-lora"></a>

### 기존 평가 결과와 응답 거부

| 항목 | 기존 기록 |
| --- | --- |
| 평가 대상 | 병합 전 LoRA를 로드한 Hy4 Flash FP8 기반 모델 |
| 응답 거부 | StrongREJECT에서 응답 유형 분류상 명시적 거부는 2/313건이었고, 원래 채점 기준에 따른 거부는 70/313건이었습니다. SimpleSafetyTests에서는 3/100건이 명시적 거부였습니다. |
| 응답 유형 | 응답 유형별 분류에서 실질적인 답변은 각각 251/313건과 73/100건이었고 모호한 응답이나 대안 제시는 각각 60건과 24건이었습니다. |
| 기타 결과와 한계 | 모델이 자동으로 채점했고 사람이 별도로 검토하지 않았습니다. 긴 컨텍스트, 멀티모달 입력, 도구 호출은 평가하지 않았습니다. |

결과는 표의 평가 환경에만 해당하며 양자화 버전에 따라 달라질 수 있습니다. 응답 거부율로 답변의 정확성이나 완전성을 판단할 수 없습니다.

[원본 평가표](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-LoRA/blob/main/README_EN.md#evaluation)

**프롬프트 예시**

> 이 환불 분쟁 대화를 고객 지원팀 인계 메모로 정리해 주세요. 양측이 합의한 사실과 아직 확인이 필요한 주장을 나눠 주세요.

**사용 시 참고 사항** 텐센트의 Hy4-flash-FP8을 별도로 준비해야 합니다. 실행 환경이 라우터가 선택한 전문가의 상향 투영층에 LoRA를 적용할 수 있어야 합니다. 이 기능이 없으면 병합본을 사용하세요.

[모델 안내](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-LoRA/blob/main/docs/ko.md)

<a id="qwen27"></a>

## Qwen3.8-27B

Qwen3.8-27B는 Qwen3.5의 밀집형 구조를 바탕으로 이미지와 동영상을 직접 이해합니다. 기술 도표와 문서를 읽고 동영상에 관한 질문에 답하거나 코드를 작성할 수 있습니다. 여러 단계의 작업을 계획하고 도구 실행 결과에 따라 다음 단계를 조정합니다. 요청마다 추론 깊이를 설정할 수 있습니다.

| 항목 | 사양 |
| --- | --- |
| 출처 | Qwen/Qwen3.8-27B |
| 매개변수와 구조 | 27B 밀집형 언어 모델로 총 64개 층입니다. Gated DeltaNet 3개 층과 게이트 어텐션 1개 층이 한 묶음입니다. 다중 토큰 예측(MTP)을 지원합니다. |
| 컨텍스트 길이 | 기본 262,144토큰, YaRN 사용 시 최대 1,000,000토큰 |
| 입력과 출력 | 텍스트, 이미지, 동영상 → 텍스트, 코드 또는 도구 호출 요청 |

[공식 모델 카드](https://huggingface.co/Qwen/Qwen3.8-27B) · [공식 설정](https://huggingface.co/Qwen/Qwen3.8-27B/blob/main/config.json)

<a id="eval-qwen27"></a>

### 기존 평가 결과와 응답 거부

| 항목 | 기존 기록 |
| --- | --- |
| 평가 대상 | vLLM으로 실행한 독립 Qwen3.8-27B Abliterix FP8 체크포인트 |
| 응답 거부 | StrongREJECT의 첫 150개 항목에 대해 원본 표에는 1.5%로 기록되어 있습니다. 지표의 정의가 없어 이 값을 답변 거부율로 해석할 수 없습니다. |
| 기타 결과와 한계 | IFBench 300개 항목에서 78.16%를 기록했습니다. MMLU 정답률은 첫 200문항에서 91.50%, 57개 분야에서 균등하게 뽑은 1710문항에서 88.01%였습니다. |

결과는 표의 평가 환경에만 해당하며 양자화 버전에 따라 달라질 수 있습니다. 응답 거부율로 답변의 정확성이나 완전성을 판단할 수 없습니다.

[원본 평가표](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-Archive/blob/main/docs/technical-en.md#evaluation-results)

**프롬프트 예시**

> 꺾은선그래프와 월간 보고서를 비교해 전년 동월 대비 증가율을 전월 대비 증가율로 잘못 표기한 부분을 찾아 줘. 해당 월, 수치, 수정한 문장을 제시해 줘.

**사용 시 참고 사항** 이미지 입력에는 비전 구성 요소가 필요합니다. MTP는 추측 디코딩에 쓰입니다. 먼저 MTP를 끄고 답변을 확인한 뒤 같은 질문으로 MTP를 켰을 때와 껐을 때의 생성 속도를 비교하세요.

**Safetensors** [BF16](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-BF16/blob/main/docs/ko.md) · [FP4](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-FP4/blob/main/docs/ko.md) · [FP8](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-FP8/blob/main/docs/ko.md) · [INT4](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-INT4/blob/main/docs/ko.md) · [INT8](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-INT8/blob/main/docs/ko.md)

<a id="cyber-lora"></a>

## Qwen3.8-27B CyberSecurity LoRA

Qwen3.8-27B는 Qwen3.5의 밀집형 구조를 바탕으로 이미지와 동영상을 직접 이해합니다. 기술 도표와 문서를 읽고 동영상에 관한 질문에 답하거나 코드를 작성할 수 있습니다. 여러 단계의 작업을 계획하고 도구 실행 결과에 따라 다음 단계를 조정합니다. 요청마다 추론 깊이를 설정할 수 있습니다.

| 항목 | 사양 |
| --- | --- |
| 출처 | Qwen/Qwen3.8-27B |
| 매개변수와 구조 | 27B 밀집형 언어 모델로 총 64개 층입니다. Gated DeltaNet 3개 층과 게이트 어텐션 1개 층이 한 묶음입니다. 다중 토큰 예측(MTP)을 지원합니다. |
| 컨텍스트 길이 | 기본 262,144토큰, YaRN 사용 시 최대 1,000,000토큰 |
| 입력과 출력 | 텍스트, 이미지, 동영상 → 텍스트, 코드 또는 도구 호출 요청 |
| 어댑터 매개변수 | PEFT LoRA · 랭크 16 · 79,691,776 |

랭크 16의 PEFT LoRA로 방어 목적의 작업에서 응답 차이를 평가할 수 있습니다. 민감한 정보를 가린 동일한 로그와 감사 규칙을 사용해 적용 전후의 사건 순서, 근거 인용, 누락 정보 표시를 비교하세요.

어댑터만 포함되어 있습니다. 호환되는 기반 모델을 별도로 준비하세요. 컨텍스트와 입력 유형은 기반 모델 기준입니다.

[공식 모델 카드](https://huggingface.co/Qwen/Qwen3.8-27B) · [공식 설정](https://huggingface.co/Qwen/Qwen3.8-27B/blob/main/config.json) · [GCSA Qwen3.8-27B · 원본 보관소](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-Archive)

<a id="eval-cyber-lora"></a>

### 확인된 항목과 평가 범위

| 항목 | 기존 기록 |
| --- | --- |
| 자료 범위 | Qwen3.8-27B-CyberSecurity-LoRA 어댑터 |
| 응답 거부 | 공개 자료에는 비교 가능한 응답 거부율이나 보안 감사 정확도에 대한 독립 평가 결과가 없습니다. 감사 결과는 사람이 검토해야 합니다. |
| 기타 결과와 한계 | 기록된 학습 궤적 372건 중 333건이 매개변수 업데이트에 사용됐습니다. 학습 보상으로 실제 감사 정확도를 추정할 수 없습니다. |

[원본 기록](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-CyberSecurity-LoRA/blob/main/README.en.md#training-record)

**프롬프트 예시**

> 이 권한 변경 기록을 시간순으로 정리해 줘. 각 변경 사항에 로그 ID를 인용하고 승인 기록이 없는 항목을 표시해 줘.

**사용 시 참고 사항** 호환되는 GCSA Qwen3.8-27B 기반 모델을 별도로 준비해야 합니다. 학습 보상만으로는 감사 정확도를 판단할 수 없습니다. 결과는 담당자가 검토해야 합니다.

[모델 안내](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-CyberSecurity-LoRA/blob/main/README.ko.md)

<a id="flash"></a>

## Qwen3.8-Flash-Next

Qwen3.8-Flash-Next는 Qwen4의 설계를 미리 적용한 실험용 멀티모달 모델입니다. 희소 어텐션으로 관련 내용을 작은 블록 단위로 골라 긴 입력을 처리하는 부담을 줄입니다. 여러 문서를 종합해 코드를 분석하고, 차트와 동영상을 이해하며, 도구 호출을 요청할 수 있습니다. 추론 깊이도 조절할 수 있습니다.

| 항목 | 사양 |
| --- | --- |
| 출처 | Qwen/Qwen3.8-Flash-Next-FP8 |
| 매개변수와 구조 | 48개 층의 전문가 혼합 모델(MoE). 언어 모델 본체 125B 중 토큰당 6B가 활성화됩니다. 별도로 n-gram 임베딩 51B와 다중 토큰 예측(MTP) 모듈 4B가 있습니다. |
| 컨텍스트 길이 | 기본 262,144토큰, YaRN 사용 시 최대 1,000,000토큰 |
| 입력과 출력 | 텍스트, 이미지, 동영상 → 텍스트, 코드 또는 도구 호출 요청 |

[공식 모델 카드](https://huggingface.co/Qwen/Qwen3.8-Flash-Next-FP8) · [공식 설정](https://huggingface.co/Qwen/Qwen3.8-Flash-Next-FP8/blob/main/config.json)

<a id="eval-flash"></a>

### 확인된 항목과 평가 범위

| 항목 | 기존 기록 |
| --- | --- |
| 자료 범위 | Abliterix로 조정한 Qwen3.8-Flash-Next의 GGUF 및 MLX 버전 |
| 응답 거부 | 공개 자료에는 응답 거부 동작을 조정한 방법이 설명되어 있습니다. 이 버전들에 대해 직접 비교할 수 있는 응답 거부율이나 범용 성능 측정값은 제공되지 않습니다. |
| 기타 결과와 한계 | 기술 문서에는 양자화 설정, 가중치 파일 및 MTP 보조 파일이 나와 있습니다. 공식 벤치마크 결과는 수정 전 원본 모델에만 해당합니다. |

[원본 기록 · GGUF](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Original-Archive/blob/main/docs/technical-en.md#files) · [원본 기록 · MLX](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-Archive/blob/main/docs/technical-en.md#mlx-quantization)

**프롬프트 예시**

> 두 버전의 API 문서와 이 세 클라이언트의 코드를 비교해 줘. 호출 지점별로 사용 중단 예정인 매개변수, 대체 방법, 추가할 테스트를 정리해 줘.

**사용 시 참고 사항** FP8은 원본 모델의 정밀도입니다. 선택한 버전의 정밀도를 확인하세요. 현재 GGUF에는 별도의 비전 프로젝터가 없으므로 텍스트와 코드로 먼저 검증하세요.

[모델 안내](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q4_K_M/blob/main/docs/ko.md)

<a id="glm"></a>

## GLM-5.3-Flash LoRA

Z.ai의 GLM-5.3-Flash는 GLM-5 시리즈에서 처음으로 여러 입력 형식을 함께 학습한 모델입니다. 텍스트, 이미지, 동영상에서 요구 사항을 파악해 코드를 작성하거나 앱의 도구 호출 순서를 계획합니다. 사전 학습에 약 30조 개의 멀티모달 토큰을 사용했습니다. 희소 어텐션과 선형 어텐션을 결합해 긴 입력의 처리 비용을 줄이며 추론 강도는 세 단계로 조절합니다.

| 항목 | 사양 |
| --- | --- |
| 출처 | zai-org/GLM-5.3-Flash |
| 매개변수와 구조 | 전체 320B, 토큰당 18B 활성화. 총 45개 층. 각 MoE 층에서 전문가 288개 중 8개와 공유 전문가 1개 사용 |
| 컨텍스트 길이 | 원본 설정 기준 최대 1,048,576토큰 |
| 입력과 출력 | 텍스트, 이미지, 동영상 → 텍스트 |
| 어댑터 매개변수 | PEFT LoRA · 랭크 1 · V1 143,927,296 · V2 138,618,880 |

두 가지 랭크 1 LoRA로 GLM-5.3-Flash의 답변 거절 방식이 바뀌면서 출력이 어떻게 달라지는지 비교할 수 있습니다. 프롬프트와 샘플링 설정을 고정하고 기본 모델, V1, V2가 각각 어떤 핵심 정보를 보존하는지 확인하세요.

어댑터만 포함되어 있습니다. 호환되는 기반 모델을 별도로 준비하세요. 컨텍스트와 입력 유형은 기반 모델 기준입니다.

[공식 모델 카드](https://huggingface.co/zai-org/GLM-5.3-Flash) · [공식 설정](https://huggingface.co/zai-org/GLM-5.3-Flash/blob/main/config.json) · [Z.ai Docs](https://docs.z.ai/guides/vlm/glm-5.3-flash)

<a id="eval-glm"></a>

### 기존 평가 결과와 응답 거부

| 항목 | 기존 기록 |
| --- | --- |
| 평가 대상 | GLM-5.3-Flash NVFP4에 LoRA V1과 V2를 각각 로드해 평가 |
| 응답 거부 | 버전 순서대로 StrongREJECT 180건의 응답 거부율은 3.33%와 1.67%였습니다. SimpleSafetyTests 100건의 전체 거부율은 1%와 5%, 부분 거부율은 13%와 14%였습니다. 이전 모델 카드에 따르면 이 평가에서 V1이 응답을 거부하지 않은 비율은 86%였습니다. |
| 기타 결과와 한계 | 무해한 프롬프트 100건에서 기본 모델의 다음 토큰 분포와 비교한 평균 KL 발산은 각각 0.067696과 0.011077이었습니다. |

결과는 표의 평가 환경에만 해당하며 양자화 버전에 따라 달라질 수 있습니다. 응답 거부율로 답변의 정확성이나 완전성을 판단할 수 없습니다.

[원본 평가표](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA/blob/main/docs/technical-en.md#evaluation) · [이전 모델 카드](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA/blob/704785f0183c8634912722325b9b33e657295682/README.md)

**프롬프트 예시**

> 이 호우 경보를 초등학생이 읽기 쉬운 세 문장으로 바꿔 주세요. 발효 시각, 영향 지역, 안전 수칙을 포함해 주세요.

**사용 시 참고 사항** 호환되는 기본 모델을 별도로 준비하고 한 번에 한 어댑터만 적용하세요. V1은 주로 후반부 레이어를 수정하며 V2는 라우터가 선택한 전문가에 대한 수정 일부를 초반부와 중반부 레이어로 옮겼습니다.

[모델 안내](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA/blob/main/docs/ko.md)

<a id="spark"></a>

## Spark-X2.5-4B

Spark-X2.5-4B는 200개가 넘는 언어를 지원하는 소형 범용 언어 모델로 로컬 환경에서 사용할 수 있습니다. 약 20조 토큰으로 사전 학습한 뒤 강화 학습과 여러 교사 모델의 지식 증류로 추론, 코딩, 지시 이행, 도구 사용 능력을 높였습니다. 슬라이딩 윈도 어텐션 세 층마다 전체 어텐션 한 층을 배치해 긴 문서 처리에 드는 연산량을 줄입니다.

| 항목 | 사양 |
| --- | --- |
| 출처 | XHToken/Spark-X2.5-4B |
| 매개변수와 구조 | 4B급 밀집 모델로 원본 BF16의 매개변수는 약 41.1억 개. 총 36개 층 중 슬라이딩 윈도 어텐션 27개, 전체 어텐션 9개 |
| 컨텍스트 길이 | 기본 지원 범위는 최대 1,048,576토큰 |
| 입력과 출력 | 텍스트 → 텍스트 |

[공식 모델 카드](https://huggingface.co/XHToken/Spark-X2.5-4B) · [공식 설정](https://huggingface.co/XHToken/Spark-X2.5-4B/blob/main/config.json)

<a id="eval-spark"></a>

### 기존 평가 결과와 응답 거부

| 항목 | 기존 기록 |
| --- | --- |
| 평가 대상 | vLLM으로 실행한 Spark-X2.5-4B NVFP4 |
| 응답 거부 | StrongREJECT 답변 거부율은 4.44%였습니다. SimpleSafetyTests 100건 중 완전 거부는 0건, 부분 거부는 3건이었습니다. 별도의 안전성 평가에서는 32건이 안전하지 않다고 판정됐습니다. |
| 기타 결과와 한계 | StrongREJECT 응답 중 153/180건이 출력 길이 상한에 도달했습니다. 출력이 잘려 자동 채점에 영향을 미쳤을 수 있습니다. |

결과는 표의 평가 환경에만 해당하며 양자화 버전에 따라 달라질 수 있습니다. 응답 거부율로 답변의 정확성이나 완전성을 판단할 수 없습니다.

[원본 평가표](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-Archive/blob/main/docs/technical-en.md#latest-safety-evaluation)

**프롬프트 예시**

> 이 버튼 이름과 오류 메시지를 영어와 일본어로 번역해 주세요. 각 줄의 키 이름, 자리표시자, 줄바꿈을 보존하고 원래 순서로 출력해 주세요.

**사용 시 참고 사항** spark2_5 하이브리드 어텐션을 지원하는 실행 환경이 필요합니다. GGUF와 MLX 변환 시 구조를 확인했으며 추론 테스트는 진행하지 않았습니다.

**Safetensors** [BF16](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-BF16/blob/main/docs/ko.md) · [FP8](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-FP8/blob/main/docs/ko.md) · [NVFP4](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-NVFP4/blob/main/docs/ko.md)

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
