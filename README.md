### Cesar Machado · AI Builder

Criei o **[FormaGraph](https://github.com/ocezao/formagraph)** a partir do Excalidraw para desenhar nós reutilizáveis e transformar imagens em diagramas editáveis.

<a href="https://github.com/ocezao/formagraph/blob/main/docs/benchmarks.md">
  <picture>
    <source media="(max-width: 640px), (min-width: 768px) and (max-width: 960px)" srcset="assets/compact.svg">
    <img src="assets/formagraph.svg" alt="Antes da revisão manual, o FormaGraph recuperou 73 de 81 conexões em 21 diagramas digitais, 42 de 42 em 15 documentos e 19 de 58 em dez fotos de quadros.">
  </picture>
</a>

[Ver o editor](https://github.com/ocezao/formagraph/blob/main/docs/evidence/README.md) · [Testes](https://github.com/ocezao/formagraph/blob/main/docs/benchmarks.md) · [Exemplos](https://github.com/ocezao/formagraph/blob/main/samples/README.md)

- **[Orquestrador multiagente](https://github.com/ocezao/orquestrador-multiagente)** · Só reescreve se puder revisar o novo texto.
- **[Busca em documentos (RAG)](https://github.com/ocezao/inteligencia-documental)** · Sinaliza citações ausentes e índices inválidos.

![Python, TypeScript, JavaScript, Go, React, FastAPI, PostgreSQL, n8n](assets/stack.svg)

<details>
<summary>Mais 4 projetos e testes</summary>

- **[Gateway MCP](https://github.com/ocezao/gateway-de-agentes-ia)** · Apliquei as [mesmas permissões](https://github.com/ocezao/gateway-de-agentes-ia/blob/main/tests/test_discovery_policy.py) ao listar e executar ferramentas.
- **[Roteador de LLMs](https://github.com/ocezao/roteador-inteligente-de-llms)** · Registrei as [tentativas por provedor](https://github.com/ocezao/roteador-inteligente-de-llms/blob/main/tests/test_availability.py) e medi a [latência do cache](https://github.com/ocezao/roteador-inteligente-de-llms/blob/main/benchmark.py).
- **[Telemetria de agentes](https://github.com/ocezao/observabilidade-de-agentes)** · [Ocultei as mensagens](https://github.com/ocezao/observabilidade-de-agentes/blob/main/cli/internal/cursorhook/privacy_export_test.go) antes da exportação, preservando o nome da ferramenta que falhou.
- **[Automação comercial](https://github.com/ocezao/automacao-comercial-inteligente)** · Uma [regra no n8n](https://github.com/ocezao/automacao-comercial-inteligente/blob/main/demo.cjs) prioriza contatos do WhatsApp e atualiza o Google Sheets.

**Código e testes**

- FormaGraph · [Editor de nós](https://github.com/ocezao/formagraph/blob/main/studio/src/vector/Designer.tsx) · [Dados da importação](https://github.com/ocezao/formagraph/blob/main/docs/evidence/benchmark.json)
- Orquestrador · [Grafo](https://github.com/ocezao/orquestrador-multiagente/blob/main/src/pipeline/graph/workflow.py) · [Testes](https://github.com/ocezao/orquestrador-multiagente/blob/main/tests/test_editorial.py) · [Quatro cenários locais](https://github.com/ocezao/orquestrador-multiagente/blob/main/demo.py) · [Execução](https://github.com/ocezao/orquestrador-multiagente/actions/runs/49121215958)
- Busca em documentos · [Validação das citações após o último token](https://github.com/ocezao/inteligencia-documental/blob/main/backend/tests/test_references.py)

Desenvolvi essas adaptações com apoio de IA. Cada repositório identifica o projeto de origem e os limites dos testes.

</details>

Busco vagas de AI Engineer ou AI Builder em Ribeirão Preto e região (CLT ou PJ).<br>[LinkedIn](https://www.linkedin.com/in/cesarmachadoia/) · [English](README.en.md)
