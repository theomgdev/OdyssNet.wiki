[Ana sayfa](https://github.com/theomgdev/OdyssNet/wiki/TR)　/　[English](https://github.com/theomgdev/OdyssNet/wiki/Hive)　/　[OdyssNet ↗](https://theomgdev.github.io/OdyssNet/?lang=tr)

# Tek hafıza, sekiz beden

Her bölümde yeni bir halka çizilir. Üç ayrı bedenin `A → D`, `D → F` ve `F → B` bağlantılarını gördüğünü düşün. Dördüncü bedene A’dan üç adım sonra nereye varacağı sorulur. Kendi durumu silindiğinde B yanıtını verebilir mi?

```sh
python examples/advanced/convergence_hive_mind.py
```

1. Sekiz beden aynı ağırlıkları kullanır. Her biri `torch.no_grad()` altında iki inceleme adımında ayrı bir yönlü bağlantı görür. İlk sembol kaynağı kurar. İkincisi yönlü ilişkiyi yazar.
2. Çekirdek sekiz izin ortalamasını alır. Ortak izi koruyup özel durumları ve dikkat geçmişini temizle. Değerlendirmede grup boyu değişince sıfırlamayı önlemek için `current_state` değerini açıkça ver.
3. Halkayı sorgula. Yalnızca okuma eğitilir. Değerlendirmede ağırlıklar sabittir. Aynı girdileri ayrı bedenlerle ve iz silinmiş halde yeniden dene.

| Sütun başına 320 sorgu | 1 adım | 2 adım | 3 adım |
|---|---:|---:|---:|
| Ortak | 1,000 | 1,000 | 1,000 |
| Ayrı | 0,297 | 0,134 | 0,094 |
| Silinmiş | 0,147 | 0,141 | 0,112 |

Rastgele başarı 0,125. Başka bir koloninin izi yerleştirildiğinde cevaplar o halkayı izler. Etkinin bir sınırı var. Yedi adım için ayrı eğitilen model dördüncü adıma kadar 1,000, yedincide 0,228 aldı. [Protokol](https://github.com/theomgdev/OdyssNet/blob/main/examples/advanced/convergence_hive_mind.py) · [Ölçümler](https://github.com/theomgdev/OdyssNet/blob/main/README_TR.md)

---

← [Zamansal dikkat ve plastisite](https://github.com/theomgdev/OdyssNet/wiki/Attention-TR)　·　[Bilgi tabloları ve StateVault](https://github.com/theomgdev/OdyssNet/wiki/Memory-TR) →
