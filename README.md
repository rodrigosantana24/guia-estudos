#  Guia de Estudo Inteligente: Sistemas Multiagentes e Workflows Agentivos

Este repositório foi criado para o desafio de projeto da Digital Innovation One (DIO), focado na criação de um Caderno Temático personalizado através do NotebookLM (Google). 
Aqui vais encontrar a curadoria de fontes, testes práticos de Engenharia de Prompts, "cicatrizes" do processo de refinamento e o Miniguia de Estudo consolidado.

## 1. Contexto e Objetivos

### Contexto

O desenvolvimento de aplicações utilizando Grandes Modelos de Linguagem (LLMs) evoluiu de simples "chatbots de pergunta e resposta" para Sistemas Agentivos (Agentic Workflows). 
Os agentes de IA são sistemas capazes de planeamento de tarefas, interação com ferramentas externas, manutenção de memória a longo prazo e colaboração mútua (Sistemas Multiagentes) 
para resolver problemas complexos sem supervisão humana direta.
Este caderno temático foi concebido para estruturar, sintetizar e dominar as arquiteturas por trás destes novos padrões de desenho.

### Objetivos de Estudo

1. Compreender a Arquitetura Básica de um Agente: Mapear os componentes fundamentais (Perfil/Persona, Planeamento, Memória e Uso de Ferramentas).

2. Diferenciar Padrões de Desenho Agentivos: Analisar as diferenças práticas entre Reflection, Tool Use, Planning (como ReAct) e Multi-Agent Collaboration.

3. Avaliar Frameworks do Mercado: Entender os conceitos de orquestração utilizados por ferramentas como CrewAI e Microsoft AutoGen.

4. Criar um Hub de Consulta Rápida: Servir como um guia de referência técnica para projetos futuros de engenharia de IA.

## 2. Curadoria de Fontes

### 1. Artigo Científico: "LLM-Powered Autonomous Agents" (Lil'Log - OpenAI)

  - Autor: Lilian Weng (Head of Applied AI Research na OpenAI).

  - Descrição: Um dos materiais mais completos e citados sobre a anatomia de um agente de IA (Planeamento, Memória e Ferramentas).

  - Link: https://lilianweng.github.io/posts/2023-06-23-agent/

### 2. Artigo de Tendências: "The Landscape of Agentic AI" (Andrew Ng - DeepLearning.AI)

  - Autor: Andrew Ng.

  - Descrição: Análise sobre o impacto dos fluxos agentivos no desempenho de LLMs mais pequenos e os 4 padrões de desenho fundamentais.

  - Link: https://www.deeplearning.ai/the-batch/how-agents-can-improve-llm-performance/

### 3. Documentação Técnica: "CrewAI Concepts & Multi-Agent Systems"

  - Autor: Equipa CrewAI.

  - Descrição: Explicação prática de como os agentes colaboram dividindo tarefas (processos sequenciais, hierárquicos e baseados em consenso).

  - Link: https://docs.crewai.com/core-concepts/Agents/

### 4. Paper de Investigação: "ReAct: Synergizing Reasoning and Acting in Language Models"

  - Autores: Shunyu Yao et al. (Princeton University & Google Research).

  - Descrição: O artigo base que introduziu a técnica de combinar raciocínio (cadeia de pensamentos) com ações práticas baseadas em APIs externas.

  - Link: https://arxiv.org/abs/2210.03629

## 3. Engenharia de Prompts e "Cicatrizes" (Troubleshooting)

Nesta secção, documentamos a jornada de refinamento na interação com o NotebookLM. Para extrair o melhor conhecimento das fontes carregadas, foi necessário evoluir as perguntas de prompts genéricos para instruções altamente estruturadas.

### Teste 1: O Prompt Ingénuo (Tentativa e Erro)

- **Prompt Utilizado:** "O que é um agente de IA e como ele funciona de acordo com os textos?"
- **Resultado:** O NotebookLM trouxe uma resposta correta, porém muito genérica e focada apenas na definição teórica básica. Não aprofundou na arquitetura de memória ou nas ferramentas.
- **Cicatriz/Lição Aprendida:** Perguntas demasiado abertas geram resumos superficiais que não diferenciam os materiais estudados. O modelo tendeu a resumir apenas um dos textos e ignorou os conceitos técnicos mais densos (como os tipos de memória).

### Teste 2: Prompt Estruturado com Atribuição de Persona (Melhoria)

