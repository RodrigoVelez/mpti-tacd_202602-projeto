# Notas para o artigo

Decisões e ideias tomadas durante o projeto que precisam entrar no artigo (modelo SBC, até 6 páginas
de conteúdo + 1 de referências). Organizado pelas seções exigidas na diretriz da Tarefa 10.
Cada item diz de onde veio e quando.

## Metodologia

### Escolha dos LLMs (26 e 27/11/2026)

Decisão: **três modelos avaliados** — Qwen 2.5 7B, Llama 3.1 8B e Gemma 3 4B — mais o bge-m3
(embeddings), o Claude Opus 5.5 (geração das perguntas) e um modelo GPT da OpenAI (juiz). O Llama 3.1 8B foi incluído em
27/11 porque passa em todos os critérios e é o modelo pequeno mais usado na literatura; sem ele,
a pergunta "por que não o Llama?" ficaria sem resposta. Total: 3 modelos × 2 condições × 50
perguntas = 300 respostas e 300 avaliações do juiz.

**Motivação de origem:** continuidade com Aguzzi et al. (2025), o trabalho relacionado mais próximo
(RAG com modelos pequenos e abertos em hipertensão), que testou as famílias Gemma 3 e Qwen 2.5/3 em
versões de 0,5B a 1,5B. Achados deles: Gemma 3 teve ganhos significativos com RAG; Qwen 3 já ia bem
sem RAG. Aqui as famílias foram levadas ao maior tamanho que roda no computador da pesquisa.

**O que a literatura usa na faixa de 3B a 14B:**

| Estudo | Modelos pequenos usados |
| --- | --- |
| RAG em diretrizes de câncer de mama (PARK et al., 2026) | Qwen2.5-14B, Llama 3 8B, OpenBioLLM-8B |
| Fine-tuning × RAG em saúde (PINGUA et al., 2025) | Llama 3.1 8B, Gemma 2 9B, Mistral 7B, Qwen2.5 7B, Phi-3.5 |
| RAG em diretriz de fibrilação atrial (MACABALES et al., 2026) | Llama 3 8B, Phi-3 Mini, Qwen3 4B (no Colab) |
| Revalida, em português (SEVERINO et al., 2025) | 31 modelos; entre os pequenos, Llama 3 8B foi o melhor (53,9%) |
| ENAMED 2026, em português (DA SILVA et al., 2026) | 7 modelos abertos; Gemma 3 4B foi o mais fraco (47,47%) |

Leitura da tabela:
- Qwen 2.5 e Gemma 3 aparecem na literatura, inclusive em português.
- Llama 3.1 8B é o modelo pequeno mais usado e o melhor entre os pequenos no Revalida. Em Pingua et
  al. (2025), o Qwen ficou atrás dos demais na maioria das métricas (registrar com honestidade).
- O Gemma 3 4B ser o mais fraco em português médico é um argumento a favor de incluí-lo: em
  diretrizes clínicas, o ganho do RAG se concentra nos modelos-base mais fracos (VOLLMER et al.,
  2026). Ter modelos fortes e um fraco mostra se esse padrão se repete.

**Critérios de seleção definidos antes do experimento:**

| Critério | Por quê | Qwen 2.5 7B | Llama 3.1 8B | Gemma 3 4B | Mistral 7B | Qwen 3 8B | Meditron 7B |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Pesos abertos e execução local em 16 GB | Privacidade e custo zero (Aguzzi) | Sim | Sim | Sim | Sim | Sim | Sim |
| Português oficialmente suportado pelo fabricante | Perguntas e diretriz em português | Sim | Sim | Sim | Não | Sim | Não |
| Treinado antes da diretriz de 2025 | Medir o conhecimento antigo (P1) | Sim | Sim | Sim | Sim | Sim | Sim |
| Contexto de pelo menos 8 mil tokens | Cabem a pergunta e os 4 trechos | Sim | Sim | Sim | Sim | Sim | Não (2 mil) |
| Sem "modo de raciocínio" por padrão | Respostas diretas e comparáveis | Sim | Sim | Sim | Sim | Não | Sim |
| Já usado em estudos de RAG ou saúde | Comparabilidade | Sim | Sim | Sim | Sim | Sim | Sim |

Resultado: passam em todos os critérios o Qwen 2.5 7B, o Llama 3.1 8B e o Gemma 3 4B. Mistral e
Meditron saem por não terem português oficial (o Meditron também pelo contexto de 2 mil tokens). O
Qwen 3 sai pelo modo de raciocínio (gera texto longo de "pensamento" antes da resposta) e fica como
trabalho futuro, já que Aguzzi et al. (2025) mostraram que ele depende menos do RAG.

