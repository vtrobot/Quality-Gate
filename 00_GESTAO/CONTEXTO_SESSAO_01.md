# Contexto da sessão 01 (28–29/11/2026)

> Resumo do que foi analisado, decidido e produzido na primeira sessão de trabalho com o Claude.
> Use este arquivo na base de conhecimento do projeto para que as próximas conversas continuem daqui.

---

## 1. Situação atual

- **Tema e título definidos.** Título atual: *Triagem automatizada de Definition of Ready com IA generativa e controles determinísticos: um estudo experimental*.
- **Entrega 01 postada em 28/11/2026:** apenas título + introdução, sem resumo e sem referências (decisão do autor para esta entrega).
- **Versão vigente do arquivo:** `entregas/Entrega01_Atualizada_4.docx`. As versões `_2` e `_3` são intermediárias. `Entrega01_Atualizada (1).docx` é a versão anterior à revisão.
- **Formato de entrega:** Word (.docx). PDF não é orientado nem avaliado (documento "Informações Gerais sobre Postagem").
- **Estrutura de pastas e cronograma criados** (ver seção 6).

---

## 2. Correções aplicadas na introdução (Entrega01_Atualizada_4)

| Trecho | Problema | Correção |
|---|---|---|
| 1º parágrafo: "demandas frequentemente ingressam nas Sprints…" (WAKE, 2003; LUCASSEN et al., 2016) | WAKE é um checklist prescritivo (INVEST), sem dados de frequência. LUCASSEN trata só de histórias de usuário, não de bugs nem de critérios de aceite | LUCASSEN sustenta só "histórias costumam ter defeitos na prática"; nova frase sobre bugs com ZIMMERMANN et al. (2010); consequências com MÉNDEZ FERNÁNDEZ et al. (2017) |
| 1º parágrafo: "bloqueios, retrabalho, falhas" (LUCASSEN et al., 2016) | LUCASSEN não mede consequências | Citação trocada por MÉNDEZ FERNÁNDEZ et al. (2017) |
| 2º parágrafo: avanço dos LLMs (LUCASSEN et al., 2016) | Anacronismo: AQUSA (2016) é NLP baseado em regras, anterior aos LLMs | AQUSA apresentada como abordagem por regras anterior aos LLMs (paralelo com a condição D) |
| 2º parágrafo: limitações dos LLMs (SILVA, 2026; OLIVEIRA; GRACIANO NETO, 2026) | OLIVEIRA; GRACIANO NETO relata **melhorias** com o ChatGPT, não limitações | Limitações agora citam SILVA (2026), SOUZA et al. (2026), OUYANG et al. (2025) e JI et al. (2023); ressalva de que os LLMs superaram a AQUSA em F1 |
| 2º parágrafo: "alucinação de evidência" | Termo sem fonte | Apresentado como termo definido por este trabalho |
| 2º parágrafo | Recuo esquerdo extra de 1,25 cm (parecia citação longa) | Recuo removido |
| Objetivo (i) | INVEST sem citação | "modelo INVEST (WAKE, 2003)" |
| Justificativa | Faltava posicionar o trabalho frente a Silva (2026) | Duas frases: o estudo responde à direção de pesquisa híbrida proposta por Silva (2026) e se diferencia dela |
| Todas | "Modelos de Linguagem Grandes" | "Grandes Modelos de Linguagem (*Large Language Models* – LLMs)" |

**Erro do Claude registrado:** o artigo do XP 2026 foi atribuído por engano a "CARVALHO et al." (nomes de outros trabalhos da mesma página do evento). Corrigido. Lição: toda referência sugerida precisa ser conferida pelo autor antes de entrar no texto.

---

## 3. Pendências da análise da Entrega 01 (corrigir até a Entrega 02)

