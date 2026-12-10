
# Makine Öğrenmesi Dönem Projesi – GCAT SATCAT Uzay Nesneleri

## Proje Hakkında

Bu projede, GCAT SATCAT (Satellite Catalog) veri seti kullanılarak uzay nesneleri üzerinde makine öğrenmesi uygulamaları gerçekleştirilmiştir.

Projenin amacı; uzay nesnelerinin özelliklerini analiz etmek, farklı makine öğrenmesi algoritmalarının performanslarını karşılaştırmak ve nesneleri yörünge özelliklerine göre gruplandırmaktır.

Çalışma kapsamında üç temel makine öğrenmesi problemi ele alınmıştır:

- **Sınıflandırma (Classification):** Uzay nesnelerinin türlerinin tahmin edilmesi.
- **Regresyon (Regression):** Uzay nesnelerinin kütle değerlerinin tahmin edilmesi.
- **Kümeleme (Clustering):** Uzay nesnelerinin yörünge özelliklerine göre gruplandırılması.

## Veri Seti

Projede GCAT SATCAT uzay nesneleri kataloğu kullanılmıştır.

- Toplam kayıt sayısı: **69.999**
- Ham özellik sayısı: **42**
- Veri seti tarihi: **9 Kasım 2026**

Sınıflandırma probleminde dört nesne sınıfı kullanılmıştır:

| Sınıf | Açıklama |
|---|---|
| D | Debris (Uzay enkazı) |
| P | Payload (Yük) |
| C | Component (Bileşen) |
| R | Rocket Body (Roket gövdesi) |

## Veri Ön İşleme

- Eksik sayısal değerler medyan ile doldurulmuştur.
- Eksik kategorik değerler ayrı bir kategori olarak ele alınmıştır.
- Kategorik değişkenlere One-Hot Encoding uygulanmıştır.
- Sayısal özellikler StandardScaler ile ölçeklendirilmiştir.
- Ön işleme adımları Pipeline yapısı içerisinde gerçekleştirilmiştir.
- Veri sızıntısını önlemek amacıyla eğitim ve test süreçleri birbirinden ayrılmıştır.
- Gruplandırılmış veri bölme işleminde Launch_Tag değişkeni kullanılmıştır.
- Deneylerde `random_state=42` kullanılmıştır.

## 1. Sınıflandırma (Classification)

Bu aşamada uzay nesnelerinin D, P, C ve R sınıflarından hangisine ait olduğu tahmin edilmiştir.

Kullanılan özellikler:

- Length
- Diameter
- Span
- Perigee
- Apogee
- Inclination
- Launch Year
- Country Code

Toplam 69.973 kayıt değerlendirmeye alınmıştır.

- Eğitim verisi: 57.042 kayıt
- Test verisi: 12.931 kayıt

### Model Karşılaştırması

| Model | CV Macro F1 | Test Macro F1 |
|---|---:|---:|
| Dummy Classifier | 0.1273 | 0.1317 |
| Logistic Regression | 0.6779 | 0.6868 |
| ANN (32) | 0.8296 | 0.8716 |
| ANN (64-32) | 0.8568 | 0.8538 |
| Random Forest | **0.9034** | 0.8932 |

### Seçilen Model: Random Forest

Çapraz doğrulama sonuçlarına göre en yüksek Macro F1 değerini Random Forest modeli elde etmiştir.

| Metrik | Değer |
|---|---:|
| Accuracy | 0.9217 |
| Macro Precision | 0.8909 |
| Macro Recall | 0.8965 |
| Macro F1 | 0.8932 |

Test verisinde toplam 1.013 yanlış sınıflandırma gerçekleşmiştir. Hataların önemli bir bölümü Debris ve Component sınıfları arasındaki karışıklıktan kaynaklanmıştır.

Sınıflandırma sonuçlarına ait ayrıntılı tablolar `outputs/` klasöründeki CSV dosyalarında bulunmaktadır.

## 2. Regresyon (Regression)

Bu aşamada uzay nesnelerinin kütle değerleri tahmin edilmiştir.

Regresyon analizinde pozitif kütle değerine sahip 37.946 kayıt kullanılmıştır.

- Eğitim verisi: 30.372 kayıt
- Test verisi: 7.574 kayıt

### Model Karşılaştırması

| Model | CV RMSE | Test RMSE | Test R² |
|---|---:|---:|---:|
| Baseline | 6307.75 | 6556.30 | -0.028 |
| Ridge Regression | 3539.90 | 3520.16 | 0.704 |
| Random Forest | **1008.65** | 1137.22 | 0.9691 |
| Log-Target Random Forest | 1037.05 | **898.13** | **0.9807** |

### Model Değerlendirmesi

Çapraz doğrulama sonuçlarına göre en düşük RMSE değerini Random Forest modeli elde etmiştir. Bu nedenle model seçimi CV RMSE kriterine göre yapılmıştır.

Log-Target Random Forest modeli ise test verisinde daha başarılı sonuçlar elde etmiştir.

| Metrik | Değer |
|---|---:|
| RMSE | 898.13 |
| MAE | 124.42 |
| R² | 0.9807 |

### Gerçek ve Tahmin Edilen Değerler

![Gerçek ve Tahmin Edilen Değerler](outputs/gercek_tahmin.png)

## 3. Kümeleme (Clustering)

