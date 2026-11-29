# Definição de tema de TCC — Engenharia de Software / QA com IA

Data da pesquisa: 18/10/2026. Busca web feita nesta sessão (ferramenta de busca, não acesso direto a IEEE/ACM/Springer com login).

**Convenção de rótulos:** **[V]** = verificado em fonte acessada nesta sessão · **[I]** = minha interpretação · **[H]** = hipótese que você precisa investigar. Não incluí autores, DOIs ou números que não apareceram nas fontes. Onde faltou o autor, cito só título e URL; complete a referência na base oficial antes de submeter.

**Limitação importante:** a busca foi ampla, mas não exaustiva. Para o Tema C não encontrei, nesta rodada, um artigo específico de LLM aplicado a priorização de regressão; isso **não prova** que não exista. Está listado como pendência na seção 2.4.

---

## 1. Resumo executivo

- Os três temas preliminares têm literatura ativa. Nenhum é virgem; a contribuição não pode ser "usar um LLM".
- **Tema A (requisitos):** há dataset público (PURE) e métricas claras, mas a evidência recente mostra LLMs com **precisão baixa (~50–59%)** e muitos falsos positivos [V], e a referência confiável exige anotação humana cara [I].
- **Tema B (diagnóstico de falhas):** a classificação de flaky tests já é um campo maduro (Flakify, FlakyCat, Q-Flakify, NeuroFlake) [V]. A lacuna mais defensável está na **triagem de falhas de CI em categorias acionáveis para QA, com evidência rastreável e abstenção** — área com benchmarks muito recentes e pequenos [V].
- **Tema C (priorização):** métrica objetiva (APFD) e dataset conhecido (RTPTorrent), mas o dataset tem problema sério de reprodutibilidade de código [V], e heurísticas baseadas em histórico são baselines fortes [I].
- **Recomendação:** Tema B **reformulado** (seção 6). Segunda opção: Tema A restrito a ambiguidade/inconsistência com anotação própria. Terceira: Tema C.

---

## 2. Resultados da pesquisa bibliográfica

### 2.1 Tema A — requisitos

| Achado | Fonte |
|---|---|
| Revisão sintetizou 26 estudos revisados por pares (2019–2025) sobre qualidade de requisitos com IA, com guinada para LLMs desde 2023 | arXiv 2608.21298 [V] |
| Estudos avaliaram GPT-4 em ambiguidade, inconsistência e incompletude; evidência preliminar, conjuntos pequenos | mesma fonte [V] |
| Estudo industrial de detecção/explicação de ambiguidade com GPT-4-Turbo | citado em arXiv 2608.21298 [V] |
| Detecção automática com precisão média 59% e recall 82%, com alta variação | ResearchGate (Context-aware LLMs for ambiguity detection) [V] |
| Benchmark Orchid (1.304 tarefas, 4 tipos de ambiguidade): precisão de detecção fica em torno de 50%, modelos tendem a super-detectar | arXiv 2604.21505 [V] |
| NLI atingiu F1 > 80% e superou ChatGPT em defeitos de requisitos; encoders especializados superaram GPT-3.5/4 na resolução de ambiguidade pronominal | revisão de trabalhos relacionados em arXiv 2609.03230 [V] |
| PURE: 79 documentos públicos, 34.268 sentenças, sem anotação de ambiguidade pronta | Ferrari, Spagnolo, Gnesi, IEEE RE 2017; Zenodo [V] |
| Título "Human-AI Collaboration in RE: Evidence of the Negative Effect of LLMs on Requirements Inspection" sugere risco de efeito negativo do LLM sobre inspetores humanos | arXiv 2608.21298 (somente título lido) [V para o título; conteúdo [H]] |

**Risco de saturação [I]:** alto. Detecção de ambiguidade com LLM é tema recorrente em RE 2024–2026.
**Lacuna [I/H]:** avaliar se o assistente **muda a decisão de um QA** (efeito de ancoragem, falsos alarmes) em vez de só medir F1 do modelo.

### 2.2 Tema B — diagnóstico de falhas

