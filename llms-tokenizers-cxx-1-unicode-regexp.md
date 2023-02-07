# LLM Tokenziers in C++ (1): Unicode Regexp

## Why Tokenizer in C++

I am trying to run the HuggingFace GPT2 model on a smart phone. To tokenize the text data, I was supposed to use HuggingFace’s GPT2 tokenizer. Unfortunately, HuggingFace only offers the Python version and declined to offer a C/C++ version in [Mar 2020](https://github.com/huggingface/tokenizers/issues/185#issuecomment-594615029). HuggingFace does offer a [Rust version](https://github.com/huggingface/tokenizers). But I'm worried that putting Rust into mobile development will create more problems.

According to [their document](https://docs.nvidia.com/deeplearning/nemo/user-guide/docs/en/stable/nlp/nemo_megatron/gpt/gpt_training.html#quick-start), NVIDIA NeMo project uses the Google Sentencepiece tokenizer library, which is in C++.  However, reading the source of HuggingFace [GPT2’s tokenizer](https://huggingface.co/docs/transformers/v4.26.0/en/model_doc/gpt2#transformers.GPT2Tokenizer), I noticed that it is of a different kind — a byte-pair encoding tokenizer. According to HuggingFace’s [nice guide](https://huggingface.co/docs/transformers/tokenizer_summary) to tokenizers, 

>Each model has its own tokenizer type. 
A pretrained model only performs properly if you feed it an input that was tokenized with the same rules that were used to tokenize its training data.


This guide also explains the three main types of tokenizers used with Transformer models: byte-pair encoding (BPE), WordPiece, and SentencePiece.  

Therefore, I decided to translate HuggingFace’s GPT2 tokenizer from Python to C++. HuggingFace’s Python tokenizer project offers steps for an [editable install](https://huggingface.co/docs/transformers/installation#editable-install). Following this guide, I git-cloned the source code, and added print invocations here and there in the Python source code to understand what the code is doing. I can also run a simple Python script using pdb to trace the chain of function calls.

## Regexp for Unicode

The first step of BPE tokenizing is to split the text into candidate tokens. The class `GPT2Tokenizer` uses Python’s regexp package to do so.

The following regexp defines a candidate token.

```
self.pat = re.compile(
  r"""'s|'t|'re|'ve|'m|'ll|'d| ?\p{L}+| ?\p{N}+| ?[^\s\p{L}\p{N}]+|\s+(?!\S)|\s+""")
```

With the triple-quote, the authors do not have to escape the quote mark. The prefix `r` before the triple-quote means the string is treated as a [raw string](https://stackoverflow.com/a/4780104/724872), so all other eescape codes will be ignored.

The general structure of this regexp is a sequence of sub-regexp’s separated by the logical-or mark, `|`. The first few sub-regexp’s correspond to commonly-used subwords such as `'ve`.

`\p{L}`, according to [this StackOverflow answer](https://stackoverflow.com/a/14891168/724872), mean a unicode letter. Similarly, `\p{N}` is a number. `\s` means a space character, which could be a space, a tab, or a newline. `\S` mean non-space character.

So, ` ?\p{L}+` means a sequence of one or more letters prefixed with or without a whitespace. This represents a “word”. Similarly, ` ?\p{N}+` represents a number without signs or the dot. 

`[^\s\p{L}\p{N}]` means a character which is not a space, a letter, or a number. This leaves us the puctunations. Therefore, ` ?[^\s\p{L}\p{N}]+` is a sequence of successive punctuators prefixed with or without a whitespace.

`\s+` means one or more spaces.

`\s+(?!\S` — what is this?

## Unicode Regexp in C++

`[std::regex](https://en.cppreference.com/w/cpp/regex)` does not accept Unicode regexp `\p{L}` or `\p{N}`. If we do so, the progrma will abort with the
`error_escape` and the message

>the expression contains an invalid escaped character or a trailing escape


This seems [a known problem](https://stackoverflow.com/a/38002322/724872), and the workaround is `boo`s`t::wregex`. Unfortunately, Boost is not part of the iOS SDK and I do not want to bring it in as a dependency of my Xcode project.  Moreover, according to [this answer](https://stackoverflow.com/a/38543269/724872),

>The Boost.Regex documentation explicitly states that there's no support for Unicode-specific character classes when using boost::wregex. If you want this functionality, you'll need to build Boost.Regex with ICU support enabled then use the boost::u32regex type instead of boost::wregex.

No! I do not want to build Boost from source code because it is huge.

I then remembered several years ago, I read Russ Cox’s great notes about doing [regular expression the right way](https://swtch.com/~rsc/regexp/) and his work [RE2](https://github.com/google/re2).

RE2 is small. It [supports Unicode regexps](https://github.com/google/re2/blob/b025c6a3ae05995660e3b882eb3277f4399ced1a/re2/testing/re2_test.cc#L1383-L1409).  More importantly, I can build it using CMake for both my macOS and iOS (Simulator)!  The following commands builds RE2 for the host.

```
cmake -B b -S . -DCMAKE_INSTALL_PREFIX=b/install
cmake —build b —target install
```

The following commands builds RE2 for iOS Simulator. You can change `iphonesimulator` into `iphones` to make it build for iOS devices.

```
cmake -B build-ios -S . \
      -DCMAKE_SYSTEM_NAME=iOS \
      -DCMAKE_OSX_SYSROOT="$(xcodebuild -version -sdk iphonesimulator  Path)" \
      -DCMAKE_OSX_DEPLOYMENT_TARGET=11.0 \
      -DCMAKE_IOS_INSTALL_COMBINED=YES \
      -DCMAKE_INSTALL_PREFIX=build-ios/install

cmake --build build-ios --target install
```

## Side-by-Side

The following Python code is copy-n-pasted from the Transformers’ tokenzier repository.

```
import regex as re

pat = re.compile(
  r"""'s|'t|'re|'ve|'m|'ll|'d| ?\p{L}+| ?\p{N}+| ?[^\s\p{L}\p{N}]+|\s+(?!\S)|\s+""")

def f(text):
  for token in re.findall(pat, text):
    print(f"token=\"{token}\"")

f("we'd  see   you say 世界你好真实好的很啊")
```

The output is as the following.

```
token="we"
token="'d"
token="  "
token="see"
token="   "
token="you"
token=" say"
token=" 世界你好真实好的很啊"
```

The following is the corresponding C++ code. **I removed the sub-regexp `\s+(?!\S`, because RE2 cannot parse it and I have no idea what it means.**

```
#include <string>
#include <iostream>
#include <re2/re2.h>
#include <re2/stringpiece.h>

int main() {
  std::string w;
  std::string text = "we'd  see   you say 世界你好真实好的很啊";
  re2::StringPiece input(text);

  RE2 re("('s|'t|'re|'ve|'m|'ll|'d| ?\\p{L}+| ?\\p{N}+| ?[^\\s\\p{L}\\p{N}]+|\\s+)");
  assert(re.ok());  // compiled; if not, see re.error();

  std::string var;
  int value;
  while (RE2::FindAndConsume(&input, re, &w)) {
    std::cout << "token=\"" << w << "\"" << std::endl;
  }
}
```

The following command builds it and links the RE2 static libarary.

```
clang++ -std=c++20 b.cc **\
** -I ~/w/re2/b/install/include \
 -L ~/w/re2/b/install/lib -lre2 -o b
```

The output is identical to the above from the Python code.
