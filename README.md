<img width="1600" style="height:auto; border-radius: 12px;" alt="banner" src="assets/banner.png" />

# 🤖 Assistentes de IA vs. Codificação Manual

> Experimento controlado *crossover within-subject* que compara a resolução de katas de programação em Python **com** e **sem** assistente de IA generativa, medindo tempo até os testes passarem (RQ1), defeitos (RQ2) e estrutura do código produzido (RQ3).

**Curso:** Engenharia de Software
**Disciplina:** Laboratório de Experimentação de Software
**Professor(a):** Danilo Maia
**Grupo:** Arthur Luiz Alves Soares · Guilherme de Almeida Rocha Vieira · Marcos Alberto Ferreira Pinto

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-9.1.1-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white)
![Radon](https://img.shields.io/badge/Radon-6.0.1-4B8BBE?style=for-the-badge&logo=python&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-Wilcoxon-8CAAE6?style=for-the-badge&logo=scipy&logoColor=white)
![Claude Code](https://img.shields.io/badge/Claude_Code-Sonnet_5-D97757?style=for-the-badge&logo=anthropic&logoColor=white)
![License](https://img.shields.io/badge/Licença-MIT-green?style=for-the-badge)

---

## Sumário

- [Visão geral](#-visão-geral)
- [Perguntas de pesquisa e hipóteses](#-perguntas-de-pesquisa-e-hipóteses)
- [Desenho do experimento](#-desenho-do-experimento)
- [Principais resultados](#-principais-resultados)
- [Estrutura do repositório](#-estrutura-do-repositório)
- [Ambiente de execução](#️-ambiente-de-execução)
- [Instalação e reprodução local](#-instalação-e-reprodução-local)
- [Rodando os testes](#-rodando-os-testes)
- [Scripts de preparação e coleta (S01/S02)](#-scripts-de-preparação-e-coleta-s01s02)
- [Análise de resultados (S03)](#-análise-de-resultados-s03)
- [Reprodutibilidade](#-reprodutibilidade)
- [Documentação](#-documentação)
- [Licença](#-licença)

---

## 📌 Visão geral

O uso de assistentes de IA generativa no desenvolvimento de software cresce rápido, mas há poucas evidências controladas sobre o efeito real no tempo de resolução, na correção funcional e na estrutura do código. Este laboratório conduz um experimento controlado em que os três integrantes do grupo resolvem **seis katas autorais em Python**, cada um com testes automatizados de aceitação, metade dos katas com o assistente de IA habilitado e metade sem.

O repositório reúne **tudo** o que sustenta o relatório: os katas e seus testes, as soluções de cada participante, os dados brutos coletados, o código de coleta e de análise estatística, as figuras e o relatório final.

| Item | Valor |
|---|---|
| Participantes | 3 (o próprio trio) |
| Katas | 6, autorais, todos de dificuldade média, com 5 a 7 testes de aceitação cada |
| Trials | 18 (3 participantes × 6 katas), 9 com IA e 9 sem IA |
| Time-box | 35 minutos por trial (censura em 2100 s) |
| Desenho | *Crossover within-subject* contrabalanceado |
| Teste estatístico | Wilcoxon signed-rank pareado por participante |

---

## 🎯 Perguntas de pesquisa e hipóteses

| RQ | Pergunta | Métricas | H0 | Direção do teste |
|---|---|---|---|---|
| **RQ1** | Qual o impacto do assistente de IA no tempo necessário para resolver uma tarefa de programação? | Tempo até passar nos testes (*time-to-green*, em segundos) | A IA **não reduz** o tempo | Unilateral |
| **RQ2** | Como o assistente de IA afeta a taxa de sucesso nos testes de aceitação do código produzido? | Taxa de sucesso e nº de testes falhando ao final do trial | A IA **não reduz** os defeitos | Unilateral |
| **RQ3** | Como o assistente de IA afeta a estrutura do código produzido? | Complexidade ciclomática (CC) e % de linhas duplicadas, com LOC como controle e MI como aprofundamento | A IA **não altera** CC nem duplicação | Bilateral |

Nível de significância adotado: **α = 0,05**. Como aprofundamento opcional, o grupo também registrou o número de prompts dos trials com IA e decompôs o Índice de Manutenibilidade (MI) nos componentes da fórmula do Radon.

---

## 🧪 Desenho do experimento

```
 Participante ──► resolve 6 katas ──► 3 com IA  +  3 sem IA  (alocação contrabalanceada)
                                          │              │
                                          ▼              ▼
                              cronômetro de trial (time-to-green, 35 min)
                                          │
                       ┌──────────────────┼──────────────────┐
                       ▼                  ▼                  ▼
                  pytest (RQ2)    Radon + jscpd (RQ3)   prompts (bônus)
                       │                  │                  │
                       └────────► data/*.csv ◄───────────────┘
                                          │
                                          ▼
                    Wilcoxon pareado · mediana/IQR · figuras · relatório
```

- **Tratamentos:** `with_ai` (Claude Code) e `without_ai` (codificação manual no VS Code).
- **Unidade de observação:** o trial (participante × kata × tratamento).
- **Unidade de pareamento:** o participante. Nenhum participante resolveu o mesmo kata nos dois tratamentos, então o pareamento por kata é usado apenas como análise de sensibilidade na RQ3.
- **Trials censurados:** entram na análise com o tempo travado no time-box, nunca são descartados (nesta amostra, nenhum trial foi censurado).
- **Outliers:** sinalizados por 1,5 × IQR e mantidos.

Os seis katas (detalhes e validação em [`docs/katas.md`](docs/katas.md)):

| Kata | Exercício | Testes |
|---|---|---:|
| `kata-01` | Faixas de sinal | 5 |
| `kata-02` | Inventário de bolsos | 6 |
| `kata-03` | Grade de entregas | 7 |
| `kata-04` | Marcadores de texto | 6 |
| `kata-05` | Rodízio de equipes | 7 |
| `kata-06` | Pontuação por vizinhança | 5 |

---

## 📊 Principais resultados

Os números abaixo são calculados pelos scripts de análise a partir dos CSVs de `data/`, sem valores fixos no código. A leitura completa, com ressalvas, está em [`docs/relatorio.md`](docs/relatorio.md).

| Questão | Resultado observado | Decisão sobre H0 |
|---|---|---|
| **RQ1** — tempo | Mediana de **37,6 s** com IA contra **721,6 s** sem IA. Todos os tempos com IA ficaram abaixo de todos os tempos sem IA | **Não rejeitada** (p unilateral = 0,125) |
| **RQ2** — defeitos | Todos os 18 trials terminaram com 100 % dos testes passando, nos dois tratamentos | Sem variação para testar (teste não aplicável) |
| **RQ3** — estrutura | Com IA: LOC mediana 14 contra 21, CC 5 contra 8, duplicação 0 % nos dois lados (p = 0,25 nas métricas testáveis) | **Não rejeitada** |

> ⚠️ **Leitura correta:** com apenas 3 participantes, o menor p-valor possível do Wilcoxon pareado é 1/2³ = 0,125, maior que α. O teste **não tem poder** para rejeitar H0 nesta amostra, por maior que seja o efeito. Não rejeitar H0 **não** é evidência de ausência de efeito. O tamanho do efeito observado em tempo é grande, mas a amostra não permite generalizar.

Figuras do relatório (todas geradas por [`scripts/generate_figures.py`](scripts/generate_figures.py)):

| | |
|---|---|
| ![RQ1 por tratamento](docs/figures/rq1_tempo_por_tratamento.png) | ![RQ3 CC × LOC](docs/figures/rq3_cc_vs_loc.png) |

---

## 🗂️ Estrutura do repositório

```
ai-assistants-vs-manual-coding-experiment/
├── assets/                  # banners do README
├── data/                    # dados brutos (somente leitura para as análises)
│   ├── trials.csv           #   tempo e testes por trial
│   ├── static_metrics.csv   #   Radon + jscpd por trial
│   ├── participant_ai_familiarity.csv
│   ├── prompts/             #   registro de prompts dos trials com IA
│   └── kanban-snapshots/    #   snapshots do board do GitHub Projects
├── docs/
│   ├── relatorio.md         # relatório final
│   ├── experiment_design.md # desenho do experimento (gerado + trechos manuais)
│   ├── katas.md             # seleção e validação dos exercícios
│   ├── analysis_rq1_rq2.md  # saída da análise de RQ1 e RQ2
│   ├── enunciado/           # enunciado oficial do laboratório
│   └── figures/             # figuras do relatório (PNG e PDF)
├── experiment/              # código do experimento
│   ├── config/              #   desenho (lab02_design.py) e gerador do relatório de desenho
│   ├── domain/              #   entidades e enums (Treatment, HelpType, PromptRecord…)
│   ├── collection/          #   cronômetro, métricas estáticas, registro de prompts
│   ├── analysis/            #   RQ1/RQ2, RQ3 e bônus (MI e prompts)
│   └── visualization/       #   figuras
├── katas/                   # os 6 katas, seus testes e as soluções dos participantes
├── kanban/                  # exportação do board do GitHub Projects v2
├── shared/                  # cliente GraphQL, configuração e retry HTTP
├── results/                 # saídas da análise (rq3/ e mi_prompts/)
├── scripts/                 # pontos de entrada executáveis (python -m scripts.<nome>)
├── tests/                   # testes do código do experimento
├── package.json             # jscpd (métrica de duplicação)
├── pytest.ini
└── requirements.txt
```

---

## 🛠️ Ambiente de execução

Fixado para **todos os trials**, para que os tratamentos sejam comparáveis dentro do experimento:

| Item | Escolha |
|---|---|
| Linguagem | Python — mínimo suportado 3.10 (compatível com Radon); análise da S03 validada com Python 3.14.5. A versão usada por cada participante nos trials não foi registrada |
| IDE | Visual Studio Code |
| Assistente de IA | Claude Code — modelo Claude Sonnet 5 (`claude-sonnet-5`); versão do Claude Code não registrada |
| Métricas estáticas | [Radon](https://radon.readthedocs.io/) 6.0.1 (`cc`, `mi`, LOC) e [jscpd](https://github.com/kucherenko/jscpd) 4.0.5 (duplicação) |
| Testes | pytest 9.1.1 (pinado em `requirements.txt`) |
| Análise e figuras | numpy, pandas, SciPy, matplotlib e seaborn (versões pinadas em `requirements.txt`) |

---

## 🚀 Instalação e reprodução local

```bash
# 1. Clonar o repositório
git clone https://github.com/marcosffp/ai-assistants-vs-manual-coding-experiment.git
cd ai-assistants-vs-manual-coding-experiment

# 2. Criar e ativar um ambiente virtual
python3 -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate

# 3. Instalar as dependências Python
pip install -r requirements.txt

# 4. Instalar o jscpd usado na métrica de duplicação
npm ci
```

O comando `npm ci` requer Node.js e npm instalados. Os scripts devem ser executados **a partir da raiz do repositório**, como módulos (`python -m scripts.<nome>`).

---

## ✅ Rodando os testes

```bash
source .venv/bin/activate
python -m pytest
```

Os seis katas e seus testes de aceitação estão em [`katas/`](katas/). Para executar apenas essa validação:

```bash
python -m pytest katas -q
```

---

## 📥 Scripts de preparação e coleta (S01/S02)

**Cronômetro de trial** (time-to-green, time-box de 35 min — [Issue #5](../../issues/5)):

```bash
python -m experiment.collection.timer <participante> <kata_id> <with_ai|without_ai> [--output data/trials.csv]
```

Por padrão, o "green" depende do participante pressionar ENTER quando achar que os testes passam (autodeclaração). Para confirmar programaticamente que os testes de aceitação realmente passam, informe `--kata-path`: o cronômetro roda `pytest` de verdade sobre esse diretório a cada `--poll-seconds` (padrão: 5 s) até obter sucesso ou o time-box acabar.

```bash
python -m experiment.collection.timer <participante> <kata_id> <with_ai|without_ai> \
  --kata-path katas/kata_01 --poll-seconds 5 --output data/trials.csv
```

**Métricas estáticas via Radon + jscpd** (complexidade ciclomática, índice de manutenibilidade, LOC e duplicação — [Issue #5](../../issues/5)):

```bash
python -m experiment.collection.static_metrics <caminho-do-trial> --json
python -m experiment.collection.static_metrics <caminho-do-trial> --participant Arthur --kata-id kata-01 --treatment with_ai --output data/static_metrics.csv
```

Por padrão, testes de aceitação não entram nas métricas. O CSV de métricas por trial pode ser unido a `data/trials.csv` pelas colunas `participant`, `kata_id` e `treatment`.

**Registro de prompts e percepção de produtividade** (ao final de cada trial):

```bash
python -m scripts.register_prompts
python -m scripts.consolidate_prompts   # consolida os registros de todos os participantes
```

**Relatório do desenho do experimento** ([Issue #3](../../issues/3)):

```bash
python -m scripts.generate_design_report
```

Gera `docs/experiment_design.md` a partir de `experiment/config/lab02_design.py`. Os trechos escritos à mão (registro de desvio de protocolo, status de mitigações etc.) ficam entre `<!-- manual:start <nome> -->` e `<!-- manual:end <nome> -->` e são preservados. Se a regeneração fosse apagar qualquer outra linha do arquivo atual, o script para sem gravar nada; `--force` grava mesmo assim.

**Snapshot do Kanban** (GitHub Projects v2): requer um token em `.env` (veja `.env.example`).

```bash
python -m scripts.generate_kanban_snapshot [--org ORG] [--project N] [--label LABEL]
```

---

## 📈 Análise de resultados (S03)

**RQ1 e RQ2 — mediana/IQR e Wilcoxon pareado** ([Issue #15](../../issues/15)):

```bash
python -m scripts.analyze_rq1_rq2
```

Lê e valida `data/trials.csv` contra o desenho (`experiment/config/lab02_design.py`), aplica o teste de Wilcoxon pareado por participante e gera [`docs/analysis_rq1_rq2.md`](docs/analysis_rq1_rq2.md) com p-valores, conclusão sobre H0, outliers, trials censurados e ressalvas.

**RQ3 — métricas estáticas** ([Issue #16](../../issues/16)): consolida `data/trials.csv` e `data/static_metrics.csv`, valida os dados, calcula mediana/IQR por tratamento, aplica Wilcoxon signed-rank pareado com tamanho de efeito e correção de multiplicidade, normaliza as métricas por LOC e gera as figuras.

```bash
python -m experiment.analysis.rq3
```

Os artefatos são escritos em `results/rq3/` (use `--output-dir` para mudar o destino). Os CSVs de `data/` são abertos somente para leitura — a análise nunca altera os dados brutos.

| Artefato | Conteúdo |
|---|---|
| `rq3_summary.md` | Resposta à RQ3, tabelas principais e interpretação |
| `data_quality_report.md` | Verificações de qualidade, conferência contra o código-fonte e outliers |
| `consolidated_trials.csv` | Os 18 trials com todas as métricas, uma linha por trial |
| `descriptive_statistics.csv` | n, mediana, Q1, Q3, IQR, mínimo e máximo por métrica × tratamento |
| `statistical_tests.csv` | Wilcoxon por métrica e por unidade de pareamento, com p-valor bruto, p ajustado (Bonferroni e Benjamini–Hochberg) e tamanho de efeito |
| `normalized_metrics.csv` | Descritiva das razões por LOC (CC/LOC e duplicação/LOC) |
| `task_allocation_balance.csv` | Dificuldade aparente dos katas de cada lado do par, por participante (confundimento tratamento × tarefa) |
| `source_integrity_check.csv` | CSV coletado na S02 × recomputação via Radon, trial a trial |
| `outliers.csv` | Observações fora de 1,5 × IQR (sinalizadas, não removidas) |
| `figures/*.png` | Figuras auxiliares da análise; as figuras do relatório são as de `docs/figures/` |

**Bônus — MI em profundidade e nº de prompts** ([Issue #18](../../issues/18)):

```bash
python -m experiment.analysis.mi_prompts
```

Análise exploratória e descritiva, sem testes de hipótese novos. Decompõe o MI nos componentes da fórmula do Radon (volume de Halstead, CC, LLOC e comentários), recalculados do código versionado, e cruza o nº de prompts (`data/prompts/prompt_records.csv`) com CC, MI harmonizado e LOC nos trials com IA. A saída vai para `results/mi_prompts/` (`mi_prompts_summary.md` e CSVs).

**Figuras do relatório** ([Issue #17](../../issues/17)):

```bash
python -m scripts.generate_figures
```

Gera em [`docs/figures/`](docs/figures/), em PNG e PDF, as figuras usadas em `docs/relatorio.md` (`experiment/visualization/report_figures.py`), a partir das análises já validadas. Cada figura responde a uma única pergunta:

| Figura | Pergunta |
|---|---|
| `rq1_tempo_por_tratamento` | Quão diferentes são os tempos entre os tratamentos? |
| `rq1_tempo_por_participante` | A diferença aparece dentro de cada pessoa? Quais katas ficaram em cada lado? |
| `rq2_desfecho_trials` | Por que a métrica de testes falhando não pôde variar? (heatmap participante × kata) |
| `rq3_loc_cc_por_tratamento` | LOC e CC diferem entre os tratamentos? |
| `rq3_loc_cc_por_participante` | Os três pares (unidade do Wilcoxon) vão na mesma direção? |
| `rq3_mi_duas_series` | O MI mudou, nas duas séries (como coletado e harmonizado)? |
| `rq3_cc_vs_loc` | A complexidade acompanha o tamanho? (bolhas: LOC × CC, área = tempo até green) |
| `rq3_cc_normalizada` | A CC por linha difere, e quanto isso depende da contagem de linhas? |
| `bonus_radar_perfil` | Qual o perfil multimétrico de cada tratamento? |
| `bonus_correlacao` | Como as métricas se correlacionam entre si? |
| `bonus_mi_componentes` | Quais componentes da fórmula movem o MI? |
| `bonus_prompts_qualidade` | O nº de prompts acompanha a qualidade do código? |

Os p-valores ficam nas tabelas do relatório, não nas figuras. A saída é determinística: regenerar as figuras não gera diff.

---

## 🔁 Reprodutibilidade

- As dependências e versões exatas estão fixadas em [`requirements.txt`](requirements.txt).
- A versão do jscpd está fixada em [`package-lock.json`](package-lock.json); use `npm ci` para reproduzir a instalação.
- O assistente de IA e sua versão (Claude Sonnet 5) são registrados aqui para permitir reprodução/replicação do experimento, conforme exigido na metodologia do Relatório Final.
- Os dados brutos de `data/` são versionados e as análises os leem somente para leitura; todos os números do relatório são recalculados por script.
- `.venv/` não é versionado (ver `.gitignore`); recrie o ambiente com os passos acima antes de rodar qualquer script do experimento.

---

## 📚 Documentação

| Documento | Conteúdo |
|---|---|
| [`docs/relatorio.md`](docs/relatorio.md) | Relatório final: introdução, GQM, metodologia, resultados, discussão e conclusão |
| [`docs/enunciado/lab02.md`](docs/enunciado/lab02.md) | Enunciado oficial do laboratório |
| [`docs/experiment_design.md`](docs/experiment_design.md) | Desenho do experimento, hipóteses e mitigações de ameaças |
| [`docs/katas.md`](docs/katas.md) | Seleção e validação dos exercícios |
| [`docs/analysis_rq1_rq2.md`](docs/analysis_rq1_rq2.md) | Análise estatística de RQ1 e RQ2 |
| [`results/rq3/rq3_summary.md`](results/rq3/rq3_summary.md) | Análise estatística de RQ3 |
| [`results/mi_prompts/mi_prompts_summary.md`](results/mi_prompts/mi_prompts_summary.md) | Bônus: MI em profundidade e nº de prompts |

Gestão do trabalho: [GitHub Projects (Kanban)](https://github.com/orgs/Laboratorio-Medicao/projects/1) · [Repositório da organização](https://github.com/Laboratorio-Medicao/Lab02).

---

## 📄 Licença

Distribuído sob a licença MIT. Veja [`LICENSE`](LICENSE).

---

<div align="center">
  <img width="70%" alt="pucminas" src="assets/banner-institucional.svg"/>
</div>
<p align="center">Fonte do banner: <a href="https://github.com/joaopauloaramuni">João Paulo Carneiro Aramuni</a></p>

---
