# GPT-2 Poem Generator

A **GPT-2 fine-tuned model** that generates poems from a given title.
The model was trained using the **Poetry Foundation Poems dataset** and optimized using **QLoRA with 4-bit quantization
** to reduce GPU memory requirements.

The system learns the structure of poems and generates creative text conditioned on a title prompt.

📒 Kaggle Notebook
[https://www.kaggle.com/code/youssef019/poem-generation-gpt-2](https://www.kaggle.com/code/youssef019/poem-generation-gpt-2)

🤗 HuggingFace Model
[https://huggingface.co/yosef-samy019/gpt-poem-generator](https://huggingface.co/yosef-samy019/gpt-poem-generator)

---

# Example Generation

* ![img.png](img.png)
* ![img_1.png](img_1.png)

---

# Architecture Overview

The system is based on **GPT-2**, a transformer language model trained to predict the next token in a sequence.
Fine-tuning adapts the model to generate poetry style text. ([Hugging Face][1])
![img_2.png](img_2.png)

---

# Project Pipeline

The full workflow consists of:

1. Dataset loading
2. Data preprocessing
3. Prompt formatting
4. Tokenization
5. QLoRA preparation
6. Fine-tuning GPT-2
7. Inference
8. Model publishing

---

# Dataset

Dataset used:

**Poetry Foundation Poems**

[https://huggingface.co/datasets/suayptalha/Poetry-Foundation-Poems](https://huggingface.co/datasets/suayptalha/Poetry-Foundation-Poems)

Each record contains:

* Title
* Poem
* Poet
* Tags

For this project only **Title** and **Poem** were used.

---

# Data Preprocessing

Before training, the dataset is cleaned and normalized.

### Title processing

Titles are:

* converted to lowercase
* stripped of punctuation
* normalized to remove repeated spaces

### Poem processing

Poems are:

* stripped of excessive whitespace
* normalized into continuous text

---

# Training Format

Each poem is converted into a structured prompt format.

```
<title> poem_title <start> poem_text <end>
```

Example:

```
<title> silent night <start> the wind moves slowly across the sky ... <end>
```

These tokens help the model understand:

* where the title begins
* where the poem starts
* where the poem ends

---

# Model

Base model:

**GPT-2 (124M parameters)**

[https://huggingface.co/openai-community/gpt2](https://huggingface.co/openai-community/gpt2)

GPT-2 is a **causal language model** that generates text by predicting the next token in a sequence.

In this project it is fine-tuned to generate poems conditioned on titles.

---

# Memory Optimization (QLoRA)

Training large language models normally requires large GPU memory.

To solve this problem, the model uses:

**QLoRA (Quantized Low Rank Adaptation)**

Key techniques used:

* 4-bit quantization
* LoRA adapters
* gradient checkpointing

Benefits:

* much lower VRAM usage
* faster training
* small trainable parameter count

Only the **LoRA layers are trained**, while the original GPT-2 weights remain frozen.

---

# Training

Training was performed using the **HuggingFace Trainer API**.

Main configuration:

* Epochs: 10
* Learning rate: 2e-4
* Gradient accumulation: 8
* FP16 training enabled
* Validation evaluation each epoch

Model checkpoints are saved after each epoch.

---

# Training Results

![img_3.png](img_3.png)

---

# Inference

Poem generation works by providing only the **title**.

Prompt format:

```
<title> your_title <start>
```

Example:

```
<title> sunday morning <start>
```

The model then generates the poem until `<end>` is produced.

Sampling parameters used:

* temperature
* top-k
* top-p
* repetition penalty

These parameters help produce **more creative and diverse poems**.

---

# Model Usage

Load the model from HuggingFace:

```python
from transformers import AutoModelForCausalLM, AutoTokenizer
```

Model repository:

[https://huggingface.co/yosef-samy019/gpt-poem-generator](https://huggingface.co/yosef-samy019/gpt-poem-generator)

---

# References

Kaggle Training Notebook
[https://www.kaggle.com/code/youssef019/poem-generation-gpt-2](https://www.kaggle.com/code/youssef019/poem-generation-gpt-2)

HuggingFace Model
[https://huggingface.co/yosef-samy019/gpt-poem-generator](https://huggingface.co/yosef-samy019/gpt-poem-generator)
