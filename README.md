# Projeto Final — Quality Gate de Definition of Ready com IA Generativa

Organização do TCC em três frentes. Regra central: **toda atividade técnica gera um registro que pode ser aproveitado no artigo.**

| Pasta | Conteúdo |
|---|---|
| `00_GESTAO/` | Diário de pesquisa, modelos de registro, controle de versões do protocolo |
| `01_ACADEMICA/` | Referências, fichamentos e rascunhos de cada seção do artigo |
| `02_DADOS/` | Taxonomia de defeitos, demandas (piloto e oficial), gabarito e concordância R1×R2 |
| `03_DESENVOLVIMENTO/` | Código, fluxos do n8n, prompts, testes, execuções e scripts de análise |
| `04_REGISTROS/` | Decisões, fichas de componentes, logs de execução e ameaças à validade |
| `entregas/` | Versões entregues à UNINTER (.docx) |
| `MATERIAL/`, `proposta/`, `ARTIGOS/` | Material da disciplina, proposta e artigos de referência (PDFs) |

## Os quatro registros e onde cada um entra no artigo

| Quando | Registro | Pasta | Seção do artigo |
|---|---|---|---|
| Tomamos uma decisão de projeto ou de método | `DEC-NNN` | `04_REGISTROS/decisoes/` | 3 Metodologia |
| Implementamos um agente, regra ou validador | `COMP-NNN` | `04_REGISTROS/componentes/` | 3 Metodologia / apêndice |
| Executamos um teste, piloto ou experimento | `EXEC-NNN` | `04_REGISTROS/execucoes/` | 4 Resultados |
| Encontramos uma limitação ou risco | linha em `AMEACAS.md` | `04_REGISTROS/` | 4/5 Ameaças à validade |

Modelos prontos em `00_GESTAO/modelos/`. Copie o modelo, renomeie com o próximo número e preencha.

## Fase exploratória × fase confirmatória

- **Exploratória (piloto):** prompts, regras e limiares podem ser ajustados usando apenas as demandas de `02_DADOS/demandas/piloto/`.
- **Congelamento do protocolo:** registrado em `00_GESTAO/PROTOCOLO_CONGELADO.md` e em um commit com tag (`protocolo-v1`).
- **Confirmatória (experimento oficial):** nada é ajustado depois do congelamento. As demandas do piloto não entram na análise final. Qualquer desvio vira registro `DEC` e linha em `AMEACAS.md`.

## Regra das referências

Nenhuma referência entra no artigo sem que o trecho que sustenta a frase tenha sido lido e anotado em `01_ACADEMICA/referencias/REFERENCIAS.md` (status **Verificada**).

## Versionamento

Recomendado: `git init` nesta pasta e commits pequenos, com mensagem que cite o registro (ex.: `COMP-003 verificador de evidência`). PDFs de terceiros e chaves de API ficam fora do repositório (ver `.gitignore`).
