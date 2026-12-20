### Cesar Machado · AI Builder

I built **[FormaGraph](https://github.com/ocezao/formagraph)** on top of Excalidraw to design reusable nodes and turn images into editable diagrams.

<a href="https://github.com/ocezao/formagraph/blob/main/docs/benchmarks.md">
  <picture>
    <source media="(max-width: 640px), (min-width: 768px) and (max-width: 960px)" srcset="assets/compact-en.svg">
    <img src="assets/formagraph-en.svg" alt="FormaGraph recovered 73 of 81 reference connections in 21 digital diagrams, 42 of 42 in 15 documents and 19 of 58 in 10 whiteboard photos before manual review.">
  </picture>
</a>

[Screenshots](https://github.com/ocezao/formagraph/blob/main/docs/evidence/README.md) · [Benchmarks](https://github.com/ocezao/formagraph/blob/main/docs/benchmarks.md) · [Samples](https://github.com/ocezao/formagraph/blob/main/samples/README.md)

- **[Multi-agent workflow](https://github.com/ocezao/orquestrador-multiagente)** · Reserves enough model calls to review each rewrite.
- **[Document search (RAG)](https://github.com/ocezao/inteligencia-documental)** · Flags missing citations and invalid source numbers.

![Python, TypeScript, JavaScript, Go, React, FastAPI, PostgreSQL, n8n](assets/stack.svg)

<details>
<summary>Four more projects and test cases</summary>

- **[MCP gateway](https://github.com/ocezao/gateway-de-agentes-ia)** · I use the [same access rules](https://github.com/ocezao/gateway-de-agentes-ia/blob/main/tests/test_discovery_policy.py) for tool discovery and execution.
- **[LLM router](https://github.com/ocezao/roteador-inteligente-de-llms)** · I [track provider attempts](https://github.com/ocezao/roteador-inteligente-de-llms/blob/main/tests/test_availability.py) and [measure cache latency](https://github.com/ocezao/roteador-inteligente-de-llms/blob/main/benchmark.py).
- **[Agent telemetry](https://github.com/ocezao/observabilidade-de-agentes)** · I [mask messages](https://github.com/ocezao/observabilidade-de-agentes/blob/main/cli/internal/cursorhook/privacy_export_test.go) before export while keeping the name of the tool that failed.
- **[Sales automation](https://github.com/ocezao/automacao-comercial-inteligente)** · An [n8n rule](https://github.com/ocezao/automacao-comercial-inteligente/blob/main/demo.cjs) prioritizes WhatsApp inquiries and updates Google Sheets per contact.

**Implementation and tests**

- FormaGraph · [Node editor](https://github.com/ocezao/formagraph/blob/main/studio/src/vector/Designer.tsx) · [Raw import data](https://github.com/ocezao/formagraph/blob/main/docs/evidence/benchmark.json)
- Multi-agent workflow · [Graph](https://github.com/ocezao/orquestrador-multiagente/blob/main/src/pipeline/graph/workflow.py) · [Tests](https://github.com/ocezao/orquestrador-multiagente/blob/main/tests/test_editorial.py) · [Four local scenarios](https://github.com/ocezao/orquestrador-multiagente/blob/main/demo.py) · [CI run](https://github.com/ocezao/orquestrador-multiagente/actions/runs/49121215958)
- Document search · [Citation checks after streaming](https://github.com/ocezao/inteligencia-documental/blob/main/backend/tests/test_references.py)

I adapted these open-source projects with AI assistance. Each repository credits the original work and documents the limits of its tests.

</details>

Open to AI Engineer or AI Builder roles in the Ribeirão Preto area, Brazil (CLT or PJ).<br>[LinkedIn](https://www.linkedin.com/in/cesarmachadoia/) · [Português](README.md)
