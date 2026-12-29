# t-SNE ve Komşuluk Dinamikleri

**Ders:** Yapay Zekada Öğrenme Yöntemleri, Konu 10
**Hazırlayan:** Hanifullah Stanikzai, Sakarya Üniversitesi

Bu projede t-SNE algoritması NumPy ile adım adım yazıldı. Sonuçlar scikit-learn ve PCA ile karşılaştırıldı.

## Dosyalar

```
.
├── tsne_project.ipynb    Bütün kod, grafikler ve gözlemler
├── dataset_554.arff      MNIST verisi (repoda yok, aşağıdaki linkten indirilir)
├── requirements.txt      Gerekli Python kütüphaneleri
└── README.md             Bu açıklama
```

## Nasıl çalıştırılır?

1. Sanal ortam oluştur ve aç (isteğe bağlı):

   ```
   python -m venv .venv
   .venv\Scripts\activate
   ```

   Mac veya Linux için ikinci satır: `source .venv/bin/activate`

2. Kütüphaneleri kur:

   ```
   pip install -r requirements.txt
   ```

3. MNIST verisini indir: https://www.openml.org/d/554
   Dosyayı `dataset_554.arff` adıyla notebook ile **aynı klasöre** kaydet.
   Dosya büyük olduğu için bu repoda yok. Iris ve Swiss Roll scikit-learn içinde hazır gelir.

4. **Tek komutla** bütün deneyleri ve grafikleri üret:

   ```
   jupyter nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=-1 tsne_project.ipynb
   ```

   İstersen notebook'u açıp **Run All** da yapabilirsin.

Ana deneylerde rastgelelik tohumu (seed) 42'dir. Tekrarlı deneylerde (6.3, 8.2, 9.7) 0–9 arası 10 farklı seed kullanılır; bu yüzden çalıştırma birkaç dakika daha uzun sürer. Aynı bilgisayarda ve aynı kütüphane sürümleriyle sonuçlar aynı çıkar. Farklı bilgisayarda yuvarlama farkları yüzünden KL değerleri ve küme uzaklıkları biraz değişebilir.

## Notebook bölümleri ve bildirideki denklemler

| Notebook bölümü | Konu | Bildiri |
|---|---|---|
| 1, 2 | PCA ve ilk karşılaştırma | Bölüm I |
| 3 | Gauss ile komşuluk olasılığı | Denklem (1) |
| 4 | Student-t ve kuyruk karşılaştırması | Denklem (4), (5), Şekil 1 |
| 5 | KL ve gradyan: çekme ve itme | Denklem (6), (9) |
| 6 | Perplexity, sigma ve P matrisi | Denklem (1), (2), (3) |
| 6.1 | Iris'te perplexity | Bölüm IV |
| 6.2 | Küme boyutu ve uzaklık | Denklem (11), Şekil 8, Tablo III |
| 6.3 | Küme boyutu ve uzaklık, 10 seed | Tablo III |
| 7.1 - 7.4 | NumPy ile t-SNE | Denklem (4), (6), (9), (10), Şekil 3 |
| 7.5 | Kayıp eğrisi | Denklem (6) |
| 7.7 | Early exaggeration | Şekil 2, 6 |
| 7.8 | P ve Q ısı haritası | Şekil 4 |
| 8, 8.1 | Swiss Roll, kuvvet okları | Şekil 5, 7, Tablo II |
| 8.2 | Swiss Roll: trustworthiness ve continuity, 10 seed | Tablo II |
| 9, 9.6 | MNIST | Şekil 7, Tablo II |
| 9.7 | MNIST: trustworthiness ve continuity, 10 seed | Tablo II |

## Sonuçlar

Komşuluğun korunması 10 komşu ile ölçülmüştür (1 en iyi):

- **Trustworthiness:** haritadaki komşular veride de komşu mu?
- **Continuity:** verideki komşular haritada da komşu mu?

### Ana çalıştırma (seed 42)

| Veri | Yöntem | Trustworthiness | Continuity |
|---|---|---|---|
| Swiss Roll (1500 nokta) | PCA | 0.8578 | 0.9948 |
| Swiss Roll (1500 nokta) | t-SNE | 0.9996 | 0.9976 |
| MNIST (3000 resim) | PCA | 0.6697 | 0.9079 |
| MNIST (3000 resim) | t-SNE | 0.9299 | 0.9452 |

### 10 seed (ortalama ± standart sapma)

| Veri | Yöntem | Trustworthiness | Continuity |
|---|---|---|---|
| Swiss Roll | PCA | 0.8609 ± 0.0067 | 0.9950 ± 0.0002 |
| Swiss Roll | t-SNE | 0.9996 ± 0.0000 | 0.9976 ± 0.0004 |
| MNIST | PCA | 0.6717 ± 0.0026 | 0.9115 ± 0.0021 |
| MNIST | t-SNE | 0.9318 ± 0.0030 | 0.9471 ± 0.0023 |

### Yapay kümeler (B kümesi A'dan 5 kat geniş)

| | Boyut B/A | Uzaklık AC/AB |
|---|---|---|
| Orijinal veri | 5.00 ± 0.00 | 4.01 ± 0.02 |
| t-SNE, perplexity 10 | 1.02 ± 0.06 | 1.80 ± 0.35 |
| t-SNE, perplexity 30 | 1.00 ± 0.07 | 0.90 ± 0.51 |
| t-SNE, perplexity 50 | 1.00 ± 0.00 | 1.45 ± 0.63 |

Iris'te NumPy ile yazılan t-SNE'nin son KL değeri 0.180, scikit-learn'ün 0.147.

## Kaynaklar

- L. van der Maaten and G. Hinton, "Visualizing data using t-SNE," *J. Mach. Learn. Res.*, vol. 9, pp. 2579–2605, 2008.
- J. Venna and S. Kaski, "Neighborhood preservation in nonlinear projection methods: An experimental study," in *Proc. ICANN*, 2001, pp. 485–491. doi: 10.1007/3-540-44668-0_68
- MNIST (mnist_784), OpenML: https://www.openml.org/d/554

Bütün kaynaklar bildirinin kaynakçasındadır.
