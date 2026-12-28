# Gabriel Gonçalves Sampaio

Engenharia de Computação (UNIFEI) · Estágio em Dados na SEPLAN · Técnico em Eletromecânica (SENAI)

[LinkedIn](https://www.linkedin.com/in/gabriel-gon%C3%A7alves-695138246/) · [gabrielsampaio059@gmail.com](mailto:gabrielsampaio059@gmail.com)

---

## Projetos

### [mapeamento-risco-queimadas-inpe](https://github.com/gabriel-goncalves1122/mapeamento-risco-queimadas-inpe)
Monitora focos de queimadas do INPE em streaming e avalia o risco sobre malha elétrica (`ONS/ANEEL`), terras indígenas (`FUNAI`), hospitais (`CNES/DATASUS`), rodovias (`DNIT`), biomas e `IBGE`. Combina `Kafka`, `Dagster`, `Apache Druid` e `Superset` com `ST-DBSCAN` e grafos `NetworkX`.

### [rag-institucional-unifei](https://github.com/gabriel-goncalves1122/rag-institucional-unifei)
Assistente virtual da UNIFEI para dúvidas de ingressantes sobre matrícula, cursos e normas. Usa busca híbrida (vetorial + BM25 em `DuckDB`), OCR para PDFs, servidor `FastMCP` e Ollama local (`qwen2.5:7b`), com 34 testes automatizados e **Hit@5 de 96,3%** na avaliação de retrieval.

### [sistema-gestao-rifas](https://github.com/gabriel-goncalves1122/sistema-gestao-rifas)
Plataforma web em produção na Comissão de Formatura da UNIFEI. Integra Pix dinâmico via Mercado Pago com baixa automática por webhooks, transações `ACID` no Firestore contra compras simultâneas, arquitetura serverless otimizada e suíte ampla de testes (`Vitest`, `Testing Library`).

### [dados-eleicoes-2024](https://github.com/gabriel-goncalves1122/dados-eleicoes-2024)
Pipeline que cruza as eleições municipais de 2024 (`TSE`, todos os municípios) com Censo 2022 e PIB setorial do `IBGE`. Entrega 8 datamarts em `Parquet (ZSTD)` e `DuckDB`, 10 análises estatísticas com PCA e uma apresentação interativa em HTML.

### [ecox14-engenharia-dados](https://github.com/gabriel-goncalves1122/ecox14-engenharia-dados)
Repositório da disciplina de Engenharia de Dados (UNIFEI) com laboratórios e projeto final sobre *Pix × Taxa Selic*, consumindo APIs Olinda e SGS do Banco Central, modelagem em Star Schema (`Parquet`), análises em `R` e slides interativos em `Reveal.js`.

---

## Fora dos repositórios públicos

Na **SEPLAN / UNIFEI**, trabalho no pipeline de limpeza e consolidação de planilhas de gestão de riscos (`Python`, `Polars`, `DuckDB`, `Kestra`, `Power BI REST API`) e no levantamento de requisitos e especificação de arquitetura do Observatório de Egressos. Na **Comissão de Formatura**, além do sistema de rifas, atuo na gestão contábil e financeira. Em 2022, venci o *Startup Weekend Maker* (equipe Moniway) com um protótipo IoT em `ESP32`, `Arduino` e `MPU-6050` embarcado em caminhões de coleta urbana.

---

`Python` · `SQL` · `TypeScript` · `R` · `C/C++` · `Polars` · `DuckDB` · `Parquet` · `Kafka` · `Dagster` · `Druid` · `RAG / FastMCP` · `Node.js` · `React` · `Docker` · `Linux`