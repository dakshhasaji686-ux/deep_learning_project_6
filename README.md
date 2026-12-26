
# PR 6 – Opening the Transformer: Attention, Encoder, Decoder & Inference

## Project Overview
This project explores Transformer architecture using Python, TensorFlow and Keras. It covers attention mechanisms, encoder and decoder architectures, pretrained language models, text generation and practical NLP applications.

## Technologies Used
- Python 3.13.5
- TensorFlow 2.20.0
- Keras 3.15.1
- KerasHub 0.34.1
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## Pretrained Models
- **DistilBERT:** Encoder-only architecture for text understanding.
- **GPT-2:** Decoder-only architecture for text generation.
- **T5-small:** Encoder-decoder architecture for translation and summarisation.

## Project Tasks

### Task 1: Introduction to Transformers
- Transformer history and evolution.
- Tokenization and batching.
- Model architecture and applications.
- Advantages and disadvantages.

### Task 2: Self-Attention
- Query, Key and Value.
- Scaled dot-product attention.
- Luong attention comparison.
- Attention visualisation.

### Task 3: Multi-Head Attention
- Multi-head attention mechanism.
- Positional encoding.
- Learned positional embeddings.
- Layer Normalization and Batch Normalization.

### Task 4: Transformer Encoder
- Encoder architecture.
- Bidirectional attention.
- Causal masking.
- Padding masks and masked language modelling.

### Task 5: Transformer Decoder
- Decoder architecture and cross-attention.
- English-to-French translation.
- Autoregressive text generation.
- Greedy, Beam Search, Top-k and Top-p decoding.

### Task 6: Evaluation and Mini Application
- IMDB sentiment classification.
- Accuracy, Precision, Recall and F1-score.
- Sequence truncation experiments.
- Inference time analysis.
- Hallucination demonstration.
- Transformer-based mini application.

## Installation

Create a virtual environment:

```bash
py -3.13 -m venv .venv
.venv\Scripts\activate
```

Install the required libraries:

```bash
pip install -r requirements.txt
```

Check the environment:

```bash
python check_environment.py
```

## Run the Project

```bash
jupyter lab
```

Open `DL_PR6.ipynb` and run all cells sequentially.

## Project Structure

```text
PR6-TensorFlow-Transformer/
│
├── DL_PR6.ipynb
├── requirements.txt
├── README.md
├── check_environment.py
└── run_windows.bat
```

## Learning Outcomes
- Understanding Transformer architecture.
- Implementing attention mechanisms using TensorFlow.
- Working with pretrained language models.
- Understanding encoder and decoder architectures.
- Performing sentiment analysis and text generation.
- Evaluating NLP models and their limitations.

## Conclusion
This project provides practical experience with Transformer architecture, attention mechanisms and pretrained language models using TensorFlow and Keras.

**Language:** Python 3.13.5  
**Framework:** TensorFlow & Keras  
**Domain:** Deep Learning and Natural Language Processing (NLP)

