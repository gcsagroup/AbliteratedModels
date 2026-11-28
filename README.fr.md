# GCSA Abliterated Models

[Accueil de la documentation](README.md) · [English](README.en.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Français](README.fr.md) · [Português](README.pt.md)

Le catalogue regroupe 24 dépôts publics sur Hugging Face. Choisissez un format pour ouvrir sa fiche et ses instructions de téléchargement en français.

## Choisir un modèle

| Modèle | Présentation | Guides Hugging Face |
| --- | --- | --- |
| [Inkling 2 Mini](#inkling) | Modèle à mélange d’experts parcimonieux, pour le texte et les images | [Safetensors](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored/blob/main/docs/fr.md) · [GGUF](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF/blob/main/docs/fr.md) · [MLX](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX/blob/main/docs/fr.md) |
| [LFM3-1.7B](#lfm3-text) | Modèle de génération de texte de 1,7 milliard de paramètres | [BF16 / FP8 / Int8 / Int4 / NVFP4](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored/blob/main/docs/fr.md) · [GGUF](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF/blob/main/docs/fr.md) · [MLX](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX/blob/main/docs/fr.md) |
| [Cua-S1 4B 0.2](#cua-s1) | Qwen3.5-4B avec l’adaptateur multimodal de Cua-S1 intégré | [BF16 / GGUF / MLX](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-MLX/blob/main/docs/fr.md) |
| [LFM3-VL-2B](#lfm3-vl) | Images et texte en entrée | [BF16 / FP8 / Int8 / Int4 / NVFP4](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored/blob/main/docs/fr.md) · [GGUF](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF/blob/main/docs/fr.md) · [MLX](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX/blob/main/docs/fr.md) |
| Qwen3.8-27B | Modèle vision-langage 27B ; MTP facultatif | [Safetensors](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP/blob/main/docs/fr.md) · [GGUF](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF/blob/main/docs/fr.md) · [MLX](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX/blob/main/docs/fr.md) |
| Qwen3.8-Flash-Next | Dérivé expérimental du modèle multimodal MoE en FP8 | [GGUF](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF/blob/main/docs/fr.md) · [MLX](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX/blob/main/docs/fr.md) |
| [GLM-5.3-Flash Uncensored](#glm-full) | Modèle complet avec LoRA v2 fusionné | [FP8 / NVFP4](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored/blob/main/docs/fr.md) · [GGUF](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF/blob/main/docs/fr.md) · [MLX](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-MLX/blob/main/docs/fr.md) |
| GLM-5.3-Flash LoRA | Adaptateurs de rang 1 ; base compatible requise | [PEFT](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA/blob/main/docs/fr.md) · [GGUF](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-GGUF/blob/main/docs/fr.md) · [MLX](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-MLX/blob/main/docs/fr.md) |
| Spark-X2.5-4B | Génération de texte 4B avec architecture personnalisée | [Safetensors](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed/blob/main/docs/fr.md) · [GGUF](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF/blob/main/docs/fr.md) · [MLX](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX/blob/main/docs/fr.md) |

Choisissez un environnement qui prend explicitement en charge l’architecture et le format retenu. Consultez la licence de la fiche, puis évaluez la qualité des réponses et les garde-fous pour votre usage. La modification des poids peut changer les refus. Les fichiers sont hébergés sur Hugging Face.

<a id="inkling"></a>

## Inkling 2 Mini

Inkling produit du texte à partir de texte ou d’images. Pour les images dans llama.cpp, utilisez une version compatible avec `inkling2_loop` et `inkling2v`. L’exemple télécharge le modèle Q4_K_M et son projecteur visuel BF16. Les répertoires MLX `4bit/`, `6bit/` et `fp8-mxfp8/` contiennent chacun un modèle complet dont les poids des experts conservent leurs précisions mixtes d’origine.

```bash
hf download GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF \
  Inkling-2-Mini-Uncensored-Q4_K_M.gguf \
  mmproj-Inkling-2-Mini-BF16.gguf \
  --local-dir ./models/inkling-gguf
```

<a id="lfm3-text"></a>

## LFM3-1.7B

Ce modèle génère du texte. Chargez un seul fichier GGUF avec une version de llama.cpp compatible avec LFM3. L’exemple sélectionne Q4_K_M. Le dépôt Safetensors propose aussi BF16 et plusieurs formats compressés. Les poids MLX 4 bits se trouvent à la racine du dépôt MLX.

```bash
hf download GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF \
  LFM3-Q4_K_M.gguf \
  --local-dir ./models/lfm3-text-gguf
```

<a id="cua-s1"></a>

## Cua-S1 4B 0.2

GCSA-AiLab a fusionné le LoRA multimodal de Cua-S1 avec Qwen3.5-4B avant la conversion. Le modèle Transformers se trouve dans `HF/merged-bf16/` et les versions MLX dans `MLX/4bit/`, `MLX/6bit/` et `MLX/8bit/`. Pour traiter une capture d’écran avec llama.cpp, téléchargez le GGUF du modèle de langage avec le projecteur issu des mêmes poids visuels fusionnés.

```bash
hf download GCSA-AiLab/cua-s1-4b-0.2-GGUF-MLX \
  GGUF/cua-s1-4b-0.2-multimodal-Q4_K_M.gguf \
  GGUF/mmproj-cua-s1-4b-0.2-multimodal-F16.gguf \
  --local-dir ./models/cua-s1
```

<a id="lfm3-vl"></a>

## LFM3-VL-2B Uncensored

Dérivé communautaire de [LiquidAI/LFM3-VL-2B](https://huggingface.co/LiquidAI/LFM3-VL-2B), il accepte des images et du texte. Le dépôt Safetensors fournit le BF16 à la racine et les autres formats dans `FP8/`, `Int8/`, `Int4/` et `NVFP4/`. Le dépôt MLX fournit les poids 4 bits à la racine, ainsi que `6bit/`, `8bit/` et `BF16/`.

Pour traiter des images, chargez un GGUF du modèle de langage et `mmproj-LFM3-VL-F16.gguf` avec une version de llama.cpp qui prend en charge les images pour LFM3-VL. Exemple pour télécharger les deux fichiers avec Q4_K_M :

```bash
hf download GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF \
  LFM3-VL-Q4_K_M.gguf mmproj-LFM3-VL-F16.gguf \
  --local-dir ./models/lfm3-vl-gguf
```

Sur Apple Silicon, utilisez un MLX-VLM compatible avec LFM3-VL. La fiche indique des vérifications d’intégrité sur CPU, sans essai d’inférence sur appareil Apple. Les résultats d’évaluation portent sur le point de contrôle BF16 source.

<a id="glm-full"></a>

## GLM-5.3-Flash Uncensored · GGUF

`Q4/` · `Q6/` · `Q8/`

Pour [Q6](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF/tree/main/Q6) ou Q8_0, téléchargez `Q6/GLM-5.3-Flash-Uncensored-GSQ-RCO-Q6.gguf` ou `Q8/GLM-5.3-Flash-Uncensored-Q8_0.gguf` et indiquez son chemin local. Ne chargez pas d’adaptateur LoRA séparé.
