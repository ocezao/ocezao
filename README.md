# Cesar Augusto Machado

**AI Builder · Inteligência artificial aplicada, automação e integração de sistemas**

Uso desenvolvimento assistido por IA para integrar agentes, APIs e dados. Meu trabalho começa com uma pergunta de negócio. A partir dela, especifico requisitos, escolho os componentes e testo como o sistema reage a falhas. Meu foco é busca em documentos, automação de processos e operação de modelos de linguagem (LLMOps).

Busco posições de **AI Engineer ou AI Builder** em Ribeirão Preto e região, em regime CLT ou PJ. [Conversar pelo LinkedIn](https://www.linkedin.com/in/cesarmachadoia/)

## Uma decisão de arquitetura

**Vale gerar outro texto se o sistema já não tem orçamento para revisá-lo?**

No [orquestrador multiagente](https://github.com/ocezao/orquestrador-multiagente), defini que redação e revisão precisam caber juntas no orçamento. Com limite de quatro chamadas, o grafo usa três, recebe uma reprovação e encerra sem entregar o rascunho. Com cinco, consegue reescrever e revisar. Se a aprovação humana estiver ativa, uma recusa ainda bloqueia a entrega.

[Código dos quatro cenários](https://github.com/ocezao/orquestrador-multiagente/blob/main/demo.py) · [Ver a decisão no grafo](https://github.com/ocezao/orquestrador-multiagente/blob/main/src/pipeline/graph/workflow.py) · [Conferir a execução no GitHub](https://github.com/ocezao/orquestrador-multiagente/actions/runs/49121215958)

## Portfólio técnico

Mantenho seis adaptações de projetos de código aberto. A tabela destaca minhas intervenções. Cada repositório identifica a origem, preserva o histórico e documenta os limites dos testes.

| Projeto | Minha contribuição | Evidência |
| --- | --- | --- |
| [Inteligência documental](https://github.com/ocezao/inteligencia-documental) | Conferir as citações de uma resposta RAG com os trechos daquele turno, após o último token. | [FastAPI e streaming](https://github.com/ocezao/inteligencia-documental/blob/main/backend/tests/test_references.py) |
| [Orquestrador multiagente](https://github.com/ocezao/orquestrador-multiagente) | Limitar chamadas e exigir aprovação explícita para liberar o texto no modo de revisão humana. | [Testes do LangGraph](https://github.com/ocezao/orquestrador-multiagente/blob/main/tests/test_editorial.py) |
| [Automação comercial](https://github.com/ocezao/automacao-comercial-inteligente) | Qualificar mensagens do WhatsApp em português e atualizar o Google Sheets por remetente. | [Lógica do nó n8n](https://github.com/ocezao/automacao-comercial-inteligente/blob/main/demo.cjs) |
| [Gateway de agentes](https://github.com/ocezao/gateway-de-agentes-ia) | Aplicar as mesmas exclusões na descoberta e na chamada de ferramentas MCP. | [Cliente FastMCP em memória](https://github.com/ocezao/gateway-de-agentes-ia/blob/main/tests/test_discovery_policy.py) |
| [Observabilidade de agentes](https://github.com/ocezao/observabilidade-de-agentes) | Mascarar o conteúdo antes da exportação e manter o nome da ferramenta e o estado da falha. | [Receptor OpenTelemetry em Go](https://github.com/ocezao/observabilidade-de-agentes/blob/main/cli/internal/cursorhook/privacy_export_test.go) |
| [Roteador de LLMs](https://github.com/ocezao/roteador-inteligente-de-llms) | Medir tentativas por provedor, acionar fallback e impedir que respostas inválidas entrem no cache. | [Falhas simuladas](https://github.com/ocezao/roteador-inteligente-de-llms/blob/main/tests/test_availability.py) · [Medição com SQLite](https://github.com/ocezao/roteador-inteligente-de-llms/blob/main/benchmark.py) |

As demonstrações automatizadas usam dados sintéticos e serviços locais ou simulados. Os resultados descrevem esses cenários de teste. A avaliação de qualidade dos modelos, custos comerciais e comportamento sob carga exige ensaios próprios.