| Achado | Fonte |
|---|---|
| iDFlakies: 422 flaky tests (50,5% order-dependent); FlakeFlagger subiu precisão de 11% para 60% | NSF PAR [V] |
| Flakify: F1 de 79%/73% no FlakeFlagger e 98%/89% no IDoFT; FlakyFix classifica em 13 categorias de correção | Tese de Sakina Fatima, Univ. de Ottawa [V] |
| Q-Flakify (LLM quantizado) usa 369 testes flaky rotulados em categorias de causa raiz | Rahman et al., ICST 2024 (autoria completa a confirmar) [V] |
| NeuroFlake: classificação multiclasse de flaky tests; afirma que nenhum trabalho prévio trata conjuntamente multiclasse, desbalanceamento real e robustez a perturbações sintáticas | arXiv 2605.11482 [V] |
| HyTri: triagem de falhas de CI com raciocínio LLM + atribuição de mudança, benchmark MFCI | DOI 10.1145/3832783.3837467 [V] |
| LogDx-CI: 35 falhas reais do GitHub Actions, 8 categorias; **ground truth rascunhado por IA e verificado por um único autor**; mediana de 5 mil linhas por log | arXiv 2605.28876 [V] |
| Em um proxy de 212 casos, classificação de tipo de falha (build/test etc.) chegou a Macro-F1 = 1,0; previsão de padrão de reparo ficou em 0,796 | ResearchGate (LLM-Driven CI Failure Diagnosis...) [V]; é conjunto próprio, não o benchmark original |
| Testes gerados por LLM para SGBDs: causa mais comum de flakiness foi coleção não ordenada (72 de 115 flaky tests) | arXiv 2601.08998; DOI 10.1145/3786583.3786919 [V] |
| Há muitas ferramentas open source/hobby de triagem com LLM (ci-triage, Faultline, Failscope), mas **sem avaliação científica** | GitHub/PyPI [V] |

**Risco de saturação [I]:** alto para classificação de flaky tests; **médio** para triagem de falhas de CI em categorias de QA.
**Lacuna [I/H]:** (1) categorias coarse são fáceis (F1 ≈ 1,0), então a dificuldade real está em separar *bug de produto × flaky × infraestrutura × defeito do teste*; (2) ground truth humano com concordância medida é raro; (3) ninguém, nas fontes vistas, avalia **abstenção/calibração** e **fidelidade da evidência citada** ao log.

### 2.3 Tema C — priorização de regressão

| Achado | Fonte |
|---|---|
| RTPTorrent: 20 projetos Java, ~100 mil builds, TravisCI | Mattis, Rein, Dürsch, Hirschfeld, MSR 2020 [V] |
| De ~100 mil builds do RTPTorrent, só ~3 mil ainda estavam recuperáveis no TravisCI; no outro dataset de 2020, mais da metade dos commits sumiu do GitHub | ResearchGate (IR-based TCP) [V] |
| LRTS: novo dataset com suítes de execução longa (TSRs ≥ 18× maiores em duração que os demais) | Cheng, Wang, Jabbarvand, Marinov, ISSTA 2024; DOI 10.1145/3650212.3680307 [V] |
| Revisão sistemática com TCPFramework sobre RTPTorrent | Chojnacki & Madeyski, arXiv 2603.00183 [V] |
| Dynamic TCP com probabilidade condicional em 3 datasets industriais | arXiv 2402.02925 [V] |
| Estudo comparativo de ML para TCP em CI | arXiv 2204.10899 [V] |
| Revisão sistemática de ML para seleção/priorização | Empirical Software Engineering, DOI 10.1007/s10664-021-10066-6 [V; autores a completar] |

**Risco de saturação [I]:** alto para ML clássico; **não verificado** para LLM em TCP.
**Lacuna [H]:** LLM usando diff + criticidade como sinal adicional ao histórico. Mas baselines de histórico são fortes e o ganho de um LLM é incerto.

### 2.4 Pendências de busca (faça você, 1–2 horas)
1. Google Scholar: `"large language model" "test case prioritization"` 2024–2026.
2. Google Scholar: `"test failure triage" OR "CI failure classification" LLM 2025 2026`.
3. IEEE/ACM: `requirements ambiguity LLM human study` (para o tema A).
4. Confirmar autores e DOI de todas as entradas marcadas "a completar".
5. Verificar se HyTri e os arXiv 26xx foram revisados por pares (hoje tratar arXiv como preprint).

---

## 3. Matriz comparativa (notas 1–5; para risco, 5 = **menor** risco)

