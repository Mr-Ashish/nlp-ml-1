# Real Estate NLP

NLP analysis on a real estate dataset using Python and scikit-learn.

## Goals

- Explore and clean real estate text data
- Apply NLP techniques (tokenization, vectorization, classification/clustering)
- Extract insights from property descriptions and listings

## Project Structure

```
nlp-ml-1/
├── data/
│   ├── raw/          # original dataset (not tracked in git)
│   └── processed/    # cleaned/transformed data (not tracked in git)
├── notebooks/        # Jupyter notebooks for exploration
├── src/              # reusable Python modules
├── requirements.txt
└── README.md
```

## Setup

```bash
# Create and activate virtual environment
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

## Stack

- **pandas** — data loading and manipulation
- **scikit-learn** — ML models and text vectorization
- **nltk** — NLP preprocessing
- **matplotlib / seaborn** — visualization
- **kaggle** — dataset download
