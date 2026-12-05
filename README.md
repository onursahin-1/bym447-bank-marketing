# Banka Telefonla Pazarlamasında Vadeli Mevduat Aboneliğinin Tahmini

BYM 447 – Makine Öğrenmesi dönem projesi (2026-2027 Güz), İstanbul Sağlık ve Teknoloji Üniversitesi.
Hazırlayan: Onur Şahin

## Rapor

Projenin Türkçe raporu: [230609029_OnurSahin_BYM447.pdf](230609029_OnurSahin_BYM447.pdf)

## Problem

Bir Portekiz bankasının telefon kampanyası kayıtlarını kullanarak, bir müşterinin aranması hâlinde
vadeli mevduata abone olup olmayacağını **yalnızca arama öncesinde bilinen bilgilerle** tahmin eden
bir ikili sınıflandırma modeli. Görüşme süresi (`duration`) ancak görüşme bittiğinde bilindiği için
hedef sızıntısı olarak modelden çıkarılmıştır.

## Veri seti

Bank Marketing, `bank-full.csv` (45.211 satır, 16 özellik) –
Moro, S., Rita, P., & Cortez, P. (2014). UCI Machine Learning Repository.
https://doi.org/10.24432/C5K306

Veri dosyası depoda yoktur. Notebook veriyi doğrudan UCI'den indirir. Notebook ile aynı klasörde
`bank-full.csv` varsa o dosyayı kullanır.

## Yöntem

- Dengesiz veri (%11,7 pozitif) nedeniyle birincil metrik: ortalama kesinlik (Average Precision);
  ikincil metrik: ROC-AUC
- Veri, keşifsel analiz ve ön işlemeden önce %80 eğitim / %20 test olarak tabakalı biçimde bölündü
- Bütün ön işleme tek bir scikit-learn `Pipeline` içinde (sızıntısız çapraz doğrulama)
- Referans model + 5 yöntem: lojistik regresyon, k-NN, karar ağacı, rastgele orman, histogram tabanlı gradyan artırma (HGB)
- Ek analizler: ablasyon çalışması, öğrenme ve doğrulama eğrileri, hata analizi

## Sonuçlar (test kümesi)

| Model | AP | ROC-AUC | F1 (eşik 0,64) |
|---|---|---|---|
| Referans (Dummy) | 0,117 | 0,500 | 0,000 |
| HGB, ayarlanmış (son model) | **0,460** | **0,806** | **0,506** |

Model aramaların %14'üyle abonelerin %56'sını yakalamakta; arama başına başarı oranını %11,7'den %46'ya çıkarmaktadır.

## Çalıştırma

```
pip install -r requirements.txt
```

Ardından `230609029_OnurSahin_BYM447.ipynb` notebook'unu baştan sona çalıştırın (Run All).
Bütün rastgelelik `RANDOM_STATE = 42` ile sabitlenmiştir. Notebook, raporun şekillerini `figures/`,
tablolarını `results/` klasörüne yazar.
