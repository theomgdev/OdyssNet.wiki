[Ana sayfa](https://github.com/theomgdev/OdyssNet/wiki/TR)　/　[English](https://github.com/theomgdev/OdyssNet/wiki/Attention)　/　[OdyssNet ↗](https://theomgdev.github.io/OdyssNet/?lang=tr)

# Zamansal dikkat ve plastisite

## Sonraki adım hangi geçmişe ihtiyaç duyuyor?

**Dikkat** önceki durumları çağırır. Güncel durum tek sorgu üretir. Önceki yazımların anahtar ve değerleri tek softmax hesabına girer. Her kayıt geçmişte olduğundan halka önbellek fiziksel sırasında kalabilir. Konum bilgisi anahtar yazılırken eklenir. Çıkarımda `no_grad` altında halka kullanılır. Eğitimde yeni yazımlar çağrı sonuna kadar türevlenebilir.

```python
from odyssnet import OdyssNet, set_seed

set_seed(42)
core = OdyssNet(64, list(range(16)), [63], attn_heads=4,
                attn_head_dim=8, attn_kv_heads=1, attn_window=128,
                attn_write='token', attn_read='step')
```

128’lik pencere yazım sayısını sınırlar. Belirteç başına dört adımda `attn_write='step'` dört kayıt tüketir. `attn_read='token'` belirteç başına tek sorguyla maliyeti düşürür. Çıktı izdüşümünün sıfırdan başlaması, dikkat kapalıyken aynı başlangıç çekirdeğiyle karşılaştırma sağlar.

**Plastisite** sinyalin nasıl yayıldığını değiştirir. `hebb_type='temporal'` ardışık durumları bağlayarak yönü yakalar. `'spatial'` eşzamanlı etkinlikleri ilişkilendirir. `'both'` ikisini birleştirir. `hebb_res='global'` ortak ayarlar, `'neuron'` nöron başına ayarlar kullanır. Faktör yazımı, sönüm kalıcılığı belirler. Öğrenilen kazanç sıfırdan başlar. Bu yüzden eğitilmemiş modelde ayarı açmak öğrenilmiş etkiyi göstermez.

## Kontrol deneyini kur

Aynı tohumla yalın çekirdeği, yalnız dikkati, yalnız plastisiteyi ve ikisini birlikte karşılaştır. Kaliteyi hem eşit belirteçte **hem** eşit sürede ölç. TinyStories deneyinde dört başlık eşit belirteçte şaşkınlığı 22,19’dan 18,57’ye düşürdü. İki dakikada yalın çekirdek daha çok belirteç gördü ve 20,11 karşısında 14,55’e ulaştı. [Ayarlar ve sonuçlar](https://github.com/theomgdev/OdyssNet/blob/main/docs/LIBRARY.md)

---

← [ChaosGrad ile eğitim](https://github.com/theomgdev/OdyssNet/wiki/Training-TR)　·　[Tek hafıza, sekiz beden](https://github.com/theomgdev/OdyssNet/wiki/Hive-TR) →