| # | Proposta | Relev. acad. | Relev. QA | Orig. | Viab. protótipo | Dados | Mensurabilidade | Referências | Risco (5=baixo) | Soma |
|---|---|---|---|---|---|---|---|---|---|---|
| A | Defeitos em requisitos (PURE + anotação própria) | 4 | 4 | 3 | 4 | 3 | 3 | 5 | 3 | 29 |
| B1 | Classificar causa de flaky tests (código) | 3 | 4 | 2 | 4 | 5 | 5 | 5 | 4 | 32 |
| **B2** | **Triagem de falhas de CI (bug/flaky/infra/teste) com evidência e abstenção** | **4** | **5** | **4** | **4** | **3** | **4** | **3** | **3** | **30** |
| C | Priorização de regressão com LLM + histórico | 4 | 4 | 3 | 3 | 2 | 5 | 4 | 2 | 27 |
| D | Qualidade de testes gerados por LLM via mutação/flakiness | 4 | 4 | 3 | 4 | 4 | 5 | 3 | 3 | 30 |
| E | Rastreabilidade requisito→teste (lacunas de cobertura) | 3 | 4 | 3 | 3 | 2 | 3 | 2 | 2 | 22 |

**Justificativas e incertezas**
- **B1 tem a maior soma, mas não é a escolha:** dados (IDoFT/FlakeFlagger) e métricas são fáceis, e justamente por isso é onde a originalidade é menor (Flakify, Q-Flakify, NeuroFlake já ocupam o espaço) [V]. Originalidade nota 2.
- **B2:** dados são a incerteza principal: você precisa montar e rotular um corpus. Nota 3 em dados e referências reflete isso. Sobe para 4 se você achar um corpus já rotulado.
- **C:** nota 2 em dados porque o RTPTorrent perdeu a maior parte do código recuperável [V]; abordagens baseadas em mudança exigem repositórios vivos.
- **D e E:** notas baseadas em conhecimento geral; **não pesquisei** essas literaturas nesta sessão [H]. Tratar como provisórias.
- Notas são julgamento meu [I], não medidas.

---

## 4. Detalhamento das três melhores propostas

### 4.1 B2 — Triagem de falhas de CI com evidência rastreável e abstenção

