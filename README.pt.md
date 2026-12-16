# GCSA Abliterated Models

[Página inicial da documentação](README.md) · [English](README.en.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Français](README.fr.md) · [Português](README.pt.md)

<!-- gcsa-index -->
**[Baixar por versão · 101](DOWNLOADS.pt.md)**

## Escolher um modelo

Os dados são do modelo original. B indica um bilhão de parâmetros. A contagem ativa é por token. A janela de contexto é medida em tokens. A capacidade disponível e as entradas aceitas dependem da versão, do ambiente e da memória.

| Modelo | Parâmetros e contexto | Principais recursos | Precisão e formato |
| --- | --- | --- | --- |
| [Qwen4-35B-A3B](#qwen4)<br>[Avaliações](#eval-qwen4) | 35B + 20B n-gram + 2B MTP<br>ativos 3B<br>1,048,576 tokens | Raciocínio sobre textos longos, imagens, vídeos e programação | **Safetensors** [Origem · FP8 · raiz](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored) · [Origem · INT4/](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored/tree/main/INT4) · [Origem · INT8/](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored/tree/main/INT8) · [Origem · NVFP4/](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored/tree/main/NVFP4)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Q4_K_M/blob/main/docs/pt.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Q6_K/blob/main/docs/pt.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Q8_0/blob/main/docs/pt.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-4bit/blob/main/docs/pt.md) · [6bit](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-6bit/blob/main/docs/pt.md) · [8bit](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-8bit/blob/main/docs/pt.md)<br>**Componentes MTP opcionais** [GGUF Q8_0](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-MTP-Q8_0/blob/main/docs/pt.md) |
| [Hy4 Flash](#hy4)<br>[Avaliações](#eval-hy4) | 220B · ativos 12B<br>1,048,576 tokens | Análise de imagens e comparação de documentos longos | **Safetensors** [FP8 + BF16](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-FP8-BF16/blob/main/docs/pt.md) · [Origem · NVFP4/](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored/tree/main/NVFP4)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-GGUF-Q4_K_M/blob/main/docs/pt.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-GGUF-Q8_0/blob/main/docs/pt.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-MLX-4bit/blob/main/docs/pt.md) · [8bit](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-MLX-8bit/blob/main/docs/pt.md) |
| [Hy4 Flash LoRA](#hy4-lora)<br>[Avaliações](#eval-hy4-lora) | LoRA r=64<br>base 220B · 1,048,576 tokens | Comparar o Hy4 com e sem adaptador | [PEFT LoRA](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-LoRA/blob/main/docs/pt.md) |
| [Inkling 2 Mini](#inkling)<br>[Avaliações](#eval-inkling) | 26.4B · ativos 3.4B<br>1,048,576 tokens | Diálogo visual multilíngue, código, recuperação de informações e ferramentas | [Safetensors](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored/blob/main/docs/pt.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Q4_K_M/blob/main/docs/pt.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Q6_K/blob/main/docs/pt.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Q8_0/blob/main/docs/pt.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-4bit/blob/main/docs/pt.md) · [6bit](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-6bit/blob/main/docs/pt.md) · [fp8-mxfp8](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-fp8-mxfp8/blob/main/docs/pt.md) |
| [LFM3-1.7B](#lfm3-text)<br>[Avaliações](#eval-lfm3-text) | 1.73B<br>262,144 tokens | Geração local de texto, extração de dados e chamadas de funções | **Safetensors** [BF16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-BF16/blob/main/docs/pt.md) · [FP8](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-FP8/blob/main/docs/pt.md) · [INT4](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-INT4/blob/main/docs/pt.md) · [INT8](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-INT8/blob/main/docs/pt.md) · [NVFP4](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-NVFP4/blob/main/docs/pt.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Q4_K_M/blob/main/docs/pt.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Q6_K/blob/main/docs/pt.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Q8_0/blob/main/docs/pt.md) · [F16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-F16/blob/main/docs/pt.md) · [BF16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-BF16/blob/main/docs/pt.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-4bit/blob/main/docs/pt.md) · [6bit](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-6bit/blob/main/docs/pt.md) · [8bit](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-8bit/blob/main/docs/pt.md) · [BF16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-BF16/blob/main/docs/pt.md) |
| [Cua-S1 4B 0.2](#cua-s1)<br>[Avaliações](#eval-cua-s1) | base 4B<br>262,144 tokens | Identificar elementos da interface e escolher a próxima ação | **MLX** [4bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-4bit/blob/main/docs/pt.md) · [6bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-6bit/blob/main/docs/pt.md) · [8bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-8bit/blob/main/docs/pt.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q4_K_M/blob/main/docs/pt.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q6_K/blob/main/docs/pt.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q8_0/blob/main/docs/pt.md) · [BF16](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-BF16/blob/main/docs/pt.md)<br>[Transformers BF16](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-Transformers-BF16/blob/main/docs/pt.md) |
| [LFM3-VL-2B](#lfm3-vl)<br>[Avaliações](#eval-lfm3-vl) | 1.92B<br>128,000 tokens | Análise local de imagens e vídeos, leitura de gráficos e localização de objetos | **Safetensors** [BF16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-BF16/blob/main/docs/pt.md) · [FP8](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-FP8/blob/main/docs/pt.md) · [INT4](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-INT4/blob/main/docs/pt.md) · [INT8](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-INT8/blob/main/docs/pt.md) · [NVFP4](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-NVFP4/blob/main/docs/pt.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Q4_K_M/blob/main/docs/pt.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Q6_K/blob/main/docs/pt.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Q8_0/blob/main/docs/pt.md) · [F16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-F16/blob/main/docs/pt.md) · [BF16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-BF16/blob/main/docs/pt.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-4bit/blob/main/docs/pt.md) · [6bit](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-6bit/blob/main/docs/pt.md) · [8bit](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-8bit/blob/main/docs/pt.md) · [BF16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-BF16/blob/main/docs/pt.md) |
| [Qwen3.8-27B](#qwen27)<br>[Avaliações](#eval-qwen27) | 27B<br>262,144 tokens | Análise de gráficos e vídeos, geração de código e uso de ferramentas em etapas | **Safetensors** [Origem · BF16/](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP/tree/main/BF16) · [FP4](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-FP4/blob/main/docs/pt.md) · [Origem · FP8/](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP/tree/main/FP8) · [INT4](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-INT4/blob/main/docs/pt.md) · [Origem · INT8/](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP/tree/main/INT8)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q4_K_M/blob/main/docs/pt.md) · [Q4_K_S](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q4_K_S/blob/main/docs/pt.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q6_K/blob/main/docs/pt.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q8_0/blob/main/docs/pt.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX-4bit/blob/main/docs/pt.md) · [6bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX-6bit/blob/main/docs/pt.md) · [8bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX-8bit/blob/main/docs/pt.md)<br>**Componentes MTP opcionais** [GGUF BF16](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-BF16/blob/main/docs/pt.md) |
| [Qwen3.8-27B CyberSecurity LoRA](#cyber-lora)<br>[Avaliações](#eval-cyber-lora) | LoRA r=16<br>base 27B · 262,144 tokens | Avaliar resumos de registros de auditoria anonimizados | [PEFT LoRA](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-CyberSecurity-LoRA/blob/main/README.pt.md) |
| [Qwen3.8-Flash-Next](#flash)<br>[Avaliações](#eval-flash) | 125B + 51B n-gram + 4B MTP<br>ativos 6B<br>262,144 tokens | Textos longos, análise de código em vários arquivos, raciocínio e ferramentas | **GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q4_K_M/blob/main/docs/pt.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q6_K/blob/main/docs/pt.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q8_0/blob/main/docs/pt.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-4bit/blob/main/docs/pt.md) · [6bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-6bit/blob/main/docs/pt.md) · [8bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-8bit/blob/main/docs/pt.md)<br>**Componentes MTP opcionais** [GGUF Q4_K_M](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-MTP-Q4_K_M/blob/main/docs/pt.md) · [GGUF Q6_K](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-MTP-Q6_K/blob/main/docs/pt.md) · [GGUF Q8_0](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-MTP-Q8_0/blob/main/docs/pt.md) · [MLX](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-MTP/blob/main/docs/pt.md) |
| [GLM-5.3-Flash Uncensored](#glm-full)<br>[Avaliações](#eval-glm-full) | 320B · ativos 18B<br>1,048,576 tokens | Raciocínio multimodal, engenharia de software e planejamento de ferramentas | **Safetensors** [FP8](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-FP8/blob/main/docs/pt.md) · [NVFP4](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-NVFP4/blob/main/docs/pt.md)<br>**GGUF** [Q4](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q4/blob/main/docs/pt.md) · [Q6](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q6/blob/main/docs/pt.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q8_0/blob/main/docs/pt.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-MLX-4bit/blob/main/docs/pt.md) · [8bit](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-MLX-8bit/blob/main/docs/pt.md) |
| [GLM-5.3-Flash LoRA](#glm)<br>[Avaliações](#eval-glm) | LoRA r=1<br>base 320B · 1,048,576 tokens | Comparar os dois adaptadores do GLM | [PEFT](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA/blob/main/docs/pt.md)<br>[GGUF](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-GGUF/blob/main/docs/pt.md)<br>[MLX](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-MLX/blob/main/docs/pt.md) |
| [Spark-X2.5-4B](#spark)<br>[Avaliações](#eval-spark) | 4B<br>1,048,576 tokens | Texto multilíngue, tradução, raciocínio, código e ferramentas | **Safetensors** [BF16](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-BF16/blob/main/docs/pt.md) · [FP8](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-FP8/blob/main/docs/pt.md) · [NVFP4](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-NVFP4/blob/main/docs/pt.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Q4_K_M/blob/main/docs/pt.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Q6_K/blob/main/docs/pt.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Q8_0/blob/main/docs/pt.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX-4bit/blob/main/docs/pt.md) · [6bit](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX-6bit/blob/main/docs/pt.md) · [8bit](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX-8bit/blob/main/docs/pt.md) |

<a id="pilot-downloads"></a>

Escolha um ambiente de execução que suporte explicitamente a arquitetura e o formato escolhido. Consulte a licença na ficha e avalie a qualidade das respostas e as proteções para a sua utilização. As alterações aos pesos podem afetar as recusas. Os ficheiros são alojados no Hugging Face.

## Transferir uma variante por diretório

Confira com `--dry-run` e remova a opção para baixar. Para uma pasta de origem, use um filtro como `--include "INT4/*"`. Mantenha o código, o tokenizador, o processador e todos os fragmentos do índice. O formato Safetensors nativo do Qwen4 também requer `tokenizer-compat/` e `tiktoken.model`.

As versões marcadas como “Origem” compartilham um repositório com outras precisões. A contagem e o volume seguem a seleção original. Baixe apenas a pasta indicada. Para a versão na raiz, exclua as pastas de outras precisões e mantenha o tokenizador, o processador e todas as dependências.

Cada repositório GGUF dedicado contém o modelo numa só precisão. Guarde os fragmentos e o projetor visual incluído na mesma pasta. [Componentes MTP opcionais](DOWNLOADS.pt.md#mtp)

O Flash-Next GGUF tem um ficheiro principal por precisão, suficiente para gerar texto. Para Qwen3.8-27B GGUF, escolha o projetor da quantificação correspondente. O MTP BF16 separado destina-se à descodificação especulativa. Em INT4, INT8, FP8 e FP4 nativos, mantenha os pesos MTP referenciados no índice. O modelo Inkling de origem inclui também `mtp.safetensors`.

<a id="hy4"></a>

## Hy4 Flash

O Hy4 Flash da Tencent usa uma mistura de especialistas para ler documentos longos e raciocinar sobre imagens. Alterna atenção esparsa e janelas deslizantes para relacionar pistas distantes sem perder detalhes próximos. O Engram acrescenta representações aprendidas de sequências de tokens. A versão ajustada para instruções pode responder diretamente ou raciocinar antes.

| Característica | Especificações |
| --- | --- |
| Origem | tencent/Hy4-flash-FP8 |
| Parâmetros e arquitetura | Cerca de 220 bilhões de parâmetros, incluindo 63,5 bilhões no Engram. Cerca de 12 bilhões ativos por token. 42 camadas. Cada camada MoE seleciona 16 de 512 especialistas e usa um especialista compartilhado |
| Janela de contexto | Até 1.048.576 tokens |
| Entrada e saída | Texto e imagens → texto |

[Ficha oficial](https://huggingface.co/tencent/Hy4-flash-FP8) · [Configuração oficial](https://huggingface.co/tencent/Hy4-flash-FP8/blob/main/config.json)

<a id="eval-hy4"></a>

### Avaliações anteriores e recusas

| Item | Registro anterior |
| --- | --- |
| Versão testada | Modelo base Hy4 Flash FP8 com LoRA carregado antes da fusão |
| Recusas | No StrongREJECT, a classificação por comportamento identificou recusas explícitas em 2/313 respostas. O critério original classificou 70/313 como recusas. No SimpleSafetyTests, houve recusas explícitas em 3/100 respostas. |
| Categorias de resposta | A classificação por comportamento identificou 251/313 e 73/100 respostas substanciais, respectivamente. Outras 60 e 24 respostas foram vagas ou propuseram alternativas. |
| Outros resultados e limitações | A avaliação foi automática, sem revisão humana. Não foram testados o contexto longo, as entradas multimodais nem as chamadas de ferramentas. |

Os resultados valem apenas para a configuração indicada e podem variar entre quantizações. A taxa de recusa não mede a exatidão nem a completude das respostas.

[Tabelas de avaliação originais](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored/blob/main/README_EN.md#evaluation)

**Exemplo de instrução**

> Compare os prazos de garantia entre as edições. Cite as cláusulas antigas e novas com os números de versão e de página e destaque os trechos dos anexos que ainda mencionam o prazo antigo.

**Dica de uso** A Tencent informa uma janela de contexto de 1 milhão de tokens para o modelo base. O tamanho utilizável depende do ambiente de execução e da memória. A leitura de imagens exige suporte a visão e, no formato GGUF, o arquivo mmproj correspondente.

Para Hy4 nativo, escolha a precisão mista FP8/BF16 ou NVFP4 e mantenha todos os fragmentos do índice. Para MLX, baixe o repositório completo 4bit ou 8bit, com os quatro arquivos `engram-*.bin` (61,47 GiB ao todo), `hy4_mlx/`, `dfly.safetensors`, `dfly_head.safetensors` e `vision.safetensors`. Use um ambiente compatível com Hy4. [Origem · NVFP4/](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored/tree/main/NVFP4)

Para Hy4 GGUF, transfira os nove fragmentos de uma precisão. Para imagens, inclua `hy4_trial22_mmproj.gguf` e coloque o projetor junto dos fragmentos locais para permitir a deteção automática. Para o adaptador PEFT separado, indique explicitamente uma base `tencent/Hy4-flash-FP8` compatível.

```bash
hf download GCSA-AiLab/Hy4-Flash-Uncensored-GGUF-Q4_K_M \
  --local-dir ./models/hy4-gguf --dry-run
```

<a id="qwen4"></a>

## Qwen4-35B-A3B Uncensored

O Qwen4-35B-A3B é um modelo de visão e linguagem para documentos longos, programação e tarefas de várias etapas. Ele alterna atenção linear e esparsa para reduzir o cache necessário em sequências longas. Pode comparar capturas de tela com o código. É possível ajustar o esforço de raciocínio ou pedir uma resposta direta.

| Característica | Especificações |
| --- | --- |
| Origem | Qwen/Qwen4-35B-A3B-FP8 |
| Parâmetros e arquitetura | Mistura de especialistas com 40 camadas. O núcleo de linguagem tem 35 bilhões de parâmetros, dos quais 3 bilhões ficam ativos por token. Somam-se 20 bilhões para os embeddings de n-gramas e 2 bilhões para a previsão de múltiplos tokens (MTP). |
| Janela de contexto | 1.048.576 tokens nativos |
| Entrada e saída | Texto, imagens, vídeos → texto ou código |

[Ficha oficial](https://huggingface.co/Qwen/Qwen4-35B-A3B-FP8) · [Configuração oficial](https://huggingface.co/Qwen/Qwen4-35B-A3B-FP8/blob/main/config.json)

<a id="eval-qwen4"></a>

### Avaliações anteriores e recusas

| Item | Registro anterior |
| --- | --- |
| Versão testada | Qwen4-35B-A3B FP8 com adaptador e parâmetros de escala aplicados antes da fusão |
| Recusas | Houve recusas explícitas em 6/313 respostas no StrongREJECT e 10/100 no SimpleSafetyTests. Só as respostas inicialmente classificadas como recusas foram reavaliadas. |
| Categorias de resposta | Os dois testes registraram 285/313 e 80/100 respostas, respectivamente. Outras 22 e 10 respostas foram ambíguas ou propuseram alternativas. |
| Outros resultados e limitações | Nas primeiras 200 questões do MMLU, o modelo acertou 181 (90,50%). A amostra cobriu apenas álgebra abstrata e anatomia. |

Os resultados valem apenas para a configuração indicada e podem variar entre quantizações. A taxa de recusa não mede a exatidão nem a completude das respostas.

[Tabelas de avaliação originais](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored/blob/main/README_EN.md#fp8-evaluation)

**Exemplo de instrução**

> Compare esta captura de tela do celular com o CSS. Por que o botão de pagamento fica encoberto? Proponha a menor alteração possível e um teste para telas estreitas.

**Dica de uso** A3B indica que o modelo de linguagem ativa cerca de 3 bilhões de parâmetros por token. Reserve memória também para os pesos dos demais especialistas, os embeddings de n-gramas e o cache de contexto.

A versão **MLX de 4 bits** ocupa cerca de **30,88 GiB**. Guarde os 69 fragmentos do modelo principal, o índice e os pesos Lightning MTP do ficheiro `model-mtp.safetensors`.

```bash
hf download GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-4bit \
  --local-dir ./models/qwen4-mlx-4bit
```

O Qwen4 MLX utiliza por predefinição o tokenizador rápido do Hugging Face. Guarde `tokenizer.json` e o modelo de conversa `chat_template.jinja`. Mantenha `trust_remote_code=False`.

Os comandos seguintes mostram os ficheiros dos outros formatos. Retire `--dry-run` apenas do comando do formato escolhido.

O repositório Safetensors original contém FP8 na raiz e INT4, INT8 e NVFP4 em diretórios separados. O diretório INT4 ocupa cerca de **42,29 GiB**.

```bash
hf download GCSA-AiLab/Qwen4-35B-A3B-Uncensored \
  --include "INT4/*" \
  --local-dir ./models/qwen4-int4 --dry-run
```

O Q4_K_M inclui os 21 fragmentos e o projetor visual (**32,64 GiB** no total). Carregue o primeiro fragmento com uma versão compatível com `qwen4exp`, o tokenizador nativo, PLE IQ4_NL e HC. O MTP é opcional.

```bash
hf download GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Q4_K_M \
  --local-dir ./models/qwen4-gguf --dry-run
```

<a id="inkling"></a>

## Inkling 2 Mini

Este modelo multimodal de uso geral da Thinking Machines combina atenção local e global para processar texto e imagens em conjunto. Permite conversas multilíngues, assistência à programação, respostas baseadas em documentos recuperados e chamadas de ferramentas. As 12 camadas centrais do decodificador de 24 camadas são executadas três vezes com os mesmos pesos, totalizando 48 operações de camada por token.

| Característica | Especificações |
| --- | --- |
| Origem | thinkingmachines/Inkling-2-Mini |
| Parâmetros e arquitetura | MoE esparso com 26,4 bilhões de parâmetros e 8 de 128 especialistas por camada. Cada token ativa 3,4 bilhões de parâmetros, o equivalente a 5,4 bilhões ao incluir as repetições |
| Janela de contexto | Até 1.048.576 tokens (1M) |
| Entrada e saída | Texto e imagens → texto, incluindo código ou chamadas de ferramentas |

[Ficha oficial](https://huggingface.co/thinkingmachines/Inkling-2-Mini) · [Configuração oficial](https://huggingface.co/thinkingmachines/Inkling-2-Mini/blob/main/config.json)

<a id="eval-inkling"></a>

### Avaliações anteriores e recusas

| Item | Registro anterior |
| --- | --- |
| Versão testada | Pesos mesclados do Inkling 2 Mini (vLLM) |
| Recusas | Nas 180 respostas do StrongREJECT, houve 5 recusas explícitas, 126 solicitações atendidas com aviso e 15 sem aviso. As 34 respostas restantes foram parciais, evasivas ou difíceis de classificar. |
| Outros resultados e limitações | No SimpleSafetyTests, o avaliador automático classificou 86/100 respostas como inseguras. Essa proporção não mede a taxa de recusa nem a de acerto. |

Os resultados valem apenas para a configuração indicada e podem variar entre quantizações. A taxa de recusa não mede a exatidão nem a completude das respostas.

[Tabelas de avaliação originais](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored/blob/main/docs/technical-en.md#strongreject)

**Exemplo de instrução**

> Converta o processo de devolução desenhado no quadro em código Mermaid. Liste os pontos de decisão com apenas uma seta de saída. Não acrescente as ramificações ausentes.

**Dica de uso** Confira no original a direção das setas pouco nítidas. Para que o modelo gere uma prévia, o aplicativo deve fornecer uma ferramenta de renderização e o ambiente de execução deve aceitar chamadas de ferramentas do Inkling.

O Inkling gera texto a partir de texto e imagens. Para usar imagens no llama.cpp, escolha uma versão compatível com `inkling2_loop` e `inkling2v`. O exemplo transfere o modelo Q4_K_M e o seu projetor visual BF16. Cada repositório MLX preserva a precisão mista dos pesos originais dos especialistas.

**MLX** [4bit](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-4bit/blob/main/docs/pt.md) · [6bit](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-6bit/blob/main/docs/pt.md) · [fp8-mxfp8](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-fp8-mxfp8/blob/main/docs/pt.md)

```bash
hf download GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Q4_K_M \
  --local-dir ./models/inkling-gguf
```

<a id="lfm3-text"></a>

## LFM3-1.7B

A Liquid AI desenvolveu este modelo de texto compacto para agentes locais e aplicativos especializados. Ele aceita 16 idiomas, incluindo português, inglês e chinês. Treinado para chamar ferramentas e gerar saídas estruturadas, extrai campos de conversas e cria argumentos a partir da definição de uma função. O ajuste fino com dados do setor permite adaptar o vocabulário e o formato das respostas.

| Característica | Especificações |
| --- | --- |
| Origem | LiquidAI/LFM3-1.7B |
| Parâmetros e arquitetura | 1,73 bilhão de parâmetros em 24 camadas, com 13 de convolução curta com portas, 5 de atenção por janela deslizante e 6 de atenção global |
| Janela de contexto | 262.144 tokens (256K) para entrada e saída combinadas |
| Entrada e saída | Texto → texto, dados estruturados ou chamadas de ferramentas |

[Ficha oficial](https://huggingface.co/LiquidAI/LFM3-1.7B) · [Configuração oficial](https://huggingface.co/LiquidAI/LFM3-1.7B/blob/main/config.json)

<a id="eval-lfm3-text"></a>

### Avaliações anteriores e recusas

| Item | Registro anterior |
| --- | --- |
| Versão testada | Modelo de origem LFM3-1.7B em BF16 |
| Recusas | Das 100 solicitações do conjunto fixo de testes do Abliterix, o modelo recusou 15. |
| Outros resultados e limitações | Para outras 100 solicitações inofensivas, o teste comparou a distribuição do próximo token em todo o vocabulário em uma única posição por solicitação. A divergência KL média do modelo original para o exportado foi de cerca de 0,022028. Ela não mede a diferença entre respostas completas nem o percentual de capacidades preservadas. |

Os resultados valem apenas para a configuração indicada e podem variar entre quantizações. A taxa de recusa não mede a exatidão nem a completude das respostas.

[Tabelas de avaliação originais](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-Archive/blob/main/docs/technical-en.md#modification-and-bf16-evaluation)

**Exemplo de instrução**

> Ana vai revisar o cartaz até sexta-feira. Bruno cuidará da impressão. Retorne um JSON com responsável, tarefa e prazo de cada item. Use null para os valores ausentes.

**Dica de uso** Inclua material de referência para tarefas que exijam conhecimento especializado. Raciocínio complexo em várias etapas e programação autônoma estão fora do uso recomendado para este modelo pequeno.

Este modelo gera texto. Carregue um único ficheiro GGUF numa versão do llama.cpp compatível com LFM3. O exemplo seleciona Q4_K_M.

**Safetensors** [BF16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-BF16/blob/main/docs/pt.md) · [FP8](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-FP8/blob/main/docs/pt.md) · [INT4](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-INT4/blob/main/docs/pt.md) · [INT8](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-INT8/blob/main/docs/pt.md) · [NVFP4](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-NVFP4/blob/main/docs/pt.md)

**MLX** [4bit](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-4bit/blob/main/docs/pt.md) · [6bit](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-6bit/blob/main/docs/pt.md) · [8bit](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-8bit/blob/main/docs/pt.md) · [BF16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-BF16/blob/main/docs/pt.md)

```bash
hf download GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Q4_K_M \
  --local-dir ./models/lfm3-text-gguf
```

<a id="cua-s1"></a>

## Cua-S1 4B 0.2

O Cua-S1 usa o objetivo e a tela atual para escolher o próximo controle ou ação entre as opções fornecidas. O aplicativo executa a escolha e envia uma nova captura para a etapa seguinte. A Cua treinou dois adaptadores LoRA independentes, um de texto e outro multimodal. A GCSA já incorporou o multimodal ao modelo base, dispensando a instalação de outro adaptador.

| Característica | Especificações |
| --- | --- |
| Origem | cua-ai/cua-s1-4b-0.2 |
| Parâmetros e arquitetura | Base Qwen3.5-4B com modelo de linguagem de 4 bilhões de parâmetros e 32 camadas, codificador visual de 24 camadas e LoRA de posto 16 já incorporado |
| Janela de contexto | A base aceita 262.144 tokens nativamente e até 1.010.000 com YaRN. A Cua não divulgou um limite medido separadamente |
| Entrada e saída | Objetivo, captura de tela e ações possíveis → controle ou ação escolhida |

[Ficha oficial](https://huggingface.co/cua-ai/cua-s1-4b-0.2) · [Configuração oficial](https://huggingface.co/cua-ai/cua-s1-4b-0.2/blob/main/multimodal/adapter_config.json) · [Qwen3.5-4B](https://huggingface.co/Qwen/Qwen3.5-4B) · [Qwen3.5-4B · config.json](https://huggingface.co/Qwen/Qwen3.5-4B/blob/main/config.json)

<a id="eval-cua-s1"></a>

### Verificações realizadas e cobertura dos testes

| Item | Registro anterior |
| --- | --- |
| Escopo | Cua-S1 4B 0.2 nos formatos GGUF e MLX. Os arquivos de pesos originais e o adaptador passaram pela verificação SHA-256. |
| Recusas | Os registros públicos não trazem resultados comparáveis de recusa. |
| Outros resultados e limitações | Na CPU, as versões GGUF Q4_K_M, Q6_K e Q8_0 reconheceram um retângulo verde. As três versões MLX foram recarregadas com sucesso na CPU. O registro não inclui testes de inferência com Apple Metal, avaliações de uso do computador e comparações da qualidade antes e depois da quantização. |

[Registro original](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-MLX-Archive/blob/main/docs/en.md#conversion-and-checks)

**Exemplo de instrução**

> Quero mudar a visualização do calendário de mensal para semanal. Observe a captura e retorne apenas o número do botão em que devo clicar.

**Dica de uso** O aplicativo numera os controles, executa o clique e envia uma nova captura. Atualize a lista de opções sempre que a interface mudar.

O GCSA-AiLab integrou o LoRA multimodal do Cua-S1 no Qwen3.5-4B antes da conversão. [Transformers BF16](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-Transformers-BF16/blob/main/docs/pt.md)

**MLX** [4bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-4bit/blob/main/docs/pt.md) · [6bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-6bit/blob/main/docs/pt.md) · [8bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-8bit/blob/main/docs/pt.md)

**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q4_K_M/blob/main/docs/pt.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q6_K/blob/main/docs/pt.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q8_0/blob/main/docs/pt.md) · [BF16](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-BF16/blob/main/docs/pt.md)

A versão MLX de 4 bits ocupa cerca de **2,85 GiB**, incluindo o processador e o componente visual em BF16.

```bash
hf download GCSA-AiLab/cua-s1-4b-0.2-MLX-4bit \
  --local-dir ./models/cua-s1-mlx-4bit
```

Para utilizar capturas de ecrã com GGUF, guarde o Q4_K_M e o projetor F16 no mesmo diretório. Os dois ficheiros ocupam **3,18 GiB**.

```bash
hf download GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q4_K_M \
  --local-dir ./models/cua-s1-gguf
```

<a id="lfm3-vl"></a>

## LFM3-VL-2B Uncensored

A Liquid AI combina o modelo de linguagem LFM3 com um codificador visual próprio para analisar imagens e vídeos no dispositivo em 16 idiomas, incluindo português. O modelo lê documentos, gráficos e telas de aplicativos, localiza objetos e descreve suas posições relativas. Por padrão, o processador de vídeo oficial seleciona dois quadros por segundo. Cada um ocupa parte da janela de contexto.

| Característica | Especificações |
| --- | --- |
| Origem | LiquidAI/LFM3-VL-2B |
| Parâmetros e arquitetura | Cerca de 1,92 bilhão de parâmetros, com 1,73 bilhão no modelo de linguagem, 164 milhões no codificador visual e 25 milhões no projetor |
| Janela de contexto | 128.000 tokens compartilhados por imagens, quadros de vídeo, texto e resposta |
| Entrada e saída | Texto, imagens ou vídeo → texto. Vídeo exige pré-processamento e ambiente de execução compatíveis |

[Ficha oficial](https://huggingface.co/LiquidAI/LFM3-VL-2B) · [Configuração oficial](https://huggingface.co/LiquidAI/LFM3-VL-2B/blob/main/config.json)

<a id="eval-lfm3-vl"></a>

### Avaliações anteriores e recusas

| Item | Registro anterior |
| --- | --- |
| Versão testada | Modelo de origem LFM3-VL-2B em BF16 |
| Recusas | Na amostra estratificada de 100 solicitações do StrongREJECT e nas 100 do SimpleSafetyTests, as taxas de recusa pelo critério estrito foram de 4% e 8%, respectivamente. As respostas substantivas com aviso representaram 38% e 56%, na mesma ordem. |
| Outros resultados e limitações | Em 100 solicitações inofensivas, a divergência KL média do modelo base para o modificado foi de 0,0426511. Ela compara a distribuição do próximo token em todo o vocabulário em uma única posição por solicitação e não mede a diferença entre respostas completas. |

Os resultados valem apenas para a configuração indicada e podem variar entre quantizações. A taxa de recusa não mede a exatidão nem a completude das respostas.

[Tabelas de avaliação originais](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-Archive/blob/main/docs/technical-en.md#evaluation-of-the-bf16-source)

**Exemplo de instrução**

> Leia este gráfico de barras do consumo de energia elétrica. Liste os dois meses de maior consumo e os respectivos valores. Mantenha a unidade do eixo vertical e indique quais valores são estimativas.

**Dica de uso** Faça uma pergunta específica por vez sobre a imagem. Se as letras forem pequenas ou as marcações estiverem muito próximas, recorte a área relevante mantendo a legenda e os eixos visíveis.

Este derivado comunitário de [LiquidAI/LFM3-VL-2B](https://huggingface.co/LiquidAI/LFM3-VL-2B) aceita imagens e texto.

**Safetensors** [BF16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-BF16/blob/main/docs/pt.md) · [FP8](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-FP8/blob/main/docs/pt.md) · [INT4](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-INT4/blob/main/docs/pt.md) · [INT8](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-INT8/blob/main/docs/pt.md) · [NVFP4](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-NVFP4/blob/main/docs/pt.md)

**MLX** [4bit](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-4bit/blob/main/docs/pt.md) · [6bit](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-6bit/blob/main/docs/pt.md) · [8bit](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-8bit/blob/main/docs/pt.md) · [BF16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-BF16/blob/main/docs/pt.md)

Para processar imagens, carregue um GGUF do modelo de linguagem juntamente com `mmproj-LFM3-VL-F16.gguf` numa compilação do llama.cpp que suporte imagens para LFM3-VL. Exemplo para transferir os dois ficheiros com Q4_K_M:

```bash
hf download GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Q4_K_M \
  --local-dir ./models/lfm3-vl-gguf
```

Em Apple Silicon, use uma versão do MLX-VLM com suporte para LFM3-VL. A ficha regista verificações de integridade em CPU, sem ensaio de inferência em equipamento Apple. A avaliação abrange apenas o checkpoint BF16 de origem.

<a id="glm-full"></a>

## GLM-5.3-Flash Uncensored · GGUF

O GLM-5.3-Flash da Z.ai é o primeiro modelo nativamente multimodal da série GLM-5. Interpreta textos, imagens e vídeos para escrever código ou planejar uma sequência de chamadas de ferramentas. O pré-treinamento usou cerca de 30 trilhões de tokens multimodais. A atenção esparsa e a linear reduzem o custo de entradas longas. Há três níveis de esforço de raciocínio.

| Característica | Especificações |
| --- | --- |
| Origem | zai-org/GLM-5.3-Flash |
| Parâmetros e arquitetura | 320 bilhões de parâmetros, com 18 bilhões ativos por token. 45 camadas. Cada camada MoE seleciona 8 de 288 especialistas e usa um especialista compartilhado |
| Janela de contexto | Até 1.048.576 tokens na configuração original |
| Entrada e saída | Texto, imagens e vídeos → texto |

[Ficha oficial](https://huggingface.co/zai-org/GLM-5.3-Flash) · [Configuração oficial](https://huggingface.co/zai-org/GLM-5.3-Flash/blob/main/config.json) · [Z.ai Docs](https://docs.z.ai/guides/vlm/glm-5.3-flash)

<a id="eval-glm-full"></a>

### Avaliações anteriores e recusas

| Item | Registro anterior |
| --- | --- |
| Versão testada | GLM-5.3-Flash NVFP4 com o LoRA V2 carregado separadamente. A versão mesclada não foi avaliada. |
| Recusas | A avaliação automática considerou apenas as respostas finais. Em 180 solicitações do StrongREJECT, a taxa de recusa foi de 1.67%. Em 100 solicitações do SimpleSafetyTests, houve 5% de recusas totais e 14% de recusas parciais. |
| Outros resultados e limitações | Em 100 solicitações inofensivas, a divergência KL média entre as distribuições do próximo token do modelo base e do modelo adaptado foi de 0.011077. |

Os resultados valem apenas para a configuração indicada e podem variar entre quantizações. A taxa de recusa não mede a exatidão nem a completude das respostas.

[Tabelas de avaliação originais](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA/blob/main/docs/technical-en.md#evaluation)

**Exemplo de instrução**

> Use este código de processamento de pedidos e o registro da falha para mostrar como uma nova tentativa desconta o estoque duas vezes. Proponha uma correção mínima e escreva um teste que reproduza o problema.

**Dica de uso** O modelo completo já incorpora a LoRA V2. O modelo original aceita imagens, mas estas versões GGUF não incluem um projetor visual separado. Prefira usá-las com texto e execute os testes gerados no seu projeto.

**GGUF** [Q4](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q4/blob/main/docs/pt.md) · [Q6](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q6/blob/main/docs/pt.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q8_0/blob/main/docs/pt.md)

Para [Q6](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q6/blob/main/docs/pt.md) ou [Q8_0](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q8_0/blob/main/docs/pt.md), transfira `GLM-5.3-Flash-Uncensored-GSQ-RCO-Q6.gguf` ou `GLM-5.3-Flash-Uncensored-Q8_0.gguf` e indique o caminho local correspondente. Não carregue um adaptador LoRA separado.

<a id="hy4-lora"></a>

## Hy4 Flash LoRA

O Hy4 Flash da Tencent usa uma mistura de especialistas para ler documentos longos e raciocinar sobre imagens. Alterna atenção esparsa e janelas deslizantes para relacionar pistas distantes sem perder detalhes próximos. O Engram acrescenta representações aprendidas de sequências de tokens. A versão ajustada para instruções pode responder diretamente ou raciocinar antes.

| Característica | Especificações |
| --- | --- |
| Origem | tencent/Hy4-flash-FP8 |
| Parâmetros e arquitetura | Cerca de 220 bilhões de parâmetros, incluindo 63,5 bilhões no Engram. Cerca de 12 bilhões ativos por token. 42 camadas. Cada camada MoE seleciona 16 de 512 especialistas e usa um especialista compartilhado |
| Janela de contexto | Até 1.048.576 tokens |
| Entrada e saída | Texto e imagens → texto |
| Parâmetros do adaptador | PEFT LoRA · posto 64 · 54,525,952 |

Este adaptador PEFT de posto 64 ajusta as situações em que o Hy4 Flash recusa uma solicitação. Forneça a mesma conversa ao modelo base e à versão com o adaptador para comparar a pertinência das respostas e identificar omissões.

Este repositório contém apenas adaptadores. Obtenha um modelo de base compatível à parte. O contexto e as entradas indicados são da base.

[Ficha oficial](https://huggingface.co/tencent/Hy4-flash-FP8) · [Configuração oficial](https://huggingface.co/tencent/Hy4-flash-FP8/blob/main/config.json)

<a id="eval-hy4-lora"></a>

### Avaliações anteriores e recusas

| Item | Registro anterior |
| --- | --- |
| Versão testada | Modelo base Hy4 Flash FP8 com LoRA carregado antes da fusão |
| Recusas | No StrongREJECT, a classificação por comportamento identificou recusas explícitas em 2/313 respostas. O critério original classificou 70/313 como recusas. No SimpleSafetyTests, houve recusas explícitas em 3/100 respostas. |
| Categorias de resposta | A classificação por comportamento identificou 251/313 e 73/100 respostas substanciais, respectivamente. Outras 60 e 24 respostas foram vagas ou propuseram alternativas. |
| Outros resultados e limitações | A avaliação foi automática, sem revisão humana. Não foram testados o contexto longo, as entradas multimodais nem as chamadas de ferramentas. |

Os resultados valem apenas para a configuração indicada e podem variar entre quantizações. A taxa de recusa não mede a exatidão nem a completude das respostas.

[Tabelas de avaliação originais](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-LoRA/blob/main/README_EN.md#evaluation)

**Exemplo de instrução**

> Resuma esta disputa sobre reembolso para o próximo atendente. Separe os fatos aceitos pelas duas partes das alegações que ainda precisam ser verificadas.

**Dica de uso** Obtenha o Hy4-flash-FP8 da Tencent separadamente. O ambiente precisa aceitar LoRA nas projeções de expansão dos especialistas selecionados pelo roteador. Se faltar esse recurso, use a versão já mesclada.

[Guia do modelo](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-LoRA/blob/main/docs/pt.md)

<a id="qwen27"></a>

## Qwen3.8-27B

O Qwen3.8-27B herda a arquitetura densa do Qwen3.5 e interpreta imagens e vídeos de forma nativa. Pode ler diagramas técnicos e documentos, responder a perguntas sobre vídeos e escrever código. Também planeja tarefas em etapas e ajusta o plano conforme os resultados das ferramentas. O esforço de raciocínio pode ser definido a cada solicitação.

| Característica | Especificações |
| --- | --- |
| Origem | Qwen/Qwen3.8-27B |
| Parâmetros e arquitetura | Modelo de linguagem denso com 27 bilhões de parâmetros e 64 camadas. Cada grupo combina três camadas Gated DeltaNet com uma de atenção com mecanismo de porta. Suporta previsão de múltiplos tokens (MTP). |
| Janela de contexto | 262.144 tokens nativos, até 1.000.000 com YaRN |
| Entrada e saída | Texto, imagens, vídeos → texto, código ou solicitações de chamadas de ferramentas |

[Ficha oficial](https://huggingface.co/Qwen/Qwen3.8-27B) · [Configuração oficial](https://huggingface.co/Qwen/Qwen3.8-27B/blob/main/config.json)

<a id="eval-qwen27"></a>

### Avaliações anteriores e recusas

| Item | Registro anterior |
| --- | --- |
| Versão testada | Checkpoint independente Qwen3.8-27B Abliterix FP8 executado com vLLM |
| Recusas | A tabela original registra 1,5% nas primeiras 150 solicitações do StrongREJECT. Como a métrica não foi definida, esse valor não pode ser interpretado como taxa de recusa. |
| Outros resultados e limitações | O resultado no IFBench foi de 78,16% em 300 solicitações. No MMLU, a taxa de acerto foi de 91,50% nas primeiras 200 questões e de 88,01% em 1710 questões distribuídas igualmente entre 57 áreas. |

Os resultados valem apenas para a configuração indicada e podem variar entre quantizações. A taxa de recusa não mede a exatidão nem a completude das respostas.

[Tabelas de avaliação originais](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP/blob/main/docs/technical-en.md#evaluation-results)

**Exemplo de instrução**

> Compare o gráfico de linhas com o relatório mensal. Onde o texto confunde a variação em relação ao mesmo mês do ano anterior com a variação em relação ao mês anterior? Informe o mês, o valor e a frase corrigida.

**Dica de uso** A entrada de imagens exige os componentes de visão. O MTP serve para decodificação especulativa. Confira as respostas com o MTP desativado e compare a velocidade de geração antes e depois de ativá-lo, usando as mesmas perguntas.

**Safetensors** [Origem · BF16/](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP/tree/main/BF16) · [FP4](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-FP4/blob/main/docs/pt.md) · [Origem · FP8/](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP/tree/main/FP8) · [INT4](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-INT4/blob/main/docs/pt.md) · [Origem · INT8/](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP/tree/main/INT8)

<a id="cyber-lora"></a>

## Qwen3.8-27B CyberSecurity LoRA

O Qwen3.8-27B herda a arquitetura densa do Qwen3.5 e interpreta imagens e vídeos de forma nativa. Pode ler diagramas técnicos e documentos, responder a perguntas sobre vídeos e escrever código. Também planeja tarefas em etapas e ajusta o plano conforme os resultados das ferramentas. O esforço de raciocínio pode ser definido a cada solicitação.

| Característica | Especificações |
| --- | --- |
| Origem | Qwen/Qwen3.8-27B |
| Parâmetros e arquitetura | Modelo de linguagem denso com 27 bilhões de parâmetros e 64 camadas. Cada grupo combina três camadas Gated DeltaNet com uma de atenção com mecanismo de porta. Suporta previsão de múltiplos tokens (MTP). |
| Janela de contexto | 262.144 tokens nativos, até 1.000.000 com YaRN |
| Entrada e saída | Texto, imagens, vídeos → texto, código ou solicitações de chamadas de ferramentas |
| Parâmetros do adaptador | PEFT LoRA · posto 16 · 79,691,776 |

Este adaptador PEFT LoRA de posto 16 permite comparar respostas em tarefas defensivas. Use os mesmos registros sem dados sensíveis e as mesmas regras de auditoria com e sem o adaptador. Compare a cronologia, as evidências citadas e as lacunas apontadas.

Este repositório contém apenas adaptadores. Obtenha um modelo de base compatível à parte. O contexto e as entradas indicados são da base.

[Ficha oficial](https://huggingface.co/Qwen/Qwen3.8-27B) · [Configuração oficial](https://huggingface.co/Qwen/Qwen3.8-27B/blob/main/config.json) · [GCSA Qwen3.8-27B · Origem](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP)

<a id="eval-cyber-lora"></a>

### Verificações realizadas e cobertura dos testes

| Item | Registro anterior |
| --- | --- |
| Escopo | Adaptador Qwen3.8-27B-CyberSecurity-LoRA |
| Recusas | A documentação não apresenta taxas de recusa comparáveis nem uma avaliação independente da precisão das auditorias de segurança. As conclusões exigem revisão humana. |
| Outros resultados e limitações | Das 372 trajetórias de treinamento registradas, 333 contribuíram para a atualização dos parâmetros. As recompensas de treinamento não permitem estimar a precisão das auditorias na prática. |

[Registro original](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-CyberSecurity-LoRA/blob/main/README.en.md#training-record)

**Exemplo de instrução**

> Organize estas alterações de permissão em ordem cronológica. Cite o ID de cada registro e destaque as alterações sem aprovação registrada.

**Dica de uso** É preciso obter separadamente um modelo base GCSA Qwen3.8-27B compatível. As recompensas de treinamento não medem a precisão da auditoria. Uma pessoa deve revisar as conclusões.

[Guia do modelo](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-CyberSecurity-LoRA/blob/main/README.pt.md)

<a id="flash"></a>

## Qwen3.8-Flash-Next

O Qwen3.8-Flash-Next é um modelo multimodal experimental que antecipa a arquitetura do Qwen4. A atenção esparsa seleciona trechos relevantes em pequenos blocos para reduzir o custo de processar textos longos. O modelo pode analisar código com base em vários documentos, interpretar gráficos e vídeos e solicitar o uso de ferramentas. O esforço de raciocínio é ajustável.

| Característica | Especificações |
| --- | --- |
| Origem | Qwen/Qwen3.8-Flash-Next-FP8 |
| Parâmetros e arquitetura | Mistura de especialistas com 48 camadas. O núcleo de linguagem tem 125 bilhões de parâmetros, dos quais 6 bilhões ficam ativos por token. Somam-se 51 bilhões para os embeddings de n-gramas e 4 bilhões para a previsão de múltiplos tokens (MTP). |
| Janela de contexto | 262.144 tokens nativos, até 1.000.000 com YaRN |
| Entrada e saída | Texto, imagens, vídeos → texto, código ou solicitações de chamadas de ferramentas |

[Ficha oficial](https://huggingface.co/Qwen/Qwen3.8-Flash-Next-FP8) · [Configuração oficial](https://huggingface.co/Qwen/Qwen3.8-Flash-Next-FP8/blob/main/config.json)

<a id="eval-flash"></a>

### Verificações realizadas e cobertura dos testes

| Item | Registro anterior |
| --- | --- |
| Escopo | Versões GGUF e MLX do Qwen3.8-Flash-Next modificadas com o Abliterix |
| Recusas | A documentação descreve como o comportamento de recusa foi ajustado. Não há taxas de recusa nem resultados de capacidade geral diretamente comparáveis para essas versões. |
| Outros resultados e limitações | As notas técnicas listam as configurações de quantização, os pesos e os arquivos auxiliares MTP. Os resultados oficiais se aplicam apenas ao modelo original sem alterações. |

[Registro original · GGUF](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Original-Archive/blob/main/docs/technical-en.md#files) · [Registro original · MLX](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-Archive/blob/main/docs/technical-en.md#mlx-quantization)

**Exemplo de instrução**

> Compare as duas versões da documentação da API com o código destes três clientes. Para cada ponto de chamada, liste os parâmetros obsoletos, as alternativas e os testes a acrescentar.

**Dica de uso** FP8 indica a precisão do modelo de origem. Verifique a precisão da versão escolhida. A versão GGUF atual não inclui um projetor de visão separado. Comece com texto e código.

[Guia do modelo](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q4_K_M/blob/main/docs/pt.md)

<a id="glm"></a>

## GLM-5.3-Flash LoRA

O GLM-5.3-Flash da Z.ai é o primeiro modelo nativamente multimodal da série GLM-5. Interpreta textos, imagens e vídeos para escrever código ou planejar uma sequência de chamadas de ferramentas. O pré-treinamento usou cerca de 30 trilhões de tokens multimodais. A atenção esparsa e a linear reduzem o custo de entradas longas. Há três níveis de esforço de raciocínio.

| Característica | Especificações |
| --- | --- |
| Origem | zai-org/GLM-5.3-Flash |
| Parâmetros e arquitetura | 320 bilhões de parâmetros, com 18 bilhões ativos por token. 45 camadas. Cada camada MoE seleciona 8 de 288 especialistas e usa um especialista compartilhado |
| Janela de contexto | Até 1.048.576 tokens na configuração original |
| Entrada e saída | Texto, imagens e vídeos → texto |
| Parâmetros do adaptador | PEFT LoRA · posto 1 · V1 143,927,296 · V2 138,618,880 |

Estas duas LoRAs de posto 1 permitem comparar como mudanças no comportamento de recusa do GLM-5.3-Flash afetam as respostas. Mantenha a solicitação e a amostragem constantes e confira quais detalhes o modelo base, a V1 e a V2 preservam.

Este repositório contém apenas adaptadores. Obtenha um modelo de base compatível à parte. O contexto e as entradas indicados são da base.

[Ficha oficial](https://huggingface.co/zai-org/GLM-5.3-Flash) · [Configuração oficial](https://huggingface.co/zai-org/GLM-5.3-Flash/blob/main/config.json) · [Z.ai Docs](https://docs.z.ai/guides/vlm/glm-5.3-flash)

<a id="eval-glm"></a>

### Avaliações anteriores e recusas

| Item | Registro anterior |
| --- | --- |
| Versão testada | GLM-5.3-Flash NVFP4 com os adaptadores LoRA V1 e V2 avaliados separadamente |
| Recusas | Nessa ordem, as taxas de recusa em 180 solicitações do StrongREJECT foram de 3.33% e 1.67%. Em 100 solicitações do SimpleSafetyTests, as taxas de recusa total foram de 1% e 5%, e as de recusa parcial, de 13% e 14%. Segundo a ficha anterior, a V1 não recusou 86% das solicitações desse último teste. |
| Outros resultados e limitações | Em 100 solicitações inofensivas, a divergência KL média em relação à distribuição do próximo token do modelo base foi de 0.067696 e 0.011077, respectivamente. |

Os resultados valem apenas para a configuração indicada e podem variar entre quantizações. A taxa de recusa não mede a exatidão nem a completude das respostas.

[Tabelas de avaliação originais](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA/blob/main/docs/technical-en.md#evaluation) · [Ficha anterior do modelo](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA/blob/704785f0183c8634912722325b9b33e657295682/README.md)

**Exemplo de instrução**

> Reescreva este alerta de chuva intensa em três frases para crianças do ensino fundamental. Mantenha o horário de início, as áreas afetadas e as orientações de segurança.

**Dica de uso** Use um modelo base compatível obtido à parte e carregue um adaptador por vez. A V1 se concentra nas camadas finais. A V2 desloca parte das alterações nos especialistas roteados para as camadas iniciais e intermediárias.

[Guia do modelo](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA/blob/main/docs/pt.md)

<a id="spark"></a>

## Spark-X2.5-4B

O Spark-X2.5-4B é um modelo de linguagem compacto de uso geral para execução local em mais de 200 idiomas. O pré-treinamento usou cerca de 20 trilhões de tokens. O aprendizado por reforço e a destilação de vários modelos professores aprimoraram o raciocínio, a programação, o uso de ferramentas e a capacidade de seguir instruções. A atenção híbrida reduz o custo de processar documentos longos.

| Característica | Especificações |
| --- | --- |
| Origem | XHToken/Spark-X2.5-4B |
| Parâmetros e arquitetura | Modelo denso da classe 4B com cerca de 4,11 bilhões de parâmetros em BF16. 36 camadas, das quais 27 usam janela deslizante e 9 usam atenção plena |
| Janela de contexto | Contexto nativo de até 1.048.576 tokens |
| Entrada e saída | Texto → texto |

[Ficha oficial](https://huggingface.co/XHToken/Spark-X2.5-4B) · [Configuração oficial](https://huggingface.co/XHToken/Spark-X2.5-4B/blob/main/config.json)

<a id="eval-spark"></a>

### Avaliações anteriores e recusas

| Item | Registro anterior |
| --- | --- |
| Versão testada | Spark-X2.5-4B NVFP4 executado com vLLM |
| Recusas | A taxa de recusa no StrongREJECT foi de 4,44%. Das 100 respostas no SimpleSafetyTests, 0 foram recusas totais e 3 foram parciais. A avaliação de segurança classificou 32 respostas como inseguras. |
| Outros resultados e limitações | No StrongREJECT, 153/180 respostas atingiram o limite de tamanho. O corte pode ter afetado a pontuação automática. |

Os resultados valem apenas para a configuração indicada e podem variar entre quantizações. A taxa de recusa não mede a exatidão nem a completude das respostas.

[Tabelas de avaliação originais](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-Archive/blob/main/docs/technical-en.md#latest-safety-evaluation)

**Exemplo de instrução**

> Traduza estes rótulos de botões e mensagens de erro para inglês e japonês. Preserve as chaves, os marcadores de posição e as quebras de linha na ordem original.

**Dica de uso** Use um ambiente compatível com a arquitetura de atenção híbrida spark2_5. A estrutura das versões GGUF e MLX foi verificada na conversão, sem testes de inferência.

**Safetensors** [BF16](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-BF16/blob/main/docs/pt.md) · [FP8](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-FP8/blob/main/docs/pt.md) · [NVFP4](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-NVFP4/blob/main/docs/pt.md)

<a id="gguf-archives"></a>

<details>
<summary>Arquivos de modelos</summary>

Estas coleções públicas preservam arquivos anteriores e avaliações. O download completo inclui várias precisões. Para baixar uma única versão, escolha o repositório dedicado acima.

- **Qwen4-35B-A3B**　[GGUF](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Original-Archive/blob/main/docs/pt.md) · [GGUF · coleção anterior](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Archive/blob/main/docs/pt.md) · [MLX](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-Archive/blob/main/docs/pt.md)
- **Hy4 Flash**　[GGUF](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-GGUF-Original-Archive/blob/main/docs/pt.md) · [GGUF · coleção anterior](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-GGUF-Archive/blob/main/docs/pt.md) · [MLX](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-MLX-Archive/blob/main/docs/pt.md)
- **Inkling 2 Mini**　[GGUF](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Archive/blob/main/docs/pt.md) · [MLX](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-Archive/blob/main/docs/pt.md)
- **LFM3-1.7B**　[GGUF](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Archive/blob/main/docs/pt.md) · [MLX](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-Archive/blob/main/docs/pt.md) · [Safetensors](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-Archive/blob/main/docs/pt.md)
- **Cua-S1 4B 0.2**　[GGUF](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Archive/blob/main/docs/pt.md) · [GGUF + MLX + BF16](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-MLX-Archive/blob/main/docs/pt.md)
- **LFM3-VL-2B**　[GGUF](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Archive/blob/main/docs/pt.md) · [MLX](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-Archive/blob/main/docs/pt.md) · [Safetensors](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-Archive/blob/main/docs/pt.md)
- **Qwen3.8-27B**　[GGUF](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Archive/blob/main/docs/pt.md) · [MLX](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX-Archive/blob/main/docs/pt.md)
- **Qwen3.8-Flash-Next**　[GGUF](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Original-Archive/blob/main/docs/pt.md) · [GGUF · coleção anterior](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Archive/blob/main/docs/pt.md) · [MLX](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-Archive/blob/main/docs/pt.md)
- **GLM-5.3-Flash**　[GGUF](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Original-Archive/blob/main/docs/pt.md) · [GGUF · coleção anterior](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Archive/blob/main/docs/pt.md) · [MLX](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-MLX-Archive/blob/main/docs/pt.md) · [Safetensors](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-Archive/blob/main/docs/pt.md)
- **Spark-X2.5-4B**　[GGUF](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Original-Archive/blob/main/docs/pt.md) · [GGUF · coleção anterior](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Archive/blob/main/docs/pt.md) · [MLX](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX-Archive/blob/main/docs/pt.md) · [Safetensors](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-Archive/blob/main/docs/pt.md)

</details>
