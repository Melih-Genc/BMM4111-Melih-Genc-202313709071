# BMM4111 · Çevrimiçi alışveriş oturumlarının makine öğrenmesiyle analizi

Bu dönem projesi, UCI Online Shoppers Purchasing Intention veri kümesindeki 12.330 oturumu üç açıdan inceler: satın alma tahmini, ürün sayfalarında geçirilen sürenin tahmini ve benzer gezinme profillerinin keşfi.

| Görev | Araştırma sorusu | Hedef veya yöntem |
| --- | --- | --- |
| Sınıflandırma | Oturum satın almayla sonuçlandı mı? | `Revenue` |
| Regresyon | Ürün sayfalarında geçirilen süre tahmin edilebilir mi? | `ProductRelated_Duration` |
| Kümeleme | Hangi gezinme profilleri benzer? | K-Means |

## Colab’da çalıştırma

1. [Notebook’u Google Colab’da açın](https://colab.research.google.com/github/Melih-Genc/BMM4111-Melih-Genc-202313709071/blob/main/BMM4111_Online_Shoppers_ML_Synced.ipynb).
2. [Depodaki CSV dosyasını](online_shoppers_intention.csv) indirin veya [UCI kaydından](https://archive.ics.uci.edu/dataset/468/online) temin edin.
3. Colab çalışma zamanına bağlanıp hücreleri sırayla çalıştırın. Yükleme hücresinde CSV dosyasını seçin; Google Drive erişimi gerekmez.

Kaydedilmiş ortam: Python 3.13.18, NumPy 2.4.6, pandas 2.2.3, scikit-learn 1.6.1 ve Matplotlib 3.10.0. Deney tohumu: `4111`.

## Deney tasarımı

- Sınıflandırma ve regresyon aynı yaklaşık %65 eğitim, %15 doğrulama ve %20 test bölmesini kullanır. Özdeş satırlar farklı bölümlere dağıtılmaz.
- Model ve ayar seçimi eğitim verisindeki beş katlı çapraz doğrulamayla yapılır. Test bölümü son değerlendirmeye ayrılır.
- Hedef bilgisi sızıntısını azaltmak için `PageValues` her üç görevden çıkarılır. Sınıflandırma `ProductRelated_Duration`, regresyon `Revenue`, kümeleme ise iki hedefi de girdi olarak kullanmaz.

## Notebook’ta kaydedilen sonuçlar

| Görev | Bulgular |
| --- | --- |
| Sınıflandırma | Lojistik regresyon çapraz doğrulamada en yüksek pozitif sınıf F1 skorunu verdi: 0,3914 ± 0,0126. Test F1: 0,4052; duyarlılık: 0,7506; kesinlik: 0,2775. |
| Regresyon | Random Forest, çapraz doğrulama MAE’sine göre seçildi: 481,0490 ± 18,6429. Doğrusal regresyonun MAE’si yakındı; test RMSE ve R² sonuçları daha iyiydi. |
| Kümeleme | Inertia eğrisi ve yorumlanabilirlik dikkate alınarak üç küme seçildi. Silhouette skoru 0,2089 (iki kümede 0,2876); kümeler örtüşebilir. |

Ayrıntılı karşılaştırmalar [notebook’ta](BMM4111_Online_Shoppers_ML_Synced.ipynb) bulunur.

## Görseller

- [Ay bazında satın alma oranı](figures/sekil_01_aylik_revenue_orani.png)
- [Satın alma durumuna göre ürün sayfası süreleri](figures/sekil_02_revenue_urun_suresi_kutu_grafigi.png)
- [Spearman korelasyonları](figures/sekil_03_spearman_korelasyon.png)
- [Sayısal değişken dağılımları](figures/sekil_04_sayisal_dagilimlar.png)
- [Random Forest: gerçek ve tahmin edilen süreler](figures/sekil_05_rf_test_tahmin.png)
- [K-Means: inertia ve silhouette karşılaştırması](figures/sekil_06_kmeans_k_karsilastirmasi.png)

![Aylara göre satın almayla sonuçlanan oturum oranı](figures/sekil_01_aylik_revenue_orani.png)

## Veri kaynağı ve lisans

Sakar, C. & Kastro, Y. (2018). *Online Shoppers Purchasing Intention Dataset*. UCI Machine Learning Repository. DOI: [10.24432/C5F88Q](https://doi.org/10.24432/C5F88Q).

Veri kümesi [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) kapsamındadır. Bu lisans proje koduna ve notebook’a otomatik olarak uygulanmaz. Ayrıntılar: [DATASET_LICENSE.md](DATASET_LICENSE.md).
