# バージョン別ダウンロード

[English](DOWNLOADS.en.md) · [简体中文](DOWNLOADS.zh-CN.md) · [繁體中文](DOWNLOADS.zh-TW.md) · [日本語](DOWNLOADS.ja.md) · [한국어](DOWNLOADS.ko.md) · [Français](DOWNLOADS.fr.md) · [Português](DOWNLOADS.pt.md)

[← ガイド](README.ja.md)

MLX は精度別のリポジトリを、GGUF は精度を一つ選んでください。分割ファイルと対応する画像プロジェクターはまとめて保存します。独立した MTP、アダプター、ネイティブ形式、Hy4 MLX は元のガイドを参照してください。容量は掲載した依存ファイルを含み、任意の独立 MTP を除きます。ダウンロードの確認は推論の動作保証ではありません。

表は元のモデルの仕様です。1B は 10 億パラメータで、活性化数は 1 トークンあたりの値です。実際に扱えるトークン数と入力形式は、ファイル、実行環境、メモリによって異なります。

## Qwen4-35B-A3B-Uncensored

**35B + 20B n-gram + 2B MTP · 活性化 3B · 1,048,576 トークン** · 長文推論、画像・動画理解、コーディング · [用途と入力例](README.ja.md#qwen4) · [評価記録](README.ja.md#eval-qwen4)

[元のリポジトリ](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored) · [ガイド](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored/blob/main/docs/ja.md)

| バージョン | 元のリポジトリ · ファイル数 | 元のリポジトリ · GiB | 専用ダウンロード先 |
|---|---:|---:|---|
| INT4 | 60 | 42.285 | [ガイド](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored/blob/main/docs/ja.md) |
| INT8 | 60 | 56.867 | [ガイド](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored/blob/main/docs/ja.md) |
| NVFP4 | 60 | 43.692 | [ガイド](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored/blob/main/docs/ja.md) |
| FP8 | 60 | 56.067 | [ガイド](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored/blob/main/docs/ja.md) |

## Qwen4-35B-A3B-Uncensored-MLX

**35B + 20B n-gram + 2B MTP · 活性化 3B · 1,048,576 トークン** · 長文推論、画像・動画理解、コーディング · [用途と入力例](README.ja.md#qwen4) · [評価記録](README.ja.md#eval-qwen4)

| バージョン | 元のリポジトリ · ファイル数 | 元のリポジトリ · GiB | 専用ダウンロード先 |
|---|---:|---:|---|
| 4bit | 89 | 30.885 | [Qwen4-35B-A3B-Uncensored-MLX-4bit](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-4bit/blob/main/docs/ja.md) |
| 6bit | 116 | 43.913 | [Qwen4-35B-A3B-Uncensored-MLX-6bit](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-6bit/blob/main/docs/ja.md) |
| 8bit | 186 | 56.942 | [Qwen4-35B-A3B-Uncensored-MLX-8bit](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-8bit/blob/main/docs/ja.md) |

[元のリポジトリ](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX) · [ガイド](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX/blob/main/docs/ja.md)

## Qwen4-35B-A3B-Uncensored-GGUF

**35B + 20B n-gram + 2B MTP · 活性化 3B · 1,048,576 トークン** · 長文推論、画像・動画理解、コーディング · [用途と入力例](README.ja.md#qwen4) · [評価記録](README.ja.md#eval-qwen4)

| バージョン | 元のリポジトリ · ファイル数 | 元のリポジトリ · GiB | 専用ダウンロード先 |
|---|---:|---:|---|
| Q4_K_M | 22 | 32.644 | [Qwen4-35B-A3B-Uncensored-GGUF-Q4_K_M](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Q4_K_M/blob/main/docs/ja.md) |
| Q6_K | 22 | 39.089 | [Qwen4-35B-A3B-Uncensored-GGUF-Q6_K](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Q6_K/blob/main/docs/ja.md) |
| Q8_0 | 22 | 46.355 | [Qwen4-35B-A3B-Uncensored-GGUF-Q8_0](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Q8_0/blob/main/docs/ja.md) |

[元のリポジトリ](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF) · [ガイド](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF/blob/main/docs/ja.md)

## Hy4-Flash-Uncensored-MLX

**220B · 活性化 12B · 1,048,576 トークン** · 画像理解と長い文書をまたぐ推論 · [用途と入力例](README.ja.md#hy4) · [評価記録](README.ja.md#eval-hy4)

[元のリポジトリ](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-MLX) · [ガイド](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-MLX/blob/main/docs/ja.md)

| バージョン | 元のリポジトリ · ファイル数 | 元のリポジトリ · GiB | 専用ダウンロード先 |
|---|---:|---:|---|
| 4bit | 81 | 147.627 | [ガイド](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-MLX/blob/main/docs/ja.md) |
| 8bit | 109 | 219.562 | [ガイド](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-MLX/blob/main/docs/ja.md) |

## Hy4-Flash-Uncensored-GGUF

**220B · 活性化 12B · 1,048,576 トークン** · 画像理解と長い文書をまたぐ推論 · [用途と入力例](README.ja.md#hy4) · [評価記録](README.ja.md#eval-hy4)

| バージョン | 元のリポジトリ · ファイル数 | 元のリポジトリ · GiB | 専用ダウンロード先 |
|---|---:|---:|---|
| Q4_K_M | 10 | 151.336 | [Hy4-Flash-Uncensored-GGUF-Q4_K_M](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-GGUF-Q4_K_M/blob/main/docs/ja.md) |
| Q8_0 | 10 | 217.803 | [Hy4-Flash-Uncensored-GGUF-Q8_0](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-GGUF-Q8_0/blob/main/docs/ja.md) |

[元のリポジトリ](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-GGUF) · [ガイド](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-GGUF/blob/main/docs/ja.md)

## Hy4-Flash-Uncensored

**220B · 活性化 12B · 1,048,576 トークン** · 画像理解と長い文書をまたぐ推論 · [用途と入力例](README.ja.md#hy4) · [評価記録](README.ja.md#eval-hy4)

[元のリポジトリ](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored) · [ガイド](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored/blob/main/docs/ja.md)

| バージョン | 元のリポジトリ · ファイル数 | 元のリポジトリ · GiB | 専用ダウンロード先 |
|---|---:|---:|---|
| NVFP4 | 118 | 153.633 | [ガイド](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored/blob/main/docs/ja.md) |
| FP8 + BF16 | 160 | 268.679 | [ガイド](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored/blob/main/docs/ja.md) |

## Hy4-Flash-Uncensored-LoRA

**LoRA r=64 · ベース 220B · 1,048,576 トークン** · Hy4 への適用前後で応答を比較 · [用途と入力例](README.ja.md#hy4-lora) · [評価記録](README.ja.md#eval-hy4-lora)

[元のリポジトリ](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-LoRA) · [ガイド](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-LoRA/blob/main/docs/ja.md)

| バージョン | 元のリポジトリ · ファイル数 | 元のリポジトリ · GiB | 専用ダウンロード先 |
|---|---:|---:|---|
| LoRA | 5 | 0.102 | [ガイド](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-LoRA/blob/main/docs/ja.md) |

## Inkling-2-Mini-Uncensored-MLX

**26.4B · 活性化 3.4B · 1,048,576 トークン** · 多言語の画像対話、コーディング、検索回答、ツール呼び出し · [用途と入力例](README.ja.md#inkling) · [評価記録](README.ja.md#eval-inkling)

| バージョン | 元のリポジトリ · ファイル数 | 元のリポジトリ · GiB | 専用ダウンロード先 |
|---|---:|---:|---|
| 4bit | 13 | 16.105 | [Inkling-2-Mini-Uncensored-MLX-4bit](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-4bit/blob/main/docs/ja.md) |
| 6bit | 13 | 16.471 | [Inkling-2-Mini-Uncensored-MLX-6bit](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-6bit/blob/main/docs/ja.md) |
| fp8-mxfp8 | 13 | 16.791 | [Inkling-2-Mini-Uncensored-MLX-fp8-mxfp8](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-fp8-mxfp8/blob/main/docs/ja.md) |

[元のリポジトリ](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX) · [ガイド](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX/blob/main/docs/ja.md)

## Inkling-2-Mini-Uncensored-GGUF

**26.4B · 活性化 3.4B · 1,048,576 トークン** · 多言語の画像対話、コーディング、検索回答、ツール呼び出し · [用途と入力例](README.ja.md#inkling) · [評価記録](README.ja.md#eval-inkling)

| バージョン | 元のリポジトリ · ファイル数 | 元のリポジトリ · GiB | 専用ダウンロード先 |
|---|---:|---:|---|
| Q4_K_M | 2 | 16.875 | [Inkling-2-Mini-Uncensored-GGUF-Q4_K_M](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Q4_K_M/blob/main/docs/ja.md) |
| Q6_K | 2 | 22.474 | [Inkling-2-Mini-Uncensored-GGUF-Q6_K](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Q6_K/blob/main/docs/ja.md) |
| Q8_0 | 2 | 26.507 | [Inkling-2-Mini-Uncensored-GGUF-Q8_0](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Q8_0/blob/main/docs/ja.md) |

[元のリポジトリ](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF) · [ガイド](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF/blob/main/docs/ja.md)

## Inkling-2-Mini-Uncensored

**26.4B · 活性化 3.4B · 1,048,576 トークン** · 多言語の画像対話、コーディング、検索回答、ツール呼び出し · [用途と入力例](README.ja.md#inkling) · [評価記録](README.ja.md#eval-inkling)

[元のリポジトリ](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored) · [ガイド](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored/blob/main/docs/ja.md)

| バージョン | 元のリポジトリ · ファイル数 | 元のリポジトリ · GiB | 専用ダウンロード先 |
|---|---:|---:|---|
| NVFP4 | 23 | 18.802 | [ガイド](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored/blob/main/docs/ja.md) |

## Cua-S1 4B 0.2

**ベース 4B · 262,144 トークン** · 画面要素を特定し、候補から次の操作を選択 · [用途と入力例](README.ja.md#cua-s1) · [評価記録](README.ja.md#eval-cua-s1)

| バージョン | 元のリポジトリ · ファイル数 | 元のリポジトリ · GiB | 専用ダウンロード先 |
|---|---:|---:|---|
| Transformers BF16 | 17 | 8.483 | [HF/merged-bf16](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-MLX/tree/main/HF/merged-bf16) |
| MLX/4bit | 12 | 2.851 | [cua-s1-4b-0.2-MLX-4bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-4bit/blob/main/docs/ja.md) |
| MLX/6bit | 12 | 3.830 | [cua-s1-4b-0.2-MLX-6bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-6bit/blob/main/docs/ja.md) |
| MLX/8bit | 12 | 4.809 | [cua-s1-4b-0.2-MLX-8bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-8bit/blob/main/docs/ja.md) |
| GGUF BF16 | 2 | 8.472 | [cua-s1-4b-0.2-GGUF-BF16](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-BF16/blob/main/docs/ja.md) |
| GGUF Q4_K_M | 2 | 3.179 | [cua-s1-4b-0.2-GGUF-Q4_K_M](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q4_K_M/blob/main/docs/ja.md) |
| GGUF Q6_K | 2 | 3.852 | [cua-s1-4b-0.2-GGUF-Q6_K](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q6_K/blob/main/docs/ja.md) |
| GGUF Q8_0 | 2 | 4.801 | [cua-s1-4b-0.2-GGUF-Q8_0](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q8_0/blob/main/docs/ja.md) |

[元のリポジトリ](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-MLX) · [ガイド](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-MLX/blob/main/docs/ja.md)

## Qwen3.8-27B-CyberSecurity-LoRA

**LoRA r=16 · ベース 27B · 262,144 トークン** · 匿名化した監査ログの要約を評価 · [用途と入力例](README.ja.md#cyber-lora) · [評価記録](README.ja.md#eval-cyber-lora)

[元のリポジトリ](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-CyberSecurity-LoRA) · [ガイド](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-CyberSecurity-LoRA/blob/main/README.ja.md)

| バージョン | 元のリポジトリ · ファイル数 | 元のリポジトリ · GiB | 専用ダウンロード先 |
|---|---:|---:|---|
| LoRA | 11 | 0.297 | [ガイド](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-CyberSecurity-LoRA/blob/main/README.ja.md) |

## LFM3-1.7B-Uncensored-MLX

**1.73B · 262,144 トークン** · 端末上での文章生成、情報抽出、関数呼び出し · [用途と入力例](README.ja.md#lfm3-text) · [評価記録](README.ja.md#eval-lfm3-text)

| バージョン | 元のリポジトリ · ファイル数 | 元のリポジトリ · GiB | 専用ダウンロード先 |
|---|---:|---:|---|
| 6bit | 8 | 1.325 | [LFM3-1.7B-Uncensored-MLX-6bit](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-6bit/blob/main/docs/ja.md) |
| 8bit | 8 | 1.728 | [LFM3-1.7B-Uncensored-MLX-8bit](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-8bit/blob/main/docs/ja.md) |
| BF16 | 8 | 3.237 | [LFM3-1.7B-Uncensored-MLX-BF16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-BF16/blob/main/docs/ja.md) |
| 4bit | 19 | 0.923 | [LFM3-1.7B-Uncensored-MLX-4bit](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-4bit/blob/main/docs/ja.md) |

[元のリポジトリ](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX) · [ガイド](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX/blob/main/docs/ja.md)

## LFM3-1.7B-Uncensored

**1.73B · 262,144 トークン** · 端末上での文章生成、情報抽出、関数呼び出し · [用途と入力例](README.ja.md#lfm3-text) · [評価記録](README.ja.md#eval-lfm3-text)

[元のリポジトリ](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored) · [ガイド](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored/blob/main/docs/ja.md)

| バージョン | 元のリポジトリ · ファイル数 | 元のリポジトリ · GiB | 専用ダウンロード先 |
|---|---:|---:|---|
| FP8 | 7 | 1.872 | [ガイド](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored/blob/main/docs/ja.md) |
| Int4 | 7 | 1.210 | [ガイド](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored/blob/main/docs/ja.md) |
| Int8 | 7 | 2.093 | [ガイド](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored/blob/main/docs/ja.md) |
| NVFP4 | 7 | 1.566 | [ガイド](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored/blob/main/docs/ja.md) |
| BF16 | 19 | 3.237 | [ガイド](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored/blob/main/docs/ja.md) |

## LFM3-1.7B-Uncensored-GGUF

**1.73B · 262,144 トークン** · 端末上での文章生成、情報抽出、関数呼び出し · [用途と入力例](README.ja.md#lfm3-text) · [評価記録](README.ja.md#eval-lfm3-text)

| バージョン | 元のリポジトリ · ファイル数 | 元のリポジトリ · GiB | 専用ダウンロード先 |
|---|---:|---:|---|
| BF16 | 1 | 3.229 | [LFM3-1.7B-Uncensored-GGUF-BF16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-BF16/blob/main/docs/ja.md) |
| F16 | 1 | 3.229 | [LFM3-1.7B-Uncensored-GGUF-F16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-F16/blob/main/docs/ja.md) |
| Q4_K_M | 1 | 1.024 | [LFM3-1.7B-Uncensored-GGUF-Q4_K_M](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Q4_K_M/blob/main/docs/ja.md) |
| Q6_K | 1 | 1.330 | [LFM3-1.7B-Uncensored-GGUF-Q6_K](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Q6_K/blob/main/docs/ja.md) |
| Q8_0 | 1 | 1.719 | [LFM3-1.7B-Uncensored-GGUF-Q8_0](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Q8_0/blob/main/docs/ja.md) |

[元のリポジトリ](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF) · [ガイド](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF/blob/main/docs/ja.md)

## GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF

**320B · 活性化 18B · 1,048,576 トークン** · マルチモーダル推論、ソフトウェア開発、ツール利用の計画 · [用途と入力例](README.ja.md#glm-full) · [評価記録](README.ja.md#eval-glm-full)

| バージョン | 元のリポジトリ · ファイル数 | 元のリポジトリ · GiB | 専用ダウンロード先 |
|---|---:|---:|---|
| Q4 | 1 | 127.659 | [GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q4](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q4/blob/main/docs/ja.md) |
| Q6 | 1 | 218.759 | [GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q6](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q6/blob/main/docs/ja.md) |
| Q8_0 | 1 | 310.318 | [GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q8_0](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q8_0/blob/main/docs/ja.md) |

[元のリポジトリ](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF) · [ガイド](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF/blob/main/docs/ja.md)

## LFM3-VL-2B-Uncensored-MLX

**1.92B · 128,000 トークン** · 端末上の画像・動画理解、図表の読み取り、物体の位置特定 · [用途と入力例](README.ja.md#lfm3-vl) · [評価記録](README.ja.md#eval-lfm3-vl)

| バージョン | 元のリポジトリ · ファイル数 | 元のリポジトリ · GiB | 専用ダウンロード先 |
|---|---:|---:|---|
| 6bit | 8 | 1.678 | [LFM3-VL-2B-Uncensored-MLX-6bit](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-6bit/blob/main/docs/ja.md) |
| 8bit | 8 | 2.081 | [LFM3-VL-2B-Uncensored-MLX-8bit](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-8bit/blob/main/docs/ja.md) |
| BF16 | 8 | 3.590 | [LFM3-VL-2B-Uncensored-MLX-BF16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-BF16/blob/main/docs/ja.md) |
| 4bit | 19 | 1.276 | [LFM3-VL-2B-Uncensored-MLX-4bit](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-4bit/blob/main/docs/ja.md) |

[元のリポジトリ](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX) · [ガイド](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX/blob/main/docs/ja.md)

## LFM3-VL-2B-Uncensored

**1.92B · 128,000 トークン** · 端末上の画像・動画理解、図表の読み取り、物体の位置特定 · [用途と入力例](README.ja.md#lfm3-vl) · [評価記録](README.ja.md#eval-lfm3-vl)

[元のリポジトリ](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored) · [ガイド](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored/blob/main/docs/ja.md)

| バージョン | 元のリポジトリ · ファイル数 | 元のリポジトリ · GiB | 専用ダウンロード先 |
|---|---:|---:|---|
| FP8 | 8 | 2.428 | [ガイド](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored/blob/main/docs/ja.md) |
| Int4 | 8 | 1.865 | [ガイド](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored/blob/main/docs/ja.md) |
| Int8 | 8 | 2.446 | [ガイド](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored/blob/main/docs/ja.md) |
| NVFP4 | 8 | 1.919 | [ガイド](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored/blob/main/docs/ja.md) |
| BF16 | 19 | 3.590 | [ガイド](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored/blob/main/docs/ja.md) |

## LFM3-VL-2B-Uncensored-GGUF

**1.92B · 128,000 トークン** · 端末上の画像・動画理解、図表の読み取り、物体の位置特定 · [用途と入力例](README.ja.md#lfm3-vl) · [評価記録](README.ja.md#eval-lfm3-vl)

| バージョン | 元のリポジトリ · ファイル数 | 元のリポジトリ · GiB | 専用ダウンロード先 |
|---|---:|---:|---|
| BF16 | 2 | 3.582 | [LFM3-VL-2B-Uncensored-GGUF-BF16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-BF16/blob/main/docs/ja.md) |
| F16 | 2 | 3.582 | [LFM3-VL-2B-Uncensored-GGUF-F16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-F16/blob/main/docs/ja.md) |
| Q4_K_M | 2 | 1.377 | [LFM3-VL-2B-Uncensored-GGUF-Q4_K_M](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Q4_K_M/blob/main/docs/ja.md) |
| Q6_K | 2 | 1.683 | [LFM3-VL-2B-Uncensored-GGUF-Q6_K](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Q6_K/blob/main/docs/ja.md) |
| Q8_0 | 2 | 2.072 | [LFM3-VL-2B-Uncensored-GGUF-Q8_0](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Q8_0/blob/main/docs/ja.md) |

[元のリポジトリ](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF) · [ガイド](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF/blob/main/docs/ja.md)

## Spark-X2.5-4B-Abliterixed-MLX

**4B · 1,048,576 トークン** · 多言語テキスト、翻訳、推論、コーディング、ツール呼び出し · [用途と入力例](README.ja.md#spark) · [評価記録](README.ja.md#eval-spark)

| バージョン | 元のリポジトリ · ファイル数 | 元のリポジトリ · GiB | 専用ダウンロード先 |
|---|---:|---:|---|
| 4bit | 16 | 2.613 | [Spark-X2.5-4B-Abliterixed-MLX-4bit](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX-4bit/blob/main/docs/ja.md) |
| 6bit | 16 | 3.493 | [Spark-X2.5-4B-Abliterixed-MLX-6bit](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX-6bit/blob/main/docs/ja.md) |
| 8bit | 16 | 4.372 | [Spark-X2.5-4B-Abliterixed-MLX-8bit](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX-8bit/blob/main/docs/ja.md) |

[元のリポジトリ](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX) · [ガイド](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX/blob/main/docs/ja.md)

## Spark-X2.5-4B-Abliterixed

**4B · 1,048,576 トークン** · 多言語テキスト、翻訳、推論、コーディング、ツール呼び出し · [用途と入力例](README.ja.md#spark) · [評価記録](README.ja.md#eval-spark)

[元のリポジトリ](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed) · [ガイド](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed/blob/main/docs/ja.md)

| バージョン | 元のリポジトリ · ファイル数 | 元のリポジトリ · GiB | 専用ダウンロード先 |
|---|---:|---:|---|
| BF16 | 14 | 7.669 | [ガイド](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed/blob/main/docs/ja.md) |
| FP8 | 16 | 4.154 | [ガイド](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed/blob/main/docs/ja.md) |
| NVFP4 | 16 | 2.613 | [ガイド](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed/blob/main/docs/ja.md) |

## Qwen3.8-Flash-Next-FP8-Abliterated-MLX

**125B + 51B n-gram + 4B MTP · 活性化 6B · 262,144 トークン** · 長文・複数ファイルのコード解析、多段階推論、ツール呼び出し · [用途と入力例](README.ja.md#flash) · [評価記録](README.ja.md#eval-flash)

| バージョン | 元のリポジトリ · ファイル数 | 元のリポジトリ · GiB | 専用ダウンロード先 |
|---|---:|---:|---|
| 4bit | 286 | 162.139 | [Qwen3.8-Flash-Next-FP8-Abliterated-MLX-4bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-4bit/blob/main/docs/ja.md) |
| 6bit | 285 | 191.401 | [Qwen3.8-Flash-Next-FP8-Abliterated-MLX-6bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-6bit/blob/main/docs/ja.md) |
| 8bit | 286 | 220.662 | [Qwen3.8-Flash-Next-FP8-Abliterated-MLX-8bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-8bit/blob/main/docs/ja.md) |

[元のリポジトリ](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX) · [ガイド](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX/blob/main/docs/ja.md)

## Qwen3.8-Flash-Next-FP8-Abliterated-GGUF

**125B + 51B n-gram + 4B MTP · 活性化 6B · 262,144 トークン** · 長文・複数ファイルのコード解析、多段階推論、ツール呼び出し · [用途と入力例](README.ja.md#flash) · [評価記録](README.ja.md#eval-flash)

| バージョン | 元のリポジトリ · ファイル数 | 元のリポジトリ · GiB | 専用ダウンロード先 |
|---|---:|---:|---|
| Q4_K_M | 1 | 110.946 | [Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q4_K_M](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q4_K_M/blob/main/docs/ja.md) |
| Q6_K | 1 | 156.105 | [Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q6_K](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q6_K/blob/main/docs/ja.md) |
| Q8_0 | 1 | 175.281 | [Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q8_0](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q8_0/blob/main/docs/ja.md) |

[元のリポジトリ](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF) · [ガイド](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF/blob/main/docs/ja.md)

## Qwen3.8-27B-Abliterated-MTP-MLX

**27B · 262,144 トークン** · 図表・動画の推論、コード生成、複数段階のツール利用 · [用途と入力例](README.ja.md#qwen27) · [評価記録](README.ja.md#eval-qwen27)

| バージョン | 元のリポジトリ · ファイル数 | 元のリポジトリ · GiB | 専用ダウンロード先 |
|---|---:|---:|---|
| 4bit | 14 | 15.193 | [Qwen3.8-27B-Abliterated-MTP-MLX-4bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX-4bit/blob/main/docs/ja.md) |
| 6bit | 16 | 21.554 | [Qwen3.8-27B-Abliterated-MTP-MLX-6bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX-6bit/blob/main/docs/ja.md) |
| 8bit | 17 | 27.914 | [Qwen3.8-27B-Abliterated-MTP-MLX-8bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX-8bit/blob/main/docs/ja.md) |

[元のリポジトリ](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX) · [ガイド](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX/blob/main/docs/ja.md)

## Qwen3.8-27B-Abliterated-MTP-GGUF

**27B · 262,144 トークン** · 図表・動画の推論、コード生成、複数段階のツール利用 · [用途と入力例](README.ja.md#qwen27) · [評価記録](README.ja.md#eval-qwen27)

| バージョン | 元のリポジトリ · ファイル数 | 元のリポジトリ · GiB | 専用ダウンロード先 |
|---|---:|---:|---|
| Q4_K_M | 2 | 15.897 | [Qwen3.8-27B-Abliterated-MTP-GGUF-Q4_K_M](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q4_K_M/blob/main/docs/ja.md) |
| Q4_K_S | 2 | 14.985 | [Qwen3.8-27B-Abliterated-MTP-GGUF-Q4_K_S](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q4_K_S/blob/main/docs/ja.md) |
| Q6_K | 2 | 21.142 | [Qwen3.8-27B-Abliterated-MTP-GGUF-Q6_K](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q6_K/blob/main/docs/ja.md) |
| Q8_0 | 2 | 27.218 | [Qwen3.8-27B-Abliterated-MTP-GGUF-Q8_0](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q8_0/blob/main/docs/ja.md) |

[元のリポジトリ](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF) · [ガイド](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF/blob/main/docs/ja.md)

## Qwen3.8-27B-Abliterated-MTP

**27B · 262,144 トークン** · 図表・動画の推論、コード生成、複数段階のツール利用 · [用途と入力例](README.ja.md#qwen27) · [評価記録](README.ja.md#eval-qwen27)

[元のリポジトリ](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP) · [ガイド](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP/blob/main/docs/ja.md)

| バージョン | 元のリポジトリ · ファイル数 | 元のリポジトリ · GiB | 専用ダウンロード先 |
|---|---:|---:|---|
| BF16 | 63 | 50.975 | [ガイド](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP/blob/main/docs/ja.md) |
| FP4 | 64 | 19.166 | [ガイド](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP/blob/main/docs/ja.md) |
| FP8 | 64 | 29.095 | [ガイド](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP/blob/main/docs/ja.md) |
| INT4 | 64 | 18.103 | [ガイド](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP/blob/main/docs/ja.md) |
| INT8 | 64 | 29.095 | [ガイド](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP/blob/main/docs/ja.md) |

## GLM-5.3-Flash-Uncensored-MLX

**320B · 活性化 18B · 1,048,576 トークン** · マルチモーダル推論、ソフトウェア開発、ツール利用の計画 · [用途と入力例](README.ja.md#glm-full) · [評価記録](README.ja.md#eval-glm-full)

| バージョン | 元のリポジトリ · ファイル数 | 元のリポジトリ · GiB | 専用ダウンロード先 |
|---|---:|---:|---|
| 4bit | 77 | 160.848 | [GLM-5.3-Flash-Uncensored-MLX-4bit](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-MLX-4bit/blob/main/docs/ja.md) |
| 8bit | 77 | 309.855 | [GLM-5.3-Flash-Uncensored-MLX-8bit](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-MLX-8bit/blob/main/docs/ja.md) |

[元のリポジトリ](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-MLX) · [ガイド](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-MLX/blob/main/docs/ja.md)

## GLM-5.3-Flash-Uncensored

**320B · 活性化 18B · 1,048,576 トークン** · マルチモーダル推論、ソフトウェア開発、ツール利用の計画 · [用途と入力例](README.ja.md#glm-full) · [評価記録](README.ja.md#eval-glm-full)

[元のリポジトリ](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored) · [ガイド](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored/blob/main/docs/ja.md)

| バージョン | 元のリポジトリ · ファイル数 | 元のリポジトリ · GiB | 専用ダウンロード先 |
|---|---:|---:|---|
| FP8 | 76 | 305.815 | [ガイド](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored/blob/main/docs/ja.md) |
| NVFP4 | 76 | 170.162 | [ガイド](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored/blob/main/docs/ja.md) |

## GLM-5.3-Flash-Abliterated-LoRA-MLX

**LoRA r=1 · ベース 320B · 1,048,576 トークン** · GLM のアダプター 2 種を比較 · [用途と入力例](README.ja.md#glm) · [評価記録](README.ja.md#eval-glm)

[元のリポジトリ](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-MLX) · [ガイド](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-MLX/blob/main/docs/ja.md)

| バージョン | 元のリポジトリ · ファイル数 | 元のリポジトリ · GiB | 専用ダウンロード先 |
|---|---:|---:|---|
| V1 | 2 | 0.274 | [ガイド](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-MLX/blob/main/docs/ja.md) |
| V2 | 2 | 0.264 | [ガイド](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-MLX/blob/main/docs/ja.md) |

## GLM-5.3-Flash-Abliterated-LoRA-GGUF

**LoRA r=1 · ベース 320B · 1,048,576 トークン** · GLM のアダプター 2 種を比較 · [用途と入力例](README.ja.md#glm) · [評価記録](README.ja.md#eval-glm)

[元のリポジトリ](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-GGUF) · [ガイド](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-GGUF/blob/main/docs/ja.md)

| バージョン | 元のリポジトリ · ファイル数 | 元のリポジトリ · GiB | 専用ダウンロード先 |
|---|---:|---:|---|
| v1 | 1 | 0.268 | [ガイド](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-GGUF/blob/main/docs/ja.md) |
| v2 | 1 | 0.258 | [ガイド](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-GGUF/blob/main/docs/ja.md) |

## GLM-5.3-Flash-Abliterated-LoRA

**LoRA r=1 · ベース 320B · 1,048,576 トークン** · GLM のアダプター 2 種を比較 · [用途と入力例](README.ja.md#glm) · [評価記録](README.ja.md#eval-glm)

[元のリポジトリ](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA) · [ガイド](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA/blob/main/docs/ja.md)

| バージョン | 元のリポジトリ · ファイル数 | 元のリポジトリ · GiB | 専用ダウンロード先 |
|---|---:|---:|---|
| V1 | 2 | 0.275 | [ガイド](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA/blob/main/docs/ja.md) |
| V2 | 3 | 0.265 | [ガイド](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA/blob/main/docs/ja.md) |

## Spark-X2.5-4B-Abliterixed-GGUF

**4B · 1,048,576 トークン** · 多言語テキスト、翻訳、推論、コーディング、ツール呼び出し · [用途と入力例](README.ja.md#spark) · [評価記録](README.ja.md#eval-spark)

| バージョン | 元のリポジトリ · ファイル数 | 元のリポジトリ · GiB | 専用ダウンロード先 |
|---|---:|---:|---|
| Q4_K_M | 1 | 2.422 | [Spark-X2.5-4B-Abliterixed-GGUF-Q4_K_M](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Q4_K_M/blob/main/docs/ja.md) |
| Q6_K | 1 | 3.147 | [Spark-X2.5-4B-Abliterixed-GGUF-Q6_K](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Q6_K/blob/main/docs/ja.md) |
| Q8_0 | 1 | 4.075 | [Spark-X2.5-4B-Abliterixed-GGUF-Q8_0](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Q8_0/blob/main/docs/ja.md) |

[元のリポジトリ](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF) · [ガイド](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF/blob/main/docs/ja.md)

<a id="gguf-archives"></a>

<details>
<summary>GGUF アーカイブ</summary>

各アーカイブには複数の量子化形式が含まれます。リポジトリ全体をダウンロードすると、すべての形式が保存されます。必要な形式が一つだけの場合は、上の表から対応する専用リポジトリを選んでください。

[Qwen4-35B-A3B](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Archive/blob/main/docs/ja.md) · [Hy4 Flash](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-GGUF-Archive/blob/main/docs/ja.md) · [Qwen3.8-Flash-Next](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Archive/blob/main/docs/ja.md) · [GLM-5.3-Flash Uncensored](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Archive/blob/main/docs/ja.md) · [Spark-X2.5-4B](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Archive/blob/main/docs/ja.md)

</details>
