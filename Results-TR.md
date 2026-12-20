[Ana sayfa](https://github.com/theomgdev/OdyssNet/wiki/TR)　/　[English](https://github.com/theomgdev/OdyssNet/wiki/Results)　/　[OdyssNet ↗](https://theomgdev.github.io/OdyssNet/?lang=tr)

# GPU sonuçlarını okumak

[Bellek çalışması](https://github.com/theomgdev/OdyssNet/blob/main/research/runs/2026-12-19-memory-arms_TR.md) 4 milyon wikisent2 belirtecinden üretilen tek Qwen3.5-0.8B önbelleğini kullanır. 18 milyon parametreli öğrenci RTX 3060 Ti 8 GB üzerinde 32 × 64 belirteçlik 2.000 adım eğitildi. Son değerlendirmede ayrılmış 32.768 belirteç kullanıldı. Kasa satırı düzeltilmiş 4.5.1 koşusuna aittir.

| Yerleşim | KL ↓ | Şaşkınlık ↓ | Belirteç/sn ↑ | Tepe GiB |
|---|---:|---:|---:|---:|
| Tablosuz | 2,6871 | 111,65 | 16.147 | 0,96 |
| GPU tablosu | 1,8536 | 52,88 | 12.678 | 3,00 |
| GPU / RAM / disk %18 / 23 / 59 | 1,8536 | 52,88 | 12.612 | 1,34 |
| Tablo + kasa | 1,8547 | 53,31 | 11.893 | 3,07 |

## Sonuçları yorumla

* KL öğretmen dağılımından uzaklığı ölçer. Tabloyu kaldırınca eğitim hızlanır ve uzaklık artar. 18 milyon sayısı çekirdeği kapsar. Tam tablo ayrıca 2,03 GiB depolama kullanır.
* Diskteki %59’luk satır payı okumaların yalnız %6,1’ini karşıladı. Farklı erişim örüntülerinde aynı dağılım yavaşlayabilir. Kasa bu deneyde belirgin kalite kazancı sağlamadı.
* Tepe GiB öğrencinin PyTorch üzerinden ayırdığı bellektir. İlk öğretmen geçişi 19,1 dakika sürdü ve yaklaşık 7,9 GB’a çıktı. Tüm deneyin kapasitesini hesaplarken öğretmen aşamasını da hesaba kat.

Karşılaştırma için öğretmenden çıkan tablonun temiz kopyasını sakla. Her kolu `--table-from` ve ayrı bir `--out` ile başlat. `--table off` ile açık tabloyu karşılaştır, ardından `--vault on --rebalance-every 250` ekle. Başlangıçtan sonraki gerçek kademe oranlarını yaz. Aynı belirteç bütçesi ve aynı ayrılmış veriyle ölç. [İlk koşu](https://github.com/theomgdev/OdyssNet/blob/main/research/runs/2026-12-19-qwen3.5-distillation_TR.md) · [Açık sorular](https://github.com/theomgdev/OdyssNet/blob/main/research/FINDINGS_TR.md)

---

← [Görüntü ve deney rehberi](https://github.com/theomgdev/OdyssNet/wiki/Experiments-TR)　·　[Kayıt ve ağ büyütme](https://github.com/theomgdev/OdyssNet/wiki/Saving-TR) →