**A conferir antes de escrever:** suporte a português e tamanho de contexto de cada modelo nos
cartões oficiais (Qwen/Qwen2.5-7B-Instruct, meta-llama/Llama-3.1-8B-Instruct, google/gemma-3-4b-it,
mistralai/Mistral-7B-Instruct, Qwen/Qwen3-8B, epfl-llm/meditron-7b); nome exato e quantização de
cada modelo usado (`ollama show <modelo>`).

**Outros pontos para a seção:**
- Qwen 2.5 7B (Alibaba, set/2024, Apache 2.0, ~5 GB quantizado); Llama 3.1 8B (Meta, jul/2024,
  licença Llama 3.1 Community, ~5 GB); Gemma 3 4B (Google, mar/2025, ~3 GB). Todos anteriores à
  diretriz de 2025 (publicada em set/2025).
- bge-m3 (BAAI, 2024): embeddings multilíngues feitos para busca, 1.024 dimensões; usado também por
  Vach et al. (2025).
- Os modelos do Ollama são quantizados e podem ter desempenho um pouco menor que o original.
- Ambiente: MacBook Air 13" (Apple M5, 16 GB de memória), Ollama, temperatura 0, zero-shot.

**Referências (completar dados ABNT: volume, número, páginas, DOI):**
- AGUZZI et al. Journal of Medical Systems, v. 49, art. 159, 2025. (já na proposta)
- DA SILVA, F. L. F. et al. Performance of Large Language Models on the Brazilian National Medical
  Education Examination: comparative benchmark study. JMIR Medical Education, 2026.
  https://consensus.app/papers/details/w:67804501-99ae-4222-8541-1fa42177dfe3/
- MACABALES, C. E. M. et al. Open-Source LLMs for Evidence-Grounded Clinical Question Answering: a RAG
  framework based on the 2024 ESC Atrial Fibrillation Guidelines. IEEE CSPA, 2026.
  https://consensus.app/papers/details/w:f2b36cab-53c6-485a-a3c9-29d8efae250a/
- PARK, C. M. et al. Can Small Open-Source Language Models With Retrieval-Augmented Generation Match
  GPT-4 Performance in Breast Cancer Clinical Decision Support? JCO Clinical Cancer Informatics, 2026.
  https://consensus.app/papers/details/w:ae7e0993-96d1-46a4-b152-2d67376246f1/
- PINGUA, B. et al. Medical LLMs: fine-tuning vs. retrieval-augmented generation. Bioengineering, 2025.
  https://consensus.app/papers/details/w:712451ed-7511-4788-9124-92de963727c1/
- SEVERINO, J. V. B. et al. Benchmarking open-source large language models on Portuguese Revalida
  multiple-choice questions. BMJ Health & Care Informatics, 2025.
  https://consensus.app/papers/details/w:98438556-6fad-476c-b914-fac543786a78/
- VOLLMER, A. et al. A Self-Controlled Benchmark of Retrieval-Augmented Generation for Large Language
  Models on Clinical Guideline Questions. Diagnostics, 2026.
  https://consensus.app/papers/details/w:b0f38f30-e11b-4d4b-a9c1-df643e29c45b/
- VACH, M. et al. Clinical Neuroradiology, 2025. (já levantado na Tarefa 6)

### Ambiente e versões dos modelos (05/12/2026)

Ollama 0.40.21 (aplicativo do site, macOS), MacBook Air 13" (Apple M5, 16 GB). Saída de `ollama list`:

| Modelo (tag Ollama) | ID | Tamanho |
| --- | --- | --- |
| qwen2.5:7b | 845dbda0ea48 | 4,7 GB |
| llama3.1:8b | 46e0c10c039e | 4,9 GB |
| gemma3:4b | 68ceab7e468a | 3,4 GB (inclui ~850 MB do módulo de imagem, não usado) |
| bge-m3:latest | 790764642607 | 1,2 GB |

Detalhes (`ollama show`):

| Modelo | Arquitetura | Parâmetros | Contexto máximo | Quantização | Licença | Prompt de sistema padrão |
| --- | --- | --- | --- | --- | --- | --- |
| qwen2.5:7b | qwen2 | 7,6B | 32.768 tokens | Q4_K_M | Apache 2.0 | "You are Qwen, created by Alibaba Cloud. You are a helpful assistant." |
| llama3.1:8b | llama | 8,0B | 131.072 tokens | Q4_K_M | Llama 3.1 Community (lançado em 23/07/2024) | Nenhum |
| gemma3:4b | gemma3 | 3,9B (+ módulo de imagem CLIP de 420M, não usado) | 131.072 tokens | Q4_K_M | Gemma Terms of Use | Nenhum; vem com temperature 1, top_k 64, top_p 0,95 (sobrescrever) |
| bge-m3:latest | bert | 567M | 8.192 tokens | F16 (sem compressão) | MIT | — (só gera embeddings; vetor de 1.024 dimensões) |

