# BMM4111 Makine Öğrenmesi – Bir Veri Kümesi, Üç Problem: Sınıflandırma, Regresyon ve Kümeleme

**Zeynep Güngören · ÖĞRENCİ NO · Balıkesir Üniversitesi, Bilgisayar Mühendisliği**

**Colab bağlantısı:** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/zeynepgungoren/BMM_ML/blob/main/BMM4111_ML_Odev.ipynb)

Bu repoda, tek bir veri kümesi üzerinde üç ayrı makine öğrenmesi görevini yapan kod yer alıyor:

| Görev | Hedef |
|---|---|
| Sınıflandırma | Dairenin oda sınıfı (0–1 / 2 / 3+), `bedrooms` sütunundan türetiliyor |
| Regresyon | Aylık kira bedeli (`price`, USD) |
| Kümeleme | Hedef yok; dairelerin özelliklerine göre doğal gruplar |

## Veri kümesi

- **Ad:** Apartment for Rent Classified (10K sürümü)
- **Kaynak:** UCI Machine Learning Repository, ID 555 – https://archive.ics.uci.edu/dataset/555/apartment+for+rent+classified
- **DOI:** 10.24432/C5X623
- **Lisans:** CC BY 4.0
- **Dosya:** `data/apartments_for_rent_classified_10K.csv` (10.000 satır, 22 sütun)

## Nasıl çalıştırılır?

### Google Colab (önerilen)

1. Yukarıdaki **Open In Colab** bağlantısına tıkla. (Ya da Colab'da *File → Open notebook → GitHub* sekmesine `zeynepgungoren/BMM_ML` yaz ve `BMM4111_ML_Odev.ipynb` dosyasını seç.)
2. Menüden **Runtime → Run all** seç.

Veri, notebook'taki `GITHUB_RAW_URL` adresinden otomatik olarak okunur. Bu adresten okunamazsa notebook bir dosya yükleme penceresi açar. O pencereden `data/apartments_for_rent_classified_10K.csv` dosyasını seçmen yeterli.

### Yerel bilgisayar

```bash
git clone https://github.com/zeynepgungoren/BMM_ML.git
cd BMM_ML
pip install -r requirements.txt
jupyter notebook BMM4111_ML_Odev.ipynb
```

Ardından **Kernel → Restart & Run All** seç.

## Yeniden üretilebilirlik

- Bütün rastgele işlemlerde aynı tohum kullanılıyor: `RANDOM_STATE = 42`. Bu işlemler eğitim/test bölmesi, çapraz doğrulama ve modellerin kendisi.
- Ön işleme adımları scikit-learn `Pipeline` içinde tanımlı. Bu sayede ölçekleme ve doldurma parametreleri yalnızca eğitim verisinden öğreniliyor.
- Kütüphane sürümleri notebook'un ilk hücresinde yazdırılıyor.
- Notebook'un baştan sona çalışması Colab'da birkaç dakika sürer.

## Repo yapısı

```
├── BMM4111_ML_Odev.ipynb   # tüm aşamalar (0–7)
├── data/
│   ├── apartments_for_rent_classified_10K.csv
│   └── KAYNAK.md           # veri kaynağı ve lisans
├── figures/                # notebook çalışınca üretilen grafikler
├── results/                # notebook çalışınca üretilen sonuç tabloları (CSV)
├── requirements.txt
└── README.md
```

## Notebook'un aşamaları

| Aşama | İçerik |
|---|---|
| 0 | Kurulum, sabit tohum, veriyi okuma |
| 1 | Veri tanıma: eksik, aykırı ve tutarsız değerler, olası sızıntı kaynakları |
| 2 | Satır ve sütun temizliği, üç görevin tanımı |
| 3 | Stratified eğitim/test bölmesi; yalnız eğitim verisinden öğrenen ön işleme (Pipeline) |
| 4 | Sınıflandırma: baseline, lojistik regresyon, KNN, Random Forest, YSA (MLP); 5 katlı CV, karmaşıklık matrisi, ROC-AUC |
| 5 | Regresyon: baseline, Ridge, Gradient Boosting, YSA (MLP); log hedef dönüşümü |
| 6 | Kümeleme: ölçekleme, dirsek yöntemi ve silhouette, K-Means, küme profilleri |
| 7 | Sızıntı deneyleri ve yeniden üretilebilirlik denetimi |

## Sonuçlar (test kümesi)

| Görev | En iyi model (CV ile seçildi) | Test sonucu | Baseline |
|---|---|---|---|
| Sınıflandırma | Random Forest | macro F1 = 0.786, ROC-AUC = 0.921 | macro F1 = 0.216 |
| Regresyon | Gradient Boosting | R² = 0.703, RMSE = 479 $, MAPE = %17.0 | R² ≈ 0, RMSE = 878 $ |
| Kümeleme | K-Means (k = 6) | silhouette = 0.28 | — |

Tabloların tamamı `results/` klasöründe. Sonuçlar Google Colab'da alındı. Farklı kütüphane sürümlerinde sayılar çok küçük farklarla değişebilir.
