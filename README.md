# t-SNE ve Komşuluk Dinamikleri

**Ders:** Yapay Zekada Öğrenme Yöntemleri, Konu 10
**Hazırlayan:** Hanifullah Stanikzai, Sakarya Üniversitesi

Bu projede t-SNE algoritması NumPy ile adım adım yazıldı. Sonuçlar scikit-learn ve PCA ile karşılaştırıldı.

## Dosyalar

```
.
├── tsne_project.ipynb    Bütün kod, grafikler ve gözlemler
├── grafics/              Projede üretilen grafikler
├── dataset/              MNIST verisi (repoda yok, aşağıdaki linkten indirilir)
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
   `dataset` adında bir klasör oluştur, dosyayı `dataset/dataset_554.arff` olarak kaydet.
   Dosya büyük olduğu için bu repoda yok. Iris ve Swiss Roll scikit-learn içinde hazır gelir.

4. Notebook'u aç ve **Run All** yap:

   ```
   jupyter notebook tsne_project.ipynb
   ```

## Notebook bölümleri

1. PCA ile boyut indirgeme
2. PCA ve t-SNE karşılaştırması
3. Gauss ile komşuluk olasılığı
4. Student-t dağılımı ve yığılma (crowding) problemi
5. KL ıraksaması ve gradyan: çekme ve itme
6. Perplexity ve sigma, grup boyutu ve uzaklık testi
7. NumPy ile yazılan t-SNE, animasyon, early exaggeration
8. Swiss Roll deneyi
9. MNIST deneyi
10. Genel sonuç

## Sonuçlar

Trustworthiness (10 komşu, 1 en iyi):

| Veri | PCA | t-SNE |
|---|---|---|
| Swiss Roll (1500 nokta) | 0.8578 | 0.9996 |
| MNIST (3000 resim) | 0.6697 | 0.9299 |

Iris'te NumPy ile yazılan t-SNE'nin son KL değeri 0.165, scikit-learn'ün 0.173.

## Kaynak

L. van der Maaten, G. Hinton, "Visualizing Data using t-SNE," *JMLR*, 9, 2579–2605, 2008.
