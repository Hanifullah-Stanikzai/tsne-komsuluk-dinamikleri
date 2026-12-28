# t-SNE ve Komşuluk Dinamikleri

**Ders:** Yapay Zekada Öğrenme Yöntemleri, Konu 10
**Hazırlayan:** Hanifullah Stanikzai, Sakarya Üniversitesi

Bu projede t-SNE algoritması NumPy ile adım adım yazıldı. Sonuçlar scikit-learn ve PCA ile karşılaştırıldı.

## Dosyalar

```
.
├── tsne_project.ipynb    Bütün kod, grafikler ve gözlemler
├── grafics/              Projede üretilen grafikler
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

Rastgelelik tohumu bütün deneylerde 42'dir. Aynı bilgisayarda ve aynı kütüphane sürümleriyle sonuçlar aynı çıkar. Farklı bilgisayarda yuvarlama farkları yüzünden KL değerleri ve küme uzaklıkları biraz değişebilir.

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
| 7.1 - 7.4 | NumPy ile t-SNE | Denklem (4), (6), (9), (10), Şekil 3 |
| 7.5 | Kayıp eğrisi | Denklem (6) |
| 7.7 | Early exaggeration | Şekil 2, 6 |
| 7.8 | P ve Q ısı haritası | Şekil 4 |
| 8, 8.1 | Swiss Roll, kuvvet okları | Şekil 5, 7, Tablo II |
| 9 | MNIST | Şekil 7, Tablo II |

## Sonuçlar

Trustworthiness (10 komşu, 1 en iyi):

| Veri | PCA | t-SNE |
|---|---|---|
| Swiss Roll (1500 nokta) | 0.8578 | 0.9996 |
| MNIST (3000 resim) | 0.6697 | 0.9299 |

Iris'te NumPy ile yazılan t-SNE'nin son KL değeri 0.180, scikit-learn'ün 0.147.

## Kaynak

L. van der Maaten, G. Hinton, "Visualizing Data using t-SNE," *JMLR*, 9, 2579–2605, 2008.

