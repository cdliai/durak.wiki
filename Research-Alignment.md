# Source spans and reproducible Turkish NLP

A search system may need `ığdır` for matching and `IĞDIR` for display. Durak can produce the matching token while retaining character positions in the string supplied to the tokenizer.

## Keep the source

```python
from durak import tokenize_with_normalized_offsets, tokenize_with_offsets

raw = "İğne  IĞDIR!"
for original, start, end in tokenize_with_offsets(raw):
    assert raw[start:end] == original

match, start, end = tokenize_with_normalized_offsets(raw)[1]
assert (match, start, end) == ("ığdır", 6, 11)
assert raw[start:end] == "IĞDIR"
```

The end is exclusive. Offsets count Python characters. If you strip HTML, remove URLs or collapse spaces before tokenizing, offsets refer to that edited string. Keep the original text separately when cleaning for another task.

## Check the baseline

The [Durak brand mention benchmark](https://github.com/cdliai/durak/tree/main/benchmarks/brand_mentions) contains 26 synthetic cases. It compares casing methods with the same candidate windows. On these inputs Turkish-aware Python and Durak both find 15 correct spans, add one false positive and miss two. The common noun `turna` illustrates why spelling alone can produce a false positive for the brand `Turna`.

Run `python benchmarks/brand_mentions/evaluate.py` from a checkout with Durak installed. Inspect missed and extra spans. An estimate for a real application requires independently labeled data from that setting.

## A small lemmatization regression check

The [25 example inputs](https://github.com/cdliai/durak/blob/34777e61403588c27b164c0f0c8f1ddd2eb8df6b/resources/tr/lemmas/eval/unseen.tsv) include unchanged words and inflected forms outside the development dictionary's lookup keys. We ran the same inputs on CPython 3.14.7 on macOS arm64 with the [published 0.4.1 package](https://pypi.org/project/durak-nlp/0.4.1/) and a wheel built from [revision 34777e6](https://github.com/cdliai/durak/commit/34777e61403588c27b164c0f0c8f1ddd2eb8df6b).

| Hybrid configuration | PyPI 0.4.1 | Development revision |
| --- | ---: | ---: |
| Default | 23 of 25 | 25 of 25 |
| `validate_roots=True` | 14 of 25 | 25 of 25 |

In the default configuration, `defterlerden` previously yielded `deft`. The revised plural handling keeps `defter`. With validation enabled, `kentler` previously yielded `kentl`. The revised root checks accept `kent`.

These are hand-picked regression examples used in development. The results show whether the listed cases work. For an independent comparison, collect fresh annotations before tuning rules.

To reproduce, run this code from the linked revision in two separate environments, one for each installation. Check `durak.__file__` to confirm the environment. Both builds may display the same package version.

```python
from pathlib import Path
from durak import Lemmatizer

path = Path("resources/tr/lemmas/eval/unseen.tsv")
rows = [line.split()[:2] for line in path.read_text(encoding="utf-8").splitlines()
        if line and not line.startswith("#")]
for check in (False, True):
    predict = Lemmatizer(strategy="hybrid", validate_roots=check)
    print(check, sum(predict(word) == root for word, root in rows), len(rows))
```

## Record an experiment

```python
from durak import get_build_info, get_resource_info

package = get_build_info()
resources = get_resource_info()
print(package["durak_version"], resources["stopwords_base"]["checksum"])
```

Save the package hash or Git revision, Python version, text encoding, resource digests, cleaning steps, model or matching method and evaluation data version. The package's `build_date` records the resource manifest timestamp. The [lemma evaluation](https://github.com/cdliai/durak/tree/main/resources/tr/lemmas/eval) separates dictionary regression examples from unseen surface forms. Neither set estimates accuracy for all Turkish text.

[Cite Durak](https://github.com/cdliai/durak/blob/main/CITATION.cff) · [Reproducibility guide](https://github.com/cdliai/durak/blob/main/docs/REPRODUCIBILITY.md) · [CDLI](https://cdli.ai)
