# 🧠 LLM Training From Scratch

An end-to-end **Large Language Model (LLM) training project** that demonstrates the complete workflow of building and training a small GPT-style language model from scratch.

The project covers **text preprocessing, BPE tokenization, Transformer-based model construction, training, validation, checkpointing, evaluation, text generation, and interactive inference**.

The implementation is designed as an educational and practical project for understanding how modern language models work internally.

---

## 🚀 Project Highlights

- GPT-style Transformer language model
- Approximately **500K parameter Nano LLM**
- Custom **BPE tokenizer**
- Raw text preprocessing pipeline
- Training and validation workflow
- Checkpoint saving and loading
- Resume training from checkpoints
- Loss and perplexity evaluation
- Text generation
- Temperature-based sampling
- Top-K sampling
- Top-P / nucleus sampling
- Interactive terminal chatbot
- Web-based chat interface
- Model evaluation utilities
- Model comparison utilities
- Automated testing
- CPU-friendly training configuration

---

## 🎯 Project Objectives

The primary objectives of this project are:

1. Understand the internal architecture of a GPT-style language model.
2. Build a small Transformer-based language model.
3. Train a custom tokenizer using Byte Pair Encoding (BPE).
4. Convert raw text into tokenized training data.
5. Train the model using next-token prediction.
6. Evaluate the model using validation loss and perplexity.
7. Save and restore model checkpoints.
8. Generate text using different sampling strategies.
9. Build an interactive chatbot for testing the trained model.
10. Understand the complete LLM development lifecycle from data preparation to inference.

---

# 🏗️ LLM Architecture

The project uses a small GPT-style Transformer architecture.

```text
                    Raw Text
                       │
                       ▼
              Text Preprocessing
                       │
                       ▼
                 BPE Tokenizer
                       │
                       ▼
                 Token IDs
                       │
                       ▼
              Token Embeddings
                       │
                       ▼
           Positional Information
                       │
                       ▼
        ┌───────────────────────────┐
        │      Transformer Block    │
        │                           │
        │  Multi-Head Attention     │
        │           ↓               │
        │  Feed Forward Network     │
        │           ↓               │
        │  Layer Normalization      │
        └───────────────────────────┘
                       │
                       ▼
                 Output Layer
                       │
                       ▼
                 Next Token
                       │
                     
                       
                       
🔄 Training Pipeline
         Raw Dataset
    │
    ▼
Data Cleaning
    │
    ▼
Text Preprocessing
    │
    ▼
BPE Tokenizer Training
    │
    ▼
Tokenization
    │
    ▼
Train / Validation Split
    │
    ▼
Sequence Preparation
    │
    ▼
GPT Model Initialization
    │
    ▼
Model Training
    │
    ▼
Validation
    │
    ▼
Checkpoint Saving
    │
    ▼
Model Evaluation
    │
    ▼
Text Generation
    │
    ▼
Interactive Chat

🧩 Main Components
1. Data Processing

The data pipeline prepares raw text for language-model training.

The preprocessing stage handles:

Raw text loading
Text cleaning
Normalization
Dataset preparation
Training/validation separation
Token sequence preparation
2. BPE Tokenizer

The project uses a Byte Pair Encoding (BPE) tokenizer.

The tokenizer converts raw text into numerical token IDs that can be processed by the neural network.

Raw Text
   ↓
BPE Tokenizer
   ↓
Tokens
   ↓
Token IDs

BPE provides a practical way to represent words, subwords, and uncommon terms while keeping the vocabulary manageable.

3. GPT-Style Transformer

The core model is a small GPT-style Transformer.

The model contains the fundamental components used in modern Transformer language models:

Token embeddings
Positional information
Self-attention
Multi-head attention
Feed-forward layers
Layer normalization
Residual connections
Output projection

The model is trained using next-token prediction.

For example:

Input:
"The cat is"

Target:
"sleeping"

📊 Model Configuration

The project is designed around a small Nano GPT model of approximately 500K parameters.

The small model size makes the project suitable for:

Learning
Experimentation
Local development
CPU-based testing
Understanding Transformer internals

Exact training performance depends on the dataset, tokenizer configuration, hardware, training duration, and hyperparameters used during execution.

📈 Model Evaluation

The project includes evaluation functionality for monitoring model performance.

Primary evaluation concepts include:

Training Loss

Measures how well the model predicts the training data.

Validation Loss

Measures how well the model generalizes to unseen validation data.

Perplexity

Perplexity provides an interpretable measure of language-model uncertainty.

A lower perplexity generally indicates better predictive performance on the evaluation dataset.


LLM_TRAINING/
│
├── data/
│   └── Dataset and processed data
│
├── tokenizer/
│   └── BPE tokenizer implementation
│
├── models/
│   └── GPT / Transformer model components
│
├── training/
│   └── Training pipeline and utilities
│
├── evaluation/
│   └── Evaluation and model analysis
│
├── tests/
│   └── Automated tests
│
├── checkpoints/
│   └── Saved model checkpoints
│
├── chat/
│   └── Interactive chat functionality
│
├── deployment/
│   └── Deployment-related components
│
├── comparison/
│   └── Model comparison utilities
│
├── requirements.txt
│
└── README.md


🛠️ Technologies Used
Programming
Python
Deep Learning
PyTorch
Transformer architecture
Neural networks
Natural Language Processing
BPE Tokenization
Token embeddings
Language modeling
Next-token prediction
Data Processing
Python-based preprocessing
Dataset preparation
Evaluation
Training loss
Validation loss
Perplexity
Text generation evaluation
Development
Git
GitHub
VS Code
Python virtual environments


▶️ Running the Project

The exact execution flow depends on the training configuration in the repository.

The general workflow is:

1. Prepare the dataset
2. Train the tokenizer
3. Prepare tokenized data
4. Initialize the model
5. Start training
6. Save checkpoints
7. Evaluate the model
8. Launch the chat interface
                       
                       ▼
                Generated Text
