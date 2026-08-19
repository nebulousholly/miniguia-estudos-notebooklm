# Miniguia de Estudos: Fundamentos de LLMs e Prompt Engineering

Caderno Temático criado no [NotebookLM](https://notebooklm.google.com/) como exercício de aprendizagem ativa com IA — desafio de projeto da [DIO](https://www.dio.me/).

---

## 1. Contexto e Objetivos

**Assunto escolhido:** Fundamentos de Large Language Models (LLMs) e Prompt Engineering.

**Por que esse tema:** é a base teórica por trás da própria ferramenta usada neste desafio (o NotebookLM é alimentado por um LLM). Entender como esses modelos funcionam e como escrever prompts melhores é conhecimento aplicável imediatamente a qualquer projeto de estudo, dev ou dados que envolva IA generativa.

**Objetivos de estudo:**
- Entender, em nível conceitual, como um LLM processa texto (tokens, contexto, geração probabilística) sem entrar em matemática de deep learning.
- Mapear as principais técnicas de prompt engineering (zero-shot, few-shot, chain-of-thought, role prompting) e quando cada uma se aplica.
- Construir um glossário de referência rápida para não precisar re-explicar os mesmos conceitos toda vez.
- Praticar a curadoria de fontes e a formulação de perguntas estratégicas para extrair respostas úteis de uma ferramenta de IA (o próprio NotebookLM).
- Documentar as dificuldades reais do processo (prompts que não funcionaram, respostas vagas, ajustes necessários) — não só o resultado final.

---

## 2. Curadoria de Fontes

Fontes abertas selecionadas e enviadas ao NotebookLM para alimentar o caderno temático:

| # | Fonte | Tipo | Link | Por que foi escolhida |
|---|-------|------|------|------------------------|
| 1 | Anthropic — Prompting best practices | Web | [platform.claude.com/docs](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices) | Documentação oficial e atualizada, direto de quem constrói os modelos; foco em técnicas práticas e testáveis. |
| 2 | Google — Whitepaper "Prompt Engineering" (Lee Boonstra) | PDF | [archive.org/details/whitepaper-prompt-engineering-v-4](https://archive.org/details/whitepaper-prompt-engineering-v-4) | Material denso e estruturado (formato PDF, ideal para upload no NotebookLM), cobre desde o básico até técnicas avançadas (CoT, ReAct, self-consistency). |
| 3 | DAIR.AI — Prompt Engineering Guide | Web | [promptingguide.ai](https://www.promptingguide.ai/) | Guia comunitário muito usado, multilíngue, com exemplos práticos e comparação entre técnicas. |
| 4 | OpenAI — Prompt engineering guide | Web | [developers.openai.com](https://developers.openai.com/api/docs/guides/prompt-engineering) | Segunda perspectiva de outro grande fornecedor, útil para comparar terminologia e boas práticas entre plataformas diferentes. |
| 5 *(bônus)* | Anthropic — Interactive Prompt Engineering Tutorial | GitHub (notebooks) | [github.com/anthropics/prompt-eng-interactive-tutorial](https://github.com/anthropics/prompt-eng-interactive-tutorial) | Material hands-on com exercícios, bom para revisão ativa depois do resumo teórico. |

> Os links acima foram verificados no momento da criação deste repositório. Antes de subir os arquivos no NotebookLM, confira se ainda estão no ar — documentações de IA mudam de URL com frequência.

---

## 3. Engenharia de Prompts e "Cicatrizes" (Troubleshooting)

Metodologia: em vez de fazer uma única pergunta genérica, testei variações do mesmo objetivo (pergunta direta → pedido de comparação → pedido de simplificação) para ver qual formulação o NotebookLM respondia melhor, sempre pedindo citação das fontes.

> **Como usar esta tabela:** as colunas de prompt e objetivo já estão prontas para uso. As colunas de resultado ficam marcadas como `[PREENCHER APÓS TESTAR NO NOTEBOOKLM]` — preencha com a resposta real obtida, a fonte citada pela ferramenta e o que precisou ser ajustado.

| # | Prompt testado | Objetivo / variação | Resposta obtida (resumo) | Fontes citadas pelo NotebookLM | Dificuldade encontrada / ajuste feito |
|---|-----------------|----------------------|----------------------------|----------------------------------|------------------------------------------|
| 1 | "Explique o que é um LLM para alguém que já programa mas nunca estudou machine learning." | Pergunta base, nível de explicação controlado | `[PREENCHER APÓS TESTAR NO NOTEBOOKLM]` | `[PREENCHER]` | `[PREENCHER]` |
| 2 | "Compare zero-shot, few-shot e chain-of-thought prompting. Quando usar cada um?" | Pedido de comparação estruturada | `[PREENCHER APÓS TESTAR NO NOTEBOOKLM]` | `[PREENCHER]` | `[PREENCHER]` |
| 3 | "Resuma em 5 bullets os principais riscos de prompt engineering mal feito citados nas fontes." | Síntese + limite de formato | `[PREENCHER APÓS TESTAR NO NOTEBOOKLM]` | `[PREENCHER]` | `[PREENCHER]` |
| 4 | "Quais fontes discordam entre si sobre a definição de 'few-shot prompting'? Aponte a divergência." | Teste de raciocínio cross-documento | `[PREENCHER APÓS TESTAR NO NOTEBOOKLM]` | `[PREENCHER]` | `[PREENCHER]` |
| 5 | "Crie um glossário de 15 termos técnicos citados nos documentos, com definição de uma linha cada." | Geração estruturada para uso futuro | `[PREENCHER APÓS TESTAR NO NOTEBOOKLM]` | `[PREENCHER]` | `[PREENCHER]` |
| 6 | "Monte um quiz de 5 perguntas de múltipla escolha sobre chain-of-thought prompting, baseado só nas fontes enviadas." | Teste de aplicação/avaliação do conteúdo | `[PREENCHER APÓS TESTAR NO NOTEBOOKLM]` | `[PREENCHER]` | `[PREENCHER]` |
| 7 | "Essa resposta parece genérica demais — reformule citando um exemplo concreto de uma das fontes." | Prompt de correção/refinamento (variação da resposta 1 ou 3) | `[PREENCHER APÓS TESTAR NO NOTEBOOKLM]` | `[PREENCHER]` | `[PREENCHER]` |

**Dificuldades gerais esperadas (a validar na prática):** respostas genéricas quando o prompt não pede citação explícita da fonte; necessidade de reformular perguntas amplas demais em sub-perguntas menores; possível mistura de terminologia entre fontes diferentes (Anthropic vs. OpenAI vs. Google) que exige pedir ao NotebookLM para explicitar de qual documento veio cada definição.

---

## 4. Miniguia de Estudo (Entrega Final)

### 4.1 Resumos estruturados

**O que é um LLM (Large Language Model)**
Um modelo estatístico treinado em grandes volumes de texto para prever a próxima unidade de texto (token) dada uma sequência anterior. Não "entende" no sentido humano — ele aprende padrões estatísticos de linguagem tão ricos que consegue produzir texto coerente, responder perguntas, traduzir e programar.

**Tokens e tokenização**
Antes de processar texto, o modelo o divide em *tokens* — pedaços de palavras, palavras inteiras ou pontuação. "Prompt engineering" pode virar 3–4 tokens, por exemplo. O modelo pensa e gera token a token, um de cada vez, escolhendo o próximo com base em probabilidade.

**Context window (janela de contexto)**
É a quantidade máxima de tokens (entrada + saída) que o modelo consegue "enxergar" de uma vez em uma conversa. Tudo que passa disso é esquecido ou precisa ser resumido/recuperado por outra técnica (ex.: RAG).

**Temperatura e top-p/top-k**
Parâmetros que controlam a aleatoriedade da geração. Temperatura baixa (perto de 0) = respostas mais previsíveis e determinísticas; temperatura alta = respostas mais criativas e variadas, com mais risco de divagar.

**Técnicas de prompt engineering:**
- **Zero-shot:** pedir a tarefa diretamente, sem exemplos.
- **Few-shot:** dar 2–5 exemplos de entrada/saída antes de pedir a tarefa real, para "ensinar pelo exemplo".
- **Chain-of-thought (CoT):** pedir ao modelo para "pensar passo a passo" antes de dar a resposta final — melhora tarefas de raciocínio.
- **Role / system prompting:** definir um papel ou contexto fixo ("Você é um revisor técnico...") para calibrar tom e foco das respostas.
- **ReAct:** alternância entre raciocínio (reasoning) e ação (ex.: consultar uma fonte, rodar uma ferramenta) — base de agentes de IA.
- **Self-consistency:** gerar várias respostas independentes para o mesmo prompt e comparar/votar na mais consistente, reduzindo erros aleatórios.

### 4.2 Glossário

| Termo | Definição curta |
|-------|------------------|
| **LLM** | Modelo de linguagem treinado em grandes volumes de texto para prever e gerar linguagem natural. |
| **Token** | Menor unidade de texto que o modelo processa (parte de palavra, palavra ou símbolo). |
| **Embedding** | Representação numérica (vetor) de um texto que captura seu significado semântico. |
| **Prompt** | A instrução ou pergunta enviada ao modelo. |
| **System prompt** | Instrução de contexto/comportamento definida antes da conversa do usuário, geralmente invisível a ele. |
| **Zero-shot prompting** | Pedir uma tarefa sem fornecer exemplos prévios. |
| **Few-shot prompting** | Fornecer alguns exemplos de entrada/saída antes da tarefa real. |
| **Chain-of-thought (CoT)** | Técnica de pedir ao modelo para raciocinar em etapas antes de responder. |
| **Temperatura** | Parâmetro que controla aleatoriedade/criatividade da geração de texto. |
| **Context window** | Quantidade máxima de tokens que o modelo consegue considerar em uma interação. |
| **Alucinação (hallucination)** | Quando o modelo gera informação incorreta ou inventada com aparência de certeza. |
| **RAG (Retrieval-Augmented Generation)** | Técnica que busca informação em uma fonte externa (documentos, banco de dados) antes de gerar a resposta, reduzindo alucinação. |
| **Fine-tuning** | Ajuste adicional de um modelo pré-treinado com dados específicos de um domínio ou tarefa. |
| **Grounding** | Ancorar a resposta do modelo em fontes verificáveis, em vez de depender só do conhecimento interno dele. |
| **Guardrails** | Regras e filtros que limitam o que um modelo pode gerar (segurança, política de uso). |
| **Jailbreak** | Tentativa de contornar as regras/guardrails de um modelo via engenharia de prompt. |
| **Top-p / Top-k** | Parâmetros que limitam o conjunto de próximos tokens candidatos durante a geração. |
| **RLHF** | Reinforcement Learning from Human Feedback — técnica de treino que usa feedback humano para alinhar o comportamento do modelo. |
| **Agentic workflow** | Fluxo em que o modelo não só responde, mas planeja e executa ações/ferramentas em etapas (ex.: ReAct). |
| **Alinhamento (alignment)** | Grau em que o comportamento do modelo corresponde às intenções e valores desejados pelos criadores/usuários. |

### 4.3 Prompts reutilizáveis para revisão futura

1. `Resuma [documento/fonte] em 5 bullets, citando de qual seção veio cada ponto.`
2. `Explique [conceito técnico] como se eu já soubesse programar mas nunca tivesse estudado IA/ML.`
3. `Compare [conceito A] e [conceito B] em uma tabela: definição, quando usar, principal risco.`
4. `Crie um quiz de 5 perguntas de múltipla escolha sobre [tema], baseado só nas fontes que te enviei.`
5. `Aponte contradições ou divergências de terminologia entre as fontes sobre [tema].`
6. `Gere um glossário de 10 termos sobre [tema] citado nas fontes, com definição de uma linha cada.`
7. `Essa resposta está genérica — refaça citando um exemplo concreto extraído de uma das fontes.`
8. `Monte um plano de revisão de 15 minutos sobre [tema], com 3 perguntas que eu deveria conseguir responder ao final.`

---

## 5. Status / Próximos Passos

- [x] Tema definido e objetivos de estudo escritos
- [x] Fontes curadas e links verificados
- [x] Resumos estruturados, glossário e prompts reutilizáveis escritos
- [ ] Upload das fontes no NotebookLM
- [ ] Rodar os 7 prompts da seção 3 no NotebookLM e preencher a tabela com respostas reais, fontes citadas e dificuldades encontradas
- [ ] Revisar o miniguia final à luz das respostas reais obtidas (ajustar resumos/glossário se o NotebookLM trouxer nuances diferentes)
