# 🤖 Chatbot Acadêmico: RAG In-Context com Phi-4 na Azure

## 📋 Visão Geral
Este projeto consiste no desenvolvimento de um assistente virtual focado no auxílio de pesquisas acadêmicas para estudantes de Engenharia de Software. O objetivo principal é permitir que o modelo de Inteligência Artificial responda a perguntas com base **exclusivamente** em uma base de conhecimento fornecida, garantindo precisão e evitando alucinações.

Para a base de conhecimento deste laboratório, foi utilizado um trecho do artigo acadêmico real: *"Aplicação de Metodologias Ágeis para Desenvolvimento de Software: um Estudo de Caso na Empresa Alliance Software"*, focando nos conceitos de Scrum e Kanban.

## 🛠️ Desafios Técnicos e Soluções Arquiteturais (O Diferencial do Projeto)

Durante a implantação na plataforma **Azure AI Foundry**, a assinatura *Azure for Students* apresentou restrições de política regional (`RequestDisallowedByAzurePolicy`) para a criação de modelos da família OpenAI (GPT-3.5 e GPT-4). 

Para não limitar o projeto apenas à teoria, a arquitetura foi adaptada para contornar múltiplas limitações da plataforma:
1. **Pivot para SLMs (Small Language Models):** Realizei o deploy do modelo **`Phi-4-mini-instruct`**, um modelo altamente eficiente da Microsoft focado em raciocínio lógico, que operou perfeitamente dentro das cotas de estudante.
2. **In-Context Learning vs UI Limitation:** A interface nativa "Adicionar seus dados" do Azure é bloqueada para modelos fora do ecossistema OpenAI. Para contornar isso e validar o conceito de Retrieval-Augmented Generation (RAG), apliquei a técnica de **In-Context Learning**. Injetamos um recorte essencial do PDF diretamente no *System Prompt* (Instruções do Sistema), forçando o modelo a atuar como um recuperador de informações restrito àquele escopo de texto.
3. **Limitação de Implantação de Web App:** Durante a tentativa de exportar o modelo para uma interface de Aplicativo Web autônomo, o sistema barrou a escolha de regiões devido à restrição do plano `Free (F1)`, que permite apenas uma instância global por assinatura de estudante. A validação técnica, portanto, foi conduzida e comprovada integralmente via Playground nativo da Azure.

## ⚙️ Processo e Base de Conhecimento

Para validar o modelo, o seguinte recorte do artigo foi injetado via Prompt de Sistema:

> "Para Prikladnicki, Willi e Milani (2014), o Scrum é um framework ágil que auxilia no gerenciamento de projetos complexos e no desenvolvimento de produtos. É conhecido como um framework que prescreve um conjunto de práticas leves e objetivas, muito utilizadas na área de desenvolvimento de software. O desenvolvimento de produtos, utilizando Scrum, ocorre em pequenos pedaços, com cada peça sobre peças criadas anteriormente. O Scrum maximiza a entrega de software de modo eficaz, adaptando-se à realidade das mudanças. Em cada atividade metodológica, ocorrem tarefas a realizar dentro de um padrão de processo chamado Sprint.
> Por outro lado, a utilização de um sistema Kanban permite um controle detalhado de produção com informações sobre quando, quanto e o que produzir. O Kanban é uma palavra japonesa que significa cartão sinalizador. O método Kanban foi inicialmente aplicado em empresas japonesas de fabricação em série e está estreitamente ligado ao conceito de "just in time"."

*Junto a este texto, foi adicionada uma trava de segurança instruindo a IA a responder com "O documento não informa" caso o usuário fizesse perguntas fora de contexto.*

## 📸 Evidências Práticas

### 1. Injeção de Contexto (System Prompt)
*Nesta etapa, o texto do artigo acadêmico e a trava de segurança ("guardrail") foram configurados nas instruções do modelo para limitar o seu escopo de resposta.*
![Configuração do Contexto](1.png)

### 2. Validação e Respostas (Chat)
*O assistente processando o contexto injetado e extraindo as informações solicitadas pelo usuário de forma precisa, validando a técnica de In-Context Learning.*
![Respostas no Chat](2.png)

## 🚀 Insights e Aprendizados
* **Flexibilidade na Nuvem:** O ecossistema de nuvem exige adaptabilidade. Quando um recurso bloqueia por política, explorar soluções como Small Language Models (SLMs) garante a continuidade da aplicação.
* **Context Window (Janela de Contexto):** Injetar dados no prompt é uma solução incrivelmente rápida e eficaz para bases de conhecimento pequenas, servindo como uma alternativa imediata e de baixo custo à criação de um índice vetorial complexo.
* **Engenharia de Prompt Avançada:** Restringir o comportamento do modelo via System Message é fundamental para evitar alucinações em assistentes corporativos ou acadêmicos.