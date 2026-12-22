<div align="center">

# 👋 Hi, I'm Chang Yong Lik <img src="https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/other/showdown/25.gif" height="40" alt="Pikachu">

**Software engineer in Tokyo**

LLM inference · Search & retrieval · Numerical computing

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/cylik/)
[![Kaggle](https://img.shields.io/badge/Kaggle-20BEFF?style=for-the-badge&logo=kaggle&logoColor=white)](https://www.kaggle.com/cylik93)
[![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)](https://huggingface.co/lik93)

</div>

---

## 🚀 What I work on

I build and optimize ML systems, with a particular interest in inference performance, retrieval correctness and multilingual models.

### ⚡ LLM inference

- **[vLLM Metal](https://github.com/vllm-project/vllm-metal)**: Implemented MoE execution on PyTorch MPS and made Granite MoE decoding 31 to 75% faster on Apple Silicon. [Backend](https://github.com/vllm-project/vllm-metal/pull/1660) · [Grouped GEMM](https://github.com/vllm-project/vllm-metal/pull/1665) · [GPU synchronization](https://github.com/vllm-project/vllm-metal/pull/1667)
- **Speculative decoding**: Extended an EAGLE-3 draft head for Qwen3-8B to support Traditional Chinese. [Model](https://huggingface.co/lik93/Qwen3-8B-eagle3-multilingual-zh-hant)

### 🔎 Search & retrieval

- **[Apache Lucene](https://github.com/apache/lucene)**: Fixed shared iterator state in sparse vector fields. [PR](https://github.com/apache/lucene/pull/17071)
- **[OpenSearch](https://github.com/opensearch-project/OpenSearch)**: Fixed hybrid query scoring under explain, vector search and CJK text handling. [PR](https://github.com/opensearch-project/neural-search/pull/2104)

### 🧮 Numerical computing

- **[JAX](https://github.com/jax-ml/jax)**: Improved float64 gamma accuracy by directly evaluating the Lanczos approximation. [PR](https://github.com/jax-ml/jax/pull/41731)
- **TensorFlow, Keras & MLIR**: Fixed numerical accuracy and special-value handling across deep learning frameworks.

### 🗄️ Data systems

- **delta-rs, arrow-rs & DataFusion**: Contributed correctness fixes across the Rust data ecosystem.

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
