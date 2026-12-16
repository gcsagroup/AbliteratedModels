# GCSA Abliterated Models

[Página inicial da documentação](README.md) · [English](README.en.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Français](README.fr.md) · [Português](README.pt.md)

<!-- gcsa-index -->
**[Baixar por versão · 101](DOWNLOADS.pt.md)**

No oMLX, pesquise o identificador completo do repositório e confirme o formato e a precisão no fim do nome. O Cua-S1 tem três repositórios MLX e quatro GGUF. Use as coleções originais como referência. A transferência integral inclui várias versões.

## Escolher um modelo

As instruções abaixo são exemplos. O uso de imagens, vídeos e ferramentas depende dos arquivos da versão escolhida e do ambiente de execução.

| Modelo | Exemplos de tarefas | Precisão e formato |
| --- | --- | --- |
| [Qwen4-35B-A3B](#qwen4) | Analisar falhas na interface com capturas e código e criar testes | [Safetensors](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored/blob/main/docs/pt.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Q4_K_M/blob/main/docs/pt.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Q6_K/blob/main/docs/pt.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-GGUF-Q8_0/blob/main/docs/pt.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-4bit/blob/main/docs/pt.md) · [6bit](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-6bit/blob/main/docs/pt.md) · [8bit](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-8bit/blob/main/docs/pt.md) |
| [Hy4 Flash](#hy4) | Rastrear alterações e localizar trechos em documentos extensos | [Safetensors](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored/blob/main/docs/pt.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-GGUF-Q4_K_M/blob/main/docs/pt.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-GGUF-Q8_0/blob/main/docs/pt.md)<br>[MLX](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-MLX/blob/main/docs/pt.md) |
| [Hy4 Flash LoRA](#hy4-lora) | Comparar respostas do Hy4 com e sem o adaptador | [PEFT LoRA](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-LoRA/blob/main/docs/pt.md) |
| [Inkling 2 Mini](#inkling) | Converter esboços em código de fluxograma | [Safetensors](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored/blob/main/docs/pt.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Q4_K_M/blob/main/docs/pt.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Q6_K/blob/main/docs/pt.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Q8_0/blob/main/docs/pt.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-4bit/blob/main/docs/pt.md) · [6bit](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-6bit/blob/main/docs/pt.md) · [fp8-mxfp8](https://huggingface.co/GCSA-AiLab/Inkling-2-Mini-Uncensored-MLX-fp8-mxfp8/blob/main/docs/pt.md) |
| [LFM3-1.7B](#lfm3-text) | Extrair campos de texto e gerar JSON ou argumentos de ferramentas localmente | [BF16 / FP8 / Int8 / Int4 / NVFP4](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored/blob/main/docs/pt.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Q4_K_M/blob/main/docs/pt.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Q6_K/blob/main/docs/pt.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Q8_0/blob/main/docs/pt.md) · [F16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-F16/blob/main/docs/pt.md) · [BF16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-BF16/blob/main/docs/pt.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-4bit/blob/main/docs/pt.md) · [6bit](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-6bit/blob/main/docs/pt.md) · [8bit](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-8bit/blob/main/docs/pt.md) · [BF16](https://huggingface.co/GCSA-AiLab/LFM3-1.7B-Uncensored-MLX-BF16/blob/main/docs/pt.md) |
| [Cua-S1 4B 0.2](#cua-s1) | Escolher a próxima ação entre as opções de uma captura de tela | **MLX** [4bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-4bit/blob/main/docs/pt.md) · [6bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-6bit/blob/main/docs/pt.md) · [8bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-8bit/blob/main/docs/pt.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q4_K_M/blob/main/docs/pt.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q6_K/blob/main/docs/pt.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q8_0/blob/main/docs/pt.md) · [BF16](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-BF16/blob/main/docs/pt.md)<br>[Transformers BF16](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-MLX/tree/main/HF/merged-bf16) |
| [LFM3-VL-2B](#lfm3-vl) | Ler recibos, gráficos e capturas de tela no dispositivo | [BF16 / FP8 / Int8 / Int4 / NVFP4](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored/blob/main/docs/pt.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Q4_K_M/blob/main/docs/pt.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Q6_K/blob/main/docs/pt.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Q8_0/blob/main/docs/pt.md) · [F16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-F16/blob/main/docs/pt.md) · [BF16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-BF16/blob/main/docs/pt.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-4bit/blob/main/docs/pt.md) · [6bit](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-6bit/blob/main/docs/pt.md) · [8bit](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-8bit/blob/main/docs/pt.md) · [BF16](https://huggingface.co/GCSA-AiLab/LFM3-VL-2B-Uncensored-MLX-BF16/blob/main/docs/pt.md) |
| [Qwen3.8-27B](#qwen27) | Conferir relatórios e gráficos, com decodificação MTP opcional | [Safetensors](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP/blob/main/docs/pt.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q4_K_M/blob/main/docs/pt.md) · [Q4_K_S](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q4_K_S/blob/main/docs/pt.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q6_K/blob/main/docs/pt.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-GGUF-Q8_0/blob/main/docs/pt.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX-4bit/blob/main/docs/pt.md) · [6bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX-6bit/blob/main/docs/pt.md) · [8bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP-MLX-8bit/blob/main/docs/pt.md) |
| [Qwen3.8-27B CyberSecurity LoRA](#cyber-lora) | Comparar resumos de registros de auditoria anonimizados em uma base compatível | [PEFT LoRA](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-CyberSecurity-LoRA/blob/main/README.pt.md) |
| [Qwen3.8-Flash-Next](#flash) | Rastrear mudanças de API na documentação e no código para planejar migrações | **GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q4_K_M/blob/main/docs/pt.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q6_K/blob/main/docs/pt.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q8_0/blob/main/docs/pt.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-4bit/blob/main/docs/pt.md) · [6bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-6bit/blob/main/docs/pt.md) · [8bit](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-MLX-8bit/blob/main/docs/pt.md) |
| [GLM-5.3-Flash Uncensored](#glm-full) | Investigar falhas com código e logs e criar testes de regressão | [FP8 / NVFP4](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored/blob/main/docs/pt.md)<br>**GGUF** [Q4](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q4/blob/main/docs/pt.md) · [Q6](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q6/blob/main/docs/pt.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q8_0/blob/main/docs/pt.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-MLX-4bit/blob/main/docs/pt.md) · [8bit](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-MLX-8bit/blob/main/docs/pt.md) |
| [GLM-5.3-Flash LoRA](#glm) | Comparar as respostas de V1 e V2 na mesma base GLM | [PEFT](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA/blob/main/docs/pt.md)<br>[GGUF](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-GGUF/blob/main/docs/pt.md)<br>[MLX](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA-MLX/blob/main/docs/pt.md) |
| [Spark-X2.5-4B](#spark) | Conversar em vários idiomas, traduzir interfaces e explicar trechos de código | [Safetensors](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed/blob/main/docs/pt.md)<br>**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Q4_K_M/blob/main/docs/pt.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Q6_K/blob/main/docs/pt.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-GGUF-Q8_0/blob/main/docs/pt.md)<br>**MLX** [4bit](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX-4bit/blob/main/docs/pt.md) · [6bit](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX-6bit/blob/main/docs/pt.md) · [8bit](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed-MLX-8bit/blob/main/docs/pt.md) |

<a id="pilot-downloads"></a>

## Exemplos para oMLX

[Qwen4 MLX 4-bit](https://huggingface.co/GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-4bit/blob/main/docs/pt.md) · [Cua-S1 MLX 4-bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-4bit/blob/main/docs/pt.md) · [Cua-S1 GGUF Q4_K_M](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q4_K_M/blob/main/docs/pt.md)

Os resultados de GGUF também incluem as coleções antigas. No oMLX, procure `gcsa cua q4` para encontrar Q4_K_M, `gcsa cua gguf-q` para comparar Q4, Q6 e Q8 ou `gcsa cua gguf bf16` para BF16.

Cada repositório GGUF dedicado contém o modelo numa só precisão. Guarde os fragmentos e o projetor visual incluído na mesma pasta. Se precisar do ficheiro MTP separado, obtenha a versão correspondente no repositório de origem.

Escolha um ambiente de execução que suporte explicitamente a arquitetura e o formato escolhido. Consulte a licença na ficha e avalie a qualidade das respostas e as proteções para a sua utilização. As alterações aos pesos podem afetar as recusas. Os ficheiros são alojados no Hugging Face.

## Transferir uma variante por diretório

Consulte a seleção com `--dry-run`. Repita `--include` para cada padrão ou indique os nomes exatos dos ficheiros. Para uma variante na raiz, exclua apenas os outros diretórios de quantificação. Conserve o código, o tokenizador, o processador, os fragmentos referenciados no índice e os subdiretórios necessários. Qwen4 requer `tokenizer-compat/` e `tiktoken.model`. Na versão LFM3 BF16 ou MLX de 4 bits na raiz, exclua apenas os subdiretórios das restantes variantes. Quando a lista corresponder aos ficheiros pretendidos, retire `--dry-run` para iniciar a transferência.

O Flash-Next GGUF tem um ficheiro principal por precisão, suficiente para gerar texto. Para usar MTP, acrescente o `mtp-*.gguf` da mesma quantificação no repositório de origem. No MLX, o `MTP/` opcional está na raiz do repositório de origem e contém o índice e 14 fragmentos. Para Qwen3.8-27B GGUF, escolha o projetor da quantificação correspondente. O MTP BF16 separado destina-se à descodificação especulativa. Em INT4, INT8, FP8 e FP4 nativos, mantenha os pesos MTP referenciados no índice. O modelo Inkling de origem inclui também `mtp.safetensors`.

<a id="hy4"></a>

## Hy4 Flash

O Hy4 Flash responde a perguntas sobre documentos longos e imagens. Pode comparar edições de um manual de produto com o histórico de revisões e os anexos para identificar mudanças e inconsistências em cada cláusula.

**Exemplo de instrução**

> Compare os prazos de garantia entre as edições. Cite as cláusulas antigas e novas com os números de versão e de página e destaque os trechos dos anexos que ainda mencionam o prazo antigo.

**Dica de uso** A Tencent informa uma janela de contexto de 1 milhão de tokens para o modelo base. O tamanho utilizável depende do ambiente de execução e da memória. A leitura de imagens exige suporte a visão e, no formato GGUF, o arquivo mmproj correspondente.

[Modelo de origem](https://huggingface.co/tencent/Hy4-flash-FP8)

A raiz do repositório Hy4 contém os pesos mistos FP8/BF16. Para NVFP4, transfira `NVFP4/` por inteiro com todos os fragmentos referenciados no índice. Para MLX, escolha `4bit/` ou `8bit/` por inteiro, incluindo os quatro ficheiros `engram-*.bin` (61,47 GiB no total), `hy4_mlx/`, `dfly.safetensors`, `dfly_head.safetensors` e `vision.safetensors`. Use um motor compatível com Hy4.

Para Hy4 GGUF, transfira os nove fragmentos de uma precisão. Para imagens, inclua `hy4_trial22_mmproj.gguf` e coloque o projetor junto dos fragmentos locais para permitir a deteção automática. A inferência de imagens ficou fora do piloto. Para o adaptador PEFT separado, indique explicitamente uma base `tencent/Hy4-flash-FP8` compatível.

```bash
hf download GCSA-AiLab/Hy4-Flash-Uncensored-GGUF-Q4_K_M \
  --local-dir ./models/hy4-gguf --dry-run
```

<a id="qwen4"></a>

## Qwen4-35B-A3B Uncensored

Este modelo de uso geral com mistura de especialistas pode analisar textos longos, raciocinar em etapas e gerar explicações, código e testes. Em ambientes com suporte a visão, também interpreta imagens e vídeos, por exemplo para identificar problemas de layout em capturas de tela.

**Exemplo de instrução**

> Compare esta captura de tela do celular com o CSS. Por que o botão de pagamento fica encoberto? Proponha a menor alteração possível e um teste para telas estreitas.

**Dica de uso** A3B indica que o modelo de linguagem ativa cerca de 3 bilhões de parâmetros por token. Reserve memória também para os pesos dos demais especialistas, os embeddings de n-gramas e o cache de contexto.

[Modelo de origem](https://huggingface.co/Qwen/Qwen4-35B-A3B-FP8)

Num Mac com Apple Silicon, escolha o repositório dedicado **MLX de 4 bits** no oMLX (cerca de **30,41 GiB**). Guarde os 69 fragmentos, o índice e o tokenizador nativo. Confirme primeiro o suporte para Qwen4.

```bash
hf download GCSA-AiLab/Qwen4-35B-A3B-Uncensored-MLX-4bit \
  --local-dir ./models/qwen4-mlx-4bit
```

O gestor de transferências do oMLX 0.8.6rc2 obteve os ficheiros MLX de 4 bits a partir de uma lista exata do repositório original. Verificámos os hashes e o índice, e o oMLX reconheceu o modelo. O único teste de texto devolveu `5` para `2+3`. Não realizámos testes de imagem nem de desempenho. Por predefinição, o oMLX bloqueia código personalizado. No teste do Qwen4, ativámos `trust_remote_code` apenas num processo isolado. Reveja o código antes de ativar esta opção e utilize-a apenas com modelos de confiança.

Para outros ambientes, utilize os comandos seguintes para pré-visualizar a transferência. Retire `--dry-run` apenas do comando escolhido.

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

O Inkling 2 Mini usa uma mistura esparsa de especialistas e combina imagens e texto para gerar explicações ou código. Pode ajudar a transformar um esboço à mão em um fluxograma editável.

**Exemplo de instrução**

> Converta o processo de devolução desenhado no quadro em código Mermaid. Liste os pontos de decisão com apenas uma seta de saída. Não acrescente as ramificações ausentes.

**Dica de uso** Confira no original a direção das setas pouco nítidas. Para que o modelo gere uma prévia, o aplicativo deve fornecer uma ferramenta de renderização e o ambiente de execução deve aceitar chamadas de ferramentas do Inkling.

[Modelo de origem](https://huggingface.co/thinkingmachines/Inkling-2-Mini)

O Inkling gera texto a partir de texto e imagens. Para usar imagens no llama.cpp, escolha uma versão compatível com `inkling2_loop` e `inkling2v`. O exemplo transfere o modelo Q4_K_M e o seu projetor visual BF16. Os diretórios MLX `4bit/`, `6bit/` e `fp8-mxfp8/` contêm modelos completos que preservam a precisão mista dos pesos originais dos especialistas.

```bash
hf download GCSA-AiLab/Inkling-2-Mini-Uncensored-GGUF-Q4_K_M \
  --local-dir ./models/inkling-gguf
```

<a id="lfm3-text"></a>

## LFM3-1.7B

O LFM3-1.7B é um modelo de texto compacto para assistentes locais. Pode extrair campos de mensagens, gerar dados estruturados e preencher argumentos com base na definição de uma ferramenta.

**Exemplo de instrução**

> Ana vai revisar o cartaz até sexta-feira. Bruno cuidará da impressão. Retorne um JSON com responsável, tarefa e prazo de cada item. Use null para os valores ausentes.

**Dica de uso** Inclua material de referência para tarefas que exijam conhecimento especializado. Raciocínio complexo em várias etapas e programação autônoma estão fora do uso recomendado para este modelo pequeno.

[Modelo de origem](https://huggingface.co/LiquidAI/LFM3-1.7B)

Este modelo gera texto. Carregue um único ficheiro GGUF numa versão do llama.cpp compatível com LFM3. O exemplo seleciona Q4_K_M. O repositório Safetensors também contém BF16 e vários formatos comprimidos. Os pesos MLX de 4 bits estão na raiz do repositório MLX.

```bash
hf download GCSA-AiLab/LFM3-1.7B-Uncensored-GGUF-Q4_K_M \
  --local-dir ./models/lfm3-text-gguf
```

<a id="cua-s1"></a>

## Cua-S1 4B 0.2

Com base em uma captura de tela e no objetivo da tarefa, o Cua-S1 escolhe o próximo controle ou ação entre as opções fornecidas. Ele pode orientar um assistente de desktop na navegação pela interface.

**Exemplo de instrução**

> Quero mudar a visualização do calendário de mensal para semanal. Observe a captura e retorne apenas o número do botão em que devo clicar.

**Dica de uso** O aplicativo numera os controles, executa o clique e envia uma nova captura. Atualize a lista de opções sempre que a interface mudar.

[Modelo de origem](https://huggingface.co/cua-ai/cua-s1-4b-0.2)

O GCSA-AiLab integrou o LoRA multimodal do Cua-S1 no Qwen3.5-4B antes da conversão. [Transformers BF16](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-MLX/tree/main/HF/merged-bf16)

**MLX** [4bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-4bit/blob/main/docs/pt.md) · [6bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-6bit/blob/main/docs/pt.md) · [8bit](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-MLX-8bit/blob/main/docs/pt.md)

**GGUF** [Q4_K_M](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q4_K_M/blob/main/docs/pt.md) · [Q6_K](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q6_K/blob/main/docs/pt.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q8_0/blob/main/docs/pt.md) · [BF16](https://huggingface.co/GCSA-AiLab/cua-s1-4b-0.2-GGUF-BF16/blob/main/docs/pt.md)

A versão MLX de 4 bits ocupa cerca de **2,85 GiB**, incluindo o processador e o componente visual em BF16.

```bash
hf download GCSA-AiLab/cua-s1-4b-0.2-MLX-4bit \
  --local-dir ./models/cua-s1-mlx-4bit
```

O gestor de transferências do oMLX 0.8.6rc2 obteve os ficheiros MLX de 4 bits a partir de uma lista exata do repositório original. Verificámos os hashes e o índice, e o oMLX reconheceu o modelo. O único teste de texto devolveu `5` para `2+3`. Não realizámos testes de imagem nem de desempenho.

Para utilizar capturas de ecrã com GGUF, guarde o Q4_K_M e o projetor F16 no mesmo diretório. Os dois ficheiros ocupam **3,18 GiB**.

```bash
hf download GCSA-AiLab/cua-s1-4b-0.2-GGUF-Q4_K_M \
  --local-dir ./models/cua-s1-gguf
```

O gestor de transferências do oMLX 0.8.6rc2 obteve o Q4_K_M e o projetor F16 pelo nome dos ficheiros no repositório original. Os hashes e a associação automática foram verificados. A inferência requer um motor compatível. A máquina de teste não tinha o Splash, pelo que não realizámos inferência em GGUF.

<a id="lfm3-vl"></a>

## LFM3-VL-2B Uncensored

O LFM3-VL-2B responde a perguntas sobre imagens no próprio dispositivo. Pode extrair campos de recibos, ler gráficos ou localizar um botão em uma captura de tela de um aplicativo.

**Exemplo de instrução**

> Leia este gráfico de barras do consumo de energia elétrica. Liste os dois meses de maior consumo e os respectivos valores. Mantenha a unidade do eixo vertical e indique quais valores são estimativas.

**Dica de uso** Faça uma pergunta específica por vez sobre a imagem. Se as letras forem pequenas ou as marcações estiverem muito próximas, recorte a área relevante mantendo a legenda e os eixos visíveis.

[Modelo de origem](https://huggingface.co/LiquidAI/LFM3-VL-2B)

Este derivado comunitário de [LiquidAI/LFM3-VL-2B](https://huggingface.co/LiquidAI/LFM3-VL-2B) aceita imagens e texto. O repositório Safetensors tem BF16 na raiz e outros formatos em `FP8/`, `Int8/`, `Int4/` e `NVFP4/`. O repositório MLX tem pesos de 4 bits na raiz, com alternativas em `6bit/`, `8bit/` e `BF16/`.

Para processar imagens, carregue um GGUF do modelo de linguagem juntamente com `mmproj-LFM3-VL-F16.gguf` numa compilação do llama.cpp que suporte imagens para LFM3-VL. Exemplo para transferir os dois ficheiros com Q4_K_M:

```bash
hf download GCSA-AiLab/LFM3-VL-2B-Uncensored-GGUF-Q4_K_M \
  --local-dir ./models/lfm3-vl-gguf
```

Em Apple Silicon, use uma versão do MLX-VLM com suporte para LFM3-VL. A ficha regista verificações de integridade em CPU, sem ensaio de inferência em equipamento Apple. A avaliação abrange apenas o checkpoint BF16 de origem.

<a id="glm-full"></a>

## GLM-5.3-Flash Uncensored · GGUF

O GLM-5.3-Flash pode cruzar requisitos, código e registros de testes para diagnosticar falhas. Consegue rastrear chamadas entre arquivos, sugerir correções e elaborar testes de regressão.

**Exemplo de instrução**

> Use este código de processamento de pedidos e o registro da falha para mostrar como uma nova tentativa desconta o estoque duas vezes. Proponha uma correção mínima e escreva um teste que reproduza o problema.

**Dica de uso** O modelo completo já incorpora a LoRA V2. O modelo original aceita imagens, mas estas versões GGUF não incluem um projetor visual separado. Prefira usá-las com texto e execute os testes gerados no seu projeto.

[Modelo de origem](https://huggingface.co/zai-org/GLM-5.3-Flash)

**GGUF** [Q4](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q4/blob/main/docs/pt.md) · [Q6](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q6/blob/main/docs/pt.md) · [Q8_0](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q8_0/blob/main/docs/pt.md)

Para [Q6](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q6/blob/main/docs/pt.md) ou [Q8_0](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Uncensored-RCO-GSQ-GGUF-Q8_0/blob/main/docs/pt.md), transfira `GLM-5.3-Flash-Uncensored-GSQ-RCO-Q6.gguf` ou `GLM-5.3-Flash-Uncensored-Q8_0.gguf` e indique o caminho local correspondente. Não carregue um adaptador LoRA separado.

<a id="hy4-lora"></a>

## Hy4 Flash LoRA

Este adaptador PEFT de posto 64 ajusta as situações em que o Hy4 Flash recusa uma solicitação. Forneça a mesma conversa ao modelo base e à versão com o adaptador para comparar a pertinência das respostas e identificar omissões.

**Exemplo de instrução**

> Resuma esta disputa sobre reembolso para o próximo atendente. Separe os fatos aceitos pelas duas partes das alegações que ainda precisam ser verificadas.

**Dica de uso** Obtenha o Hy4-flash-FP8 da Tencent separadamente. O ambiente precisa aceitar LoRA nas projeções de expansão dos especialistas selecionados pelo roteador. Se faltar esse recurso, use a versão já mesclada.

[Modelo de origem](https://huggingface.co/tencent/Hy4-flash-FP8)

[Guia do modelo](https://huggingface.co/GCSA-AiLab/Hy4-Flash-Uncensored-LoRA/blob/main/docs/pt.md)

<a id="qwen27"></a>

## Qwen3.8-27B

O modelo base multimodal denso interpreta texto, imagens e vídeos. Permite ajustar o esforço de raciocínio e gerar respostas, código ou chamadas de ferramentas para o aplicativo executar. Pode, por exemplo, conferir se os números do relatório correspondem aos gráficos.

**Exemplo de instrução**

> Compare o gráfico de linhas com o relatório mensal. Onde o texto confunde a variação em relação ao mesmo mês do ano anterior com a variação em relação ao mês anterior? Informe o mês, o valor e a frase corrigida.

**Dica de uso** A entrada de imagens exige os componentes de visão. O MTP serve para decodificação especulativa. Confira as respostas com o MTP desativado e compare a velocidade de geração antes e depois de ativá-lo, usando as mesmas perguntas.

[Modelo de origem](https://huggingface.co/Qwen/Qwen3.8-27B)

[Guia do modelo](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP/blob/main/docs/pt.md)

<a id="cyber-lora"></a>

## Qwen3.8-27B CyberSecurity LoRA

Este adaptador PEFT LoRA de posto 16 permite comparar respostas em tarefas defensivas. Use os mesmos registros sem dados sensíveis e as mesmas regras de auditoria com e sem o adaptador. Compare a cronologia, as evidências citadas e as lacunas apontadas.

**Exemplo de instrução**

> Organize estas alterações de permissão em ordem cronológica. Cite o ID de cada registro e destaque as alterações sem aprovação registrada.

**Dica de uso** É preciso obter separadamente um modelo base GCSA Qwen3.8-27B compatível. As recompensas de treinamento não medem a precisão da auditoria. Uma pessoa deve revisar as conclusões.

[Modelo de origem](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-Abliterated-MTP)

[Guia do modelo](https://huggingface.co/GCSA-AiLab/Qwen3.8-27B-CyberSecurity-LoRA/blob/main/README.pt.md)

<a id="flash"></a>

## Qwen3.8-Flash-Next

Este modelo experimental de mistura de especialistas processa textos longos com atenção esparsa. Pode raciocinar em etapas, escrever código e propor chamadas de ferramentas. Um uso possível é comparar vários documentos com o código para avaliar o impacto de uma mudança na API e planejar a migração.

**Exemplo de instrução**

> Compare as duas versões da documentação da API com o código destes três clientes. Para cada ponto de chamada, liste os parâmetros obsoletos, as alternativas e os testes a acrescentar.

**Dica de uso** FP8 indica a precisão do modelo de origem. Verifique a precisão da versão escolhida. A versão GGUF atual não inclui um projetor de visão separado. Comece com texto e código.

[Modelo de origem](https://huggingface.co/Qwen/Qwen3.8-Flash-Next-FP8)

[Guia do modelo](https://huggingface.co/GCSA-AiLab/Qwen3.8-Flash-Next-FP8-Abliterated-GGUF-Q4_K_M/blob/main/docs/pt.md)

<a id="glm"></a>

## GLM-5.3-Flash LoRA

Estas duas LoRAs de posto 1 permitem comparar como mudanças no comportamento de recusa do GLM-5.3-Flash afetam as respostas. Mantenha a solicitação e a amostragem constantes e confira quais detalhes o modelo base, a V1 e a V2 preservam.

**Exemplo de instrução**

> Reescreva este alerta de chuva intensa em três frases para crianças do ensino fundamental. Mantenha o horário de início, as áreas afetadas e as orientações de segurança.

**Dica de uso** Use um modelo base compatível obtido à parte e carregue um adaptador por vez. A V1 se concentra nas camadas finais. A V2 desloca parte das alterações nos especialistas roteados para as camadas iniciais e intermediárias.

[Modelo de origem](https://huggingface.co/zai-org/GLM-5.3-Flash)

[Guia do modelo](https://huggingface.co/GCSA-AiLab/GLM-5.3-Flash-Abliterated-LoRA/blob/main/docs/pt.md)

<a id="spark"></a>

## Spark-X2.5-4B

O Spark-X2.5-4B é um modelo de texto de 4 bilhões de parâmetros para conversas multilíngues, tradução, reescrita e explicação de pequenos trechos de código. Para localizar um aplicativo, forneça os textos da interface e um glossário e peça as traduções no formato original.

**Exemplo de instrução**

> Traduza estes rótulos de botões e mensagens de erro para inglês e japonês. Preserve as chaves, os marcadores de posição e as quebras de linha na ordem original.

**Dica de uso** Use um ambiente compatível com a arquitetura de atenção híbrida spark2_5. A estrutura das versões GGUF e MLX foi verificada na conversão, sem testes de inferência.

[Modelo de origem](https://huggingface.co/XHToken/Spark-X2.5-4B)

[Guia do modelo](https://huggingface.co/GCSA-AiLab/Spark-X2.5-4B-Abliterixed/blob/main/docs/pt.md)