1. **Título provisório:** *Triagem Assistida por IA de Falhas em Pipelines de CI: Classificação Acionável com Evidência Rastreável e Abstenção*
2. **Problema:** QA gasta tempo decidindo se uma falha é bug de produto, teste flaky, problema de infraestrutura ou defeito do teste.
3. **Pergunta de pesquisa:** Em que medida um pipeline híbrido (regras + redução de log + LLM com citação de evidência e opção de abster-se) classifica falhas de CI em categorias acionáveis melhor do que baselines sem LLM e LLM puro?
4. **Hipóteses [H]:** H1: o híbrido supera TF-IDF+classificador em F1 macro nas categorias difíceis. H2: a abstenção reduz erros confiantes à custa de cobertura. H3: citações de evidência são majoritariamente fiéis ao log.
5. **Objetivo geral:** projetar e avaliar um protótipo de triagem de falhas de CI.
6. **Específicos:** construir corpus rotulado; implementar 4 configurações; medir F1 macro, calibração e fidelidade da evidência; analisar erros.
7. **Justificativa:** problema diário de QA; categorias coarse já são resolvidas (F1=1,0 no proxy [V]), então o valor está nas distinções finas.
8. **Estado da arte:** HyTri, LogDx-CI, pipelines de flaky classification [V].
9. **Lacuna [I/H]:** ground truth com concordância humana medida, abstenção, fidelidade de evidência. LogDx-CI usa ground truth rascunhado por IA [V], o que é uma fragilidade que você pode endereçar com rotulagem humana dupla.
10–11. **Protótipo/escopo:** CLI em Python que recebe log + metadados, reduz o log (Drain/regex), classifica em 4–5 classes, devolve justificativa com trechos do log e opção "indeterminado". Fora do escopo: reparo automático, integração com Jira, UI.
12. **Arquitetura:** coleta (GitHub API) → pré-processamento/redução → extração de assinatura → classificador (regras | TF-IDF+LR | LLM zero-shot | LLM+evidência+abstenção) → relatório JSON.
13. **Tecnologias:** Python, scikit-learn, Drain3, um LLM via API de baixo custo e um modelo local (Ollama) para reprodutibilidade.
14. **Metodologia:** experimento controlado offline, mesmas entradas para todas as configurações.
15. **Variáveis:** independentes: configuração, modelo, redução de log (sim/não). Dependentes: F1 macro, precisão/recall por classe, taxa de abstenção, custo, fidelidade da evidência.
16. **Métricas:** P = TP/(TP+FP); R = TP/(TP+FN); F1 = 2PR/(P+R); macro = média das classes. Cobertura = respondidos/total; risco = erros entre respondidos. Fidelidade = citações cujo trecho existe literalmente no log / total de citações. Custo = tokens × preço. Concordância de rotulagem = κ de Cohen.
17. **Dados:** falhas reais de GitHub Actions de repositórios abertos (usar execuções com re-run que passou para ajudar a identificar flaky); LCA-CI-Builds-Repair (JetBrains) como fonte complementar [citada em fonte secundária; verificar]. Alvo: 150–300 casos.
18. **Referência confiável:** dois rotuladores (você + um colega QA), κ ≥ 0,6 como meta [H], conciliação dos desacordos, protocolo de rotulagem escrito. Rotular **sem** ver a saída do LLM.
19. **Baselines:** regras/regex; TF-IDF + regressão logística; LLM zero-shot sem redução; (opcional) HyTri se código disponível.
20. **Análise:** IC por bootstrap, McNemar entre pares de configurações, análise qualitativa de erros por classe.
21. **Ameaças:** corpus pequeno e viés de seleção (repos populares, Python/Java); rotulagem subjetiva; contaminação (o LLM pode ter visto esses logs); logs que somem; resultados específicos do modelo/versão.
22. **Cronograma:** seção 10.
23. **Riscos:** corpus insuficiente; κ baixo; custo de API. Mitigação: tamanho mínimo viável de 100 casos; modelo local.
24. **Referências:** seção 11.

### 4.2 A — Qualidade de requisitos com IA (versão restrita)

1. **Título:** *Detecção de Ambiguidades e Contradições em Requisitos com LLM: Avaliação de Falsos Alarmes e Efeito sobre a Revisão do QA*
2. **Pergunta:** Com que precisão e custo um LLM detecta ambiguidade/contradição em requisitos, e a precisão baixa (~50% [V]) pode ser mitigada por verificação em duas etapas?
3. **Dados:** subconjunto da PURE (79 docs [V]) com **anotação própria** de ~300–500 requisitos; ou injeção sistemática de defeitos (como feito com NASA JWST [V]).
4. **Baselines:** lista de palavras fracas/regras, BERT afinado (se houver tempo), LLM zero-shot e few-shot.
5. **Métricas:** P/R/F1 por tipo de defeito, taxa de falso positivo, κ entre anotadores, tempo de revisão.
6. **Ameaças:** defeitos injetados ≠ defeitos reais; anotação subjetiva; viés de ancoragem.
7. **Observação:** o título citado em arXiv 2608.21298 sugere efeito negativo do LLM em inspeção humana; vale ler o conteúdo antes de decidir [H].
8. **Risco principal:** saturação do tema e custo da anotação.

### 4.3 C — Priorização de regressão (versão restrita)

1. **Título:** *Priorização de Testes de Regressão em CI: LLM como Sinal Complementar ao Histórico de Falhas*
2. **Pergunta:** Um sinal semântico (diff, mensagens de commit) obtido via LLM melhora o APFD em relação a heurísticas de histórico?
3. **Dados:** RTPTorrent (metadados e resultados disponíveis) [V]; **atenção:** código só recuperável para uma pequena fração [V]. Alternativa: LRTS [V]. Antes de decidir, verifique quantos builds você consegue reconstruir.
4. **Métricas:** APFD = 1 − (ΣTF_i)/(n·m) + 1/(2n), onde TF_i é a posição do primeiro teste que revela a falha i, n = nº de testes, m = nº de falhas; tempo até a primeira falha.
5. **Baselines:** aleatório, histórico (falhas recentes), ordenação por tempo, gradient boosting (como em Cheng et al. [V]).
6. **Risco principal:** baseline de histórico forte; resultado pode ser nulo [I]. Resultado nulo bem documentado é publicável em TCC, mas decepciona.

