# Wikinews Search — Elasticsearch

[![CI](https://github.com/pyxidious/wikinews-search-elasticsearch/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/pyxidious/wikinews-search-elasticsearch/actions/workflows/ci.yml)
![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![Elasticsearch](https://img.shields.io/badge/Elasticsearch-8.15-005571?logo=elasticsearch&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-3.0%2B-000000?logo=flask&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Apache Lucene](https://img.shields.io/badge/Apache%20Lucene-Search-F58220)
![Pytest](https://img.shields.io/badge/Testing-pytest-0A9EDC?logo=pytest&logoColor=white)
![BM25](https://img.shields.io/badge/Ranking-BM25-blueviolet)
![Research](https://img.shields.io/badge/Research-Reproducible%20Experiments-success)

**A full-text search engine for Italian Wikinews articles, built with Python, Elasticsearch and Flask.**

Data Engineering · Information Retrieval · Natural Language Processing · Performance Evaluation

[🇬🇧 English](#english) | [🇮🇹 Italiano](#italiano)

---

<a id="english"></a>

# 🇬🇧 English

## Overview

**Wikinews Search** is a full-text information retrieval system designed to index, search and explore Italian-language news articles from [Wikinews](https://it.wikinews.org/).

The project implements an end-to-end data processing and retrieval pipeline, covering dataset ingestion, HTML preprocessing, document indexing, linguistic analysis, relevance ranking, web-based search and experimental evaluation.

The search engine is powered by **Elasticsearch 8**, built on Apache Lucene, and uses a custom Italian language analyzer combined with the **BM25 ranking algorithm**.

Originally developed as Homework 4 for a university Data Engineering course, the project also includes an extensive experimental framework for evaluating search relevance, query latency, throughput and indexing performance.

## Key Features

- **Full-text search:** search across article titles and contents.
- **Italian language analysis:** tokenization, elision handling, stopword removal, accent normalization and stemming.
- **BM25 relevance ranking:** relevance-based retrieval using configurable field weights.
- **Advanced query syntax:** Boolean operators, phrase queries, exclusions, prefix matching and fuzzy search.
- **Faceted search:** filter results by category and year using Elasticsearch aggregations.
- **Result highlighting:** display relevant text fragments with highlighted search terms.
- **Web interface:** Flask-based application with search results, pagination and article reading pages.
- **REST API:** programmatic access to search functionality through JSON endpoints.
- **Streaming ingestion:** process compressed datasets without loading the entire corpus into memory.
- **Experimental evaluation:** comparison of retrieval configurations and systematic performance benchmarking.
- **Research reproducibility:** preserved experimental inputs, checksums, evaluation scripts and offline metric recalculation.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python 3.10+ | Application logic and data processing |
| Elasticsearch 8.15 | Document indexing and full-text retrieval |
| Apache Lucene | Underlying search engine and scoring |
| Flask | Web application and REST API |
| Beautiful Soup 4 | HTML parsing and preprocessing |
| lxml | HTML processing |
| Docker Compose | Elasticsearch deployment |
| pytest | Automated testing |
| GitHub Actions | Continuous integration |

## System Architecture

```text
Wikimedia Enterprise HTML Dump
              |
              v
     Streaming Data Ingestion
           (dump.py)
              |
              v
    HTML Parsing and Cleaning
         (parsing.py)
              |
              v
        Bulk Indexing
         (indexer.py)
              |
              v
        Elasticsearch
              ^
              |
       Query Processing
         (searcher.py)
              ^
              |
       Flask Application
          (webapp.py)
              ^
              |
       Web Interface / API
              ^
              |
             User
```

The pipeline separates data ingestion, document preprocessing, indexing, retrieval and presentation into independent application modules.

## Dataset

The source dataset is the Italian Wikinews dump distributed through Wikimedia Enterprise HTML.

| Property | Value |
|---|---|
| Source | Italian Wikinews |
| Dataset | Wikimedia Enterprise HTML |
| Snapshot date | March 20, 2025 |
| Language | Italian |
| Archive format | Compressed JSON / NDJSON |
| Bulk indexing operations per benchmark run | 12,257 |
| Unique indexed documents per benchmark run | 12,209 |

**Official dataset:**

[Download Wikimedia Enterprise HTML dump](https://dumps.wikimedia.org/other/enterprise_html/runs/20250320/itwikinews-NS0-20250320-ENTERPRISE-HTML.json.tar.gz)

The ingestion pipeline processes article titles, textual content, identifiers, source URLs, dates and categories. Redirects, invalid records, empty pages and content outside the main namespace are excluded.

## Information Retrieval Model

### Italian Text Analyzer

The custom Elasticsearch analyzer implements the following processing pipeline:

```text
Input text
    |
Standard tokenizer
    |
Italian elision filter
    |
Lowercase normalization
    |
Italian stopword removal
    |
Accent normalization
    |
Light Italian stemming
    |
Indexed tokens
```

This allows linguistically related terms to be retrieved even when their surface forms differ.

| Query | Matching example |
|---|---|
| `elezione` | `elezioni` |
| `citta` | `città` |
| `universita` | `università` |
| `Italia` | `L'Italia` |

### Ranking Configurations

The experimental framework compares three retrieval configurations:

| Configuration | Analyzer | Ranking | Field weights |
|---|---|---|---|
| A | Standard | BM25 | Uniform |
| B | Custom Italian | BM25 | Uniform |
| C | Custom Italian | BM25 | Title boosted (`title^3`) |

**Configuration B is the application default.** Title-only and body-only matches are ordered by BM25 score, with ties resolved by ascending article ID. The `title^3` boost belongs to historical configuration C.

Configurations B and C share the same Italian-language index. Changing search-time field weights does not require reindexing.

## Getting Started

### Prerequisites

- Python 3.10 or later
- Git
- Docker and Docker Compose
- An internet connection for the initial dataset download

### 1. Clone the repository

```bash
git clone https://github.com/pyxidious/wikinews-search-elasticsearch.git
cd wikinews-search-elasticsearch
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

Linux / macOS:

```bash
source .venv/bin/activate
```

Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

### 3. Install dependencies

```bash
python -m pip install -r requirements.txt
```

### 4. Start Elasticsearch

```bash
docker compose up -d
```

Once Elasticsearch is ready, verify the connection:

```bash
curl http://localhost:9200
```

> **Security warning:** the provided Docker Compose configuration disables Elasticsearch security for local development. It must not be used unchanged in a production environment.

### 5. Download and index the dataset

```bash
python -m wikinews_search download
python -m wikinews_search index
```

> **Warning:** the `index` command recreates the selected Elasticsearch index, replacing its existing contents.

### 6. Start the web application

```bash
python -m wikinews_search serve
```

Open the application in your browser:

**http://127.0.0.1:5000/**

## Quick Demo

To explore the application without downloading the complete dataset, generate and index a small synthetic sample containing 11 articles.

```bash
python scripts/make_sample_dump.py data/sample.json.tar.gz

python -m wikinews_search index --dump data/sample.json.tar.gz --index-name itwikinews_sample

python -m wikinews_search serve --index-name itwikinews_sample
```

Using a separate index prevents the sample dataset from replacing the main corpus.

### Windows Demo Launcher

For an existing, populated Italian-language index:

```powershell
.\scripts\start_demo.ps1
```

To explicitly select an index:

```powershell
.\scripts\start_demo.ps1 -IndexName itwikinews_hw4_italiano
```

The launcher starts Elasticsearch if necessary, checks the selected index, starts Flask and opens the browser. It does not create, delete or rebuild indices.

See the [Demo Guide](DEMO_GUIDE.md) for additional instructions and measured search examples.

## Search Syntax

The search engine supports Elasticsearch's `simple_query_string` syntax.

| Query | Description |
|---|---|
| `terremoto` | Single-term search |
| `Roma Milano` | Implicit OR |
| `Roma \| Milano` | Explicit OR |
| `Roma + Milano` | AND |
| `"banca centrale"` | Phrase search |
| `elezioni -Roma` | Term exclusion |
| `econom*` | Prefix search |
| `teremoto~1` | Fuzzy search with one allowed edit |

Phrase queries operate on analyzed tokens rather than literal strings. Stemming, stopword removal and accent normalization remain active.

Search results can also be filtered by category or year and sorted by relevance or date.

## REST API

The application exposes the following endpoints:

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Web search interface |
| GET | `/api/search` | JSON search results |
| GET | `/health` | Application health endpoint |

### Example request

```http
GET /api/search?q=terremoto&category=Italia&year=2023&sort=date&page=1&page_size=10
```

Using cURL:

```bash
curl "http://127.0.0.1:5000/api/search?q=terremoto&page=1&page_size=10"
```

### Search parameters

| Parameter | Description |
|---|---|
| `q` | Search query |
| `category` | Category filter |
| `year` | Year filter |
| `sort` | Relevance or date ordering |
| `page` | Page number |
| `page_size` | Results per page, up to 50 |

## Configuration

The Elasticsearch connection can be configured through environment variables.

| Variable | Default |
|---|---|
| `ES_URL` | `http://localhost:9200` |
| `ES_INDEX` | `itwikinews` |
| `ES_USERNAME` | Not configured |
| `ES_PASSWORD` | Not configured |

The command-line interface also provides the following commands:

| Command | Description |
|---|---|
| `download` | Download the Wikimedia dataset |
| `validate-dump` | Validate the dataset without Elasticsearch |
| `index` | Create and populate the search index |
| `serve` | Start the Flask application |
| `stats` | Display the indexed document count |

Additional options are available through:

```bash
python -m wikinews_search --help
```

## Experimental Evaluation

The project includes separate experiments addressing two fundamental aspects of information retrieval systems:

- **Retrieval effectiveness:** how relevant the returned documents are.
- **System performance:** how efficiently the application processes indexing and search workloads.

### Search Relevance

The consolidated relevance evaluation includes:

- 18 synthetic search queries.
- 244 query-document pairs.
- 210 distinct articles.
- 15 query groups.
- Two LLM-based relevance judges: GPT-6 and Claude Opus 5.5.
- nDCG@10 as the primary evaluation metric.
- Precision@5 and MRR@10 as secondary metrics.

#### Mean nDCG@10 Results

| Configuration | GPT-6 | Claude Opus 5.5 |
|---|---:|---:|
| A — Standard analyzer | 0.8828 | 0.8193 |
| **B — Italian analyzer** | **0.9607** | **0.8916** |
| C — Italian analyzer + title boost | 0.8926 | 0.8194 |

Configuration B achieves the highest mean nDCG@10 under both sets of relevance judgments within the evaluated pool.

However, these results are based exclusively on LLM-generated annotations. They have not been validated by human assessors and do not establish universal superiority of the Italian analyzer.

The complete methodology, statistical analysis, confidence intervals and sensitivity analyses are available in the [Final Evaluation Report](experiments/llm-evaluation/FINAL_REPORT.md).

### Performance Benchmarking

The performance evaluation campaign conducted on November 18, 2026, compares direct Elasticsearch requests and HTTP requests processed through Flask.

| Experimental indicator | Value |
|---|---:|
| Synthetic benchmark queries | 94 |
| Experimental cells | 240 |
| Replications per condition | 5 |
| Measured search requests | 1,336,275 |
| Indexing runs | 20 |
| Unique documents per indexing run | 12,209 |
| Bulk indexing errors | 0 |
| Capacity cells meeting the predefined criterion | 113 / 120 |

The benchmarks investigate query latency, throughput, concurrency, indexing speed, storage requirements and differences between retrieval configurations.

These measurements describe the recorded experimental environment and workload, rather than guaranteed production performance.

Further details are available in the [Performance Benchmark Documentation](experiments/performance-20261118/README.md).

## Research Reproducibility

The repository preserves experimental inputs, historical results, evaluation scripts, checksums and documented verification procedures.

The relevance metrics can be recalculated offline without Elasticsearch or external LLM API calls.

```bash
python -m pip install -r experiments/llm-evaluation/requirements-reproduction.txt

python -B experiments/llm-evaluation/reproduce.py --out .reproduction/llm
```

The original relevance annotations remain unchanged during recalculation.

Reproducing the numerical results is distinct from reproducing the original LLM annotations, for which some historical prompts and execution parameters are unavailable.

Full performance recalculation requires the separate raw-data archive described in the experimental documentation. Its public download URL has not yet been assigned.

For additional information:

- [Experiments Overview](experiments/README.md)
- [Relevance Evaluation and Reproduction](experiments/llm-evaluation/README.md)
- [Scientific Evaluation Report](experiments/llm-evaluation/FINAL_REPORT.md)
- [Performance Benchmark](experiments/performance-20261118/README.md)
- [Research and Release Assets](experiments/RELEASE_ASSETS.md)

## Repository Structure

```text
wikinews-search-elasticsearch/
|
+-- .github/                 # Continuous integration
+-- data/                    # Dataset and generated reports
+-- experiments/             # Experimental evaluation
|   +-- llm-evaluation/      # Relevance evaluation
|   +-- performance-20261118/# Performance benchmarking
|
+-- scripts/                 # Utilities and demo launcher
+-- tests/                   # Automated tests
+-- wikinews_search/         # Application source code
|   +-- cli.py               # Command-line interface
|   +-- config.py            # Configuration
|   +-- dump.py              # Streaming dataset ingestion
|   +-- parsing.py           # HTML preprocessing
|   +-- indexer.py           # Elasticsearch indexing
|   +-- searcher.py          # Query processing and retrieval
|   +-- statistics.py        # Processing statistics
|   +-- webapp.py            # Flask application
|
+-- docker-compose.yml
+-- requirements.txt
+-- requirements-dev.txt
+-- pytest.ini
+-- DEMO_GUIDE.md
+-- TESTING.md
+-- README.md
```

## Testing

Install the development dependencies:

```bash
python -m pip install -r requirements-dev.txt
```

Run the test suite:

```bash
python -m pytest
```

The project includes unit tests, web application tests and Elasticsearch integration tests.

Local integration tests are skipped when Elasticsearch is unavailable. GitHub Actions requires a healthy Elasticsearch service and fails if the tests cannot connect to it.

See [TESTING.md](TESTING.md) for the testing strategy.

## Limitations

- The dataset represents a historical snapshot rather than a continuously updated news collection.
- Elasticsearch pagination is limited to a retrieval window of 10,000 results.
- Article creation and modification dates may differ from actual journalistic publication dates.
- HTML preprocessing relies partly on heuristics and known structural patterns.
- Relevance judgments are AI-generated and have not undergone human validation.
- Experimental queries are synthetic and may not represent real-world user behavior.
- Original LLM annotation generation is not fully reproducible.
- Complete performance metric recalculation requires a separate raw-data archive.

## Academic Context

This project was originally developed as Homework 4 for a university course in **Data Engineering**.

It explores practical applications of:

- Data ingestion and preprocessing.
- Information retrieval systems.
- Natural language processing.
- Inverted indexing.
- Relevance ranking.
- Search engine optimization.
- Experimental design and performance evaluation.
- Computational reproducibility.

## Data Attribution and Licensing

The news articles originate from [Italian Wikinews](https://it.wikinews.org/), a Wikimedia project.

Article licensing information should be verified through the original source pages and the `license` field provided in the Wikimedia dataset.

Third-party software and libraries remain subject to their respective licenses.

---

<a id="italiano"></a>

# 🇮🇹 Italiano

## Panoramica

**Wikinews Search** è un sistema di Information Retrieval progettato per indicizzare, ricercare ed esplorare gli articoli giornalistici in lingua italiana provenienti da [Wikinotizie](https://it.wikinews.org/).

Il progetto implementa una pipeline completa di elaborazione e recupero dell'informazione, comprendente acquisizione del dataset, preprocessing dell'HTML, indicizzazione dei documenti, analisi linguistica, ordinamento per rilevanza, ricerca mediante interfaccia web e valutazione sperimentale.

Il motore di ricerca utilizza **Elasticsearch 8**, basato su Apache Lucene, combinando un analizzatore personalizzato per la lingua italiana con l'algoritmo di ranking **BM25**.

Originariamente sviluppato come Homework 4 del corso universitario di Ingegneria dei Dati, il progetto comprende inoltre un framework sperimentale dedicato alla valutazione della rilevanza, della latenza delle interrogazioni, del throughput e delle prestazioni di indicizzazione.

## Funzionalità principali

- **Ricerca full-text:** interrogazione del titolo e del contenuto degli articoli.
- **Analisi linguistica italiana:** tokenizzazione, gestione delle elisioni, rimozione delle stopword, normalizzazione degli accenti e stemming.
- **Ranking BM25:** ordinamento dei documenti secondo la rilevanza rispetto alla query.
- **Sintassi avanzata:** operatori booleani, ricerca per frase, esclusioni, prefissi e fuzzy search.
- **Ricerca a faccette:** filtri per categoria e anno mediante le aggregazioni di Elasticsearch.
- **Highlighting:** evidenziazione dei termini ricercati nei frammenti di testo.
- **Interfaccia web:** applicazione Flask con risultati, paginazione e pagine di lettura degli articoli.
- **API REST:** accesso programmatico alle funzionalità di ricerca tramite JSON.
- **Elaborazione in streaming:** gestione di dataset compressi senza caricare l'intero corpus in memoria.
- **Valutazione sperimentale:** confronto tra configurazioni di ricerca e benchmark prestazionali.
- **Riproducibilità scientifica:** conservazione degli input sperimentali, checksum, script di valutazione e procedure di ricalcolo offline.

## Tecnologie utilizzate

| Tecnologia | Funzione |
|---|---|
| Python 3.10+ | Logica applicativa ed elaborazione dei dati |
| Elasticsearch 8.15 | Indicizzazione e ricerca full-text |
| Apache Lucene | Motore di ricerca sottostante e scoring |
| Flask | Applicazione web e API REST |
| Beautiful Soup 4 | Parsing e preprocessing HTML |
| lxml | Elaborazione HTML |
| Docker Compose | Avvio di Elasticsearch |
| pytest | Test automatizzati |
| GitHub Actions | Integrazione continua |

## Architettura del sistema

```text
Dump Wikimedia Enterprise HTML
              |
              v
   Acquisizione in streaming
           (dump.py)
              |
              v
    Parsing e pulizia HTML
         (parsing.py)
              |
              v
      Indicizzazione bulk
         (indexer.py)
              |
              v
        Elasticsearch
              ^
              |
    Elaborazione delle query
         (searcher.py)
              ^
              |
     Applicazione Flask
          (webapp.py)
              ^
              |
      Interfaccia web / API
              ^
              |
            Utente
```

L'architettura separa l'acquisizione dei dati, il preprocessing, l'indicizzazione, il recupero dell'informazione e la presentazione dei risultati in moduli applicativi indipendenti.

## Dataset

Il dataset utilizzato è il dump italiano di Wikinotizie distribuito tramite Wikimedia Enterprise HTML.

| Proprietà | Valore |
|---|---|
| Fonte | Wikinotizie |
| Dataset | Wikimedia Enterprise HTML |
| Data dello snapshot | 20 marzo 2025 |
| Lingua | Italiano |
| Formato | JSON / NDJSON compresso |
| Operazioni bulk per prova di indicizzazione | 12.257 |
| Documenti univoci per prova di indicizzazione | 12.209 |

**Dataset ufficiale:**

[Scarica il dump Wikimedia Enterprise HTML](https://dumps.wikimedia.org/other/enterprise_html/runs/20250320/itwikinews-NS0-20250320-ENTERPRISE-HTML.json.tar.gz)

La pipeline estrae titoli, contenuti testuali, identificativi, URL delle fonti, date e categorie. Vengono esclusi redirect, record non validi, pagine vuote e contenuti esterni al namespace principale.

## Modello di Information Retrieval

### Analizzatore della lingua italiana

L'analizzatore personalizzato di Elasticsearch implementa la seguente pipeline:

```text
Testo in ingresso
    |
Tokenizzazione standard
    |
Gestione delle elisioni
    |
Conversione in minuscolo
    |
Rimozione delle stopword italiane
    |
Normalizzazione degli accenti
    |
Stemming italiano leggero
    |
Token indicizzati
```

L'obiettivo è consentire il recupero di termini linguisticamente correlati anche quando presentano forme superficiali differenti.

| Query | Esempio di corrispondenza |
|---|---|
| `elezione` | `elezioni` |
| `citta` | `città` |
| `universita` | `università` |
| `Italia` | `L'Italia` |

### Configurazioni di ranking

Il framework sperimentale confronta tre configurazioni:

| Configurazione | Analizzatore | Ranking | Pesi dei campi |
|---|---|---|---|
| A | Standard | BM25 | Uniformi |
| B | Italiano personalizzato | BM25 | Uniformi |
| C | Italiano personalizzato | BM25 | Titolo potenziato (`title^3`) |

**La configurazione B è quella predefinita dell'applicazione.** I risultati che corrispondono solo nel titolo o solo nel corpo sono ordinati per punteggio BM25 e, a parità di punteggio, per ID articolo crescente. Il peso `title^3` appartiene alla configurazione sperimentale storica C.

Le configurazioni B e C condividono lo stesso indice italiano. La modifica dei pesi in fase di ricerca non richiede una nuova indicizzazione.

## Installazione e avvio

### Prerequisiti

- Python 3.10 o superiore
- Git
- Docker e Docker Compose
- Connessione Internet per il download iniziale del dataset

### 1. Clonazione del repository

```bash
git clone https://github.com/pyxidious/wikinews-search-elasticsearch.git
cd wikinews-search-elasticsearch
```

### 2. Creazione dell'ambiente virtuale

```bash
python -m venv .venv
```

Linux / macOS:

```bash
source .venv/bin/activate
```

Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

### 3. Installazione delle dipendenze

```bash
python -m pip install -r requirements.txt
```

### 4. Avvio di Elasticsearch

```bash
docker compose up -d
```

Una volta avviato Elasticsearch, verificare la connessione:

```bash
curl http://localhost:9200
```

> **Avvertenza di sicurezza:** la configurazione Docker Compose fornita disabilita i meccanismi di sicurezza di Elasticsearch per facilitare lo sviluppo locale. Non deve essere utilizzata senza modifiche in un ambiente di produzione.

### 5. Download e indicizzazione del dataset

```bash
python -m wikinews_search download
python -m wikinews_search index
```

> **Attenzione:** il comando `index` ricrea l'indice Elasticsearch selezionato, sostituendone il contenuto precedente.

### 6. Avvio dell'applicazione web

```bash
python -m wikinews_search serve
```

L'applicazione è accessibile dal browser al seguente indirizzo:

**http://127.0.0.1:5000/**

## Demo rapida

Per utilizzare l'applicazione senza scaricare il dataset completo, è possibile generare e indicizzare un piccolo dataset sintetico contenente 11 articoli di esempio.

```bash
python scripts/make_sample_dump.py data/sample.json.tar.gz

python -m wikinews_search index --dump data/sample.json.tar.gz --index-name itwikinews_sample

python -m wikinews_search serve --index-name itwikinews_sample
```

L'utilizzo di un indice separato impedisce al dataset di esempio di sostituire il corpus principale.

### Launcher per Windows

Se è già disponibile un indice italiano popolato:

```powershell
.\scripts\start_demo.ps1
```

Per selezionare esplicitamente un indice:

```powershell
.\scripts\start_demo.ps1 -IndexName itwikinews_hw4_italiano
```

Il launcher avvia Elasticsearch se necessario, verifica l'indice selezionato, avvia Flask e apre il browser. Non crea, elimina o ricostruisce gli indici.

Per ulteriori informazioni consultare la [Guida alla demo](DEMO_GUIDE.md).

## Sintassi delle interrogazioni

Il motore supporta la sintassi `simple_query_string` di Elasticsearch.

| Query | Descrizione |
|---|---|
| `terremoto` | Ricerca di un singolo termine |
| `Roma Milano` | OR implicito |
| `Roma \| Milano` | OR esplicito |
| `Roma + Milano` | AND |
| `"banca centrale"` | Ricerca per frase |
| `elezioni -Roma` | Esclusione di un termine |
| `econom*` | Ricerca per prefisso |
| `teremoto~1` | Ricerca fuzzy con un errore consentito |

La ricerca per frase opera sui token analizzati e non sulle stringhe letterali. Stemming, rimozione delle stopword e normalizzazione degli accenti rimangono attivi.

I risultati possono inoltre essere filtrati per categoria o anno e ordinati per rilevanza o data.

## API REST

L'applicazione espone i seguenti endpoint:

| Metodo | Endpoint | Descrizione |
|---|---|---|
| GET | `/` | Interfaccia web di ricerca |
| GET | `/api/search` | Risultati della ricerca in JSON |
| GET | `/health` | Endpoint di verifica dello stato |

### Esempio di richiesta

```http
GET /api/search?q=terremoto&category=Italia&year=2023&sort=date&page=1&page_size=10
```

Mediante cURL:

```bash
curl "http://127.0.0.1:5000/api/search?q=terremoto&page=1&page_size=10"
```

### Parametri disponibili

| Parametro | Descrizione |
|---|---|
| `q` | Interrogazione testuale |
| `category` | Filtro per categoria |
| `year` | Filtro per anno |
| `sort` | Ordinamento per rilevanza o data |
| `page` | Numero della pagina |
| `page_size` | Risultati per pagina, fino a 50 |

## Configurazione

La connessione a Elasticsearch può essere configurata mediante variabili d'ambiente.

| Variabile | Valore predefinito |
|---|---|
| `ES_URL` | `http://localhost:9200` |
| `ES_INDEX` | `itwikinews` |
| `ES_USERNAME` | Non configurato |
| `ES_PASSWORD` | Non configurata |

L'interfaccia a riga di comando mette inoltre a disposizione i seguenti comandi:

| Comando | Descrizione |
|---|---|
| `download` | Download del dataset Wikimedia |
| `validate-dump` | Validazione del dataset senza Elasticsearch |
| `index` | Creazione e popolamento dell'indice |
| `serve` | Avvio dell'applicazione Flask |
| `stats` | Visualizzazione del numero di documenti indicizzati |

Ulteriori opzioni sono disponibili mediante:

```bash
python -m wikinews_search --help
```

## Valutazione sperimentale

Il progetto comprende due attività sperimentali distinte, dedicate ad aspetti fondamentali dei sistemi di Information Retrieval:

- **Efficacia del recupero:** rilevanza dei documenti restituiti.
- **Prestazioni del sistema:** efficienza nella gestione dei carichi di ricerca e indicizzazione.

### Valutazione della rilevanza

La valutazione consolidata comprende:

- 18 query sintetiche.
- 244 coppie query-documento.
- 210 articoli distinti.
- 15 gruppi di query.
- Due giudici di rilevanza basati su LLM: GPT-6 e Claude Opus 5.5.
- nDCG@10 come metrica primaria.
- Precision@5 e MRR@10 come metriche secondarie.

#### Risultati medi nDCG@10

| Configurazione | GPT-6 | Claude Opus 5.5 |
|---|---:|---:|
| A — Analizzatore standard | 0,8828 | 0,8193 |
| **B — Analizzatore italiano** | **0,9607** | **0,8916** |
| C — Analizzatore italiano + peso del titolo | 0,8926 | 0,8194 |

La configurazione B ottiene il valore medio di nDCG@10 più elevato secondo entrambi i giudici di rilevanza, limitatamente al pool sperimentale analizzato.

Tali risultati derivano esclusivamente da annotazioni generate mediante LLM. Non sono stati sottoposti a validazione umana e non costituiscono una dimostrazione della superiorità generalizzata dell'analizzatore italiano.

La metodologia completa, gli intervalli di confidenza, le analisi statistiche e le analisi di sensibilità sono disponibili nel [Rapporto finale di valutazione](experiments/llm-evaluation/FINAL_REPORT.md).

### Benchmark delle prestazioni

La campagna sperimentale del 18 novembre 2026 confronta le richieste dirette a Elasticsearch con le richieste HTTP elaborate attraverso Flask.

| Indicatore sperimentale | Valore |
|---|---:|
| Query sintetiche di benchmark | 94 |
| Celle sperimentali | 240 |
| Repliche per condizione | 5 |
| Richieste di ricerca misurate | 1.336.275 |
| Prove di indicizzazione | 20 |
| Documenti univoci per indicizzazione | 12.209 |
| Errori di indicizzazione bulk | 0 |
| Celle di capacità conformi al criterio prefissato | 113 / 120 |

I benchmark analizzano latenza delle interrogazioni, throughput, concorrenza, velocità di indicizzazione, occupazione dello spazio di archiviazione e differenze tra le configurazioni di ricerca.

Le misurazioni descrivono l'ambiente sperimentale e il carico di lavoro registrati, senza costituire una garanzia delle prestazioni in produzione.

Ulteriori dettagli sono disponibili nella [Documentazione dei benchmark](experiments/performance-20261118/README.md).

## Riproducibilità scientifica

Il repository conserva gli input sperimentali, i risultati storici, gli script di valutazione, i checksum e le procedure documentate di verifica.

Le metriche di rilevanza possono essere ricalcolate offline senza Elasticsearch e senza effettuare chiamate alle API dei modelli linguistici.

```bash
python -m pip install -r experiments/llm-evaluation/requirements-reproduction.txt

python -B experiments/llm-evaluation/reproduce.py --out .reproduction/llm
```

Le annotazioni originali rimangono inalterate durante il ricalcolo.

La riproducibilità dei risultati numerici deve essere distinta dalla riproducibilità della generazione delle annotazioni originali, per la quale alcuni prompt e parametri storici non sono disponibili.

Il ricalcolo completo delle prestazioni richiede l'archivio separato dei dati grezzi descritto nella documentazione sperimentale. Il relativo URL pubblico di download non è ancora stato assegnato.

Documentazione di riferimento:

- [Panoramica degli esperimenti](experiments/README.md)
- [Valutazione della rilevanza e riproducibilità](experiments/llm-evaluation/README.md)
- [Rapporto di verifica scientifica](experiments/llm-evaluation/FINAL_REPORT.md)
- [Benchmark delle prestazioni](experiments/performance-20261118/README.md)
- [Materiali per la ricerca e la pubblicazione](experiments/RELEASE_ASSETS.md)

## Struttura del repository

```text
wikinews-search-elasticsearch/
|
+-- .github/                 # Integrazione continua
+-- data/                    # Dataset e report generati
+-- experiments/             # Valutazione sperimentale
|   +-- llm-evaluation/      # Valutazione della rilevanza
|   +-- performance-20261118/# Benchmark prestazionali
|
+-- scripts/                 # Utility e launcher della demo
+-- tests/                   # Test automatizzati
+-- wikinews_search/         # Codice sorgente applicativo
|   +-- cli.py               # Interfaccia a riga di comando
|   +-- config.py            # Configurazione
|   +-- dump.py              # Acquisizione in streaming
|   +-- parsing.py           # Preprocessing HTML
|   +-- indexer.py           # Indicizzazione Elasticsearch
|   +-- searcher.py          # Elaborazione delle query
|   +-- statistics.py        # Statistiche di elaborazione
|   +-- webapp.py            # Applicazione Flask
|
+-- docker-compose.yml
+-- requirements.txt
+-- requirements-dev.txt
+-- pytest.ini
+-- DEMO_GUIDE.md
+-- TESTING.md
+-- README.md
```

## Testing

Installare le dipendenze di sviluppo:

```bash
python -m pip install -r requirements-dev.txt
```

Eseguire la suite di test:

```bash
python -m pytest
```

Il progetto comprende test unitari, test dell'applicazione web e test di integrazione con Elasticsearch.

In locale i test di integrazione vengono saltati quando Elasticsearch non è disponibile. GitHub Actions richiede che Elasticsearch sia operativo e segnala un errore se i test non riescono a connettersi.

Per approfondire la strategia di testing consultare [TESTING.md](TESTING.md).

## Limitazioni

- Il dataset rappresenta uno snapshot storico e non una raccolta di notizie continuamente aggiornata.
- La paginazione di Elasticsearch è limitata a una finestra di 10.000 risultati.
- Le date di creazione e modifica degli articoli possono differire dalle effettive date di pubblicazione giornalistica.
- Il preprocessing dell'HTML si basa parzialmente su euristiche e strutture note.
- Le annotazioni di rilevanza sono generate mediante AI e non sono state validate da giudici umani.
- Le query sperimentali sono sintetiche e potrebbero non rappresentare il comportamento degli utenti reali.
- La generazione delle annotazioni LLM originali non è completamente riproducibile.
- Il ricalcolo completo delle metriche prestazionali richiede un archivio separato dei dati grezzi.

## Contesto accademico

Il progetto è stato originariamente sviluppato come Homework 4 del corso universitario di **Ingegneria dei Dati**.

L'attività approfondisce l'applicazione pratica dei seguenti ambiti:

- Acquisizione e preprocessing dei dati.
- Sistemi di Information Retrieval.
- Natural Language Processing.
- Indicizzazione inversa.
- Ranking di rilevanza.
- Ottimizzazione dei motori di ricerca.
- Progettazione sperimentale e valutazione delle prestazioni.
- Riproducibilità computazionale.

## Attribuzione dei dati e licenze

Gli articoli giornalistici provengono da [Wikinotizie](https://it.wikinews.org/), un progetto Wikimedia.

Le informazioni relative alle licenze dei singoli articoli devono essere verificate consultando le pagine originali e il campo `license` presente nel dataset Wikimedia.

I software e le librerie di terze parti rimangono soggetti alle rispettive licenze.