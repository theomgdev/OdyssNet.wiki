[Ana sayfa](https://github.com/theomgdev/OdyssNet/wiki/TR)　/　[English](https://github.com/theomgdev/OdyssNet/wiki/Saving)　/　[OdyssNet ↗](https://theomgdev.github.io/OdyssNet/?lang=tr)

# Kayıt ve ağ büyütme

## Aynı mimaride devam et

Bu bölümü [Kurulum ve XOR](https://github.com/theomgdev/OdyssNet/wiki/Start-TR) sayfasındaki CPU betiğinin devamında çalıştır. Modeli, eniyileyiciyi ve eğitici durumunu kaydeder. Aynı ayarları yeniden kurup sıfırdan başlayan tahmini denetler. Zaten `xor.pt` adlı dosyan varsa yeni bir yol kullan.

```python
from odyssnet import save_checkpoint, load_checkpoint, get_checkpoint_info

save_checkpoint(model, trainer.optimizer, len(losses), losses[-1],
                'xor.pt', trainer_state=trainer.state_dict())
print(get_checkpoint_info('xor.pt'))
restored = OdyssNet(3, [0, 1], [2])
again = OdyssNetTrainer(restored)
load_checkpoint(restored, again.optimizer, 'xor.pt', trainer=again)
torch.testing.assert_close(again.predict(x, thinking_steps=5), scores)
```

Kayıt, canlı dikkat önbelleğini veya sürmekte olan durum akışını yeniden oluşturmaz. Birebir devam için veri konumunu, rastgele sayı üretecinin durumunu ve ön işlemeyi sakla. Harici bellek dosyalarını ayrıca koru. `optimizer=None` ile eniyileyici durumu olmadan kaydedebilirsin. `strict=False` eksik ya da fazla anahtarları kabul eder. Uyumsuz tensör boyutları yine hata verir.

## Boyutu değiştir

* **Eğitim sırasında büyüt.** `trainer.expand(amount=2)` canlı çekirdeği büyütür ve eniyileyici durumunu taşır. Sonrasında `trainer.optimizer` değerini yeniden al. İzdüşüm girdileri değiştiği için dikkat önbelleği silinir.
* **Başka model başlat.** Yeni çekirdeği kurup `odyssnet` içinden `transplant_weights(larger, 'xor.pt')` çağır. Sol üstteki örtüşen blok taşınır. Mevcut nöron kimliklerinin anlamını koru. Eşit eğitim bütçesinde yeni bir çekirdekle karşılaştır.

[Kayıt kodu](https://github.com/theomgdev/OdyssNet/blob/main/odyssnet/utils/odyssstore.py) · [Büyütme](https://github.com/theomgdev/OdyssNet/blob/main/odyssnet/utils/neurogenesis.py)

---

← [GPU sonuçlarını okumak](https://github.com/theomgdev/OdyssNet/wiki/Results-TR)　·　[Sorun giderme ve katkı](https://github.com/theomgdev/OdyssNet/wiki/Help-TR) →