---

## 5. Comparação de riscos, custos e dificuldades

| | B2 triagem CI | A requisitos | C priorização |
|---|---|---|---|
| Custo financeiro | Baixo (modelo local possível) | Baixo | Baixo–médio (muitas inferências) |
| Principal gargalo | Montar e rotular corpus | Anotação humana | Reconstruir dados/código |
| Risco de resultado nulo | Médio | Médio | **Alto** |
| Risco de saturação | Médio | **Alto** | Alto |
| Mensurabilidade | Boa (F1, κ) | Boa, mas dependente de anotação | **Muito boa** (APFD) |
| Utilidade imediata p/ QA | **Alta** | Alta | Média |

---

## 6. Recomendação

**Tema B2, reformulado como triagem de falhas de CI com abstenção e evidência rastreável.**

Por quê [I]:
- Resolve uma dor diária de QA, e você conhece o domínio.
- A lacuna não é "usar IA": é **rotulagem humana com concordância medida**, **categorias difíceis** e **fidelidade da evidência**.
- Funciona sem dados da empresa (GitHub Actions público).
- Tem fallback: se o LLM não superar o baseline, o resultado continua sendo uma contribuição de avaliação.

O que pode dar errado: não achar casos suficientes com causa rastreável. Decida isso na **semana 2**; se falhar, migre para o Tema A restrito.

---

## 7. Título final sugerido

**Triagem Assistida por IA de Falhas em Pipelines de CI: Avaliação Experimental de Classificação com Evidência Rastreável e Abstenção**

## 8. Problema, objetivo geral e específicos

- **Problema:** Um pipeline híbrido com LLM classifica falhas de CI em bug de produto, flaky, infraestrutura e defeito de teste com qualidade superior a baselines sem LLM, e com evidência verificável?
- **Objetivo geral:** Projetar e avaliar experimentalmente um protótipo de triagem de falhas de CI.
- **Específicos:** (1) construir e documentar um corpus rotulado por dois avaliadores; (2) implementar quatro configurações de classificação; (3) comparar F1 macro, cobertura/risco e custo; (4) medir fidelidade das evidências citadas; (5) analisar categorias de erro.

## 9. Desenho experimental resumido

1. Coletar 150–300 falhas de CI públicas; excluir duplicatas e logs ilegíveis.
2. Rotular com protocolo escrito; calcular κ; conciliar.
3. Separar 20–30% como conjunto de desenvolvimento (prompts), congelar prompts, avaliar no restante.
4. Rodar as 4 configurações com mesma entrada; 3 execuções para o LLM (variabilidade).
5. Reportar métricas com IC bootstrap; testes pareados; análise de erros.
6. Publicar código, prompts, versões de modelo e IDs dos casos (os logs podem sumir; arquivar cópia respeitando licenças).

## 10. Plano de execução (9 semanas)

| Semana | Atividade |
|---|---|
| 1 | Fechar tema; protocolo de busca; leitura de HyTri, LogDx-CI, FlakyCat/Q-Flakify |
| 2 | Coletar 50 casos piloto; **ponto de decisão** (viabilidade do corpus) |
| 3 | Coleta completa; protocolo de rotulagem |
| 4 | Rotulagem dupla; cálculo de κ |
| 5 | Baselines (regras, TF-IDF) |
| 6 | Pipeline LLM + redução de log + evidência/abstenção |
| 7 | Experimentos finais e análise estatística |
| 8 | Análise de erros; ameaças à validade; escrita |
| 9 | Revisão, reprodutibilidade, entrega |

---

## 11. Referências (somente as verificadas nesta sessão)

