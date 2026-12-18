# Durak ile Türkçe metin işleme

[Durak](https://github.com/cdliai/durak), [CDLI](https://cdli.ai) tarafından geliştirilen açık kaynaklı bir Türkçe doğal dil işleme aracıdır. Python’dan kullanılır. Harf dönüşümü, sözcük konumları ve kök bulma gibi işlemlerde Rust çekirdeğinden yararlanır. Kurulumdan sonra metinler bilgisayarınızda işlenir.

## Kurulum

macOS veya Linux terminalinde Python 3.9 ya da daha güncel bir sürümle çalışın. İlk komut yeni bir sanal ortam oluşturur. Yeni bir terminal açtığınızda aynı dizinde ikinci komutla ortamı etkinleştirebilirsiniz.

```sh
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade durak-nlp
durak version
echo "İSTANBUL'da kitaplar" | durak process --format json -
```

`pip` komutunu ayrıca tanımlamanız gerekmez. `python -m pip` etkin Python ortamını kullanır. Son komuttaki `-`, Durak’ın metni standart girdiden okumasını sağlar.

## Arama sonucunu özgün metinde gösterin

```python
from durak import tokenize_with_normalized_offsets

metin = "Bugün IĞDIR çok soğuk."
for sozcuk, bas, son in tokenize_with_normalized_offsets(metin):
    if sozcuk == "ığdır":
        print(metin[bas:son])  # IĞDIR
```

Arama için küçük harfe dönüştürülmüş sözcüğü, ekranda göstermek için özgün metni kullanın. Konumları temizlikten önce alın. Bağlantıları veya fazla boşlukları silmek karakterlerin yerini değiştirebilir.

## Metni sözcüklere ayırın

```python
from durak import Pipeline, Lemmatizer

hazirla = Pipeline(["clean", "tokenize"])
assert hazirla("Çocuklar kitapları okudu.") == ["çocuklar", "kitapları", "okudu", "."]

bul = Lemmatizer(strategy="lookup")
assert bul("kitaplar") == "kitap"
```

`lookup` sözlükte bulamadığı sözcüğü korur. Varsayılan `hybrid` seçeneği bu durumda ek kurallarını dener. Örneğin “yazar” sözcüğünün isim mi fiil mi olduğunu belirlemek için cümle bağlamı gerekir. Durak her sözcük için tek sonuç döndürür.

## 0.5.0 ile gelenler

[Durak 0.5.0](https://pypi.org/project/durak-nlp/0.5.0/) ile sözcükleri hecelerine ayırabilir, tekrar eden sözcükler için önbellek kullanabilir ve emojileri etiketleyebilirsiniz. Emoji etiketleri sözlükten gelir. Bir cümlenin duygusunu belirlemek için bağlam gerekir.

```python
from durak import Lemmatizer, clean_text, syllabify

assert syllabify("öğrenci") == ["öğ", "ren", "ci"]
assert clean_text("Güzel 😊", emoji_mode="sentiment") == "güzel [HAPPY]"
bul = Lemmatizer(cache_size=128, validate_roots=True)
assert bul("defterlerden") == "defter"
```

Sözlük ve ek kuralları da değişti. Önceki sürümle karşılaştırmak için [sürüm notlarına](https://github.com/cdliai/durak/blob/v0.5.0/CHANGELOG.md) bakın.

## Katkı

Bir hata bildirirken kısa bir girdi, aldığınız sonuç, beklediğiniz sonuç ve `durak version` çıktısını ekleyin. Özel verilerinizi paylaşmadan aynı hatayı gösteren bir örnek hazırlayın.

Bir ekin veya hece sınırının yanlış belirlendiği kısa bir örnekle başlayabilirsiniz. [Ölçüm kümesinde](https://github.com/cdliai/durak/tree/v0.5.0/resources/tr/lemmas/eval) aynı örnek var mı kontrol edin. Bir kodlama ajanıyla çalışıyorsanız değişikliği gözden geçirin ve çalıştırdığınız testleri belirtin. [Katkı verenlerin çalışmalarını inceleyin](https://cdli.ai/acik-kaynak/katki-verenler).

[Hata bildirin](https://github.com/cdliai/durak/issues) · [Proje kapsamı](https://github.com/cdliai/durak/blob/main/docs/ROADMAP.md) · [Araştırma örneği](https://github.com/cdliai/durak/wiki/Research-Alignment) · [CDLI açık kaynak projeleri](https://cdli.ai/acik-kaynak)