Kümeleme aşamasında uzay nesneleri yörünge özelliklerine göre gruplandırılmıştır.

Kullanılan değişkenler:

- Perigee
- Apogee
- Inclination

Yörünge irtifası değişkenlerine Log1p dönüşümü uygulanmış, ardından StandardScaler ile ölçeklendirme yapılmıştır.

K-Means algoritması kullanılarak farklı küme sayıları değerlendirilmiştir.

Silhouette skoruna göre en yüksek sonuç k=2 için elde edilmiştir. Ancak kümelerin daha ayrıntılı yorumlanabilmesi ve yörünge gruplarının ayrıştırılabilmesi amacıyla k=4 tercih edilmiştir.

### Küme Dağılımları

| Küme | Kayıt Sayısı | Oran | Medyan Perigee | Medyan Apogee | Medyan Inclination |
|---|---:|---:|---:|---:|---:|
| Cluster 0 | 33.054 | %47.4 | 647 km | 821 km | 97.3° |
| Cluster 1 | 28.751 | %41.2 | 265 km | 322 km | 53.2° |
| Cluster 2 | 2.959 | %4.2 | 35.581 km | 35.795 km | 2.2° |
| Cluster 3 | 4.999 | %7.2 | 440 km | 34.998 km | 47.3° |

### Kümelerin Yorumlanması

- **Cluster 0:** Yüksek eğimli ve düşük yörüngeli nesnelerin yoğun olduğu kümedir. Debris oranı %61.8'dir.
- **Cluster 1:** Çok düşük yörünge irtifalarına sahip nesnelerin bulunduğu kümedir. Payload oranı %55.8'dir.
- **Cluster 2:** GEO benzeri yörüngeleri temsil etmektedir. Payload oranı %61.2'dir.
- **Cluster 3:** Yüksek eliptik ve transfer benzeri yörüngeleri temsil etmektedir. Debris oranı %44, Rocket Body oranı %26.4'tür.

### Yörünge Kümeleri Görselleştirmesi

![Yörünge Kümeleri](outputs/yorunge_kumeleri.png)

## Deney Tasarımı ve Veri Sızıntısı

Model değerlendirmesinde veri sızıntısını önlemek amacıyla grup bazlı çapraz doğrulama yaklaşımı kullanılmıştır.

Launch_Tag değişkeni gruplandırma amacıyla değerlendirilmiştir. Böylece aynı fırlatmaya ait kayıtların eğitim ve doğrulama kümelerine dağılmasının önüne geçilmesi hedeflenmiştir.

Satır bazlı çapraz doğrulama ile grup bazlı çapraz doğrulama sonuçları arasındaki fark, veri bölme stratejisinin model performansı üzerindeki etkisini göstermektedir.

| Problem | Row-wise CV | Group CV |
|---|---:|---:|
| Classification Macro F1 | 0.9704 | 0.8729 |
| Regression RMSE | 947.10 | 1008.65 |

## Proje Çıktıları

Model değerlendirme ve analiz sonuçları `outputs/` klasöründe CSV ve PNG formatlarında saklanmaktadır.

| Dosya | Açıklama |
|---|---|
| `siniflandirma_cv.csv` | Sınıflandırma çapraz doğrulama sonuçları |
| `siniflandirma_metrikler.csv` | Sınıflandırma metrikleri |
| `siniflandirma_ozet.csv` | Sınıflandırma sonuç özeti |
| `regresyon_cv.csv` | Regresyon çapraz doğrulama sonuçları |
| `regresyon_metrikler.csv` | Regresyon metrikleri |
| `regresyon_rapor.csv` | Regresyon sonuç raporu |
| `gercek_tahmin.png` | Gerçek ve tahmin edilen değerlerin görselleştirmesi |
| `kume_profili.csv` | Küme profilleri |
| `kume_secimi.csv` | Küme sayısı seçim sonuçları |
| `kume_tur_yuzde.csv` | Kümelere göre nesne türü yüzdeleri |
| `yorunge_kumeleri.png` | Yörünge kümelerinin görselleştirmesi |
| `cv_grup_duyarlilik.csv` | Grup bazlı çapraz doğrulama karşılaştırması |

## Proje Dosya Yapısı

```text
ML_Space_Objects_Assignment/
│
├── dataset/
│
├── notebook/
│   └── makine_ogrenmesi_donem_odevi_Berfin_Hazar_V3 2.ipynb
│
├── outputs/
│   ├── cv_grup_duyarlilik.csv
│   ├── gercek_tahmin.png
│   ├── kume_profili.csv
│   ├── kume_secimi.csv
│   ├── kume_tur_yuzde.csv
│   ├── regresyon_cv.csv
│   ├── regresyon_metrikler.csv
│   ├── regresyon_rapor.csv
│   ├── siniflandirma_cv.csv
│   ├── siniflandirma_metrikler.csv
│   ├── siniflandirma_ozet.csv
│   └── yorunge_kumeleri.png
│
├── .gitignore
├── LICENSE
└── README.md
```

## Kullanılan Teknolojiler

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Geliştirici

**Berfin Hazar**

Bilgisayar Mühendisliği Öğrencisi

- GitHub: [github.com/berfinhazar](https://github.com/berfinhazar)
- Proje Deposu: [ML_Space_Objects_Assignment](https://github.com/berfinhazar/ML_Space_Objects_Assignment)
