# Durak · Turkish NLP in Python and Rust

[Durak](https://github.com/cdliai/durak) is an open-source project from [CDLI](https://cdli.ai) for preparing Turkish text. Use it to preserve source positions during annotation, handle dotted and dotless I in search, and compare word forms using a small dictionary and suffix rules. Text processing runs locally.

[**Türkçe başlangıç**](https://github.com/cdliai/durak/wiki/Turkce) · [Install from PyPI](https://pypi.org/project/durak-nlp/) · [Source](https://github.com/cdliai/durak) · [CDLI open source](https://cdli.ai/en/open-source)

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

## New in 0.5.0

[Durak 0.5.0 on PyPI](https://pypi.org/project/durak-nlp/0.5.0/) includes written syllables, a configurable lemma cache and emoji labels. The updated dictionary and suffix rules can change results. See the [release notes](https://github.com/cdliai/durak/blob/v0.5.0/CHANGELOG.md) when comparing runs.

```python
from durak import Lemmatizer, clean_text, syllabify

assert syllabify("Türkçe") == ["Türk", "çe"]
assert clean_text("Güzel 😊", emoji_mode="sentiment") == "güzel [HAPPY]"
lemma = Lemmatizer(cache_size=128, validate_roots=True)
assert lemma("kitaplarımda") == "kitap"
```

## Contribute a Turkish example

Try a word whose suffix or syllable boundary is easy to get wrong. Include the input, expected output, Durak version and a test. If a coding agent helped, review the change and record the tests you ran. See [the evaluation cases](https://github.com/cdliai/durak/tree/v0.5.0/resources/tr/lemmas/eval) and [the people behind Durak](https://cdli.ai/en/open-source/contributors).

For research, use the [citation record](https://github.com/cdliai/durak/blob/main/CITATION.cff) and include the exact version or commit. [Durak on Zenodo](https://doi.org/10.5281/zenodo.17477942) · [CDLI on GitHub](https://github.com/cdliai)
