# Chang Yong Lik

ML engineer in Tokyo. I work on LLM inference, search, and the numerics underneath deep learning frameworks, mostly through open source.

## What I work on

**LLM inference**
- [vllm-metal](https://github.com/vllm-project/vllm-metal): 6 merged PRs on Apple Silicon serving. Recent: MoE experts on PyTorch MPS with `grouped_mm` (#1660, #1665) and removing a per-layer GPU wait (#1667), which took Granite decode from 89 to 156 tok/s.
- Speculative decoding for CJK: an EAGLE-3 head for Qwen3-8B extended to Traditional Chinese ([model](https://huggingface.co/lik93/Qwen3-8B-eagle3-multilingual-zh-hant)), with an RFC in vLLM for training-language metadata.

**Search**
- [OpenSearch](https://github.com/opensearch-project/OpenSearch), [neural-search](https://github.com/opensearch-project/neural-search), [k-NN](https://github.com/opensearch-project/k-NN), [ml-commons](https://github.com/opensearch-project/ml-commons): 18 merged PRs, mostly correctness fixes in hybrid query, vector search and CJK text handling.
- [Lucene](https://github.com/apache/lucene): independent iterators for sparse `KnnVectorValues` (#17071).
- [ja-highlighter](https://github.com/ahlag/ja-highlighter): a sentence highlighter model for Japanese, Chinese and English.

**Framework numerics**
- [JAX](https://github.com/jax-ml/jax), [TensorFlow](https://github.com/tensorflow/tensorflow), [Keras](https://github.com/keras-team/keras), [MLIR](https://github.com/llvm/llvm-project): accuracy and special-value fixes, such as float64 `gamma` (jax#41731) and complex eigenvalues under XLA (tf#130003).

**Data systems**
- [delta-rs](https://github.com/delta-io/delta-rs), [arrow-rs](https://github.com/apache/arrow-rs), [DataFusion](https://github.com/apache/datafusion): 12 merged fixes.

## About

Originally from Malaysia, in Tokyo since junior high school. I speak English, Mandarin, Cantonese, Japanese and Malay, which is why much of my work is about CJK text.

[LinkedIn](https://www.linkedin.com/in/cylik/) · [Kaggle](https://www.kaggle.com/cylik93)
