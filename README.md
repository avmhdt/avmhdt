# José Carvalho

Software engineer working in Python and Rust: backend, data and ML systems. Based in Florianópolis, Brazil.

For four years I've built production systems for trading firms: real-time services, data pipelines, ML training pipelines, and the tests and tooling around them. I'm now taking that engineering into product companies, and I'm looking for backend, data engineering or ML/AI engineering roles: in Florianópolis, hybrid in Santa Catarina, Curitiba, Porto Alegre or São Paulo, or remote.

## Public work

| Project | What it shows | Stack |
|---|---|---|
| [backtest-overfitting-lab](https://github.com/avmhdt/backtest-overfitting-lab) | A Python library published on PyPI as [`overfitlab`](https://pypi.org/project/overfitlab/), with a [docs site](https://avmhdt.github.io/backtest-overfitting-lab/) and CI that tests, builds the docs and releases. | Python, GitHub Actions |
| [equity-factor-pipeline](https://github.com/avmhdt/equity-factor-pipeline) | A point-in-time data pipeline. Its README is generated from the results, and a test fails the build if a published number drifts from the data. | Python |
| [llm-text-alpha](https://github.com/avmhdt/llm-text-alpha) | Language-model scoring of filings, transcripts and news, with checks that the result is not leakage or memorization. | Python, PyTorch, Transformers, LLM APIs |
| [crypto_ml_prediction_dashboard](https://github.com/avmhdt/crypto_ml_prediction_dashboard) | An ML pipeline (50+ engineered features, meta-labeled LightGBM models) served by a FastAPI and WebSocket backend to a live dashboard. | Python, FastAPI, LightGBM, Next.js |
| [regime-portfolio-construction](https://github.com/avmhdt/regime-portfolio-construction) | A walk-forward research system: regime detection with an HMM and change-point detection, compared with a simple baseline through a formal test. | Python |
| [stat-arb-pairs](https://github.com/avmhdt/stat-arb-pairs) | A careful replication with an honest answer: after realistic costs, none of the strategies makes money on US stocks after 2002. | Python |

## Not public (happy to walk through)

- **A production trading platform**, client work at Authex. Python services with FastAPI, asyncio and PostgreSQL/TimescaleDB, running in Docker. The engine rebuilds its whole state by deterministic replay from the database, and a parity test gate blocks any change that would make live trading diverge from the backtest. About 4,500 automated tests.
- **A Rust pairs-trading engine**, a 2026 rebuild from scratch: an async tokio workspace with PostgreSQL and Prometheus, Grafana and Loki, deployed on GCP.
- **ML microservices at Odum Research**: data ingestion, feature engineering and model training, with CI/CD and a 90% test-coverage target.

## Tools

Python · Rust · SQL · FastAPI · asyncio · PostgreSQL / TimescaleDB · Redis · pandas · scikit-learn · LightGBM · Docker · GitHub Actions · Linux · AWS · GCP · Prometheus · Grafana

## Background

BSc in Computer Science from UFJF. My thesis solved Navier–Stokes flows driven by heat and magnetic fields with finite-difference ADI methods ([code](https://github.com/avmhdt/Navier-Stokes-Natural-Convection-MHD), in C). Native Portuguese, fluent English.

## Contact

[LinkedIn](https://www.linkedin.com/in/jos%C3%A9-c-63045a103/)

<details>
<summary><b>Em português</b></summary>

<br>

Engenheiro de software com foco em Python e Rust: sistemas de back-end, dados e machine learning. Moro em Florianópolis.

Há quatro anos construo sistemas em produção para empresas de trading: serviços em tempo real, pipelines de dados, pipelines de treinamento de modelos, e os testes e ferramentas em volta deles. Agora quero levar essa engenharia para empresas de produto, em vagas de back-end, engenharia de dados ou engenharia de ML/IA: em Florianópolis, híbrido em Santa Catarina, Curitiba, Porto Alegre ou São Paulo, ou remoto.

**Projetos públicos**

- [backtest-overfitting-lab](https://github.com/avmhdt/backtest-overfitting-lab): biblioteca Python publicada no PyPI como [`overfitlab`](https://pypi.org/project/overfitlab/), com [site de documentação](https://avmhdt.github.io/backtest-overfitting-lab/) e CI que testa, gera a documentação e publica as versões.
- [equity-factor-pipeline](https://github.com/avmhdt/equity-factor-pipeline): pipeline de dados point-in-time. O README é gerado a partir dos resultados, e um teste quebra o build se algum número publicado divergir dos dados.
- [llm-text-alpha](https://github.com/avmhdt/llm-text-alpha): pontuação de documentos, transcrições e notícias com modelos de linguagem, com verificações de que o resultado não vem de vazamento de dados nem de memorização.
- [crypto_ml_prediction_dashboard](https://github.com/avmhdt/crypto_ml_prediction_dashboard): pipeline de machine learning (mais de 50 features, modelos LightGBM com meta-labeling) servido por um back-end FastAPI com WebSocket a um painel em tempo real.
- [regime-portfolio-construction](https://github.com/avmhdt/regime-portfolio-construction): sistema de pesquisa walk-forward com detecção de regimes (HMM e change points), comparado a uma referência simples com um teste estatístico formal.
- [stat-arb-pairs](https://github.com/avmhdt/stat-arb-pairs): uma replicação cuidadosa com uma resposta honesta: com custos realistas, nenhuma das estratégias dá lucro em ações americanas depois de 2002.

**Não públicos (posso apresentar)**

- **Uma plataforma de trading em produção**, projeto de cliente na Authex: serviços Python com FastAPI, asyncio e PostgreSQL/TimescaleDB em Docker. A engine reconstrói todo o seu estado por replay determinístico a partir do banco, e um teste de paridade bloqueia qualquer mudança que faça a operação real divergir do backtest. Cerca de 4.500 testes automatizados.
- **Uma engine de pairs trading em Rust**, reconstruída do zero em 2026: workspace assíncrono com tokio, PostgreSQL, Prometheus, Grafana e Loki, implantada na GCP.
- **Microsserviços de ML na Odum Research**: ingestão de dados, engenharia de features e treinamento de modelos, com CI/CD e meta de 90% de cobertura de testes.

**Formação:** Bacharel em Ciência da Computação pela UFJF. Meu TCC resolveu escoamentos de Navier–Stokes induzidos por calor e campos magnéticos com métodos ADI de diferenças finitas ([código](https://github.com/avmhdt/Navier-Stokes-Natural-Convection-MHD), em C). Português nativo, inglês fluente.

**Contato:** [LinkedIn](https://www.linkedin.com/in/jos%C3%A9-c-63045a103/)

</details>
