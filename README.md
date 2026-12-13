# Kalp Hastalığı Sınıflandırma

Bu projede Kaggle üzerinde yer alan **Heart Disease** veri seti kullanılarak **Extra Trees Classifier (Extremely Randomized Trees)** algoritması ile ikili sınıflandırma modeli geliştirilmiştir.

## Kullanılan Model Parametreleri (`model_parametreleri`)

| Parametre | Değer | Açıklama |
| :--- | :--- | :--- |
| `n_estimators` | `200` | Modelde bir araya getirilecek toplam karar ağacı sayısını belirler. |
| `max_depth` | `12` | Ağaçların veriyi ezberlemesini (overfitting) önlemek için maksimum derinliği sınırlar. |
| `min_samples_split` | `4` | Bir düğümün (dalın) ikiye bölünebilmesi için içinde bulunması gereken en az veri sayısıdır. |
| `min_samples_leaf` | `2` | Ağacın en uçtaki yaprak düğümünde kalması gereken minimum örnek sayısıdır. |
| `max_features` | `"sqrt"` | Her bölünmede toplam sütun sayısının karekökü kadar rastgele özellik seçilmesini sağlar. |
| `random_state` | `42` | Kod her çalıştırıldığında aynı sonuçların üretilmesi için rastgelelik çekirdeğini sabitler. |
| `n_jobs` | `-1` | Eğitimin paralel ve hızlı gerçekleşmesi için bilgisayarın tüm işlemci çekirdeklerini kullanır. |

## Veri Ön İşleme ve Değerlendirme Metrikleri
- **Veri Bölme (`train_test_split`):** Veri seti %80 eğitim, %20 test olarak ayrılmış; `stratify=y` parametresi ile hasta/sağlıklı sınıf oranının korunması sağlanmıştır.
- **Eksik Veri & Ölçeklendirme:** Sayısal sütunlardaki eksikler `median` ile doldurulup `StandardScaler` ile ölçeklendirilmiş; kategorik sütunlardaki eksikler `most_frequent` ile doldurulup `OneHotEncoder` ile dönüştürülmüştür.
- **Değerlendirme (`degerlendirme_metrikleri`):** Model başarısı `Accuracy`, `Precision`, `Recall` ve `F1_Score` metrikleri ile hesaplanarak tek bir sözlük değişkeninde saklanmıştır.
