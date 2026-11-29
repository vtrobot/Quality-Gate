# Frente de desenvolvimento

| Pasta | Conteúdo |
|---|---|
| `src/verificador/` | Condição D e controles determinísticos (regras, validação de schema, verificação de evidência) — código próprio |
| `src/agregacao/` | Voto majoritário e regra de desempate |
| `prompts/` | Texto integral de cada prompt, versionado (A, agentes de B/C) |
| `n8n/` | Fluxos exportados (.json) de cada condição |
| `testes/` | Testes automatizados dos componentes |
| `experimentos/` | Saídas brutas de cada execução (uma subpasta por EXEC-NNN; não editar) |
| `analise/` | Scripts Python de métricas e testes estatísticos, notebooks e figuras |

Toda execução registra: ID da demanda, condição, nº da execução, modelo/versão, parâmetros, saída bruta, estado final, tempo e custo.
