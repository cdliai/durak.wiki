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

## Record an experiment

```python
from durak import get_build_info, get_resource_info

package = get_build_info()
resources = get_resource_info()
print(package["durak_version"], resources["stopwords_base"]["checksum"])
```

Save the package hash or Git revision, Python version, text encoding, resource digests, cleaning steps, model or matching method and evaluation data version. The package's `build_date` records the resource manifest timestamp. The [lemma evaluation](https://github.com/cdliai/durak/tree/main/resources/tr/lemmas/eval) separates dictionary regression examples from unseen surface forms. Neither set estimates accuracy for all Turkish text.

[Cite Durak](https://github.com/cdliai/durak/blob/main/CITATION.cff) · [Reproducibility guide](https://github.com/cdliai/durak/blob/main/docs/REPRODUCIBILITY.md) · [CDLI](https://cdli.ai)
