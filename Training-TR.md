[Ana sayfa](https://github.com/theomgdev/OdyssNet/wiki/TR)　/　[English](https://github.com/theomgdev/OdyssNet/wiki/Training)　/　[OdyssNet ↗](https://theomgdev.github.io/OdyssNet/?lang=tr)

# ChaosGrad ile eğitim

## Uygun eğitim döngüsünü seç

Bellekteki bağımsız örnekler için `fit` her turda sırayı karıştırır. Veri yükleyici, adım hedefleri, gradyan biriktirme veya sürekli akış için `train_batch` kullan. Bu örnek iki küçük gruptan tek güncelleme yapar.

```python
import torch
from odyssnet import OdyssNet, OdyssNetTrainer, set_seed

set_seed(42)
device = 'cuda' if torch.cuda.is_available() else 'cpu'
model = OdyssNet(4, [0, 1], [3], device=device)
trainer = OdyssNetTrainer(model)
x = torch.randn(16, 2, device=device)
for batch in x.chunk(2):
    target = batch.mean(dim=1, keepdim=True)
    loss = trainer.train_batch(batch, target, thinking_steps=5,
                               gradient_accumulation_steps=2)
print(loss, model.W.diagonal().abs().max().item())
```

İkinci değer sıfır olmalı. `full_sequence=True` ile hedefi dönen diziyle eşleştir, konumları `mask` ile ağırlıklandır. Kayıp işlevi farklı eksen sırası bekliyorsa `output_transform` kullan. Eğitici karma hassasiyeti, gradyan kırpmayı ve erişilen bilgi satırlarının ayrı güncellemesini yönetir.

## Öğrenme oranını ne zaman belirlemeliyim?

`lr=None` ile başla. ChaosGrad, Adam tarzı eleman bazında normalleştirmeyle adım ölçeğini eğitim sırasında kestirir. Güncelleme sınırı ilk ağırlıkların RMS değerine dayanır. Eğitici ani kayıp sıçramalarını bildirir, böylece kestirim küçülebilir. Kontrollü karşılaştırmalarda `lr=1e-4` gibi sabit oranla parametre ailelerine göre AdamW tarzı güncellemeler yapabilirsin. Özel eniyileyiciyi `optimizer=...` ile ver.

Kendin ayarlarken `ChaosGrad.from_model(model)` kullan. Ağırlık azaltma çekirdek, izdüşüm ve dikkat matrislerine uygulanır. Plastisite logitlerine uygulanırsa sigmoid değerleri 0,5’e sürüklenir. Karşılaştırmalarda tohumu, veri sırasını, hassasiyeti, grup büyüklüğünü ve adım bütçesini sabit tut. [Eğitici](https://github.com/theomgdev/OdyssNet/blob/main/odyssnet/training/trainer.py) · [Eniyileyici](https://github.com/theomgdev/OdyssNet/blob/main/odyssnet/training/chaos_optimizer.py)

---

← [Girdi, çıktı ve durum](https://github.com/theomgdev/OdyssNet/wiki/Inputs-TR)　·　[Zamansal dikkat ve plastisite](https://github.com/theomgdev/OdyssNet/wiki/Attention-TR) →