- [ ] **Objetivo geral com três ações** ("projetar, implementar e avaliar"). O modelo pede uma única ação. Sugestão: "avaliar experimentalmente quatro condições de triagem…".
- [ ] **Contagem de seções:** o texto diz "cinco seções, além desta introdução" e lista quatro. Corrigir para "cinco seções, incluindo esta introdução".
- [ ] **Paginação** ausente (canto superior direito).
- [ ] **Autoria:** "TAMBOSI J, Valmor" → formato ABNT (provavelmente TAMBOSI JUNIOR, Valmor). Inserir nota de rodapé real (Referências → Inserir Nota de Rodapé), não um parágrafo com "¹".
- [ ] **Linha do orientador** com nota ².
- [ ] "Hipóteses **pré-registradas**" → "definidas previamente" (o registro é um commit/tag no Git, não um pré-registro formal).
- [ ] Não fixar "100 demandas" no objetivo (iii); o plano de corte permite 60.
- [ ] Definir em uma frase os três estados (Prosseguir, Prosseguir com Ressalvas, Revisão Obrigatória).
- [ ] Uma frase sobre como o problema foi identificado (experiência prática em QA), como pede o modelo de Instruções.
- [ ] Na Entrega 02, **incluir a lista de referências** (toda obra citada precisa constar).

---

## 4. Referências citadas na introdução: situação

Todas estão em `01_ACADEMICA/referencias/REFERENCIAS.md` com status **A ler**. Nenhuma foi lida integralmente ainda, exceto a dissertação de Silva (2026).

Pontos a confirmar:
- **OUYANG et al.** — TOSEM, DOI 10.1145/3697010: confirmar o ano do volume (2024 ou 2025) e ajustar a citação no texto (hoje está 2025).
- **OLIVEIRA; GRACIANO NETO (2026)** — ISE/SBC: completar páginas e DOI.
- **ZIMMERMANN et al. (2010)** e **MÉNDEZ FERNÁNDEZ et al. (2017)**: ler e confirmar que sustentam exatamente as frases da introdução.
- **SILVA, I. R. S. et al. (XP 2026)** — artigo derivado da dissertação. Não usar por enquanto: sem páginas/anais, e a autoria difere entre a dissertação (4 autores: Silva, Gorgônio, Perkusich, Dantas) e a página do evento (6 autores). A introdução cita a dissertação, que foi lida.

---

## 5. Trabalho-chave: SILVA (2026)

**Referência:** SILVA, Izabella Ribeiro de Souza. *Avaliação do uso de Large Language Models na identificação de defeitos em User Stories*. 2026. 142 f. Dissertação (Mestrado em Ciência da Computação) – PPGCC/CEEI/UFCG, Campina Grande, 2026. Orientador: Kyller Costa Gorgônio; coorientador: Mirko Perkusich. Defesa: 05/03/2026. PDF em `ARTIGOS/` (ou na pasta de uploads).

**O que fez:**
- 292 histórias de usuário de 5 projetos industriais (datasets públicos).
- Ferramenta AQUSA (baseline por regras) × 8 LLMs (DeepSeek-chat, DeepSeek-reasoner, Gemini-2.5-flash, Gemini-3-flash, Gemini-3-pro, GPT-4.1, GPT-5, GPT-5.2).
- Zero-shot, one-shot e few-shot; 5 execuções independentes por história; temperatura 0,5 (1,0 para modelos de raciocínio).
- Gabarito por dois especialistas; métricas Precision, Recall, F1, MCC, desvio padrão, coeficiente de variação e Pass@k.
- **Escopo restrito aos 5 critérios do QUS que a AQUSA suporta** (sintáticos e pragmáticos do texto da história).

**Resultados úteis para o TCC:**
- LLMs com F1 médio maior que a AQUSA; AQUSA com menos falsos positivos, mas recall baixo.
- Nos LLMs, mais falsos negativos que falsos positivos, sobretudo em zero-shot; exemplos no prompt aumentaram falsos positivos.
- Variabilidade significativa entre execuções com a mesma entrada; DeepSeek com muitos falsos positivos e alta volatilidade (risco de alucinação).
- Zero-shot competitivo, muitas vezes igual ou melhor que one/few-shot.
- Pass@k indica "conhecimento latente": o modelo acerta em algumas execuções e erra em outras (apoia o voto majoritário).
- Menciona que temperatura zero não garante determinismo.
- Ameaça citada: vazamento de dados (datasets públicos podem estar no treino dos modelos).

**Conclusão e trabalhos futuros (apoio direto à condição C):**
- Resumo: estratégia em camadas (regras para validação estrutural + LLM para análise semântica, com agregação) é a mais robusta.
- Trabalhos futuros (5.2): arquiteturas híbridas com agentes LLM e agentes determinísticos para reduzir falsos positivos; framework de agentes; geração de critérios de aceite; integração com pipelines.

