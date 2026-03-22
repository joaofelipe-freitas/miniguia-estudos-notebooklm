# 📓 Miniguia de Estudos: Explorando RAG (Retrieval-Augmented Generation) com NotebookLM

Bem-vindo ao meu repositório do desafio de projeto da DIO: **"Caderno Temático no NotebookLM"**. Este projeto tem como foco o uso da Inteligência Artificial como uma ferramenta de aprendizagem ativa, explorando o conceito de RAG (Retrieval-Augmented Generation).

---

## 🎯 Contexto e Objetivos

**Assunto Escolhido:** Retrieval-Augmented Generation (RAG) e a integração de modelos de linguagem com bases de conhecimento externas.

**Objetivos de Estudo:**
1. Compreender o funcionamento básico da arquitetura RAG.
2. Identificar as vantagens do uso de RAG em relação ao fine-tuning tradicional para atualização de conhecimento.
3. Explorar como o NotebookLM do Google atua como uma aplicação prática de RAG voltada para o usuário final.
4. Criar um material de consulta rápida e eficiente para revisões futuras.

---

## 📚 Curadoria de Fontes

Para alimentar o NotebookLM e obter informações precisas, as seguintes fontes foram selecionadas e carregadas na ferramenta:

1. **[What is Retrieval-Augmented Generation, aka RAG? (IBM) - Artigo]**
   - *Descrição:* Uma visão geral completa sobre o conceito, funcionamento e casos de uso de RAG.
   - *Link:* [IBM - What is RAG?](https://www.ibm.com/topics/retrieval-augmented-generation)
2. **[Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks (Paper Original de Lewis et al., 2020) - PDF]**
   - *Descrição:* O artigo científico fundacional que cunhou o termo RAG, oferecendo aprofundamento técnico.
   - *Link:* [arXiv:2005.11401](https://arxiv.org/abs/2005.11401)
3. **[Guia Prático do NotebookLM (Google Cloud Blog) - Artigo]**
   - *Descrição:* Documentação e exemplos práticos elaborados pelo Google sobre como maximizar o uso do seu próprio assistente baseado em RAG.
   - *Link:* [Google - NotebookLM Blog](https://blog.google/technology/ai/notebooklm-google-ai/)

*(Nota: Os arquivos PDF/Texto extraídos desses links foram upados no meu caderno temático do NotebookLM).*

---

## ⚙️ Engenharia de Prompts e "Cicatrizes"

Nesta etapa, registrei o processo de interação com a IA, as dificuldades encontradas e como ajustei os prompts para respostas mais precisas baseadas exclusivamente nas minhas fontes.

### Teste 1: Compreensão Básica
- **Prompt Inicial:** *"O que é RAG?"*
- **Resposta Obtida (Resumo):** A IA deu uma resposta muito genérica e longa, sem focar nos benefícios práticos que eu queria entender.
- **Troubleshooting (A "Cicatriz"):** Percebi que precisava direcionar a IA para comparar o RAG com algo que eu já conhecia para fixar o conceito.
- **Prompt Refinado:** *"Baseado nos documentos fornecidos, explique o que é RAG em um parágrafo e cite a sua principal vantagem em relação ao treinamento de um modelo do zero (fine-tuning)."*
- **Resultado:** Resposta muito mais cirúrgica, destacando que o RAG busca informações em tempo real e evita a necessidade de retreinar o modelo constantemente (reduzindo alucinações).

### Teste 2: Aprofundamento Técnico
- **Prompt Inicial:** *"Me explique o paper do Lewis et al."*
- **Resposta Obtida (Resumo):** A IA retornou um jargão técnico muito denso e difícil de digerir.
- **Troubleshooting:** Reestruturei o prompt pedindo uma analogia e estruturação em tópicos.
- **Prompt Refinado:** *"Aja como um professor didático de Ciência da Computação. Use os dados do paper de Lewis et al. para explicar a arquitetura RAG (Retriever e Generator) usando uma analogia simples do dia a dia, como alguém indo a uma biblioteca."*
- **Resultado:** A IA comparou o *Retriever* a um bibliotecário que busca o livro certo e o *Generator* ao pesquisador que lê o livro e escreve o relatório. Isso clarificou totalmente o conceito!

---

## 📖 Miniguia de Estudo

Com base nas iterações e no conhecimento consolidado pelo NotebookLM, abaixo está o miniguia final sobre o tema.

### Resumo Estruturado: O Ecossistema RAG

* **O Problema:** LLMs (Large Language Models) padrão são treinados em dados até uma data de corte. Eles não sabem de fatos recentes e podem "alucinar" se questionados sobre informações privadas.
* **A Solução (RAG):** RAG é um framework de IA que melhora a qualidade das respostas de um LLM integrando-o a dados externos e confiáveis.
* **Como Funciona (Dois Passos):**
  1. **Retrieval (Recuperação):** O sistema busca, em uma base de dados externa (seus PDFs, links), os fragmentos de texto mais relevantes para a pergunta do usuário.
  2. **Generation (Geração):** O LLM recebe a sua pergunta original E os fragmentos recuperados para formular uma resposta precisa, informando de onde tirou a informação.
* **NotebookLM na Prática:** O NotebookLM é uma aplicação excelente de RAG. Em vez de usar a internet inteira, ele gera respostas estritamente baseadas (grounded) nos documentos (fontes) que você faz o upload.

### Glossário de Conceitos
| Termo | Definição |
|-------|-----------|
| **LLM** | Large Language Model (Grande Modelo de Linguagem). A "mente" da IA, ex: Gemini. |
| **RAG** | Retrieval-Augmented Generation. Técnica que une a criatividade do LLM à precisão de uma pesquisa em base de dados externa. |
| **Retriever** | O componente do RAG que "pesquisa" os documentos para encontrar os trechos mais relevantes. |
| **Generator** | O componente do RAG que elabora a resposta final com base nos trechos encontrados pelo Retriever. |
| **Alucinação** | Quando a IA responde algo que parece convincente, mas é factualmente incorreto ou não está fundamentado nos dados corretos. O RAG reduz isso drasticamente. |
| **Fine-tuning** | Modificar os pesos internos de um modelo treinando-o com mais dados. Geralmente mais caro e demorado que o RAG. |

### Prompts Reutilizáveis (Cheat Sheet)
Para futuras revisões ou novos documentos no NotebookLM, posso usar estes prompts:
* **Para Resumir Novos Papers:** *"Crie um bullet-point summary das 3 principais contribuições deste artigo científico."*
* **Para Preparação de Provas/Entrevistas:** *"Baseado nestes guias, crie 5 perguntas de múltipla escolha com opções de A a D, e forneça o gabarito comentado ao final."*
* **Para Esclarecer Dúvidas Mapeadas:** *"Há divergências ou contradições sobre o conceito de [CONCEITO X] entre os documentos A e B? Pontue as diferenças."*

---

Feito com 🩵 e Inteligência Artificial.
