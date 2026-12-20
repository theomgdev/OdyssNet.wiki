[Ana sayfa](https://github.com/theomgdev/OdyssNet/wiki/TR)　/　[English](https://github.com/theomgdev/OdyssNet/wiki/Home)　/　[OdyssNet ↗](https://theomgdev.github.io/OdyssNet/?lang=tr)

# OdyssNet

Ağırlık sayısını sabit tutup bir sinir ağına daha fazla zaman verirsek neler öğrenebilir? OdyssNet bu soruyu PyTorch üzerinde tekrarlayan bir çekirdekle araştırıyor. Bu rehber **4.5.1** sürümünü temel alıyor.

[**Tarayıcıda bir rakam çiz →**](https://theomgdev.github.io/OdyssNet/?lang=tr#playground) · [Kaynak kod](https://github.com/theomgdev/OdyssNet) · [API başvurusu](https://github.com/theomgdev/OdyssNet/blob/main/docs/LIBRARY.md) · [Araştırma notları](https://github.com/theomgdev/OdyssNet/blob/main/research/README_TR.md)

## Nereden başlamalı?

* **İlk saat.** [Kurulum ve XOR](https://github.com/theomgdev/OdyssNet/wiki/Start-TR) ile başla, ardından [Rakam deneyinin içi](https://github.com/theomgdev/OdyssNet/wiki/Playground-TR) sayfasına geç. Çıkışı okuduğun adımı değiştir ve hangi rakamın öne geçtiğini izle.
* **Model kurarken.** [Bir adım nasıl çalışır?](https://github.com/theomgdev/OdyssNet/wiki/Core-TR) → [Girdi, çıktı ve durum](https://github.com/theomgdev/OdyssNet/wiki/Inputs-TR) → [ChaosGrad ile eğitim](https://github.com/theomgdev/OdyssNet/wiki/Training-TR) → [Kayıt ve ağ büyütme](https://github.com/theomgdev/OdyssNet/wiki/Saving-TR).
* **Çağrılar arasında ne kalır?** [Zamansal dikkat ve plastisite](https://github.com/theomgdev/OdyssNet/wiki/Attention-TR) → [Tek hafıza, sekiz beden](https://github.com/theomgdev/OdyssNet/wiki/Hive-TR) → [Bilgi tabloları ve StateVault](https://github.com/theomgdev/OdyssNet/wiki/Memory-TR).
* **Metinle eğitim.** [Dil modelleri ve damıtma](https://github.com/theomgdev/OdyssNet/wiki/Language-TR) → [SFT, DPO ve GRPO](https://github.com/theomgdev/OdyssNet/wiki/Alignment-TR) → [GPU sonuçlarını okumak](https://github.com/theomgdev/OdyssNet/wiki/Results-TR).
* **Karşılaştırma seçerken.** [Görüntü ve deney rehberi](https://github.com/theomgdev/OdyssNet/wiki/Experiments-TR) sayfasında görevleri ve neyi ölçtüklerini bulabilirsin. Deney takılırsa [Sorun giderme ve katkı](https://github.com/theomgdev/OdyssNet/wiki/Help-TR) sayfasına bak.

## Üç temel kavram

**Nöron**, durum vektöründeki bir konumdur. **Adım**, vektörün tamamının bir kez güncellenmesidir. **Sıfır gizli nöron**, doğrudan eşlemeli modelde her konumun girdi veya çıktı görevi üstlenmesi demektir. Ağın değişen bir iç durumu vardır. Beş adımı kâğıtta açarsan aynı ağırlıkları kullanan beş doğrusal olmayan dönüşüm görürsün.

---

[Kurulum ve XOR](https://github.com/theomgdev/OdyssNet/wiki/Start-TR) →