**Como o TCC se diferencia (já escrito na justificativa):**
1. Critérios além dos 5 do QUS/AQUSA: completude de regras, ambiguidade sem métrica, critérios de aceite verificáveis, cenários de exceção.
2. Inclui relatos de bug.
3. Mede a decisão de encaminhamento (3 estados), não só a detecção de defeitos.
4. Implementa e avalia o híbrido, isolando cada camada (B×A, C×B, C×D).
5. Verifica a evidência citada pelo modelo por código (Silva fez inspeção manual).

**Outros trabalhos próximos encontrados:**
- SOUZA, C. E. M. et al. *Agreement-based confidence for LLM-based functional classification of user stories*. ISE 2026, SBC, p. 61–66, DOI 10.5753/ise.2026.32934 — 3 execuções por modelo; acurácia e estabilidade não coincidem; discordância entre modelos como sinal de confiança.
- Hernández-Agüero (CIbSE) — LLM com INVEST em contexto industrial (não verificado).

---

## 6. Decisões de organização

**Três frentes:** Acadêmica · Dados · Desenvolvimento. A frente de Dados (taxonomia, demandas, gabarito R1/R2) é separada porque é o maior risco do projeto.

**Princípio:** a metodologia orienta o software; o software existe para produzir as evidências da pesquisa.

**Quatro registros (toda atividade gera material para o artigo):**
- DEC-NNN — decisões → Metodologia
- COMP-NNN — componentes → Metodologia / apêndice
- EXEC-NNN — execuções → Resultados
- AMEACAS.md — limitações → Ameaças à validade
- Diário de pesquisa em `00_GESTAO/DIARIO_DE_PESQUISA.md`

**Fronteira exploratória × confirmatória:** ajustes só com demandas de piloto; congelamento do protocolo (`PROTOCOLO_CONGELADO.md` + tag `protocolo-v1`); depois disso nada é ajustado olhando resultados.

**Referências:** nenhuma entra no artigo sem o trecho de sustentação lido e registrado (status Verificada).

**Arquivos criados na pasta `PROJETOFINAL`:** `README.md`, `.gitignore`, `00_GESTAO/` (diário, modelos DEC/COMP/EXEC, protocolo), `01_ACADEMICA/` (banco de referências, modelo de fichamento, rascunhos por seção), `02_DADOS/` (taxonomia v0, pastas de demandas/gabarito/concordância), `03_DESENVOLVIMENTO/` (src, prompts, n8n, testes, experimentos, análise), `04_REGISTROS/` (decisões, componentes, execuções, AMEACAS.md com 3 ameaças iniciais).

**Cronograma:** planilha no Claude, "Cronograma TCC — Quality Gate de DoR" (https://claude.ai/artifact/EeiYKxq6iPfarRjDqkuz2L). 73 tarefas em 10 fases (T0.1 a T9.10), com frente, entregável, dependências, seção do artigo e status. Datas ainda não preenchidas (tarefa T0.4).

---

## 7. Regras da disciplina (resumo)

- Artigo de 12 a 15 páginas (sem resumo e referências); Arial 12; espaçamento 1,5; margens 3/3/2/2 cm; recuo 1,25 cm; título 14 negrito centralizado; resumo 150–250 palavras em Arial 10 simples; 3 a 5 palavras-chave; paginação no canto superior direito; ABNT.
- TCC deve incluir desenvolvimento de software e pesquisa empírica ("Requisitos" de Engenharia da Computação — confirmar se vale igual para Engenharia de Software).
- A Aula de Orientação diz que só desenvolver um sistema não basta: é preciso aprofundar (comparar soluções, analisar estatisticamente). O desenho com 4 condições atende.
- Cuidado: n8n é low-code; deixar claro na Metodologia o que é código próprio (verificador, validadores, agregação, scripts Python), com linguagem, diagrama de arquitetura e fluxograma.

---

## 8. Próximos passos

1. **T0.1** — `git init` e primeiro commit na pasta (fazer no terminal: o ambiente remoto do Claude não iniciou no computador por falta de espaço em disco).
2. **T0.2** — confirmar com o orientador os requisitos do curso, o uso do n8n e o escopo.
3. **T1.2** — ler e fichar as referências da introdução (prioridade: Ji, Ouyang, Méndez Fernández, Zimmermann).
4. **T2.1** — fechar a taxonomia de defeitos v1.
5. **T2.6** — convidar o avaliador R2 o quanto antes.
6. Corrigir as pendências da seção 3 para a Entrega 02.
