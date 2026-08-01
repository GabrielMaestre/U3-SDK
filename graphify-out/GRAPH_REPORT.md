# Graph Report - DOCS  (2026-07-31)

## Corpus Check
- Corpus is ~27,294 words - fits in a single context window. You may not need a graph.

## Summary
- 32 nodes · 29 edges · 7 communities (5 shown, 2 thin omitted)
- Extraction: 79% EXTRACTED · 21% INFERRED · 0% AMBIGUOUS · INFERRED: 6 edges (avg confidence: 0.85)
- Token cost: 0 input · 0 output

## Community Hubs (Navigation)
- Relev?ncia de Mundo e Servidor
- Terrain e Renderiza??o
- Programa e Backlog
- Profiling e Valida??o
- Streaming de Assets
- Invent?rio Administrativo
- Compet?ncias T?cnicas

## God Nodes (most connected - your core abstractions)
1. `Plano de Modernização U3 SDK` - 5 edges
2. `LDM Rocket Contexto de Integração` - 3 edges
3. `Testes de Performance e Stress` - 3 edges
4. `Manifesto de Assets por Sessão` - 3 edges
5. `Estudo de Mesh e Terrain` - 2 edges
6. `Resumo de Agressores de Performance` - 2 edges
7. `Verificação Server-Side` - 2 edges
8. `Backlog de Melhorias` - 2 edges
9. `Top 50 Agressores de Performance` - 2 edges
10. `Unity MCP Local` - 2 edges

## Surprising Connections (you probably didn't know these)
- `Plano de Modernização U3 SDK` --references--> `Top 50 Agressores de Performance`  [EXTRACTED]
  README.md → TOPLAG.md
- `Manifesto de Assets por Sessão` --conceptually_related_to--> `Compatibilidade Dedicated Release`  [INFERRED]
  ASSET_RESIDENCY_STREAMING.md → SERVER_SIDE.md
- `Plano de Modernização U3 SDK` --references--> `Testes de Performance e Stress`  [EXTRACTED]
  README.md → PERFORMANCE_TESTING.md
- `Plano de Modernização U3 SDK` --references--> `Backlog de Melhorias`  [EXTRACTED]
  README.md → TODO.md
- `Plano de Modernização U3 SDK` --references--> `Unity MCP Local`  [EXTRACTED]
  README.md → UNITY_MCP.md

## Hyperedges (group relationships)
- **Fluxo de Otimização Orientado por Evidência** — docs_claude_sugestoes_performance_2026_07_17_evidence_first_optimization, docs_performance_testing_reproducible_profiling, docs_toplag_measured_performance_ranking [EXTRACTED 1.00]
- **Escalabilidade Segura de Mundo e Servidor** — docs_ldm_spatial_relevance, docs_render_culling_observations_2026_07_20_visual_subcells, docs_server_side_dedicated_release_compatibility [INFERRED 0.85]
- **Ciclo Seguro de Assets e Memória** — docs_asset_residency_streaming_session_manifest, docs_toplag_measured_performance_ranking, docs_performance_testing_reproducible_profiling [INFERRED 0.85]

## Communities (7 total, 2 thin omitted)

### Community 0 - "Relev?ncia de Mundo e Servidor"
Cohesion: 0.29
Nodes (7): LDM Rocket Contexto de Integração, Relevância Espacial Compartilhada, Índice SteamNetworkingSockets por Conexão, Observações de Renderização e Granularidade, Subcélulas Visuais Client-Side, Compatibilidade Dedicated Release, Verificação Server-Side

### Community 1 - "Terrain e Renderiza??o"
Cohesion: 0.33
Nodes (6): Estudo de Mesh e Terrain, LOD Nativo de Terrain Distante, Instancing Seletivo, Resumo de Agressores de Performance, Gargalo de Submissão de Render CPU, Custo de Scripts e Ticks

### Community 2 - "Programa e Backlog"
Cohesion: 0.40
Nodes (6): Plano de Modernização U3 SDK, Programa de Modernização Unturned, Backlog de Melhorias, Backlog Priorizado de Otimização, Unity MCP Local, Bridge MCP Local do Unity Editor

### Community 3 - "Profiling e Valida??o"
Cohesion: 0.40
Nodes (5): Sugestões de Performance 2026-07-17, Otimização Baseada em Evidência, Testes de Performance e Stress, Profiling Standalone Reproduzível, Validação de Migração Unity 6.3

### Community 4 - "Streaming de Assets"
Cohesion: 0.50
Nodes (4): Asset Residency Streaming, Manifesto de Assets por Sessão, Top 50 Agressores de Performance, Ranking de Agressores Medidos

## Knowledge Gaps
- **12 isolated node(s):** `Inventário Administrativo`, `Asset Residency Streaming`, `Sugestões de Performance 2026-07-17`, `Observações de Renderização e Granularidade`, `Skills Necessárias` (+7 more)
  These have ≤1 connection - possible missing edges or undocumented components.
- **2 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `Plano de Modernização U3 SDK` connect `Programa e Backlog` to `Profiling e Valida??o`, `Streaming de Assets`?**
  _High betweenness centrality (0.304) - this node is a cross-community bridge._
- **Why does `Manifesto de Assets por Sessão` connect `Streaming de Assets` to `Relev?ncia de Mundo e Servidor`?**
  _High betweenness centrality (0.239) - this node is a cross-community bridge._
- **Why does `Top 50 Agressores de Performance` connect `Streaming de Assets` to `Programa e Backlog`?**
  _High betweenness centrality (0.237) - this node is a cross-community bridge._
- **Are the 2 inferred relationships involving `Manifesto de Assets por Sessão` (e.g. with `Compatibilidade Dedicated Release` and `Ranking de Agressores Medidos`) actually correct?**
  _`Manifesto de Assets por Sessão` has 2 INFERRED edges - model-reasoned connections that need verification._
- **What connects `Inventário Administrativo`, `Asset Residency Streaming`, `Sugestões de Performance 2026-07-17` to the rest of the system?**
  _12 weakly-connected nodes found - possible documentation gaps or missing edges._