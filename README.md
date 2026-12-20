# Cesar Augusto Machado

**AI Builder** · IA aplicada, automação e integração de sistemas

Desenvolvo agentes e APIs com apoio de IA. Trabalho com busca em documentos (RAG) e operação de modelos de linguagem (LLMOps). Testo o que acontece quando um provedor falha, uma citação aponta para um trecho inexistente ou o orçamento de chamadas acaba.

Busco posições de **AI Engineer ou AI Builder** em Ribeirão Preto e região (CLT ou PJ). [LinkedIn](https://www.linkedin.com/in/cesarmachadoia/)

<p>
  <img src="assets/linguagens.svg" alt="Linguagem principal dos sete projetos segundo o GitHub. Python em 3, TypeScript em 2, JavaScript em 1 e Go em 1.">
  <img src="assets/tecnologias.svg" alt="Tecnologias que uso nos projetos. React, Next.js, FastAPI, PostgreSQL, LangGraph, MCP, n8n e OpenTelemetry.">
</p>

## Projetos de código aberto

Mantenho sete adaptações. Em cada repositório, documento o projeto de origem, as mudanças que fiz e os limites dos testes.

- **[FormaGraph](https://github.com/ocezao/formagraph)** · Parti do Excalidraw para criar um [editor de nós](https://github.com/ocezao/formagraph/blob/main/studio/src/vector/Designer.tsx) reutilizáveis e converter [imagens em diagramas](https://github.com/ocezao/formagraph/blob/main/docs/benchmarks.md) editáveis.
- **[Inteligência documental](https://github.com/ocezao/inteligencia-documental)** · Adicionei a [validação dos índices das citações](https://github.com/ocezao/inteligencia-documental/blob/main/backend/tests/test_references.py) ao fim de cada resposta em streaming.
- **[Orquestrador multiagente](https://github.com/ocezao/orquestrador-multiagente)** · Limitei as chamadas ao modelo e adicionei uma etapa opcional de [aprovação humana](https://github.com/ocezao/orquestrador-multiagente/blob/main/tests/test_editorial.py).
- **[Automação comercial](https://github.com/ocezao/automacao-comercial-inteligente)** · Criei uma [regra no n8n](https://github.com/ocezao/automacao-comercial-inteligente/blob/main/demo.cjs) que prioriza mensagens do WhatsApp e atualiza o Google Sheets por contato.
- **[Gateway de agentes](https://github.com/ocezao/gateway-de-agentes-ia)** · Unifiquei as [regras de acesso](https://github.com/ocezao/gateway-de-agentes-ia/blob/main/tests/test_discovery_policy.py) para listar e executar ferramentas MCP.
- **[Observabilidade de agentes](https://github.com/ocezao/observabilidade-de-agentes)** · [Ocultei o conteúdo das mensagens](https://github.com/ocezao/observabilidade-de-agentes/blob/main/cli/internal/cursorhook/privacy_export_test.go) antes da exportação via OpenTelemetry, mantendo o registro da ferramenta que falhou.
- **[Roteador de LLMs](https://github.com/ocezao/roteador-inteligente-de-llms)** · Registrei as [tentativas por provedor](https://github.com/ocezao/roteador-inteligente-de-llms/blob/main/tests/test_availability.py), bloqueei respostas inválidas e medi a [latência do cache](https://github.com/ocezao/roteador-inteligente-de-llms/blob/main/benchmark.py).

## Por que o agente para na terceira chamada?

Na demonstração do [orquestrador](https://github.com/ocezao/orquestrador-multiagente/blob/main/src/pipeline/graph/workflow.py), o primeiro rascunho diz “Em breve”. A revisão pede um prazo. O agente precisa de **mais duas chamadas** ao modelo, uma para reescrever e outra para revisar.

![Com limite de quatro chamadas, o agente usa três e para na primeira reprovação. Com cinco, reescreve o texto e passa pela segunda revisão.](assets/revisao.svg)

Com limite de quatro, o fluxo termina sem entregar o rascunho. Com cinco, a segunda revisão aprova a frase “O prazo é de dez dias”. Se a aprovação humana estiver ativa, uma recusa ainda bloqueia a entrega.

[Reproduzir os quatro cenários](https://github.com/ocezao/orquestrador-multiagente/blob/main/demo.py) · [Ver a execução no GitHub Actions](https://github.com/ocezao/orquestrador-multiagente/actions/runs/49121215958)

Usei um modelo local com respostas fixas para testar as decisões do fluxo. Qualidade das respostas, custos reais e desempenho sob carga exigem avaliações próprias.
