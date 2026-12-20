[Ana sayfa](https://github.com/theomgdev/OdyssNet/wiki/TR)　/　[English](https://github.com/theomgdev/OdyssNet/wiki/Alignment)　/　[OdyssNet ↗](https://theomgdev.github.io/OdyssNet/?lang=tr)

# SFT, DPO ve GRPO

[Dil modelleri ve damıtma](https://github.com/theomgdev/OdyssNet/wiki/Language-TR) sayfasındaki öğrenciyi kullan. Önceki istemin bilgisi yeni skoru etkilemesin diye her dizi sıfır durumundan başlar. Bilgi tablosu varsayılan olarak donuktur. Çekirdek değiştikçe yanıt yine değişebilir.

| Amaç | Girdi | İzlenecek değer |
|---|---|---|
| SFT | yönerge ve yanıt | ayrılmış yanıtların negatif log olabilirliği, düşük daha iyi |
| DPO | aynı istem, seçilen ve reddedilen yanıt | tercih doğruluğu ve fark |
| GRPO | istemler ve puan işlevi | ödül, uzaklık ve gerçek yanıtlar |

## Ağırlıkları açıkça aktar

Bu örnek komutlar veri kümelerini indirir. GRPO puanlama için öğretmene de ihtiyaç duyar. Yönerge verilerini indirmeden küçük bir yapay görev denemek için `python examples/advanced/convergence_alignment.py` çalıştır.

```sh
python examples/advanced/experiment_distill.py --mode sft --run runs/qwen --sft-data HuggingFaceH4/ultrachat_200k --split train_sft --steps 1000
python examples/advanced/experiment_distill.py --mode dpo --run runs/qwen --weights runs/qwen/aligned_sft.pt --pairs trl-lib/ultrafeedback_binarized --steps 500
python examples/advanced/experiment_distill.py --mode grpo --run runs/qwen --weights runs/qwen/aligned_dpo.pt --steps 60
python examples/advanced/experiment_distill.py --mode gen --run runs/qwen --weights runs/qwen/aligned_grpo.pt --prompt "Explain why the sky looks blue."
```

SFT istem belirteçlerini maskeler ve kaybı yanıttan hesaplar. DPO iki yanıtın ortak belirteçlerini korumak için varsayılan `sft_weight=1.0` kullanır. GRPO aynı istemin birden fazla örneğini puanlar. Örneklemeyi değiştirirsen aynı diziyi yeniden puanlarken log olasılıkların eşleştiğini doğrula. Farklı bağlam veya önbellek ölçülen politikayı değiştirir.

Kayıtlı deneyde yanıt NLL değeri 6,80’den 4,64’e, tercih doğruluğu 0,50’den 0,55’e, öğretmenin ortalama log olasılığı −14,4’ten −8,0’a gitti. Bunlar üç farklı hedef. [Aşama örneklerini](https://github.com/theomgdev/OdyssNet/blob/main/research/runs/2026-12-19-samples_TR.md) ve [deney düzenini](https://github.com/theomgdev/OdyssNet/blob/main/research/runs/2026-12-19-qwen3.5-distillation_TR.md) birlikte incele.

---

← [Dil modelleri ve damıtma](https://github.com/theomgdev/OdyssNet/wiki/Language-TR)　·　[Görüntü ve deney rehberi](https://github.com/theomgdev/OdyssNet/wiki/Experiments-TR) →
