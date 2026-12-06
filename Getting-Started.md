# Getting Started

## Requirements

- Python 3.13 (earlier 3.x versions are likely fine)
- `pytest` for the tests
- `flask` for the web version

```
pip install pytest flask
```

## Run the command-line app

```
python -m src.cli
```

## Run the web app

```
python run_web.py
```

Then open <http://127.0.0.1:5000> in a browser.

## Load the sample cards

`biology_cards_full.csv` holds 612 Edexcel Biology cards with the columns `topic, subtopic, question, answer, difficulty` (1 = recall, 2 = explain, 3 = higher or calculation). Use the import option in the menu (or on the web page) and give it the file name. Rows that are invalid or already in the deck are skipped and reported.

## Run the tests

```
python -m pytest
```

## Run the benchmarks

```
python -m benchmarks.benchmark_sorts
python -m benchmarks.benchmark_sorts --quick
python -m benchmarks.benchmark_sorts --large
```

Replace `benchmark_sorts` with another benchmark name (for example `benchmark_scheduler`, `benchmark_search`, `benchmark_deck`, `benchmark_spellcheck`). Results are saved in `benchmarks/results/`.