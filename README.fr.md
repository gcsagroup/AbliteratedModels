# GCSA Abliterated Models

[Accueil de la documentation](README.md) · [English](README.en.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Français](README.fr.md) · [Português](README.pt.md)

Le catalogue regroupe 17 dépôts publics sur Hugging Face. Choisissez un format pour ouvrir sa fiche et ses instructions de téléchargement en français.

## Choisir un modèle

| Modèle | Présentation | Guides Hugging Face |
| --- | --- | --- |
| [LFM3-VL-2B](#lfm3-vl) | Images et texte en entrée | [BF16 / FP8 / Int8 / Int4 / NVFP4](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored/blob/main/docs/fr.md) · [GGUF](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF/blob/main/docs/fr.md) · [MLX](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX/blob/main/docs/fr.md) |
| Qwen3.8-27B | Modèle vision-langage 27B ; MTP facultatif | [Safetensors](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP/blob/main/docs/fr.md) · [GGUF](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF/blob/main/docs/fr.md) · [MLX](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX/blob/main/docs/fr.md) |
| Qwen3.8-Flash-Next | Dérivé expérimental du modèle multimodal MoE en FP8 | [GGUF](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF/blob/main/docs/fr.md) · [MLX](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX/blob/main/docs/fr.md) |
| [GLM-5.3-Flash Uncensored](#glm-full) | Modèle complet avec LoRA v2 fusionné | [FP8 / NVFP4](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored/blob/main/docs/fr.md) · [GGUF](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF/blob/main/docs/fr.md) · [MLX](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-MLX/blob/main/docs/fr.md) |
| GLM-5.3-Flash LoRA | Adaptateurs de rang 1 ; base compatible requise | [PEFT](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA/blob/main/docs/fr.md) · [GGUF](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-GGUF/blob/main/docs/fr.md) · [MLX](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-MLX/blob/main/docs/fr.md) |
| Spark-X2.5-4B | Génération de texte 4B avec architecture personnalisée | [Safetensors](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed/blob/main/docs/fr.md) · [GGUF](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF/blob/main/docs/fr.md) · [MLX](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX/blob/main/docs/fr.md) |

Choisissez un environnement qui prend explicitement en charge l’architecture et le format retenu. Consultez la licence de la fiche, puis évaluez la qualité des réponses et les garde-fous pour votre usage. La modification des poids peut changer les refus. Les fichiers sont hébergés sur Hugging Face.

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
