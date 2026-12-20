[Ana sayfa](https://github.com/theomgdev/OdyssNet/wiki/TR)　/　[English](https://github.com/theomgdev/OdyssNet/wiki/Inputs)　/　[OdyssNet ↗](https://theomgdev.github.io/OdyssNet/?lang=tr)

# Girdi, çıktı ve durum

## Önce arayüzü seç

B grup büyüklüğü, T dizi uzunluğu, N nöron sayısı, I girdi konumu sayısı ve O çıktı konumu sayısı olsun.

| Eğitici girdisi | Anlamı | Ayar |
|---|---|---|
| float `(B,I)` | tek görüntü veya vektör | `pulse_mode=True` tek darbe, `False` tekrar |
| float `(B,T,I)` | vektör akışı | `pulse_mode=False`, adım sayısını T’nin katı seç |
| int64 `(B,T)` | doğrudan indisler | sözlük yok, `-1` girdiyi atlar |
| int64 `(B,T)` | belirteç kimlikleri | `vocab_size=V`, gömme ve sözlüğe açılan çıktı |

Tamsayı görüntü tensörü indis yoluna girer. Ölçümleri kayan noktalı sayılara dönüştür. Bir adımdaki tüm değerler yerel aralığa sığarsa yerel indisler kullanılır. Girdi konumları bitişik değilse tutarlı biçimde yerel indis kullan.

```python
import torch
from odyssnet import OdyssNet, OdyssNetTrainer, set_seed

set_seed(42)
model = OdyssNet(8, [0, 1], [6, 7], pulse_mode=False)
trainer = OdyssNetTrainer(model)
x = torch.randn(4, 3, 2)
y = trainer.predict(x, thinking_steps=6, full_sequence=True)
assert y.shape == (4, 3, 2)
```

Her girdi iki adım alır. Eğitici girdi başına bir çıktı döndürür. `full_sequence` kapalıyken sonuncusunu alırsın. Doğrudan `model(x, steps=...)` çağrısı `(outputs, final_state)` döndürür. Yoğun doğrudan kipte N konuma yerleştirilmiş veri bekler ve N konumu geri verir. Otomatik yerleştirme için eğiticiyi kullan.

## Durum sınırları

`trainer.predict` her çağrıdan önce sıfırlar. Akışta ardışık parçaları modele doğrudan ver veya `keep_state=True` ile satır sırasını koruyarak eğit. Taşınan durum grafikten ayrıldığından gradyan parça sınırında durur. Bazı akışlar bittiğinde `model.reset_rows(mask)` ile ilgili satırların durumunu ve dikkat geçmişini sil. Tam `reset_state(batch_size=B)` ortak Hebb izini de temizler. Grup büyüklüğü değişince tam sıfırlama otomatik tetiklenebilir.

---

← [Bir adım nasıl çalışır?](https://github.com/theomgdev/OdyssNet/wiki/Core-TR)　·　[ChaosGrad ile eğitim](https://github.com/theomgdev/OdyssNet/wiki/Training-TR) →