Atenção: o Gemma vem com parâmetros de geração próprios (temperature 1). O script deve fixar temperature 0 (e os demais parâmetros) em todas as chamadas, para os três modelos.

### Prompt de sistema único (05/12/2026)

Decisão: os três modelos avaliados recebem **o mesmo prompt de sistema, escrito pelo pesquisador**,
que substitui o prompt padrão de cada modelo (o Qwen, por exemplo, vem com "You are Qwen, created by
Alibaba Cloud. You are a helpful assistant."). Objetivo: comparação justa entre os modelos. O texto
exato do prompt (sem RAG e com RAG) deve aparecer no artigo, como pede a diretriz da disciplina.

### Padronização dos modelos para evitar viés (05/12/2026)

Os três modelos vêm do Ollama com configurações padrão diferentes. Para que a comparação meça só o
modelo e o RAG, e não diferenças de configuração, todos rodam com os mesmos ajustes:

| Item | Qwen 2.5 7B (padrão) | Llama 3.1 8B (padrão) | Gemma 3 4B (padrão) | Usado no experimento (todos) |
| --- | --- | --- | --- | --- |
| Prompt de sistema | "You are Qwen, created by Alibaba Cloud. You are a helpful assistant." | Nenhum | Nenhum | O mesmo texto, escrito pelo pesquisador (sem RAG e com RAG) |
| Temperatura | padrão do Ollama | padrão do Ollama | 1 | 0 |
| top_k / top_p | padrão do Ollama | padrão do Ollama | 64 / 0,95 | fixados iguais para todos (irrelevantes com temperatura 0) |
| Semente (seed) | aleatória | aleatória | aleatória | fixa (mesmo valor) |
| Janela de contexto usada (num_ctx) | padrão do Ollama | padrão do Ollama | padrão do Ollama | 8.192 tokens |
| Limite de tokens da resposta (num_predict) | padrão | padrão | padrão | mesmo limite para todos |
| Quantização | Q4_K_M | Q4_K_M | Q4_K_M | Q4_K_M (não alterada; já igual) |
| Uso de imagem | — | — | módulo de visão disponível | não usado (só texto) |

Também iguais para todos: as mesmas 50 perguntas, o mesmo prompt de usuário (zero-shot, sem exemplos),
na condição com RAG os mesmos 4 trechos recuperados pelo mesmo modelo de embeddings (bge-m3), o mesmo
computador (MacBook Air M5, 16 GB) e a mesma versão do Ollama (0.40.21).

Rascunho de texto para a Metodologia:
"Para evitar que diferenças de configuração interferissem na comparação, os três modelos foram
executados com parâmetros idênticos: o prompt de sistema padrão de cada modelo foi substituído por um
mesmo prompt, a temperatura foi fixada em 0 (o Gemma 3 vem configurado com temperatura 1), a semente
foi fixada e a janela de contexto foi definida em 8.192 tokens. Todos usam a mesma quantização
(Q4_K_M), as mesmas perguntas e, na condição com RAG, os mesmos trechos recuperados."

O script deve registrar esses parâmetros nos metadados de cada execução (reprodutibilidade).

### Juiz: GPT da OpenAI no lugar do Claude Opus (05/12/2026)

Decisão do orientador: o juiz não pode ser o Claude Opus 5.5, que gerou as perguntas. Um LLM-juiz
tende a favorecer textos parecidos com os que ele próprio produz (autopreferência; ZHENG et al., 2023).

Primeiro se pensou no Google Gemini, mas o Gemma 3 4B, um dos modelos avaliados, também é do Google.
Por isso o juiz é um modelo GPT da OpenAI, empresa que não fez as perguntas (Anthropic) nem nenhum
dos modelos avaliados (Alibaba, Meta e Google). Isso também resolve uma limitação listada na proposta
(Tarefa 6), que dizia que o mesmo modelo gerava as perguntas e julgava as respostas.

Pendente: nome exato e versão do modelo GPT, parâmetros (temperatura) e custo. O modelo será escolhido
na etapa do juiz.

### Busca: Recall@4 e teste das tabelas de recomendação (06/12/2026)

- Recall@4 nas 50 perguntas de teste: 64% (32 de 50). Por tema: 01 30%, 02 70%, 03 60%, 04 90%, 05 70%.
  Quando acerta, o gabarito vem em 1º lugar em 14 perguntas, 2º em 11, 3º em 6 e 4º em 1.
- Parte dos erros não são erros: a busca traz outro trecho que também responde (ex.: 01-14 e 05-01),
  porque a diretriz repete informações (o capítulo 14 resume os anteriores). O Recall@4 subestima a busca.
- Erros reais: tabelas de recomendação genéricas e a Figura 3.1 aparecem em muitas buscas e tomam vagas.
- Experimento (feito num notebook à parte, já apagado): quebrar as tabelas de recomendação em uma linha por
  trecho. Avaliado em 95 perguntas de validação (as geradas que não entraram no teste), com acerto de tabela
  exigindo a linha certa. Resultado: versão atual 47%, versão com tabelas quebradas 45% (McNemar exato
  p = 0,79). Decisão: manter a versão atual. O teste das 50 perguntas não foi usado na decisão.
- A diferença entre 47% (validação) e 64% (teste) mostra que o Recall@4 varia bastante com as perguntas.
- Trabalhos futuros: busca híbrida com BM25 (melhor que bge-m3 em VACH et al., 2025).

### Armazenamento e busca dos vetores (26/11/2026)

- A proposta previa pgvector (Docker). Trocado por matriz numpy salva em arquivo (`data/rag/`):
  busca exata por similaridade de cosseno sobre todos os trechos, mesmo resultado do pgvector sem
  índice aproximado, e roda no Google Colab (que não tem Docker). Explicar a troca em uma frase.

## Considerações e trabalhos futuros

### Modelo especializado em saúde: MedGemma (26/11/2026)

- Ideia: comparar o Gemma 3 4B com sua versão médica, o **MedGemma 4B** (Google, mai/2025), para
  responder "o que ajuda mais um modelo pequeno: treino em medicina ou a diretriz certa via RAG?".
- Por que ficou de fora: o suporte ao português não é documentado. O cartão do modelo diz apenas
  que "a limitation of our evaluations was that they included primarily English language prompts".
  Além disso, foi treinado antes da diretriz de 2025 e acrescentaria 100 respostas e 100 avaliações
  do juiz (custo de API), o que não cabia no prazo.
- Sugestão de texto: "Modelos médicos como o MedGemma não foram incluídos porque o suporte ao
  português não é documentado (as avaliações do fabricante usaram principalmente perguntas em
  inglês). Compará-los ao uso de RAG é um trabalho futuro."
- Referência: GOOGLE. MedGemma 1 model card. Disponível em:
  https://developers.google.com/health-ai-developer-foundations/medgemma/model-card-v1.
  Acesso em: 26 nov. 2026.

### Robustez a erros de digitação e gírias (desde a proposta)

- Mantida como limitação (comentário do Prof. Alex na Tarefa 6). Referência levantada: Cho et al.
  (2024), "Typos that broke the RAG's back".

### Erro de busca e erro de geração: como foram classificados (09/12/2026)

Onde entra no artigo: Metodologia, logo depois da definição de Recall@4 (usa o mesmo
trecho-gabarito), em duas ou três frases. Os números vão em Resultados, §5 (P3), com a Figura 5.

A classificação é automática (notebook, item 11) e cruza duas informações:
1. O juiz marcou a resposta com RAG como INCORRETA (item 8).
2. A busca colocou o trecho-gabarito entre os 4 trechos enviados ao modelo (item 5.2).
   - Evidência: o endereço na diretriz de onde saiu a resposta literal (página, tipo e número),
     registrado na geração das perguntas e conferido pelo especialista.
   - Trecho-gabarito: o trecho (entre os 529) que contém esse endereço (item 3.3).

| Juiz | Trecho-gabarito entre os 4? | Classificação |
|---|---|---|
| INCORRETA | Não | Erro de busca: o modelo não recebeu a informação certa |
| INCORRETA | Sim | Erro de geração: recebeu a informação certa e errou mesmo assim |
| CORRETA | Não | Acerto com a busca falhando (12 ou 13 das 18 perguntas) |
| CORRETA | Sim | Acerto com a busca certa |

Resultados: Qwen 6 de busca e 6 de geração; Llama 5 e 5; Gemma 6 e 12.

Limites a declarar:
- Gabarito estrito: a diretriz repete informações (resumos de capítulo, quadros). A busca pode
  trazer outro trecho com a mesma resposta e mesmo assim contar como erro de busca; parte dos
  erros de busca pode ser erro de geração. Explica também os acertos com a busca "falhando".
- O critério só sabe se o trecho estava disponível, não se o modelo o usou ou respondeu com o
  que já sabia.
- Depende do rótulo do juiz: se o juiz errou, a classificação herda o erro.

### Pontos para conferir na avaliação final do artigo (08/12/2026)

- Comentário do professor, para entrar nas limitações: os dados são sintéticos. Não existe dataset
  nem benchmark de perguntas de leigos sobre a Diretriz 2025, e as perguntas foram geradas por um
  modelo proprietário (Claude Opus 5.5).
- Conferir se algum trecho do texto é sustentado por uma referência guardada em
  `referencias-reserva.bib`; se for, mover a entrada para o `referencias.bib` e citar.