- **Prompt Utilizado:** "Age como um Engenheiro de IA Sénior. Com base EXCLUSIVAMENTE nas fontes carregadas de Lilian Weng e Andrew Ng, cria uma tabela comparativa detalhando a diferença entre 'Planeamento sem Feedback' (ex: Chain-of-Thought tradicional) e 'Planeamento com Feedback' (ex: Reflection / ReAct). Destaca o impacto na taxa de sucesso das tarefas."
- **Resultado:** Excelente. O NotebookLM estruturou uma tabela limpa e utilizou dados específicos extraídos do artigo de Lilian Weng, correlacionando-os com a visão de Andrew Ng de que modelos mais antigos com fluxos agentivos superam modelos mais recentes sem fluxos.
- **Cicatriz/Lição Aprendida:** Forçar o formato de saída (tabela, lista) e delimitar de que autores a informação deve ser extraída evita alucinações e melhora drasticamente a utilidade do resumo técnico.

### Teste 3: Prompt para Resolução de Conflito de Conceitos (Troubleshooting)

- **Problema Encontrado:** Ao perguntar sobre "Memória", o NotebookLM misturou o conceito de memória RAM/hardware com a definição de memória de curta/longa duração de agentes de IA baseada em bases de dados vetoriais.
- **Prompt de Correção (Troubleshooting):** "Esclarece a analogia que Lilian Weng faz sobre memória no contexto de agentes. Não te refiras a computadores físicos. Explica o que representa a 'Memória de Curto Prazo' (Short-term memory) e a 'Memória de Longo Prazo' (Long-term memory) no contexto de Context Window de LLMs e Bases de Dados Vetoriais (RAG). Utiliza analogias humanas."
- **Resultado:** O modelo corrigiu a rota perfeitamente, explicando que a memória de curto prazo é o contexto do prompt e a memória de longo prazo é o repositório vetorial de busca semântica para recuperação de informações passadas.

## 4. Miniguia de Estudo (Entrega Final)

### Resumo Estruturado do Assunto

A arquitetura moderna de um agente autónomo baseado em LLM pode ser modelada e explicada matematicamente pela seguinte relação simplificada de tomada de decisão:

$$A(t) = f(\text{Persona}, \text{Memória}(t), \text{Percepção}(t), \text{Ferramentas})$$

Onde a ação final $A(t)$ no tempo $t$ é influenciada pelo perfil do agente (Persona), pelo seu histórico acumulado de interações ($\text{Memória}$), pelos estímulos do ambiente ($\text{Percepção}$) e pelos recursos externos disponíveis ($\text{Ferramentas}$).

#### Os Quatro Pilares de um Agente de IA:

1. **Perfil (Agent Profile / Persona):** Define quem o agente é, as suas restrições, tom de voz e especialidade (ex: "És um revisor de código especialista em Python").

2. **Planeamento (Planning):**
   - Decomposição de Tarefas: O agente divide um problema complexo em subetapas menores e geríveis.
   - Reflexão e Autocrítica: O agente analisa a sua própria saída para corrigir erros de forma autónoma antes de entregar a resposta final.

3. **Memória (Memory):**
   - Curto Prazo: O histórico de conversação que cabe dentro da janela de contexto da LLM.
   - Longo Prazo: Acesso a bases externas persistentes através de busca por similaridade em Bases de Dados de Vetores (RAG).

4. **Uso de Ferramentas (Tool Use):** Capacidade de invocar APIs externas para procurar dados na web, calcular equações, executar código ou guardar ficheiros.

### Glossário Técnico de Conceitos-Chave

- **LLM (Large Language Model):** O motor cognitivo do agente, responsável pelo processamento de linguagem natural e tomada de decisões lógicas.
- **RAG (Retrieval-Augmented Generation):** Técnica de enriquecer o prompt enviado ao modelo com dados recuperados de bases de dados externas antes da geração da resposta.
- **ReAct (Reasoning and Acting):** Padrão de desenho onde o modelo gera um "Pensamento" (Reasoning), executa uma "Ação" (Acting) chamando uma API e lê a "Observação" (Observation) para decidir o próximo passo.
- **Crew (Orquestração):** Grupo de agentes que trabalham de forma coordenada, onde a saída de uma tarefa executada pelo Agente A serve de entrada (contexto) para a tarefa do Agente B.
- **Janela de Contexto (Context Window):** O limite máximo de tokens (palavras/caracteres) que uma LLM consegue processar de uma só vez numa chamada.

### Prompts Reutilizáveis para Revisão Técnica

Guarda estes prompts para utilizar no teu NotebookLM ou noutros assistentes de IA (como Gemini ou ChatGPT) para rever e expandir os teus estudos sobre o tema:

#### 1. Prompt para Simulação de Entrevista Técnica:
```text
Age como um entrevistador técnico sénior da OpenAI. Faz-me 3 perguntas complexas, uma de cada vez, sobre a implementação de memória de longo prazo (RAG) em arquiteturas de agentes de IA. Avalia as minhas respostas com feedbacks construtivos e notas de 1 a 10.
