# 🧠 Custom Byte Pair Encoding (BPE) Tokenizer and Autoregressive Causal Language Model from Scratch

## 📌 Project Overview

This project demonstrates the implementation of a **Byte Pair Encoding (BPE) Tokenizer** and an **Autoregressive Causal Language Model** from scratch using Python. The objective is to understand the core concepts behind modern Large Language Models (LLMs) by building their fundamental components without relying on pre-trained tokenizers or language modeling libraries.

The project covers the complete workflow, from text preprocessing and vocabulary creation to tokenization, model training, and text generation.

---

## 🎯 Objectives

- Build a Byte Pair Encoding (BPE) tokenizer from scratch.
- Learn how subword tokenization works.
- Implement an autoregressive causal language model.
- Train the model on text datasets.
- Generate coherent text using next-token prediction.
- Gain practical knowledge of Natural Language Processing (NLP) and Large Language Models (LLMs).

---

## ✨ Features

- ✅ Custom Byte Pair Encoding (BPE) implementation
- ✅ Vocabulary generation using merge operations
- ✅ Text encoding and decoding
- ✅ Data preprocessing pipeline
- ✅ Token frequency analysis
- ✅ Autoregressive causal language modeling
- ✅ Next-token prediction
- ✅ Text generation from trained model
- ✅ Modular and well-structured Python code
- ✅ Easy to understand for beginners

---

## 🛠️ Technologies Used

- Python 3.x
- NumPy
- Pandas
- Matplotlib (Optional)
- PyTorch / TensorFlow (depending on implementation)
- Jupyter Notebook

---

## 📂 Project Structure

```
Custom-Byte-Pair-Encoding-BPE-Tokenizer-and-Autoregressive-Causal-Language-Model-from-Scratch/
│
├── data/
│   ├── dataset.txt
│
├── tokenizer/
│   ├── bpe_tokenizer.py
│   ├── vocabulary.py
│
├── model/
│   ├── causal_language_model.py
│   ├── train.py
│   ├── generate.py
│
├── notebooks/
│   ├── experiments.ipynb
│
├── outputs/
│   ├── generated_text.txt
│
├── requirements.txt
├── README.md
└── LICENSE
```

---

## ⚙️ How It Works

### 1. Data Preprocessing
- Load the text dataset.
- Clean and normalize the text.
- Split into words and characters.

### 2. Byte Pair Encoding (BPE)
- Initialize vocabulary.
- Count character pair frequencies.
- Merge the most frequent pairs.
- Repeat until the desired vocabulary size is reached.
- Encode and decode text using learned merges.

### 3. Language Model
- Convert tokens into numerical IDs.
- Train an autoregressive causal language model.
- Predict the next token based on previous tokens.
- Generate new text sequences.

---

## 🚀 Installation

Clone the repository:

```bash
git clone https://github.com/yourusername/Custom-Byte-Pair-Encoding-BPE-Tokenizer-and-Autoregressive-Causal-Language-Model-from-Scratch.git
```

Move into the project directory:

```bash
cd Custom-Byte-Pair-Encoding-BPE-Tokenizer-and-Autoregressive-Causal-Language-Model-from-Scratch
```

Install the required packages:

```bash
pip install -r requirements.txt
```

---

## ▶️ Usage

Train the tokenizer:

```bash
python tokenizer/bpe_tokenizer.py
```

Train the language model:

```bash
python model/train.py
```

Generate text:

```bash
python model/generate.py
```

---

## 📊 Applications

- Large Language Models (LLMs)
- Natural Language Processing (NLP)
- Machine Translation
- Text Generation
- Chatbots
- Text Summarization
- AI Research
- Educational Purposes

---

## 📚 Learning Outcomes

Through this project, you will learn:

- Tokenization techniques
- Byte Pair Encoding (BPE)
- Vocabulary construction
- Neural language modeling
- Next-token prediction
- Sequence generation
- Fundamentals of transformer-based language models

---

## 🔮 Future Improvements

- Add Transformer architecture
- Implement Multi-Head Attention
- Support larger datasets
- GPU acceleration
- Beam Search text generation
- Save and load trained models
- Interactive inference interface
- Fine-tuning on custom datasets

---

## 🤝 Contributing

Contributions are welcome!

1. Fork the repository.
2. Create a new branch.
3. Make your changes.
4. Commit your changes.
5. Push to your branch.
6. Open a Pull Request.

---

*

Computer Science Student | AI & Machine Learning Enthusiast

If you found this project useful, don't forget to ⭐ star the repository!
