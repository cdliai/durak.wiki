# Durak · Turkish NLP in Python and Rust

[Durak](https://github.com/cdliai/durak) is an open-source project from [CDLI](https://cdli.ai) for preparing Turkish text. Use it to preserve source positions during annotation, handle dotted and dotless I in search, and compare word forms using a small dictionary and suffix rules. Text processing runs locally.

[**Türkçe başlangıç**](https://github.com/cdliai/durak/wiki/Turkce) · [Install from PyPI](https://pypi.org/project/durak-nlp/) · [Source](https://github.com/cdliai/durak) · [CDLI](https://cdli.ai)

## Try it with the published package

Use Python 3.9 or later. In a macOS or Linux terminal, run these commands in the same shell.

```sh
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade durak-nlp
durak version
```

The distribution is `durak-nlp`. The Python import and terminal command are both `durak`.

```python
from durak import Lemmatizer, Normalizer, tokenize_with_normalized_offsets

assert Normalizer()("IĞDIR İZMİR") == "ığdır izmir"
assert Lemmatizer(strategy="lookup")("kitaplar") == "kitap"

raw = "İğne  IĞDIR!"
token, start, end = tokenize_with_normalized_offsets(raw)[1]
assert (token, raw[start:end]) == ("ığdır", "IĞDIR")
```

## Choose a workflow

| Goal | Guide |
| --- | --- |
| Highlight a search result without losing original spelling | [Source spans and reproducibility](https://github.com/cdliai/durak/wiki/Research-Alignment) |
| Build a token pipeline for Turkish text | [Türkçe örnekler](https://github.com/cdliai/durak/wiki/Turkce) |
| Choose dictionary lookup or suffix rules | [Lemmatizer design](https://github.com/cdliai/durak/blob/main/docs/design/lemmatizer.md) |
| Understand what belongs in Durak | [Project scope](https://github.com/cdliai/durak/blob/main/docs/ROADMAP.md) |
| Contribute a correction | [Contributing](https://github.com/cdliai/durak/blob/main/CONTRIBUTING.md) · [Issues](https://github.com/cdliai/durak/issues) |

## Release and development

The examples above work with [0.4.1](https://pypi.org/project/durak-nlp/0.4.1/). Turkish syllabification, per-instance lemma caching and emoji sentiment labels were added to `main` after that release. See [changes by version](https://github.com/cdliai/durak/blob/main/CHANGELOG.md) before using a development example.

For research, use the [citation record](https://github.com/cdliai/durak/blob/main/CITATION.cff) and include the exact version or commit. [Durak on Zenodo](https://doi.org/10.5281/zenodo.17477942) · [CDLI on GitHub](https://github.com/cdliai)
