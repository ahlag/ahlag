<div align="center">

# 👋 Hi, I'm Chang Yong Lik <img src="https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/other/showdown/25.gif" height="40" alt="Pikachu">

**Software engineer in Tokyo**

LLM inference · Search · Deep learning framework numerics

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/cylik/)
[![Kaggle](https://img.shields.io/badge/Kaggle-20BEFF?style=for-the-badge&logo=kaggle&logoColor=white)](https://www.kaggle.com/cylik93)
[![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)](https://huggingface.co/lik93)

</div>

---

## 🚀 What I work on

I spend most of my open-source time making models run faster and search return the right thing, especially for Chinese, Japanese and Korean text.

### ⚡ LLM inference

- 🍎 **[vllm-metal](https://github.com/vllm-project/vllm-metal)**: MoE execution on PyTorch MPS, then 31 to 75% faster Granite MoE decoding on Apple Silicon. [Backend](https://github.com/vllm-project/vllm-metal/pull/1660) · [Grouped GEMM](https://github.com/vllm-project/vllm-metal/pull/1665) · [GPU wait](https://github.com/vllm-project/vllm-metal/pull/1667)
- 🈶 **Speculative decoding for CJK**: an EAGLE-3 head for Qwen3-8B extended to Traditional Chinese ([model](https://huggingface.co/lik93/Qwen3-8B-eagle3-multilingual-zh-hant)).

### 🔎 Search

- 🧭 **[OpenSearch](https://github.com/opensearch-project/OpenSearch)**, **[neural-search](https://github.com/opensearch-project/neural-search)**, **[k-NN](https://github.com/opensearch-project/k-NN)**, **[ml-commons](https://github.com/opensearch-project/ml-commons)**: correctness fixes in hybrid query, vector search and CJK text handling.
- 🪶 **[Lucene](https://github.com/apache/lucene)**: independent iterators for sparse `KnnVectorValues`. [Fix](https://github.com/apache/lucene/pull/17071)

### 🧮 Framework numerics

- 🔢 **[JAX](https://github.com/jax-ml/jax)**, **[TensorFlow](https://github.com/tensorflow/tensorflow)**, **[Keras](https://github.com/keras-team/keras)**, **[MLIR](https://github.com/llvm/llvm-project)**: accuracy and special-value fixes, such as [float64 `gamma`](https://github.com/jax-ml/jax/pull/41731) and [complex eigenvalues under XLA](https://github.com/tensorflow/tensorflow/pull/130003).

### 🗄️ Data systems

- 🦀 **[delta-rs](https://github.com/delta-io/delta-rs)**, **[arrow-rs](https://github.com/apache/arrow-rs)**, **[DataFusion](https://github.com/apache/datafusion)**: fixes in the Rust data stack.

---

## 🛠️ Tools I reach for

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![JAX](https://img.shields.io/badge/JAX-5E35B1?style=flat-square&logo=google&logoColor=white)
![vLLM](https://img.shields.io/badge/vLLM-30A2FF?style=flat-square)
![OpenSearch](https://img.shields.io/badge/OpenSearch-005EB8?style=flat-square&logo=opensearch&logoColor=white)
![Lucene](https://img.shields.io/badge/Lucene-019B8F?style=flat-square&logo=apache&logoColor=white)

---

## 🌏 About me

🇲🇾 Originally from Malaysia, 🇯🇵 in Tokyo since junior high school.

🗣️ I speak English, Mandarin, Cantonese, Japanese and Malay, which is why much of my work is about CJK text.

🥾 Away from the keyboard: hiking, cycling and travel.
