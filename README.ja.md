# GCSA Abliterated Models

[ドキュメントのホーム](README.md) · [English](README.en.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Français](README.fr.md) · [Português](README.pt.md)

<!-- gcsa-index -->
**[バージョン別ダウンロード · 101](DOWNLOADS.ja.md)**

oMLX でリポジトリ ID 全体を検索し、名前の末尾の形式と精度を確認してください。Cua-S1 は MLX が 3 種類、GGUF が 4 種類あり、精度ごとに専用のリポジトリがあります。元のリポジトリは出典の確認用です。一括ダウンロードすると複数のバージョンが含まれます。

## モデル一覧

| モデル | 概要 | 精度と形式 |
| --- | --- | --- |
| [Qwen4-35B-A3B](#qwen4) | Qwen4-35B-A3B-FP8 ベースの統合済みモデル | [Safetensors](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored/blob/main/docs/ja.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Q4_K_M/blob/main/docs/ja.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Q6_K/blob/main/docs/ja.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Q8_0/blob/main/docs/ja.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-4bit/blob/main/docs/ja.md) · [6bit](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-6bit/blob/main/docs/ja.md) · [8bit](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-8bit/blob/main/docs/ja.md) |
| [Hy4 Flash](#hy4) | Tencent Hy4 Flash にアダプターを統合したモデル | [Safetensors](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored/blob/main/docs/ja.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-GGUF-Q4_K_M/blob/main/docs/ja.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-GGUF-Q8_0/blob/main/docs/ja.md)<br>[MLX](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-MLX/blob/main/docs/ja.md)<br>[PEFT LoRA](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-LoRA/blob/main/docs/ja.md) |
| [Inkling 2 Mini](#inkling) | テキストと画像を入力できる疎な混合エキスパートモデル | [Safetensors](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored/blob/main/docs/ja.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Q4_K_M/blob/main/docs/ja.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Q6_K/blob/main/docs/ja.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Q8_0/blob/main/docs/ja.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-4bit/blob/main/docs/ja.md) · [6bit](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-6bit/blob/main/docs/ja.md) · [fp8-mxfp8](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-fp8-mxfp8/blob/main/docs/ja.md) |
| [LFM3-1.7B](#lfm3-text) | 1.7B のテキスト生成モデル | [BF16 / FP8 / Int8 / Int4 / NVFP4](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored/blob/main/docs/ja.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Q4_K_M/blob/main/docs/ja.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Q6_K/blob/main/docs/ja.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Q8_0/blob/main/docs/ja.md) · [F16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-F16/blob/main/docs/ja.md) · [BF16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-BF16/blob/main/docs/ja.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-4bit/blob/main/docs/ja.md) · [6bit](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-6bit/blob/main/docs/ja.md) · [8bit](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-8bit/blob/main/docs/ja.md) · [BF16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-BF16/blob/main/docs/ja.md) |
| [Cua-S1 4B 0.2](#cua-s1) | Cua-S1 のマルチモーダルアダプターを統合した Qwen3.5-4B | **MLX** [4bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-4bit/blob/main/docs/ja.md) · [6bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-6bit/blob/main/docs/ja.md) · [8bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-8bit/blob/main/docs/ja.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q4_K_M/blob/main/docs/ja.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q6_K/blob/main/docs/ja.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q8_0/blob/main/docs/ja.md) · [BF16](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-BF16/blob/main/docs/ja.md)<br>[Transformers BF16](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-MLX/tree/main/HF/merged-bf16) |
| [LFM3-VL-2B](#lfm3-vl) | 画像とテキストを入力可能 | [BF16 / FP8 / Int8 / Int4 / NVFP4](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored/blob/main/docs/ja.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Q4_K_M/blob/main/docs/ja.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Q6_K/blob/main/docs/ja.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Q8_0/blob/main/docs/ja.md) · [F16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-F16/blob/main/docs/ja.md) · [BF16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-BF16/blob/main/docs/ja.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-4bit/blob/main/docs/ja.md) · [6bit](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-6bit/blob/main/docs/ja.md) · [8bit](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-8bit/blob/main/docs/ja.md) · [BF16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-BF16/blob/main/docs/ja.md) |
| Qwen3.8-27B | 27B の視覚言語モデル。MTP は任意 | [Safetensors](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP/blob/main/docs/ja.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q4_K_M/blob/main/docs/ja.md) · [Q4_K_S](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q4_K_S/blob/main/docs/ja.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q6_K/blob/main/docs/ja.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q8_0/blob/main/docs/ja.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX-4bit/blob/main/docs/ja.md) · [6bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX-6bit/blob/main/docs/ja.md) · [8bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX-8bit/blob/main/docs/ja.md) |
| Qwen3.8-27B CyberSecurity LoRA | 互換性のある Qwen3.8-27B ベース用の PEFT アダプター | [PEFT LoRA](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-CyberSecurity-LoRA/blob/main/README.ja.md) |
| Qwen3.8-Flash-Next | FP8 のマルチモーダル MoE から派生した実験版 | **GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q4_K_M/blob/main/docs/ja.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q6_K/blob/main/docs/ja.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q8_0/blob/main/docs/ja.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-4bit/blob/main/docs/ja.md) · [6bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-6bit/blob/main/docs/ja.md) · [8bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-8bit/blob/main/docs/ja.md) |
| [GLM-5.3-Flash Uncensored](#glm-full) | LoRA v2 を統合済みの完全なモデル | [FP8 / NVFP4](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored/blob/main/docs/ja.md)<br>**GGUF** [Q4](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q4/blob/main/docs/ja.md) · [Q6](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q6/blob/main/docs/ja.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q8_0/blob/main/docs/ja.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-MLX-4bit/blob/main/docs/ja.md) · [8bit](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-MLX-8bit/blob/main/docs/ja.md) |
| GLM-5.3-Flash LoRA | ランク 1 のアダプター。対応ベースモデルが必要 | [PEFT](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA/blob/main/docs/ja.md)<br>[GGUF](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-GGUF/blob/main/docs/ja.md)<br>[MLX](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-MLX/blob/main/docs/ja.md) |
| Spark-X2.5-4B | 独自アーキテクチャの 4B テキスト生成モデル | [Safetensors](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed/blob/main/docs/ja.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Q4_K_M/blob/main/docs/ja.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Q6_K/blob/main/docs/ja.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Q8_0/blob/main/docs/ja.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX-4bit/blob/main/docs/ja.md) · [6bit](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX-6bit/blob/main/docs/ja.md) · [8bit](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX-8bit/blob/main/docs/ja.md) |

<a id="pilot-downloads"></a>

## oMLX での選択例

[Qwen4 MLX 4-bit](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-4bit/blob/main/docs/ja.md) · [Cua-S1 MLX 4-bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-4bit/blob/main/docs/ja.md) · [Cua-S1 GGUF Q4_K_M](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q4_K_M/blob/main/docs/ja.md)

GGUF の検索結果には従来の複数精度のリポジトリも含まれます。oMLX で Q4_K_M を探すには `gcsa cua q4`、Q4・Q6・Q8 を比較するには `gcsa cua gguf-q`、BF16 を探すには `gcsa cua gguf bf16` と入力します。

GGUF の専用リポジトリは本体の精度ごとに分かれています。分割ファイルと付属の視覚プロジェクターは同じフォルダーに保存してください。別途 MTP が必要な場合は元のリポジトリで同じ精度のものを取得します。

モデルのアーキテクチャと形式の両方に対応する実行環境を選んでください。モデルカードのライセンスを読み、用途に応じて出力品質と安全性を確認してください。重みの変更は応答の拒否動作に影響することがあります。モデルファイルは Hugging Face から取得できます。

## ディレクトリごとに一つの版を取得する

`--dry-run` で選択を確認してください。複数のパターンには一つずつ `--include` を付けるか、正確なファイル名を列挙します。ルートにある版では他の量子化ディレクトリだけを除外し、コード、トークナイザー、プロセッサ、索引が参照するファイル、必要なサブディレクトリを残します。Qwen4 では `tokenizer-compat/` と `tiktoken.model` が必要です。LFM3 の BF16 または MLX 4 ビットのルート版では他の精度のサブディレクトリだけを除外します。 必要なファイルだけが表示されたら、`--dry-run` を外してダウンロードします。

Flash-Next GGUF は各精度に本体ファイルが一つあり、テキスト生成にはそれを取得します。MTP を使う場合は元のリポジトリの同じ精度のディレクトリから `mtp-*.gguf` を追加します。MLX 用の任意の `MTP/` は元のリポジトリのルートにあり、索引と 14 分割の重みを含みます。Qwen3.8-27B GGUF では精度に対応する視覚プロジェクターを選び、投機的デコーディングには独立した BF16 MTP を追加します。ネイティブ INT4・INT8・FP8・FP4 は索引が参照する MTP 重みが必要です。Inkling の元の重みには独立した `mtp.safetensors` も含まれます。

<a id="hy4"></a>

## Hy4 Flash

Hy4 のルートには FP8/BF16 混合精度の重みがあります。NVFP4 は `NVFP4/` 全体を取得し、インデックスが参照する分割ファイルをすべて残します。MLX は `4bit/` または `8bit/` 全体を選び、4 個の `engram-*.bin`（計 61.47 GiB）、`hy4_mlx/`、`dfly.safetensors`、`dfly_head.safetensors`、`vision.safetensors` を含めてください。Hy4 対応の実行環境が必要です。

Hy4 GGUF は一つの精度の全 9 分割ファイルを選びます。画像には `hy4_trial22_mmproj.gguf` も必要です。自動検出にはプロジェクターをローカルの分割ファイルと同じディレクトリに置きます。今回の試験では画像推論を行っていません。独立した PEFT LoRA を使う場合は、互換性のある `tencent/Hy4-flash-FP8` を明示的に指定します。

```bash
hf download GCSA-AiLab/Hy4-Flash-Uncensored-GGUF-Q4_K_M \
  --local-dir ./models/hy4-gguf --dry-run
```

<a id="qwen4"></a>

## Qwen4-35B-A3B Uncensored

Apple シリコン搭載 Mac の oMLX では、専用の **MLX 4 ビット版**（約 **30.41 GiB**）を選びます。69 個すべての分割ファイル、インデックス、ネイティブトークナイザーを一緒に保存してください。実行環境が Qwen4 に対応しているか事前に確認してください。

```bash
hf download GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-4bit \
  --local-dir ./models/qwen4-mlx-4bit
```

oMLX 0.8.6rc2 の内蔵ダウンローダーで、元のリポジトリからファイルを個別に指定して MLX 4 ビット版を取得しました。ハッシュとインデックスの検証に合格し、oMLX がモデルを認識しました。テキスト推論では `2+3` に対して `5` と回答しました。ベンチマークや画像テストは実施していません。 oMLX は既定でカスタムコードの読み込みを拒否します。Qwen4 のテストでは隔離したプロセスでのみ `trust_remote_code` を有効にしました。コードを確認したうえで、信頼できるモデルに限って有効にしてください。

ほかの実行環境では、以下のコマンドでダウンロード内容を確認できます。選択したコマンドだけから `--dry-run` を外してください。

元の Safetensors リポジトリはルートが FP8 で、INT4、INT8、NVFP4 は別のフォルダーにあります。INT4 は約 **42.29 GiB** です。

```bash
hf download GCSA-AiLab/Qwen4-35B-A3B-Uncensored \
  --include "INT4/*" \
  --local-dir ./models/qwen4-int4 --dry-run
```

Q4_K_M は全 21 分割と視覚プロジェクターを含めて **32.64 GiB** です。`qwen4exp`、ネイティブトークナイザー、PLE IQ4_NL、HC 対応のビルドで最初のファイルを読み込みます。MTP は任意です。

```bash
hf download GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Q4_K_M \
  --local-dir ./models/qwen4-gguf --dry-run
```

<a id="inkling"></a>

## Inkling 2 Mini

Inkling はテキストと画像を入力として受け取り、テキストを生成します。llama.cpp で画像を扱うには、`inkling2_loop` と `inkling2v` に対応したビルドを使います。次の例では Q4_K_M と BF16 の視覚プロジェクターを取得します。MLX の `4bit/`、`6bit/`、`fp8-mxfp8/` はそれぞれ完全なモデルで、エキスパートの重みは元の混合精度を保持しています。

```bash
hf download GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Q4_K_M \
  --local-dir ./models/inkling-gguf
```

<a id="lfm3-text"></a>

## LFM3-1.7B

テキスト生成用モデルです。LFM3 に対応した llama.cpp では GGUF ファイルを一つ選びます。次の例は Q4_K_M です。Safetensors 版には BF16 と複数の圧縮形式があり、MLX 版のルートには 4 ビットの重みがあります。

```bash
hf download GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Q4_K_M \
  --local-dir ./models/lfm3-text-gguf
```

<a id="cua-s1"></a>

## Cua-S1 4B 0.2

GCSA-AiLab が Cua-S1 のマルチモーダル LoRA を Qwen3.5-4B に統合し、各形式に変換しました。 [Transformers BF16](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-MLX/tree/main/HF/merged-bf16)

**MLX** [4bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-4bit/blob/main/docs/ja.md) · [6bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-6bit/blob/main/docs/ja.md) · [8bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-8bit/blob/main/docs/ja.md)

**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q4_K_M/blob/main/docs/ja.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q6_K/blob/main/docs/ja.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q8_0/blob/main/docs/ja.md) · [BF16](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-BF16/blob/main/docs/ja.md)

MLX 4 ビット版はプロセッサーと BF16 の視覚部分を含めて約 **2.85 GiB** です。

```bash
hf download GCSA-AiLab/cua-s1-4b-0.2-MLX-4bit \
  --local-dir ./models/cua-s1-mlx-4bit
```

oMLX 0.8.6rc2 の内蔵ダウンローダーで、元のリポジトリからファイルを個別に指定して MLX 4 ビット版を取得しました。ハッシュとインデックスの検証に合格し、oMLX がモデルを認識しました。テキスト推論では `2+3` に対して `5` と回答しました。ベンチマークや画像テストは実施していません。

GGUF でスクリーンショットを使う場合は、Q4_K_M と F16 視覚プロジェクター（合計 **3.18 GiB**）を同じフォルダーに保存します。

```bash
hf download GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q4_K_M \
  --local-dir ./models/cua-s1-gguf
```

oMLX 0.8.6rc2 の内蔵ダウンローダーで、元のリポジトリから Q4_K_M と F16 視覚プロジェクターをファイル名で指定して取得しました。ハッシュとスキャン時の自動ペアリングを確認しました。推論には対応するバックエンドが必要です。テスト機には Splash がなく、GGUF の推論は未実施です。

<a id="lfm3-vl"></a>

## LFM3-VL-2B Uncensored

[LiquidAI/LFM3-VL-2B](https://huggingface.co/LiquidAI/LFM3-VL-2B) を基にしたコミュニティ版で、画像とテキストを入力できます。Safetensors のルートは BF16 で、ほかの形式は `FP8/`、`Int8/`、`Int4/`、`NVFP4/` にあります。MLX のルートは 4 ビットで、`6bit/`、`8bit/`、`BF16/` も選べます。

画像を扱うには、LFM3-VL の画像入力に対応する llama.cpp で、言語モデルの GGUF 一つと `mmproj-LFM3-VL-F16.gguf` を一緒に読み込みます。Q4_K_M と対応する視覚ファイルのダウンロード例：

```bash
hf download GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Q4_K_M \
  --local-dir ./models/lfm3-vl-gguf
```

Apple Silicon では LFM3-VL に対応する MLX-VLM を使ってください。モデルカードには CPU 上の整合性確認が記載されていますが、Apple デバイスでの推論は記録されていません。評価は変換元の BF16 チェックポイントに限ります。

<a id="glm-full"></a>

## GLM-5.3-Flash Uncensored · GGUF

**GGUF** [Q4](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q4/blob/main/docs/ja.md) · [Q6](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q6/blob/main/docs/ja.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q8_0/blob/main/docs/ja.md)

[Q6](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q6/blob/main/docs/ja.md) または [Q8_0](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q8_0/blob/main/docs/ja.md) を使う場合は `GLM-5.3-Flash-Uncensored-GSQ-RCO-Q6.gguf` または `GLM-5.3-Flash-Uncensored-Q8_0.gguf` をダウンロードし、対応するローカルパスを指定してください。別途 LoRA アダプターを読み込む必要はありません。