1. Mattis, T.; Rein, P.; Dürsch, F.; Hirschfeld, R. *RTPTorrent: An Open-source Dataset for Evaluating Regression Test Prioritization.* MSR 2020. https://www.hpi.uni-potsdam.de/hirschfeld/publications/media/MattisReinDuerschHirschfeld_2020_RTPTorrentAnOpenSourceDatasetForEvaluatingRegressionTestPrioritization_AcmDL.pdf
2. Cheng, R.; Wang, S.; Jabbarvand, R.; Marinov, D. *Revisiting Test-Case Prioritization on Long-Running Test Suites.* ISSTA 2024. https://doi.org/10.1145/3650212.3680307
3. Ferrari, A.; Spagnolo, G. O.; Gnesi, S. *PURE: A Dataset of Public Requirements Documents.* IEEE RE 2017. https://ieeexplore.ieee.org/document/8049173 · https://zenodo.org/record/1414116
4. *iDFlakies: A Framework for Detecting and Partially Classifying Flaky Tests.* https://par.nsf.gov/biblio/10101224
5. Fatima, S. *Detection, Categorization and Repair of Flaky Tests Using Large Language Models* (tese, Univ. de Ottawa; Flakify/FlakyFix). https://ruor.uottawa.ca/items/d32f1ccb-a023-46ff-a571-29c820f4bae6
6. Rahman, S. et al. *Quantizing Large-Language Models for Predicting Flaky Tests* (ICST 2024). https://misailo.cs.illinois.edu/papers/flakyq-icst24.pdf
7. *NeuroFlake: A Neuro-Symbolic LLM Framework for Flaky Test Classification.* arXiv 2605.11482 (preprint). https://arxiv.org/pdf/2605.11482
8. *HyTri: Hybrid Triage of CI Failures via LLM Guided Semantic Reasoning and Change Attribution.* https://doi.org/10.1145/3832783.3837467
9. *LogDx-CI: Benchmarking Log Reduction Tools for LLM Root-Cause Diagnosis.* arXiv 2605.28876 (preprint; autoria única, ground truth rascunhado por IA). https://arxiv.org/abs/2605.28876
10. *On the Flakiness of LLM-Generated Tests for Industrial and Open-Source Database Management Systems.* https://doi.org/10.1145/3786583.3786919 · arXiv 2601.08998
11. *Assessing the Impact of Requirement Ambiguity on LLM-based Function-Level Code Generation* (benchmark Orchid). arXiv 2604.21505 (preprint). https://arxiv.org/html/2604.21505v2
12. *Human-AI Collaboration in Requirements Engineering: Evidence of the Negative Effect of LLMs on Requirements Inspection.* arXiv 2608.21298 (preprint). https://arxiv.org/pdf/2608.21298
13. *Two Truths and A Lie? Benchmarking Off-the-Shelf LLMs for Requirements Quality Assessment.* arXiv 2609.03230 (preprint). https://arxiv.org/pdf/2609.03230
14. Chojnacki, T.; Madeyski, L. *Test Case Prioritization: A Systematic Review* (TCPFramework). arXiv 2603.00183 (preprint). https://arxiv.org/pdf/2603.00183v2
15. *Test case selection and prioritization using machine learning: a systematic literature review.* Empirical Software Engineering. https://doi.org/10.1007/s10664-021-10066-6
16. *Dynamic Test Case Prioritization in Industrial Test Result Datasets.* arXiv 2402.02925. https://arxiv.org/pdf/2402.02925
17. *Comparative Study of Machine Learning Test Case Prioritization for Continuous Integration Testing.* arXiv 2204.10899. https://arxiv.org/pdf/2204.10899
18. *Empirically revisiting and enhancing IR-based test-case prioritization* (ISSTA). https://www.researchgate.net/publication/343047988
19. *LLM-Driven CI Failure Diagnosis and Automated Repair: From GitHub Actions Logs to Patch Recommendation* (proxy CI-Repair-Sim212; trabalho não revisado). https://www.researchgate.net/publication/401215124

**Itens que citei de passagem sem verificação completa:** FlakyCat (mencionado dentro do artigo de Q-Flakify), dataset LCA-CI-Builds-Repair da JetBrains (visto só como referência em outro texto), FlakeFlagger (resultado visto no resumo do iDFlakies/NSF), e as propostas D e E.

---

## Resposta final

**Qual tema oferece o melhor equilíbrio?** A triagem de falhas de CI (B2). Ela une relevância direta para QA, protótipo pequeno, métricas objetivas (F1 macro, κ, cobertura/risco) e uma lacuna defensável: avaliação com rotulagem humana confiável, categorias difíceis e fidelidade da evidência — não a simples chamada de um LLM. O principal risco é montar o corpus rotulado; teste isso nas duas primeiras semanas e, se falhar, caia para o Tema A restrito.
