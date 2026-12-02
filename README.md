# BMM4111 Makine Öğrenmesi – Dönem Ödevi

**Öğrenci:** AD SOYAD · **Numara:** ÖĞRENCİ NO · Balıkesir Üniversitesi, Bilgisayar Mühendisliği

Bu repoda, tek bir veri kümesi üzerinde üç ayrı makine öğrenmesi görevini yapan kod yer alıyor:

| Görev | Hedef |
|---|---|
| Sınıflandırma | Dairenin oda sınıfı (0–1 / 2 / 3+), `bedrooms` sütunundan türetiliyor |
| Regresyon | Aylık kira bedeli (`price`, USD) |
| Kümeleme | Hedef yok; dairelerin özelliklerine göre doğal gruplar |

## Veri kümesi
- **Ad:** Apartment for Rent Classified (10K sürümü)
- **Kaynak:** UCI Machine Learning Repository, ID 555
  https://archive.ics.uci.edu/dataset/555/apartment+for+rent+classified
- **DOI:** 10.24432/C5X623
- **Lisans:** CC BY 4.0
- **Dosya:** `data/apartments_for_rent_classified_10K.csv` (10.000 satır, 22 sütun)

## Nasıl çalıştırılır?

### Google Colab (önerilen)
1. `BMM4111_ML_Odev.ipynb` dosyasını Colab'da aç: *File → Open notebook → GitHub* sekmesine repo adresini yapıştır.
2. Menüden *Runtime → Run all* seç.

Veri, notebook'taki `GITHUB_RAW_URL` adresinden otomatik olarak okunur. Bu adres boşsa notebook dosya yükleme penceresi açar.

### Yerel bilgisayar
```bash
git clone https://github.com/KULLANICI/REPO.git
cd REPO
pip install -r requirements.txt
jupyter notebook BMM4111_ML_Odev.ipynb
```
Ardından *Kernel → Restart & Run All* seç.

## Yeniden üretilebilirlik
- Bütün rastgele işlemlerde aynı tohum kullanılıyor: `RANDOM_STATE = 42`. Bu işlemler eğitim/test bölmesi, çapraz doğrulama ve modellerin kendisi.
- Ön işleme adımları scikit-learn `Pipeline` içinde tanımlı. Bu sayede ölçekleme ve doldurma parametreleri yalnızca eğitim verisinden öğreniliyor.
- Kütüphane sürümleri notebook'un ilk hücresinde yazdırılıyor.

## Repo yapısı
```
├── BMM4111_ML_Odev.ipynb   # tüm aşamalar (0–7)
├── data/
│   ├── apartments_for_rent_classified_10K.csv
│   └── KAYNAK.md           # veri kaynağı ve lisans
├── figures/                # notebook çalışınca üretilen grafikler
├── requirements.txt
└── README.md
```

## Sonuçlar
_(Aşamalar tamamlandıkça doldurulacak.)_
