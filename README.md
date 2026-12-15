# BMM4111 Makine Öğrenmesi Dönem Ödevi

UCI Online Shoppers Purchasing Intention Dataset üzerinde sınıflandırma, regresyon ve gözetimsiz kümeleme çalışmalarını içeren ders projesi.

## Veri kümesi

- Kaynak: [UCI Machine Learning Repository — Online Shoppers Purchasing Intention Dataset](https://archive.ics.uci.edu/dataset/468/online)
- Atıf: Sakar, C. & Kastro, Y. (2018). *Online Shoppers Purchasing Intention Dataset*. UCI Machine Learning Repository. DOI: [10.24432/C5F88Q](https://doi.org/10.24432/C5F88Q).
- Veri kümesi 12.330 oturum, 17 özellik ve `Revenue` hedefi dâhil 18 sütun içerir.
- Bu depoda `online_shoppers_intention.csv` dosyası proje girdisi olarak bulunur.
- UCI kaydında veri lisansı [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) olarak belirtilmiştir. Atıf ve lisans ayrıntıları [`DATASET_LICENSE.md`](DATASET_LICENSE.md) dosyasındadır.
- Notebook çalışırken `online_shoppers_intention.csv` dosyasını Colab yükleme penceresinden seçmeni ister. Depo kopyasını indirip yükleyebilir veya aynı UCI kaydından alabilirsin.

## Görevler

1. **Sınıflandırma:** `Revenue` ile oturumun alışverişle sonuçlanıp sonuçlanmadığını tahmin etme.
2. **Regresyon:** `ProductRelated_Duration` değerini tahmin etme.
3. **Kümeleme:** hedef etiketleri kullanmadan oturum gezinme profillerini keşfetme.

Hedef sızıntısı riskini azaltmak için `PageValues` tüm görevlerden çıkarılmıştır. Sınıflandırmada regresyon hedefi, regresyonda `Revenue`, kümelemede her iki hedef özelliklerden çıkarılmıştır.

## Colab'da çalıştırma

1. `BMM4111_Online_Shoppers_ML_Synced.ipynb` notebook'unu Google Colab'da aç.
2. Çalışma zamanına bağlan ve notebook'u baştan sona çalıştır.
3. CSV yükleme hücresi sorunca `online_shoppers_intention.csv` dosyasını seç.

Notebook Google Colab'ın hazır ortam paketlerini kullanır; ek paket kurulumu gerektirmez. Projede bildirilen ortam: Python 3.13.18, NumPy 2.4.6, pandas 2.2.3, scikit-learn 1.6.1 ve Matplotlib 3.10.0. Yeniden üretilebilirlik için seed `4111` kullanılmıştır.

Deney tasarımında sınıflandırma ve regresyon için aynı, yinelenen tam satır gruplarını bölümler arasında ayırmayan yaklaşık `%65/%15/%20` train/validation/test bölmesi kullanılır. Model ve ayar seçimi yalnızca train içindeki 5 katlı çapraz doğrulamayla yapılır; test son değerlendirmeye ayrılır.

## Sonuçların kısa özeti

- Sınıflandırmada lojistik regresyon en yüksek train-CV pozitif sınıf F1 değerini verdi (`0,3914 ± 0,0126`); test F1 `0,4052` oldu. Recall (`0,7506`) yüksek, precision (`0,2775`) düşüktür; sınıf dengesizliği nedeniyle accuracy tek başına yeterli değildir.
- Regresyonda Random Forest CV MAE'ye göre seçildi (`481,0490 ± 18,6429`). Doğrusal regresyonun CV ve test MAE değerleri çok yakındır; doğrusal model test RMSE ve R²'de daha iyi sonuç verdi.
- Kümelemede k=3, inertia eğrisi ve yorumlanabilir gezinme profilleriyle seçildi. Silhouette `0,2089` olup k=2'nin `0,2876` değerinden düşüktür; kümeler örtüşebilir.

Bu özet gerçek Colab çıktılarından derlenmiştir. Sonuçlar ve grafikler için notebook'taki değerlendirme notlarına bak.

## Grafikler

Notebook'ta üretilen ve proje klasöründe saklanan grafikler:

- `3.7-1.png` — Aylara göre alışverişle sonuçlanan oturum oranı.
- `3.7-2.png` — `Revenue` gruplarına göre `ProductRelated_Duration` dağılımı.
- `3.7-3.png` — Sayısal değişkenlerin Spearman korelasyon ısı haritası.
- `3.7-4.png` — Sayısal değişkenlerin dağılım histogramları.
- `6.2-1.png` — Regresyonda gerçek ve tahmin edilen değerlerin karşılaştırması.
- `7.1-1.png` — Küme sayısı adayları için inertia ve silhouette karşılaştırması.

![Aylara göre Revenue oranı](figures/3.7-1.png)

![ProductRelated_Duration dağılımı](figures/3.7-2.png)

![Spearman korelasyon ısı haritası](figures/3.7-3.png)

![Sayısal değişken histogramları](figures/3.7-4.png)

![Regresyon gerçek-tahmin grafiği](figures/6.2-1.png)

![Küme sayısı karşılaştırma grafiği](figures/7.1-1.png)

## Lisans ve kapsam

Bu proje akademik ders çalışmasıdır. CC BY 4.0 lisansı yalnızca UCI veri kümesi için geçerlidir. Bu depodaki proje kodu/notebook için ayrı bir açık kaynak lisansı belirlenmemiştir.

