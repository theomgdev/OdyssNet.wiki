[Ana sayfa](https://github.com/theomgdev/OdyssNet/wiki/TR)　/　[English](https://github.com/theomgdev/OdyssNet/wiki/Memory)　/　[OdyssNet ↗](https://theomgdev.github.io/OdyssNet/?lang=tr)

# Bilgi tabloları ve StateVault

## Belleği sorguya göre seç

| Sorulabilen soru | Mekanizma | Ömür |
|---|---|---|
| Yakın geçmişte ne etkindi? | dikkat KV önbelleği | sınırlı akış |
| Hangi özellikler birlikte görüldü? | Hebb izi | sıfırlama veya sönüme kadar |
| Bundan önce hangi belirteçler vardı? | bilgi tablosu | harici satırlar |
| Benzer bir durumda bulunduk mu? | StateVault | harici durum vektörleri |

**KnowledgeTable.** ContextHasher son belirteç gruplarını birkaç satıra eşler. Okuyucu bu satırları `x_extra` üzerinden girdi gömmesine ekler. Adresler belirteçlerden belli olduğundan sonraki parça hesaplama sırasında getirilebilir. Adres çakışmaları farklı bağlamları karıştırabilir. Yalnız erişilen satırlar satır bazında Adagrad ile güncellenir. Eğitici AMP ölçeğini yönetir. Özel döngüde geri yayılımın ardından gerçek ölçekle `knowledge_step(grad_scale)` çağır.

**StateVault.** Arama, güncel durumun izdüşümünden üretilen imzayı kullanır. Parça başında okuma, sonunda koşullu yazma yapılır. Benzer durumlar birleşebilir. Dikkat varsa çağrılan vektörler yakın geçmişle aynı softmax hesabına girer. Yoksa öğrenilen bir kapı sonucu duruma katar. Küçük `stride` daha sık ve daha pahalı okuma sağlar.

## Ayırmadan önce planla

```sh
python examples/advanced/experiment_distill.py --mode plan --rows 8M --dim 64
```

8.388.608 satır × 260 bayt için 2,03 GiB gerekir. L1 ekran kartı belleğini, L2 sabitlenmiş RAM’i, L3 diski kullanır. `--reserve-vram` ile gerçek eğitim adımına yer bırak. CUDA başlamadan alınan plan boş alanı fazla gösterebilir. Eğitim günlüğünde gerçek yerleşimi ve erişim oranlarını kontrol et.

Ortak bütçe için `plan_memory(..., vault_dim=core.num_neurons, vault_states=count)` kullan. Aşağıdaki sırayla içten dışa sar. `rebalance(table, vault)` mevcut bütçeyi bayt başına okumalara göre dağıtır. Tablo dosyalarını ve kasa parçalarını deneyle birlikte sakla.

```text
StatefulOdyssWrapper(KnowledgeOdyssWrapper(core, table, hasher), vault)
```

[Kurulum ve bütçe](https://github.com/theomgdev/OdyssNet/blob/main/docs/KNOWLEDGE.md) · [Depolama ve arama](https://github.com/theomgdev/OdyssNet/blob/main/docs/STATE_VAULT.md) · [GPU sonuçlarını okumak](https://github.com/theomgdev/OdyssNet/wiki/Results-TR)

---

← [Tek hafıza, sekiz beden](https://github.com/theomgdev/OdyssNet/wiki/Hive-TR)　·　[Dil modelleri ve damıtma](https://github.com/theomgdev/OdyssNet/wiki/Language-TR) →
