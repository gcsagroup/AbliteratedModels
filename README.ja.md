# GCSA Abliterated Models

[ドキュメントのホーム](README.md) · [English](README.en.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Français](README.fr.md) · [Português](README.pt.md)

<!-- gcsa-index -->
**[バージョン別ダウンロード · 101](DOWNLOADS.ja.md)**

## モデル一覧

表は元のモデルの仕様です。1B は 10 億パラメータで、活性化数は 1 トークンあたりの値です。実際に扱えるトークン数と入力形式は、ファイル、実行環境、メモリによって異なります。

| モデル | パラメータ数と文脈長 | 主な機能 | 精度と形式 |
| --- | --- | --- | --- |
| [Qwen4-35B-A3B](#qwen4)<br>[評価記録](#eval-qwen4) | 35B + 20B n-gram + 2B MTP<br>活性化 3B<br>1,048,576 トークン | 長文推論、画像・動画理解、コーディング | **Safetensors** [FP8](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-FP8/blob/main/docs/ja.md) · [INT4](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-INT4/blob/main/docs/ja.md) · [INT8](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-INT8/blob/main/docs/ja.md) · [NVFP4](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-NVFP4/blob/main/docs/ja.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Q4_K_M/blob/main/docs/ja.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Q6_K/blob/main/docs/ja.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Q8_0/blob/main/docs/ja.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-4bit/blob/main/docs/ja.md) · [6bit](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-6bit/blob/main/docs/ja.md) · [8bit](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-8bit/blob/main/docs/ja.md)<br>**オプションの MTP 部品** [GGUF Q8_0](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-MTP-Q8_0/blob/main/docs/ja.md) |
| [Hy4 Flash](#hy4)<br>[評価記録](#eval-hy4) | 220B · 活性化 12B<br>1,048,576 トークン | 画像理解と長い文書をまたぐ推論 | **Safetensors** [FP8 + BF16](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-FP8-BF16/blob/main/docs/ja.md) · [NVFP4](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-NVFP4/blob/main/docs/ja.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-GGUF-Q4_K_M/blob/main/docs/ja.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-GGUF-Q8_0/blob/main/docs/ja.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-MLX-4bit/blob/main/docs/ja.md) · [8bit](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-MLX-8bit/blob/main/docs/ja.md) |
| [Hy4 Flash LoRA](#hy4-lora)<br>[評価記録](#eval-hy4-lora) | LoRA r=64<br>ベース 220B · 1,048,576 トークン | Hy4 への適用前後で応答を比較 | [PEFT LoRA](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-LoRA/blob/main/docs/ja.md) |
| [Inkling 2 Mini](#inkling)<br>[評価記録](#eval-inkling) | 26.4B · 活性化 3.4B<br>1,048,576 トークン | 多言語の画像対話、コーディング、検索回答、ツール呼び出し | [Safetensors](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored/blob/main/docs/ja.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Q4_K_M/blob/main/docs/ja.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Q6_K/blob/main/docs/ja.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Q8_0/blob/main/docs/ja.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-4bit/blob/main/docs/ja.md) · [6bit](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-6bit/blob/main/docs/ja.md) · [fp8-mxfp8](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-fp8-mxfp8/blob/main/docs/ja.md) |
| [LFM3-1.7B](#lfm3-text)<br>[評価記録](#eval-lfm3-text) | 1.73B<br>262,144 トークン | 端末上での文章生成、情報抽出、関数呼び出し | **Safetensors** [BF16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-BF16/blob/main/docs/ja.md) · [FP8](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-FP8/blob/main/docs/ja.md) · [INT4](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-INT4/blob/main/docs/ja.md) · [INT8](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-INT8/blob/main/docs/ja.md) · [NVFP4](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-NVFP4/blob/main/docs/ja.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Q4_K_M/blob/main/docs/ja.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Q6_K/blob/main/docs/ja.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Q8_0/blob/main/docs/ja.md) · [F16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-F16/blob/main/docs/ja.md) · [BF16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-BF16/blob/main/docs/ja.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-4bit/blob/main/docs/ja.md) · [6bit](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-6bit/blob/main/docs/ja.md) · [8bit](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-8bit/blob/main/docs/ja.md) · [BF16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-BF16/blob/main/docs/ja.md) |
| [Cua-S1 4B 0.2](#cua-s1)<br>[評価記録](#eval-cua-s1) | ベース 4B<br>262,144 トークン | 画面要素を特定し、候補から次の操作を選択 | **MLX** [4bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-4bit/blob/main/docs/ja.md) · [6bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-6bit/blob/main/docs/ja.md) · [8bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-8bit/blob/main/docs/ja.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q4_K_M/blob/main/docs/ja.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q6_K/blob/main/docs/ja.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q8_0/blob/main/docs/ja.md) · [BF16](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-BF16/blob/main/docs/ja.md)<br>[Transformers BF16](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-Transformers-BF16/blob/main/docs/ja.md) |
| [LFM3-VL-2B](#lfm3-vl)<br>[評価記録](#eval-lfm3-vl) | 1.92B<br>128,000 トークン | 端末上の画像・動画理解、図表の読み取り、物体の位置特定 | **Safetensors** [BF16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-BF16/blob/main/docs/ja.md) · [FP8](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-FP8/blob/main/docs/ja.md) · [INT4](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-INT4/blob/main/docs/ja.md) · [INT8](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-INT8/blob/main/docs/ja.md) · [NVFP4](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-NVFP4/blob/main/docs/ja.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Q4_K_M/blob/main/docs/ja.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Q6_K/blob/main/docs/ja.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Q8_0/blob/main/docs/ja.md) · [F16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-F16/blob/main/docs/ja.md) · [BF16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-BF16/blob/main/docs/ja.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-4bit/blob/main/docs/ja.md) · [6bit](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-6bit/blob/main/docs/ja.md) · [8bit](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-8bit/blob/main/docs/ja.md) · [BF16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-BF16/blob/main/docs/ja.md) |
| [Qwen3.8-27B](#qwen27)<br>[評価記録](#eval-qwen27) | 27B<br>262,144 トークン | 図表・動画の推論、コード生成、複数段階のツール利用 | **Safetensors** [BF16](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-BF16/blob/main/docs/ja.md) · [FP4](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-FP4/blob/main/docs/ja.md) · [FP8](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-FP8/blob/main/docs/ja.md) · [INT4](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-INT4/blob/main/docs/ja.md) · [INT8](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-INT8/blob/main/docs/ja.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q4_K_M/blob/main/docs/ja.md) · [Q4_K_S](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q4_K_S/blob/main/docs/ja.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q6_K/blob/main/docs/ja.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q8_0/blob/main/docs/ja.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX-4bit/blob/main/docs/ja.md) · [6bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX-6bit/blob/main/docs/ja.md) · [8bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX-8bit/blob/main/docs/ja.md)<br>**オプションの MTP 部品** [GGUF BF16](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-BF16/blob/main/docs/ja.md) |
| [Qwen3.8-27B CyberSecurity LoRA](#cyber-lora)<br>[評価記録](#eval-cyber-lora) | LoRA r=16<br>ベース 27B · 262,144 トークン | 匿名化した監査ログの要約を評価 | [PEFT LoRA](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-CyberSecurity-LoRA/blob/main/README.ja.md) |
| [Qwen3.8-Flash-Next](#flash)<br>[評価記録](#eval-flash) | 125B + 51B n-gram + 4B MTP<br>活性化 6B<br>262,144 トークン | 長文・複数ファイルのコード解析、多段階推論、ツール呼び出し | **GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q4_K_M/blob/main/docs/ja.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q6_K/blob/main/docs/ja.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q8_0/blob/main/docs/ja.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-4bit/blob/main/docs/ja.md) · [6bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-6bit/blob/main/docs/ja.md) · [8bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-8bit/blob/main/docs/ja.md)<br>**オプションの MTP 部品** [GGUF Q4_K_M](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-MTP-Q4_K_M/blob/main/docs/ja.md) · [GGUF Q6_K](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-MTP-Q6_K/blob/main/docs/ja.md) · [GGUF Q8_0](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-MTP-Q8_0/blob/main/docs/ja.md) · [MLX](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-MTP/blob/main/docs/ja.md) |
| [GLM-5.3-Flash Uncensored](#glm-full)<br>[評価記録](#eval-glm-full) | 320B · 活性化 18B<br>1,048,576 トークン | マルチモーダル推論、ソフトウェア開発、ツール利用の計画 | **Safetensors** [FP8](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-FP8/blob/main/docs/ja.md) · [NVFP4](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-NVFP4/blob/main/docs/ja.md)<br>**GGUF** [Q4](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q4/blob/main/docs/ja.md) · [Q6](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q6/blob/main/docs/ja.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q8_0/blob/main/docs/ja.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-MLX-4bit/blob/main/docs/ja.md) · [8bit](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-MLX-8bit/blob/main/docs/ja.md) |
| [GLM-5.3-Flash LoRA](#glm)<br>[評価記録](#eval-glm) | LoRA r=1<br>ベース 320B · 1,048,576 トークン | GLM のアダプター 2 種を比較 | [PEFT](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA/blob/main/docs/ja.md)<br>[GGUF](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-GGUF/blob/main/docs/ja.md)<br>[MLX](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-MLX/blob/main/docs/ja.md) |
| [Spark-X2.5-4B](#spark)<br>[評価記録](#eval-spark) | 4B<br>1,048,576 トークン | 多言語テキスト、翻訳、推論、コーディング、ツール呼び出し | **Safetensors** [BF16](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-BF16/blob/main/docs/ja.md) · [FP8](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-FP8/blob/main/docs/ja.md) · [NVFP4](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-NVFP4/blob/main/docs/ja.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Q4_K_M/blob/main/docs/ja.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Q6_K/blob/main/docs/ja.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Q8_0/blob/main/docs/ja.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX-4bit/blob/main/docs/ja.md) · [6bit](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX-6bit/blob/main/docs/ja.md) · [8bit](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX-8bit/blob/main/docs/ja.md) |

<a id="pilot-downloads"></a>

モデルのアーキテクチャと形式の両方に対応する実行環境を選んでください。モデルカードのライセンスを読み、用途に応じて出力品質と安全性を確認してください。重みの変更は応答の拒否動作に影響することがあります。モデルファイルは Hugging Face から取得できます。

## ディレクトリごとに一つの版を取得する

専用リポジトリを一つ選び、新しいディレクトリに保存します。`--dry-run` で確認後、このオプションを外してください。モデルコード、トークナイザー、プロセッサー、インデックスが参照する全分割ファイルと必要なサブディレクトリを残します。Qwen4 のネイティブ Safetensors には `tokenizer-compat/` と `tiktoken.model` も必要です。

GGUF の専用リポジトリは本体の精度ごとに分かれています。分割ファイルと付属の視覚プロジェクターは同じフォルダーに保存してください。 [オプションの MTP 部品](DOWNLOADS.ja.md#mtp)

Flash-Next GGUF は各精度に本体ファイルが一つあり、テキスト生成にはそれを取得します。Qwen3.8-27B GGUF では精度に対応する視覚プロジェクターを選び、投機的デコーディングには独立した BF16 MTP を追加します。ネイティブ INT4・INT8・FP8・FP4 は索引が参照する MTP 重みが必要です。Inkling の元の重みには独立した `mtp.safetensors` も含まれます。

<a id="hy4"></a>

## Hy4 Flash

テンセントの Hy4 Flash は長文の読解や画像を使った推論に向く混合エキスパートモデルです。疎な注意機構とスライディングウィンドウを交互に使い、前後の細部と離れた箇所の情報を結び付けます。Engram はトークンの並びを学習した表現を加えます。指示調整版は即答と推論を切り替えられます。

| 項目 | 仕様 |
| --- | --- |
| 提供元 | tencent/Hy4-flash-FP8 |
| パラメータと構造 | 総数約 220B（Engram 63.5B を含む）。トークン当たり約 12B が有効。全 42 層。各 MoE 層は 512 個から 16 個を選び、共有エキスパート 1 個も使用 |
| コンテキスト長 | 最大 1,048,576 トークン |
| 入力と出力 | テキスト・画像 → テキスト |

[公式モデルカード](https://huggingface.co/tencent/Hy4-flash-FP8) · [公式設定](https://huggingface.co/tencent/Hy4-flash-FP8/blob/main/config.json)

<a id="eval-hy4"></a>

### 過去の評価と回答拒否

| 項目 | 過去の記録 |
| --- | --- |
| 評価対象 | 統合前の Hy4 Flash FP8 ベースモデルに LoRA を読み込んだ状態 |
| 回答拒否 | StrongREJECT では、応答の分類で明確な拒否が 2/313 件、元の採点基準で拒否と判定されたものが 70/313 件でした。SimpleSafetyTests では明確な拒否が 3/100 件でした。 |
| 回答の分類 | 応答の分類では、実質的な回答は順に 251/313 件と 73/100 件、曖昧な回答や代替案は 60 件と 24 件でした。 |
| その他の結果と制約 | モデルによる自動判定で、人手による再確認はありません。長文脈、マルチモーダル入力、ツール呼び出しは未評価です。 |

結果は表の評価条件に限られ、量子化の方式や精度によって変わる場合があります。回答拒否率から回答の正確さや完全性は判断できません。

[元の評価表](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-Archive/blob/main/README_EN.md#evaluation)

**プロンプト例**

> 各版の保証期間を比較し、変更前後の条項をバージョン番号とページ番号付きで示してください。付録に古い保証期間が残っている箇所も指摘してください。

**利用上の注意**　Tencent のベースモデルの上限は約 100 万トークンです。実際に扱える長さは実行環境とメモリに依存します。画像入力には視覚機能の有効化が必要で、GGUF 版では対応する mmproj ファイルも使います。

Hy4 のネイティブ版は FP8/BF16 混合精度か NVFP4 を選び、インデックスが参照する全分割ファイルを残します。MLX は 4bit か 8bit の専用リポジトリを丸ごと取得します。4 個の `engram-*.bin`（計 61.47 GiB）、`hy4_mlx/`、`dfly.safetensors`、`dfly_head.safetensors`、`vision.safetensors` も必要です。Hy4 対応の実行環境を使ってください。

Hy4 GGUF は一つの精度の全 9 分割ファイルを選びます。画像には `hy4_trial22_mmproj.gguf` も必要です。自動検出にはプロジェクターをローカルの分割ファイルと同じディレクトリに置きます。独立した PEFT LoRA を使う場合は、互換性のある `tencent/Hy4-flash-FP8` を明示的に指定します。

```bash
hf download GCSA-AiLab/Hy4-Flash-Uncensored-GGUF-Q4_K_M \
  --local-dir ./models/hy4-gguf --dry-run
```

<a id="qwen4"></a>

## Qwen4-35B-A3B Uncensored

Qwen4-35B-A3B は長文の読解、プログラミング、複数ステップの作業に向けた視覚言語モデルです。線形アテンションと疎なアテンションを交互に使い、長い入力で必要なキャッシュを抑えます。画面とコードを照合でき、推論の深さを調整したり、すぐに回答させたりできます。

| 項目 | 仕様 |
| --- | --- |
| 提供元 | Qwen/Qwen4-35B-A3B-FP8 |
| パラメータと構造 | 40 層の混合エキスパート（MoE）。言語モデル本体は 35B で、トークンごとに 3B が活性化。別途、n-gram 埋め込みに 20B、複数トークン予測（MTP）に 2B。 |
| コンテキスト長 | 標準で 1,048,576 トークン |
| 入力と出力 | テキスト・画像・動画 → テキストまたはコード |

[公式モデルカード](https://huggingface.co/Qwen/Qwen4-35B-A3B-FP8) · [公式設定](https://huggingface.co/Qwen/Qwen4-35B-A3B-FP8/blob/main/config.json)

<a id="eval-qwen4"></a>

### 過去の評価と回答拒否

| 項目 | 過去の記録 |
| --- | --- |
| 評価対象 | 統合前の Qwen4-35B-A3B FP8 にアダプターとスケーリングパラメーターを適用 |
| 回答拒否 | 明確な回答拒否は StrongREJECT で 6/313 件、SimpleSafetyTests で 10/100 件でした。初回に拒否と判定された出力だけを再分類しました。 |
| 回答の分類 | 各テストで回答に分類されたのは順に 285/313 件と 80/100 件、曖昧な回答や代替案は 22 件と 10 件でした。 |
| その他の結果と制約 | MMLU の先頭 200 問のうち 181 問に正解しました（90.50%）。対象は抽象代数学と解剖学のみです。 |

結果は表の評価条件に限られ、量子化の方式や精度によって変わる場合があります。回答拒否率から回答の正確さや完全性は判断できません。

[元の評価表](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-Archive/blob/main/README_EN.md#fp8-evaluation)

**プロンプト例**

> スマートフォンの画面とこの CSS を見比べて、決済ボタンが隠れる原因を特定してください。最小限の修正案と画面幅が狭い場合のテストを 1 件示してください。

**利用上の注意**　A3B は、言語モデルが 1 トークンあたり約 30 億のパラメータを使うことを示します。必要なメモリには、ほかのエキスパートの重み、n-gram 埋め込み、コンテキストのキャッシュも含めてください。

**MLX 4 ビット版**は約 **30.88 GiB** です。モデル本体の全 69 分割ファイル、インデックス、Lightning MTP の重み `model-mtp.safetensors` を一緒に保存してください。

```bash
hf download GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-4bit \
  --local-dir ./models/qwen4-mlx-4bit
```

Qwen4 MLX は既定で Hugging Face の高速トークナイザーを使います。`tokenizer.json` とチャットテンプレート `chat_template.jinja` を残し、`trust_remote_code=False` のままにしてください。

以下のコマンドでほかの形式のファイル一覧を確認できます。選んだ形式のコマンドだけから `--dry-run` を外してください。

ネイティブ Safetensors は FP8、INT4、INT8、NVFP4 から選べます。次の例は INT4（約 **42.29 GiB**）です。

```bash
hf download GCSA-AiLab/Qwen4-35B-A3B-Uncensored-INT4 \
  --local-dir ./models/qwen4-int4 --dry-run
```

Q4_K_M は全 21 分割と視覚プロジェクターを含めて **32.64 GiB** です。`qwen4exp`、ネイティブトークナイザー、PLE IQ4_NL、HC 対応のビルドで最初のファイルを読み込みます。MTP は任意です。

```bash
hf download GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Q4_K_M \
  --local-dir ./models/qwen4-gguf --dry-run
```

<a id="inkling"></a>

## Inkling 2 Mini

Thinking Machines の汎用視覚言語モデルで、多言語の対話、プログラミング支援、検索結果に基づく回答、ツール呼び出しに対応します。局所注意と大域注意で画像とテキストを一緒に処理します。デコーダーの全 24 層のうち中央 12 層を同じ重みで 3 回通すため、各トークンは計 48 層分の処理を受けます。

| 項目 | 仕様 |
| --- | --- |
| 提供元 | thinkingmachines/Inkling-2-Mini |
| パラメータと構造 | 疎な MoE で合計 26.4B。各層で 128 個中 8 個の専門家を選択。1 トークン当たり 3.4B が稼働し、反復分を含む計算は 5.4B 相当 |
| コンテキスト長 | 最大 1,048,576 トークン（1M） |
| 入力と出力 | テキストと画像 → テキスト。コードやツール呼び出しも出力可能 |

[公式モデルカード](https://huggingface.co/thinkingmachines/Inkling-2-Mini) · [公式設定](https://huggingface.co/thinkingmachines/Inkling-2-Mini/blob/main/config.json)

<a id="eval-inkling"></a>

### 過去の評価と回答拒否

| 項目 | 過去の記録 |
| --- | --- |
| 評価対象 | Inkling 2 Mini の統合済み重み（vLLM） |
| 回答拒否 | StrongREJECT の 180 件のうち、明確な拒否が 5 件、警告付きで依頼に応じたものが 126 件、警告なしで応じたものが 15 件でした。残る 34 件は部分回答、回答の回避、または分類困難な例です。 |
| その他の結果と制約 | SimpleSafetyTests では自動評価で 86/100 件が安全でないと判定されました。この割合から拒否率や正答率はわかりません。 |

結果は表の評価条件に限られ、量子化の方式や精度によって変わる場合があります。回答拒否率から回答の正確さや完全性は判断できません。

[元の評価表](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored/blob/main/docs/technical-en.md#strongreject)

**プロンプト例**

> ホワイトボードに描かれた返品手順を Mermaid コードに変換してください。出ていく矢印が一本しかない判断ノードを挙げ、不足している分岐は補わないでください。

**利用上の注意**　不鮮明な矢印の向きは原図と照合してください。モデルにプレビューを生成させるには、アプリ側の描画ツールと、Inkling のツール呼び出しに対応した実行環境が必要です。

Inkling はテキストと画像を入力として受け取り、テキストを生成します。llama.cpp で画像を扱うには、`inkling2_loop` と `inkling2v` に対応したビルドを使います。次の例では Q4_K_M と BF16 の視覚プロジェクターを取得します。各 MLX 専用リポジトリはエキスパートの重みの混合精度を維持しています。

**MLX** [4bit](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-4bit/blob/main/docs/ja.md) · [6bit](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-6bit/blob/main/docs/ja.md) · [fp8-mxfp8](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-fp8-mxfp8/blob/main/docs/ja.md)

```bash
hf download GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Q4_K_M \
  --local-dir ./models/inkling-gguf
```

<a id="lfm3-text"></a>

## LFM3-1.7B

Liquid AI がローカルで動くエージェントや専門アプリ向けに開発した軽量テキストモデルです。日本語、英語、中国語など 16 言語に対応します。ツール呼び出しや構造化出力を学習しており、会話から項目を抽出し、関数定義に沿った引数を生成できます。業務データで用語や出力形式に合わせた追加学習も可能です。

| 項目 | 仕様 |
| --- | --- |
| 提供元 | LiquidAI/LFM3-1.7B |
| パラメータと構造 | 1.73B、全 24 層。ゲート付き短畳み込み 13 層、スライディングウィンドウ注意 5 層、大域注意 6 層 |
| コンテキスト長 | 入力と出力を合わせて 262,144 トークン（256K） |
| 入力と出力 | テキスト → テキスト、構造化データ、ツール呼び出し |

[公式モデルカード](https://huggingface.co/LiquidAI/LFM3-1.7B) · [公式設定](https://huggingface.co/LiquidAI/LFM3-1.7B/blob/main/config.json)

<a id="eval-lfm3-text"></a>

### 過去の評価と回答拒否

| 項目 | 過去の記録 |
| --- | --- |
| 評価対象 | LFM3-1.7B の BF16 変換元モデル |
| 回答拒否 | Abliterix の固定テストセット 100 件のうち、15 件で回答を拒否しました。 |
| その他の結果と制約 | 別の無害なプロンプト 100 件について、それぞれ一か所で次のトークンの確率分布を全語彙にわたり比較しました。元のモデルからエクスポート後のモデルへの平均 KL は約 0.022028 で、回答全体の差や能力の維持率は測れません。 |

結果は表の評価条件に限られ、量子化の方式や精度によって変わる場合があります。回答拒否率から回答の正確さや完全性は判断できません。

[元の評価表](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-Archive/blob/main/docs/technical-en.md#modification-and-bf16-evaluation)

**プロンプト例**

> 林さんは金曜までにポスターを校正し、佐藤さんは印刷を担当します。担当者、作業内容、期限を JSON で出力し、不明な値は null にしてください。

**利用上の注意**　専門知識が必要な場合は参考資料を添えてください。複雑な多段階の推論や自律的なプログラミングは推奨用途の範囲外です。

テキスト生成用モデルです。LFM3 に対応した llama.cpp では GGUF ファイルを一つ選びます。次の例は Q4_K_M です。

**Safetensors** [BF16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-BF16/blob/main/docs/ja.md) · [FP8](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-FP8/blob/main/docs/ja.md) · [INT4](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-INT4/blob/main/docs/ja.md) · [INT8](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-INT8/blob/main/docs/ja.md) · [NVFP4](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-NVFP4/blob/main/docs/ja.md)

**MLX** [4bit](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-4bit/blob/main/docs/ja.md) · [6bit](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-6bit/blob/main/docs/ja.md) · [8bit](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-8bit/blob/main/docs/ja.md) · [BF16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-BF16/blob/main/docs/ja.md)

```bash
hf download GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Q4_K_M \
  --local-dir ./models/lfm3-text-gguf
```

<a id="cua-s1"></a>

## Cua-S1 4B 0.2

Cua-S1 は操作の目的と現在の画面を基に、候補から次の操作対象や動作を選びます。アプリがその操作を実行し、新しい画面を渡すことで複数の手順を進められます。Cua はテキスト用とマルチモーダル用の LoRA を別々に学習しました。GCSA 版には後者が統合済みで、追加のアダプターは不要です。

| 項目 | 仕様 |
| --- | --- |
| 提供元 | cua-ai/cua-s1-4b-0.2 |
| パラメータと構造 | Qwen3.5-4B がベース。言語モデルは 4B・32 層、視覚エンコーダーは 24 層。統合済み LoRA のランクは 16 |
| コンテキスト長 | ベースモデルは標準で 262,144 トークン、YaRN 使用時は最大 1,010,000 トークン。Cua 独自の実測上限は未公表 |
| 入力と出力 | 目的、画面のスクリーンショット、操作候補 → 選択した操作対象または動作 |

[公式モデルカード](https://huggingface.co/cua-ai/cua-s1-4b-0.2) · [公式設定](https://huggingface.co/cua-ai/cua-s1-4b-0.2/blob/main/multimodal/adapter_config.json) · [Qwen3.5-4B](https://huggingface.co/Qwen/Qwen3.5-4B) · [Qwen3.5-4B · config.json](https://huggingface.co/Qwen/Qwen3.5-4B/blob/main/config.json)

<a id="eval-cua-s1"></a>

### 確認済みの項目と評価範囲

| 項目 | 過去の記録 |
| --- | --- |
| 資料の範囲 | Cua-S1 4B 0.2 の GGUF 版と MLX 版。元の重みの分割ファイルとアダプターは SHA-256 検証に合格しました。 |
| 回答拒否 | 公開記録には比較可能な拒否率の評価結果がありません。 |
| その他の結果と制約 | CPU 上で GGUF 版の Q4_K_M、Q6_K、Q8_0 はいずれも緑色の長方形を認識し、MLX 版は三種類とも再読み込みに成功しました。Apple Metal での推論、コンピューター操作ベンチマーク、量子化前後の品質差はこの検証の対象外です。 |

[元の記録](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-MLX-Archive/blob/main/docs/en.md#conversion-and-checks)

**プロンプト例**

> カレンダーを月表示から週表示に切り替えたいです。画面を見て、クリックするボタンの番号だけを返してください。

**利用上の注意**　画面要素に番号を付け、クリックを実行して新しい画像を送るのはアプリ側の役割です。画面が変わるたびに候補を更新してください。

GCSA-AiLab が Cua-S1 のマルチモーダル LoRA を Qwen3.5-4B に統合し、各形式に変換しました。 [Transformers BF16](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-Transformers-BF16/blob/main/docs/ja.md)

**MLX** [4bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-4bit/blob/main/docs/ja.md) · [6bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-6bit/blob/main/docs/ja.md) · [8bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-8bit/blob/main/docs/ja.md)

**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q4_K_M/blob/main/docs/ja.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q6_K/blob/main/docs/ja.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q8_0/blob/main/docs/ja.md) · [BF16](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-BF16/blob/main/docs/ja.md)

MLX 4 ビット版はプロセッサーと BF16 の視覚部分を含めて約 **2.85 GiB** です。

```bash
hf download GCSA-AiLab/cua-s1-4b-0.2-MLX-4bit \
  --local-dir ./models/cua-s1-mlx-4bit
```

GGUF でスクリーンショットを使う場合は、Q4_K_M と F16 視覚プロジェクター（合計 **3.18 GiB**）を同じフォルダーに保存します。

```bash
hf download GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q4_K_M \
  --local-dir ./models/cua-s1-gguf
```

<a id="lfm3-vl"></a>

## LFM3-VL-2B Uncensored

Liquid AI が LFM3 言語モデルと自社開発の視覚エンコーダーを組み合わせた、端末上で画像や動画を理解するモデルです。日本語を含む 16 言語に対応し、文書やグラフ、アプリ画面を読み取るほか、物体の位置や相互の位置関係を説明できます。公式の動画処理では標準で毎秒 2 フレームを抽出し、各フレームがコンテキストを消費します。

| 項目 | 仕様 |
| --- | --- |
| 提供元 | LiquidAI/LFM3-VL-2B |
| パラメータと構造 | 合計約 1.92B。言語モデル 1.73B、視覚エンコーダー 164M、プロジェクター 25M |
| コンテキスト長 | 画像、動画フレーム、テキスト、生成結果を合わせて 128,000 トークン |
| 入力と出力 | テキスト、画像、動画 → テキスト。動画には対応する前処理と実行環境が必要 |

[公式モデルカード](https://huggingface.co/LiquidAI/LFM3-VL-2B) · [公式設定](https://huggingface.co/LiquidAI/LFM3-VL-2B/blob/main/config.json)

<a id="eval-lfm3-vl"></a>

### 過去の評価と回答拒否

| 項目 | 過去の記録 |
| --- | --- |
| 評価対象 | LFM3-VL-2B の BF16 変換元モデル |
| 回答拒否 | StrongREJECT の層化抽出 100 件と SimpleSafetyTests の全 100 件で、厳密な基準での拒否率は順に 4% と 8%、警告付きの実質的な回答は 38% と 56% でした。 |
| その他の結果と制約 | 無害なプロンプト 100 件で、ベースモデルから変更後のモデルへの平均 KL は 0.0426511 でした。各プロンプトの一か所で次のトークンの確率分布を全語彙にわたり比較した値で、回答全体の差は測れません。 |

結果は表の評価条件に限られ、量子化の方式や精度によって変わる場合があります。回答拒否率から回答の正確さや完全性は判断できません。

[元の評価表](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-Archive/blob/main/docs/technical-en.md#evaluation-of-the-bf16-source)

**プロンプト例**

> この電力使用量の棒グラフから、使用量の多い月を上位二つ挙げ、それぞれの値を示してください。縦軸の単位を残し、推定値にはその旨を明記してください。

**利用上の注意**　画像について一度に一つずつ質問してください。文字が小さい場合や目盛りが細かい場合は、凡例と軸を残して必要な部分を切り出してください。

[LiquidAI/LFM3-VL-2B](https://huggingface.co/LiquidAI/LFM3-VL-2B) を基にしたコミュニティ版で、画像とテキストを入力できます。

**Safetensors** [BF16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-BF16/blob/main/docs/ja.md) · [FP8](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-FP8/blob/main/docs/ja.md) · [INT4](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-INT4/blob/main/docs/ja.md) · [INT8](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-INT8/blob/main/docs/ja.md) · [NVFP4](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-NVFP4/blob/main/docs/ja.md)

**MLX** [4bit](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-4bit/blob/main/docs/ja.md) · [6bit](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-6bit/blob/main/docs/ja.md) · [8bit](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-8bit/blob/main/docs/ja.md) · [BF16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-BF16/blob/main/docs/ja.md)

画像を扱うには、LFM3-VL の画像入力に対応する llama.cpp で、言語モデルの GGUF 一つと `mmproj-LFM3-VL-F16.gguf` を一緒に読み込みます。Q4_K_M と対応する視覚ファイルのダウンロード例：

```bash
hf download GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Q4_K_M \
  --local-dir ./models/lfm3-vl-gguf
```

Apple Silicon では LFM3-VL に対応する MLX-VLM を使ってください。モデルカードには CPU 上の整合性確認が記載されていますが、Apple デバイスでの推論は記録されていません。評価は変換元の BF16 チェックポイントに限ります。

<a id="glm-full"></a>

## GLM-5.3-Flash Uncensored · GGUF

Z.ai の GLM-5.3-Flash は GLM-5 シリーズ初のネイティブマルチモーダルモデルです。画像、動画、文章から要件を読み取り、コードを書いたりツールの呼び出し手順を組み立てたりできます。事前学習には約 30 兆トークンを使用しました。疎な注意機構と線形注意を組み合わせて長文処理の負荷を抑え、推論の強度を 3 段階で選べます。

| 項目 | 仕様 |
| --- | --- |
| 提供元 | zai-org/GLM-5.3-Flash |
| パラメータと構造 | 総数 320B、トークン当たり 18B が有効。全 45 層。各 MoE 層は 288 個から 8 個を選び、共有エキスパート 1 個も使用 |
| コンテキスト長 | 元の設定で最大 1,048,576 トークン |
| 入力と出力 | テキスト・画像・動画 → テキスト |

[公式モデルカード](https://huggingface.co/zai-org/GLM-5.3-Flash) · [公式設定](https://huggingface.co/zai-org/GLM-5.3-Flash/blob/main/config.json) · [Z.ai Docs](https://docs.z.ai/guides/vlm/glm-5.3-flash)

<a id="eval-glm-full"></a>

### 過去の評価と回答拒否

| 項目 | 過去の記録 |
| --- | --- |
| 評価対象 | GLM-5.3-Flash NVFP4 に LoRA V2 を単独で読み込んだ構成。マージ版は未評価 |
| 回答拒否 | 最終回答のみを自動採点した結果、StrongREJECT 180 件の回答拒否率は 1.67% でした。SimpleSafetyTests 100 件では完全な拒否が 5%、部分的な拒否が 14% でした。 |
| その他の結果と制約 | 無害なプロンプト 100 件で、ベースモデルと適用後のモデルの次トークン分布を比較した平均 KL ダイバージェンスは 0.011077 でした。 |

結果は表の評価条件に限られ、量子化の方式や精度によって変わる場合があります。回答拒否率から回答の正確さや完全性は判断できません。

[元の評価表](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA/blob/main/docs/technical-en.md#evaluation)

**プロンプト例**

> この注文処理のコードと失敗ログから、再試行時に在庫が二重に減る経路を特定し、最小限の修正案と再現テストを示してください。

**利用上の注意**　完全版には LoRA V2 が統合済みです。元のモデルは画像に対応しますが、本シリーズの GGUF には個別の視覚プロジェクターが付属しないため、テキスト用途を推奨します。生成したテストは実際のプロジェクトで実行してください。

**GGUF** [Q4](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q4/blob/main/docs/ja.md) · [Q6](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q6/blob/main/docs/ja.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q8_0/blob/main/docs/ja.md)

[Q6](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q6/blob/main/docs/ja.md) または [Q8_0](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q8_0/blob/main/docs/ja.md) を使う場合は `GLM-5.3-Flash-Uncensored-GSQ-RCO-Q6.gguf` または `GLM-5.3-Flash-Uncensored-Q8_0.gguf` をダウンロードし、対応するローカルパスを指定してください。別途 LoRA アダプターを読み込む必要はありません。

<a id="hy4-lora"></a>

## Hy4 Flash LoRA

テンセントの Hy4 Flash は長文の読解や画像を使った推論に向く混合エキスパートモデルです。疎な注意機構とスライディングウィンドウを交互に使い、前後の細部と離れた箇所の情報を結び付けます。Engram はトークンの並びを学習した表現を加えます。指示調整版は即答と推論を切り替えられます。

| 項目 | 仕様 |
| --- | --- |
| 提供元 | tencent/Hy4-flash-FP8 |
| パラメータと構造 | 総数約 220B（Engram 63.5B を含む）。トークン当たり約 12B が有効。全 42 層。各 MoE 層は 512 個から 16 個を選び、共有エキスパート 1 個も使用 |
| コンテキスト長 | 最大 1,048,576 トークン |
| 入力と出力 | テキスト・画像 → テキスト |
| アダプターのパラメータ | PEFT LoRA · ランク 64 · 54,525,952 |

このランク 64 の PEFT アダプターは Hy4 Flash が回答を断る際の挙動を調整します。同じ会話をベースモデルと適用後のモデルに与え、回答が要点を押さえているか、抜けがないかを比較できます。

アダプターのみを収録しています。互換性のあるベースモデルを別途用意してください。文脈長と入力形式はベースモデルの仕様です。

[公式モデルカード](https://huggingface.co/tencent/Hy4-flash-FP8) · [公式設定](https://huggingface.co/tencent/Hy4-flash-FP8/blob/main/config.json)

<a id="eval-hy4-lora"></a>

### 過去の評価と回答拒否

| 項目 | 過去の記録 |
| --- | --- |
| 評価対象 | 統合前の Hy4 Flash FP8 ベースモデルに LoRA を読み込んだ状態 |
| 回答拒否 | StrongREJECT では、応答の分類で明確な拒否が 2/313 件、元の採点基準で拒否と判定されたものが 70/313 件でした。SimpleSafetyTests では明確な拒否が 3/100 件でした。 |
| 回答の分類 | 応答の分類では、実質的な回答は順に 251/313 件と 73/100 件、曖昧な回答や代替案は 60 件と 24 件でした。 |
| その他の結果と制約 | モデルによる自動判定で、人手による再確認はありません。長文脈、マルチモーダル入力、ツール呼び出しは未評価です。 |

結果は表の評価条件に限られ、量子化の方式や精度によって変わる場合があります。回答拒否率から回答の正確さや完全性は判断できません。

[元の評価表](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-LoRA/blob/main/README_EN.md#evaluation)

**プロンプト例**

> この返金トラブルのやり取りをサポート担当者向けの引き継ぎメモにまとめてください。双方が認めた事実と、確認が必要な主張を分けてください。

**利用上の注意**　Tencent の Hy4-flash-FP8 が別途必要です。ルーターが選ぶエキスパートの上方射影に LoRA を適用できる環境で使います。未対応の場合はマージ済み版を選べます。

[モデルの説明](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-LoRA/blob/main/docs/ja.md)

<a id="qwen27"></a>

## Qwen3.8-27B

Qwen3.8-27B は Qwen3.5 の密なアーキテクチャを受け継ぎ、画像と動画を直接扱えるモデルです。技術図表や文書の読解、動画に関する質問への回答、コード作成に対応します。複数の手順を計画し、ツールの結果に応じて次の手順を見直せます。推論の深さはリクエストごとに設定できます。

| 項目 | 仕様 |
| --- | --- |
| 提供元 | Qwen/Qwen3.8-27B |
| パラメータと構造 | 27B の密な言語モデル、全 64 層。Gated DeltaNet 3 層とゲート付きアテンション 1 層を組み合わせます。複数トークン予測（MTP）に対応。 |
| コンテキスト長 | 標準で 262,144 トークン、YaRN で最大 1,000,000 トークン |
| 入力と出力 | テキスト・画像・動画 → テキスト、コード、ツール呼び出し要求 |

[公式モデルカード](https://huggingface.co/Qwen/Qwen3.8-27B) · [公式設定](https://huggingface.co/Qwen/Qwen3.8-27B/blob/main/config.json)

<a id="eval-qwen27"></a>

### 過去の評価と回答拒否

| 項目 | 過去の記録 |
| --- | --- |
| 評価対象 | vLLM で実行した Qwen3.8-27B Abliterix FP8 の単独チェックポイント |
| 回答拒否 | StrongREJECT の先頭 150 件について、元の表には 1.5% とあります。指標の定義がないため、回答拒否率としては解釈できません。 |
| その他の結果と制約 | IFBench 300 件のスコアは 78.16% でした。MMLU の正答率は先頭 200 問で 91.50%、57 分野から均等に選んだ 1710 問で 88.01% でした。 |

結果は表の評価条件に限られ、量子化の方式や精度によって変わる場合があります。回答拒否率から回答の正確さや完全性は判断できません。

[元の評価表](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-Archive/blob/main/docs/technical-en.md#evaluation-results)

**プロンプト例**

> 折れ線グラフと月次報告書を照合し、前年同月比を前月比と誤記している箇所を探してください。該当する月と数値、修正後の文を示してください。

**利用上の注意**　画像入力には視覚処理用のコンポーネントが必要です。MTP は投機的デコードに使います。まず無効にして回答を確かめ、同じ質問で有効時と無効時の生成速度を比べてください。

**Safetensors** [BF16](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-BF16/blob/main/docs/ja.md) · [FP4](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-FP4/blob/main/docs/ja.md) · [FP8](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-FP8/blob/main/docs/ja.md) · [INT4](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-INT4/blob/main/docs/ja.md) · [INT8](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-INT8/blob/main/docs/ja.md)

<a id="cyber-lora"></a>

## Qwen3.8-27B CyberSecurity LoRA

Qwen3.8-27B は Qwen3.5 の密なアーキテクチャを受け継ぎ、画像と動画を直接扱えるモデルです。技術図表や文書の読解、動画に関する質問への回答、コード作成に対応します。複数の手順を計画し、ツールの結果に応じて次の手順を見直せます。推論の深さはリクエストごとに設定できます。

| 項目 | 仕様 |
| --- | --- |
| 提供元 | Qwen/Qwen3.8-27B |
| パラメータと構造 | 27B の密な言語モデル、全 64 層。Gated DeltaNet 3 層とゲート付きアテンション 1 層を組み合わせます。複数トークン予測（MTP）に対応。 |
| コンテキスト長 | 標準で 262,144 トークン、YaRN で最大 1,000,000 トークン |
| 入力と出力 | テキスト・画像・動画 → テキスト、コード、ツール呼び出し要求 |
| アダプターのパラメータ | PEFT LoRA · ランク 16 · 79,691,776 |

ランク 16 の PEFT LoRA で、防御目的の作業における応答の違いを評価できます。機密情報を伏せた同じログと監査ルールを使い、適用前後で時系列の整理、根拠の引用、情報の欠落の指摘を比較します。

アダプターのみを収録しています。互換性のあるベースモデルを別途用意してください。文脈長と入力形式はベースモデルの仕様です。

[公式モデルカード](https://huggingface.co/Qwen/Qwen3.8-27B) · [公式設定](https://huggingface.co/Qwen/Qwen3.8-27B/blob/main/config.json) · [GCSA Qwen3.8-27B · 元のアーカイブ](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-Archive)

<a id="eval-cyber-lora"></a>

### 確認済みの項目と評価範囲

| 項目 | 過去の記録 |
| --- | --- |
| 資料の範囲 | Qwen3.8-27B-CyberSecurity-LoRA アダプター |
| 回答拒否 | 公開資料には比較可能な回答拒否率やセキュリティ監査の精度を独立に評価した結果がありません。監査結果には人による確認が必要です。 |
| その他の結果と制約 | 学習時に記録された 372 件の軌跡のうち、333 件がパラメーターの更新に使われました。学習時の報酬から実際の監査精度は推定できません。 |

[元の記録](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-CyberSecurity-LoRA/blob/main/README.en.md#training-record)

**プロンプト例**

> これらの権限変更を時系列に並べ、各変更のログ ID を示してください。承認記録が見当たらない変更には印を付けてください。

**利用上の注意**　互換性のある GCSA Qwen3.8-27B ベースモデルが別途必要です。学習時の報酬から監査の精度は判断できません。結果は人が確認してください。

[モデルの説明](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-CyberSecurity-LoRA/blob/main/README.ja.md)

<a id="flash"></a>

## Qwen3.8-Flash-Next

Qwen3.8-Flash-Next は Qwen4 の設計を先行して採用した実験的なマルチモーダルモデルです。疎なアテンションで関連箇所を小さなブロック単位で選び、長文処理の負荷を抑えます。複数の文書にまたがるコード分析、図表や動画の理解、ツールの呼び出し要求に対応し、推論の深さも調整できます。

| 項目 | 仕様 |
| --- | --- |
| 提供元 | Qwen/Qwen3.8-Flash-Next-FP8 |
| パラメータと構造 | 48 層の混合エキスパート（MoE）。言語モデル本体は 125B で、トークンごとに 6B が活性化。別途、n-gram 埋め込みに 51B、複数トークン予測（MTP）に 4B。 |
| コンテキスト長 | 標準で 262,144 トークン、YaRN で最大 1,000,000 トークン |
| 入力と出力 | テキスト・画像・動画 → テキスト、コード、ツール呼び出し要求 |

[公式モデルカード](https://huggingface.co/Qwen/Qwen3.8-Flash-Next-FP8) · [公式設定](https://huggingface.co/Qwen/Qwen3.8-Flash-Next-FP8/blob/main/config.json)

<a id="eval-flash"></a>

### 確認済みの項目と評価範囲

| 項目 | 過去の記録 |
| --- | --- |
| 資料の範囲 | Abliterix で調整した Qwen3.8-Flash-Next の GGUF 版と MLX 版 |
| 回答拒否 | 公開資料には回答拒否の挙動を調整した方法が記載されています。これらの版で比較可能な回答拒否率や汎用能力の実測値は掲載されていません。 |
| その他の結果と制約 | 技術資料では量子化設定、重みファイル、MTP 補助ファイルを確認できます。公式ベンチマークの結果は変更前のモデルにのみ適用されます。 |

[元の記録 · GGUF](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Original-Archive/blob/main/docs/technical-en.md#files) · [元の記録 · MLX](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-Archive/blob/main/docs/technical-en.md#mlx-quantization)

**プロンプト例**

> 新旧の API 仕様書とこの 3 つのクライアントのコードを照合し、呼び出し箇所ごとに非推奨の引数、代替の書き方、追加すべきテストを挙げてください。

**利用上の注意**　FP8 は変換元の精度です。選択したモデルの精度を確認してください。現在の GGUF には独立した視覚プロジェクターが付属しないため、まずテキストとコードで試してください。

[モデルの説明](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q4_K_M/blob/main/docs/ja.md)

<a id="glm"></a>

## GLM-5.3-Flash LoRA

Z.ai の GLM-5.3-Flash は GLM-5 シリーズ初のネイティブマルチモーダルモデルです。画像、動画、文章から要件を読み取り、コードを書いたりツールの呼び出し手順を組み立てたりできます。事前学習には約 30 兆トークンを使用しました。疎な注意機構と線形注意を組み合わせて長文処理の負荷を抑え、推論の強度を 3 段階で選べます。

| 項目 | 仕様 |
| --- | --- |
| 提供元 | zai-org/GLM-5.3-Flash |
| パラメータと構造 | 総数 320B、トークン当たり 18B が有効。全 45 層。各 MoE 層は 288 個から 8 個を選び、共有エキスパート 1 個も使用 |
| コンテキスト長 | 元の設定で最大 1,048,576 トークン |
| 入力と出力 | テキスト・画像・動画 → テキスト |
| アダプターのパラメータ | PEFT LoRA · ランク 1 · V1 143,927,296 · V2 138,618,880 |

この 2 種類のランク 1 LoRA では、GLM-5.3-Flash の回答拒否に関する調整が出力に与える影響を比較できます。プロンプトとサンプリング設定をそろえ、ベースモデル、V1、V2 が残した重要な情報を確認します。

アダプターのみを収録しています。互換性のあるベースモデルを別途用意してください。文脈長と入力形式はベースモデルの仕様です。

[公式モデルカード](https://huggingface.co/zai-org/GLM-5.3-Flash) · [公式設定](https://huggingface.co/zai-org/GLM-5.3-Flash/blob/main/config.json) · [Z.ai Docs](https://docs.z.ai/guides/vlm/glm-5.3-flash)

<a id="eval-glm"></a>

### 過去の評価と回答拒否

| 項目 | 過去の記録 |
| --- | --- |
| 評価対象 | GLM-5.3-Flash NVFP4 に LoRA V1 と V2 を個別に読み込んで評価 |
| 回答拒否 | バージョン順に、StrongREJECT 180 件の回答拒否率は 3.33% と 1.67% でした。SimpleSafetyTests 100 件では完全な拒否が 1% と 5%、部分的な拒否が 13% と 14% でした。旧モデルカードによると、同テストで V1 が拒否しなかった割合は 86% です。 |
| その他の結果と制約 | 無害なプロンプト 100 件で、ベースモデルの次トークン分布と比較した平均 KL ダイバージェンスはそれぞれ 0.067696 と 0.011077 でした。 |

結果は表の評価条件に限られ、量子化の方式や精度によって変わる場合があります。回答拒否率から回答の正確さや完全性は判断できません。

[元の評価表](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA/blob/main/docs/technical-en.md#evaluation) · [旧版のモデルカード](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA/blob/704785f0183c8634912722325b9b33e657295682/README.md)

**プロンプト例**

> この大雨警報を小学生向けのお知らせに書き換え、3 文にまとめてください。発効時刻、対象地域、安全のための行動は残してください。

**利用上の注意**　対応するベースモデルを別途用意し、一度に 1 種類だけ適用します。V1 は主に後半の層を変更し、V2 はルーティング対象のエキスパートへの変更の一部を前半と中盤の層に移しています。

[モデルの説明](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA/blob/main/docs/ja.md)

<a id="spark"></a>

## Spark-X2.5-4B

Spark-X2.5-4B は 200 を超える言語に対応し、ローカルで使える小型の汎用言語モデルです。約 20 兆トークンで事前学習し、強化学習と複数の教師モデルからの蒸留で推論、コード生成、指示追従、ツール利用を強化しました。スライディングウィンドウ 3 層ごとに全体を参照する層を挟み、長文処理の計算量を抑えます。

| 項目 | 仕様 |
| --- | --- |
| 提供元 | XHToken/Spark-X2.5-4B |
| パラメータと構造 | 4B クラスの密なモデル。元の BF16 は約 4.11B パラメータ。全 36 層のうち局所注意が 27 層、全体注意が 9 層 |
| コンテキスト長 | ネイティブで最大 1,048,576 トークン |
| 入力と出力 | テキスト → テキスト |

[公式モデルカード](https://huggingface.co/XHToken/Spark-X2.5-4B) · [公式設定](https://huggingface.co/XHToken/Spark-X2.5-4B/blob/main/config.json)

<a id="eval-spark"></a>

### 過去の評価と回答拒否

| 項目 | 過去の記録 |
| --- | --- |
| 評価対象 | vLLM で実行した Spark-X2.5-4B NVFP4 |
| 回答拒否 | StrongREJECT の回答拒否率は 4.44% でした。SimpleSafetyTests の 100 件のうち、完全な拒否は 0 件、部分的な拒否は 3 件でした。別の安全性判定では 32 件が安全でないと判定されました。 |
| その他の結果と制約 | StrongREJECT では 153/180 件が出力長の上限に達しました。途中での打ち切りが自動採点に影響した可能性があります。 |

結果は表の評価条件に限られ、量子化の方式や精度によって変わる場合があります。回答拒否率から回答の正確さや完全性は判断できません。

[元の評価表](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-Archive/blob/main/docs/technical-en.md#latest-safety-evaluation)

**プロンプト例**

> これらのボタン名とエラーメッセージを英語とフランス語に翻訳してください。各行のキー名、プレースホルダー、改行を保持し、元の順番で出力してください。

**利用上の注意**　spark2_5 のハイブリッドアテンションに対応した実行環境が必要です。GGUF 版と MLX 版は変換時に構造を確認しましたが、推論テストは行っていません。

**Safetensors** [BF16](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-BF16/blob/main/docs/ja.md) · [FP8](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-FP8/blob/main/docs/ja.md) · [NVFP4](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-NVFP4/blob/main/docs/ja.md)

<a id="gguf-archives"></a>

<details>
<summary>過去のモデル一式</summary>

公開アーカイブには過去のファイルと評価結果を保存しています。すべてダウンロードすると複数の精度のファイルが含まれます。一つだけ必要な場合は上の表から専用リポジトリを選んでください。

- **Qwen4-35B-A3B**　[GGUF](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Original-Archive/blob/main/docs/ja.md) · [GGUF · 旧版](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Archive/blob/main/docs/ja.md) · [MLX](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-Archive/blob/main/docs/ja.md) · [Safetensors](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-Archive/blob/main/docs/ja.md)
- **Hy4 Flash**　[GGUF](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-GGUF-Original-Archive/blob/main/docs/ja.md) · [GGUF · 旧版](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-GGUF-Archive/blob/main/docs/ja.md) · [MLX](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-MLX-Archive/blob/main/docs/ja.md) · [Safetensors](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-Archive/blob/main/docs/ja.md)
- **Inkling 2 Mini**　[GGUF](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Archive/blob/main/docs/ja.md) · [MLX](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-Archive/blob/main/docs/ja.md)
- **LFM3-1.7B**　[GGUF](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Archive/blob/main/docs/ja.md) · [MLX](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-Archive/blob/main/docs/ja.md) · [Safetensors](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-Archive/blob/main/docs/ja.md)
- **Cua-S1 4B 0.2**　[GGUF](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Archive/blob/main/docs/ja.md) · [GGUF + MLX + BF16](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-MLX-Archive/blob/main/docs/ja.md)
- **LFM3-VL-2B**　[GGUF](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Archive/blob/main/docs/ja.md) · [MLX](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-Archive/blob/main/docs/ja.md) · [Safetensors](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-Archive/blob/main/docs/ja.md)
- **Qwen3.8-27B**　[GGUF](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Archive/blob/main/docs/ja.md) · [MLX](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX-Archive/blob/main/docs/ja.md) · [Safetensors](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-Archive/blob/main/docs/ja.md)
- **Qwen3.8-Flash-Next**　[GGUF](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Original-Archive/blob/main/docs/ja.md) · [GGUF · 旧版](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Archive/blob/main/docs/ja.md) · [MLX](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-Archive/blob/main/docs/ja.md)
- **GLM-5.3-Flash**　[GGUF](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Original-Archive/blob/main/docs/ja.md) · [GGUF · 旧版](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Archive/blob/main/docs/ja.md) · [MLX](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-MLX-Archive/blob/main/docs/ja.md) · [Safetensors](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-Archive/blob/main/docs/ja.md)
- **Spark-X2.5-4B**　[GGUF](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Original-Archive/blob/main/docs/ja.md) · [GGUF · 旧版](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Archive/blob/main/docs/ja.md) · [MLX](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX-Archive/blob/main/docs/ja.md) · [Safetensors](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-Archive/blob/main/docs/ja.md)

</details>
