# LLM Tokenzier in C++ (0): Port from Python

## Why Tokenizer in C++

### Serving GPT2

I am trying to run the HuggingFace GPT2 model on a smart phone. To tokenize the text data, I was supposed to use HuggingFace’s GPT2 tokenizer. Unfortunately, HuggingFace only offers the Python version and declined to offer a C/C++ version in [Mar 2020](https://github.com/huggingface/tokenizers/issues/185#issuecomment-594615029).

HuggingFace does offer a [Rust version](https://github.com/huggingface/tokenizers). But I'm worried that putting Rust into mobile development will create more problems.

According to [their document](https://docs.nvidia.com/deeplearning/nemo/user-guide/docs/en/stable/nlp/nemo_megatron/gpt/gpt_training.html#quick-start), NVIDIA NeMo project uses the Google Sentencepiece tokenizer library, which is in C++.  However, reading the source of HuggingFace [GPT2’s tokenizer](https://huggingface.co/docs/transformers/v4.26.0/en/model_doc/gpt2#transformers.GPT2Tokenizer), I noticed that it is of a different kind — a byte-pair encoding tokenizer. According to HuggingFace’s [nice guide](https://huggingface.co/docs/transformers/tokenizer_summary) to tokenizers, 

>Each model has its own tokenizer type. 
A pretrained model only performs properly if you feed it an input that was tokenized with the same rules that were used to tokenize its training data.


This guide also explains the three main types of tokenizers used with Transformer models: byte-pair encoding (BPE), WordPiece, and SentencePiece.  

Therefore, I decided to translate HuggingFace’s GPT2 tokenizer from Python to C++. HuggingFace’s Python tokenizer project offers steps for an [editable install](https://huggingface.co/docs/transformers/installation#editable-install). Following this guide, I git-cloned the source code, and added print invocations here and there in the Python source code to understand what the code is doing. I can also run a simple Python script using pdb to trace the chain of function calls.
