# Análise de conformidade com interface de LLM

> Notebooks que usam um modelo de linguagem como interface para encontrar e explicar anomalias em processos de negócio.

## O que dá para fazer

- Detectar anomalias semânticas em um log de eventos com o xSemAD, por tipo de restrição, como Init, End, Precedence, Response, Succession, Co-Existence e Choice.
- Perguntar em português: o modelo de linguagem escolhe a análise e chama a ferramenta.
- Usar um agente que combina a detecção de anomalias com código Python sobre o log e responde em linguagem simples.

Os três notebooks mostram essa evolução, na ordem: análise com xSemAD, perguntas e respostas e, por fim, o agente.

## Como foi feito

- Python, com pm4py, pandas, PyTorch, Transformers e LangChain.
- Gemini como modelo de linguagem, em um agente no padrão ReAct.
- Log de exemplo com autorizações e reembolsos de viagens internacionais de uma organização.
- O modelo pré-treinado do xSemAD não está incluído no repositório.

## Contexto

Projeto da disciplina IF691, em 2025.

[Ver o código no GitHub](https://github.com/JDaniloC/Projeto-IF691-2025)
