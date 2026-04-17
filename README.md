# 🧠 LLM-KT-Code

**Large Language Models for Knowledge Tracing**

A research-focused implementation of **LLM-based Knowledge Tracing (KT)**, demonstrating how Large Language Models can enhance learning analytics, recommendation systems, and student performance prediction.

---

## 📌 Overview

This project explores how **Large Language Models (LLMs)** can be integrated into **Knowledge Tracing (KT)** systems to improve prediction accuracy and personalization.

Traditional KT models rely on historical interaction data, while LLM-KT enhances them by:

* Leveraging semantic understanding from LLMs
* Generating richer feature representations
* Improving generalization across datasets

---

## 🚀 Key Features

* 🧠 LLM-enhanced knowledge tracing
* 📊 Dataset preprocessing pipeline
* ⚡ Training and evaluation scripts
* 🔍 Model performance analysis
* 🔗 Easy integration with existing KT models

---

## 📂 Project Structure

```bash
LLM-KT-Code/
│
├── configs/             # Configuration files
├── examples/            # Data preprocessing & scripts
├── pykt/                # Core KT framework
├── models/              # LLM-KT models
├── datasets/            # Dataset handling
├── scripts/             # Training & evaluation scripts
├── requirements.txt
└── README.md
```

---

## 🧑‍💻 Prerequisites

* Python 3.6+
* PyTorch
* NumPy, Pandas
* CUDA (optional for GPU training)

---

## ⚙️ Installation

```bash
# Create environment
conda create -n llmkt python=3.8
conda activate llmkt

# Clone repo
git clone https://github.com/VEERAPANDI/LLM-KT-Code.git
cd LLM-KT-Code

# Install dependencies
pip install -r requirements.txt
```

---

## 📥 Dataset Preparation

Download datasets from:

👉 [https://pykt-toolkit.readthedocs.io/en/latest/datasets.html](https://pykt-toolkit.readthedocs.io/en/latest/datasets.html)

Preprocess dataset:

```bash
cd examples
python data_preprocess.py --dataset_name=ednet_all
```

---

## 🏋️ Training

```bash
python train.py --seq_len 200
```

Or distributed training:

```bash
python -m torch.distributed.launch \
  --nproc_per_node=1 train.py --seq_len=200
```

---

## 📊 Evaluation

```bash
python evaluate.py --model_path /path/to/model
```

---

## 🧪 Use Cases

* 🎓 Intelligent tutoring systems
* 📈 Student performance prediction
* 📚 Personalized learning paths
* 🛒 Recommendation systems

---

## 🧠 How LLM-KT Works

LLM-KT enhances traditional models by:

1. Generating semantic embeddings using LLMs
2. Injecting features into intermediate layers
3. Allowing models to reconstruct knowledge states

This approach improves flexibility and works across multiple collaborative filtering and KT models ([CatalyzeX][1])

---

## 🛠 Tech Stack

* Python
* PyTorch
* LLM frameworks (HuggingFace / OpenAI)
* pyKT Toolkit

---

## 🤝 Contributing

Contributions are welcome!

1. Fork the repository
2. Create a branch
3. Commit changes
4. Submit a Pull Request

---

## ⭐ Support

If you find this useful, give it a ⭐ on GitHub!

---

## 📜 License

MIT License

---

## 📚 References

* LLM-KT Research Paper
* Knowledge Tracing literature
* pyKT Toolkit Documentation
