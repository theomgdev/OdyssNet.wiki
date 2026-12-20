[Ana sayfa](https://github.com/theomgdev/OdyssNet/wiki/TR)　/　[English](https://github.com/theomgdev/OdyssNet/wiki/Core)　/　[OdyssNet ↗](https://theomgdev.github.io/OdyssNet/?lang=tr)

# Bir adım nasıl çalışır?

`(grup, N)` biçimindeki `h` durumu için doğrudan eşlemeli varsayılan çekirdek, değerlendirme kipinde tek darbeyle aşağıdaki hesabı yapar. `x` girdi konumlarına yerleştirilmiş ve ölçeklenmiştir. Vektörle çarpım eleman bazındadır.

```text
mix    = h @ W + B
memory = tanh(h * memory_feedback) * memory_gate
pulse  = x if t == 0 else 0
h_next = RMSNorm(tanh(mix + memory + pulse))
```

* **Yönlendirme.** `W[i,j]` etkinliği i konumundan j konumuna taşır. Köşegen sıfırdır. Her nöronun kendinden ne kadar sinyal taşıyacağını ayrı bir geri besleme yolu belirler.
* **Ölçek.** Tanh normalleştirme öncesi etkinliği sınırlar. RMSNorm her satırı karelerin ortalamasının karekökü ve öğrenilen nöron kazançlarıyla ölçekler. Eğitimde dropout açıksa maske normalleştirmeden önce uygulanır.
* **Okuma.** Girdi konumları özellik taşıyabilir. Doğrudan kipte eğitici `output_ids` konumlarından ölçeklenmiş çıkışları alır. Sözlük kipinde kod çözücü etkinliği ham sınıf skorlarına yansıtır.

## Derinliğin maliyeti nedir?

Yoğun çekirdekte kullanılabilir `N(N−1)` çapraz bağlantı vardır. `model.get_num_params()` kilitli köşegeni çıkarır ve diğer eğitilebilir tensörleri de sayar. T adımın matris çarpım maliyeti yaklaşık `T × grup × N²` ölçeğindedir. Eğitim, gradyanlar için ara değerleri tutar. Adım sayısını iki katına çıkarmak, ağırlık eklemeden çarpım sayısını ikiye katlar.

Sürekli verilmesi gereken sabit bir kontrol sinyali için `pulse_mode=False` dene. Dizilerde bir girdi belirteci ile bir iç adımı ayrı düşün. İsteğe bağlı kapılar, dikkat ve plastisite denklemi değiştirir. [İleri geçiş](https://github.com/theomgdev/OdyssNet/blob/main/odyssnet/core/network.py) ve [ayar başvurusu](https://github.com/theomgdev/OdyssNet/blob/main/docs/LIBRARY.md) ayrıntıları içerir.

---

← [Rakam deneyinin içi](https://github.com/theomgdev/OdyssNet/wiki/Playground-TR)　·　[Girdi, çıktı ve durum](https://github.com/theomgdev/OdyssNet/wiki/Inputs-TR) →
