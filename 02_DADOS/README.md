# Frente de dados

| Pasta | Conteúdo |
|---|---|
| `taxonomia/` | Taxonomia de defeitos (códigos, definição, exemplo, base normativa) — versionada |
| `demandas/piloto/` | Demandas usadas só na fase exploratória (não entram na análise final) |
| `demandas/oficial/` | Demandas do experimento confirmatório |
| `gabarito/` | Gabarito R1 (autor) e R2 (avaliador independente), defeitos injetados por demanda |
| `concordancia/` | Cálculo de Kappa R1×R2 e resolução de divergências |

Regra: cada demanda tem um ID estável (ex.: `HU-001`, `BUG-001`) e o gabarito registra, para cada uma, os defeitos presentes e o estado esperado (Prosseguir | Prosseguir com Ressalvas | Revisão Obrigatória).
