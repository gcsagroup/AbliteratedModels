# GCSA Abliterated Models

[Página inicial da documentação](README.md) · [English](README.en.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Français](README.fr.md) · [Português](README.pt.md)

O catálogo reúne 24 repositórios públicos no Hugging Face. Escolha um formato para abrir a ficha e as instruções de transferência em português.

## Escolher um modelo

| Modelo | Apresentação | Guias do Hugging Face |
| --- | --- | --- |
| [Inkling 2 Mini](#inkling) | Modelo com mistura esparsa de especialistas, para texto e imagens | [Safetensors](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored/blob/main/docs/pt.md) · [GGUF](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF/blob/main/docs/pt.md) · [MLX](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX/blob/main/docs/pt.md) |
| [LFM3-1.7B](#lfm3-text) | Modelo de geração de texto com 1,7 mil milhões de parâmetros | [BF16 / FP8 / Int8 / Int4 / NVFP4](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored/blob/main/docs/pt.md) · [GGUF](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF/blob/main/docs/pt.md) · [MLX](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX/blob/main/docs/pt.md) |
| [Cua-S1 4B 0.2](#cua-s1) | Qwen3.5-4B com o adaptador multimodal do Cua-S1 incorporado | [BF16 / GGUF / MLX](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-MLX/blob/main/docs/pt.md) |
| [LFM3-VL-2B](#lfm3-vl) | Imagens e texto como entrada | [BF16 / FP8 / Int8 / Int4 / NVFP4](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored/blob/main/docs/pt.md) · [GGUF](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF/blob/main/docs/pt.md) · [MLX](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX/blob/main/docs/pt.md) |
| Qwen3.8-27B | Modelo de visão e linguagem de 27B; MTP opcional | [Safetensors](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP/blob/main/docs/pt.md) · [GGUF](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF/blob/main/docs/pt.md) · [MLX](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX/blob/main/docs/pt.md) |
| Qwen3.8-Flash-Next | Derivado experimental do modelo multimodal MoE em FP8 | [GGUF](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF/blob/main/docs/pt.md) · [MLX](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX/blob/main/docs/pt.md) |
| [GLM-5.3-Flash Uncensored](#glm-full) | Modelo completo com LoRA v2 incorporado | [FP8 / NVFP4](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored/blob/main/docs/pt.md) · [GGUF](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF/blob/main/docs/pt.md) · [MLX](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-MLX/blob/main/docs/pt.md) |
| GLM-5.3-Flash LoRA | Adaptadores de posto 1; requer uma base compatível | [PEFT](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA/blob/main/docs/pt.md) · [GGUF](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-GGUF/blob/main/docs/pt.md) · [MLX](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-MLX/blob/main/docs/pt.md) |
| Spark-X2.5-4B | Geração de texto de 4B com arquitetura personalizada | [Safetensors](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed/blob/main/docs/pt.md) · [GGUF](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF/blob/main/docs/pt.md) · [MLX](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX/blob/main/docs/pt.md) |

Escolha um ambiente de execução que suporte explicitamente a arquitetura e o formato escolhido. Consulte a licença na ficha e avalie a qualidade das respostas e as proteções para a sua utilização. As alterações aos pesos podem afetar as recusas. Os ficheiros são alojados no Hugging Face.

<a id="inkling"></a>

## Inkling 2 Mini

O Inkling gera texto a partir de texto e imagens. Para usar imagens no llama.cpp, escolha uma versão compatível com `inkling2_loop` e `inkling2v`. O exemplo transfere o modelo Q4_K_M e o seu projetor visual BF16. Os diretórios MLX `4bit/`, `6bit/` e `fp8-mxfp8/` contêm modelos completos que preservam a precisão mista dos pesos originais dos especialistas.

```bash
hf download GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF \
  Inkling-2-Mini-Uncensored-Q4_K_M.gguf \
  mmproj-Inkling-2-Mini-BF16.gguf \
  --local-dir ./models/inkling-gguf
```

<a id="lfm3-text"></a>

## LFM3-1.7B

Este modelo gera texto. Carregue um único ficheiro GGUF numa versão do llama.cpp compatível com LFM3. O exemplo seleciona Q4_K_M. O repositório Safetensors também contém BF16 e vários formatos comprimidos. Os pesos MLX de 4 bits estão na raiz do repositório MLX.

```bash
hf download GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF \
  LFM3-Q4_K_M.gguf \
  --local-dir ./models/lfm3-text-gguf
```

<a id="cua-s1"></a>

## Cua-S1 4B 0.2

O GCSA-AiLab integrou o LoRA multimodal do Cua-S1 no Qwen3.5-4B antes da conversão. O modelo Transformers encontra-se em `HF/merged-bf16/` e as variantes MLX em `MLX/4bit/`, `MLX/6bit/` e `MLX/8bit/`. Para processar uma captura de ecrã no llama.cpp, transfira o GGUF do modelo de linguagem e o projetor obtido dos mesmos pesos visuais após a integração.

```bash
hf download GCSA-AiLab/cua-s1-4b-0.2-GGUF-MLX \
  GGUF/cua-s1-4b-0.2-multimodal-Q4_K_M.gguf \
  GGUF/mmproj-cua-s1-4b-0.2-multimodal-F16.gguf \
  --local-dir ./models/cua-s1
```

<a id="lfm3-vl"></a>

## LFM3-VL-2B Uncensored

Este derivado comunitário de [LiquidAI/LFM3-VL-2B](https://huggingface.co/LiquidAI/LFM3-VL-2B) aceita imagens e texto. O repositório Safetensors tem BF16 na raiz e outros formatos em `FP8/`, `Int8/`, `Int4/` e `NVFP4/`. O repositório MLX tem pesos de 4 bits na raiz, com alternativas em `6bit/`, `8bit/` e `BF16/`.

Para processar imagens, carregue um GGUF do modelo de linguagem juntamente com `mmproj-LFM3-VL-F16.gguf` numa compilação do llama.cpp que suporte imagens para LFM3-VL. Exemplo para transferir os dois ficheiros com Q4_K_M:

```bash
hf download GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF \
  LFM3-VL-Q4_K_M.gguf mmproj-LFM3-VL-F16.gguf \
  --local-dir ./models/lfm3-vl-gguf
```

Em Apple Silicon, use uma versão do MLX-VLM com suporte para LFM3-VL. A ficha regista verificações de integridade em CPU, sem ensaio de inferência em equipamento Apple. A avaliação abrange apenas o checkpoint BF16 de origem.

<a id="glm-full"></a>

## GLM-5.3-Flash Uncensored · GGUF

`Q4/` · `Q6/` · `Q8/`

Para [Q6](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF/tree/main/Q6) ou Q8_0, transfira `Q6/GLM-5.3-Flash-Uncensored-GSQ-RCO-Q6.gguf` ou `Q8/GLM-5.3-Flash-Uncensored-Q8_0.gguf` e indique o caminho local correspondente. Não carregue um adaptador LoRA separado.
