# NVIDIA GENL Practice Notebooks

This repository contains beginner-friendly Python practice notebooks for machine learning, NLP preprocessing, model conversion, and Hugging Face Transformers workflows.

## Contents

| Notebook                         | Topic                                                                                     |
| -------------------------------- | ----------------------------------------------------------------------------------------- |
| `Classification_demo.ipynb`      | Iris dataset exploration, logistic regression training, and accuracy evaluation           |
| `spacy_preprocessing_demo.ipynb` | Numeric scaling and categorical encoding with scikit-learn                                |
| `tokenization_demo.ipynb`        | spaCy tokenization and named entity recognition using tweet sentiment data                |
| `transformers_demo.ipynb`        | Hugging Face pipelines for sentiment analysis, NER, question answering, and summarization |
| `ONNX_demo.ipynb`                | Training a TensorFlow MNIST model and exporting it to ONNX                                |

## Setup

Create and activate a virtual environment:

```bash
python -m venv .venv
.venv\Scripts\activate
```

Install the dependencies:

```bash
pip install -r dependencies.txt
```

Download the spaCy English model used by `tokenization_demo.ipynb`:

```bash
python -m spacy download en_core_web_sm
```

## Running the Notebooks

Start Jupyter from the project folder:

```bash
jupyter notebook
```

Then open any `.ipynb` file and run the cells from top to bottom.

## Notes

- `tokenization_demo.ipynb` expects a local `Tweets.csv` file with `text` and `airline_sentiment` columns.
- `ONNX_demo.ipynb` creates a `model.onnx` file after training and conversion.
- Some Transformer pipelines may download model files the first time they are run.
