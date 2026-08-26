# ♻️ Akıllı Atık Yönetim Sistemi

Elektrik-Elektronik ve Yazılım Mühendisliği disiplinlerinin ortak çalışmasıyla geliştirilen, 
ESP32 ve sensörlerden alınan verilerle atık kutusunun doluluk seviyesini gerçek zamanlı 
izleyen akıllı atık yönetim sistemi.

## 🎯 Proje

Sensör verileri Firebase Realtime Database üzerinden toplanarak işlenmiş; doluluk 
analizi, zaman bazlı analizler, görselleştirme ve makine öğrenmesi çalışmaları 
gerçekleştirilmiştir.

## 👩‍💻 Katkım — Veri Analizi

Projede veri tarafında görev aldım:

- Firebase'den sensör verilerinin alınması ve veri setinin hazırlanması
- Veri temizleme ve özellik mühendisliği
- Doluluk, dolma hızı ve boşaltma analizi
- Saatlik ve haftalık veri analizi
- Veri görselleştirme
- Makine öğrenmesi modellerinin geliştirilmesi ve karşılaştırılması
- Analiz sonuçlarının Flask API ile entegrasyonu

### 🤖 Kullanılan Modeller

- Random Forest Regressor
- Gradient Boosting Regressor
- Linear Regression

Model karşılaştırmasında en düşük MAE değerini Random Forest elde etmiştir.

## 🛠️ Teknolojiler

`Python` `Pandas` `NumPy` `Matplotlib` `Scikit-learn`  
`Firebase` `Flask` `REST API` `ESP32`

## 📊 Analiz

Çalışmada 1346 sensör kaydı üzerinde doluluk istatistikleri, durum dağılımı, 
zaman bazlı analizler ve makine öğrenmesi modelleri uygulanmıştır. 
:contentReference[oaicite:0]{index=0}

## 👥 Proje

Elektrik Mühendisliği × Yazılım Mühendisliği
