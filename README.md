# TelcoTR — Müşteri Kaybı (Churn) Tahmin Modeli

Bu proje, 7.043 telekomünikasyon müşterisinin demografik, hizmet ve fatura verilerini analiz ederek **müşteri kaybını (churn) önceden tahmin eden** ve pazarlama ekiplerine aksiyon alınabilir iş içgörüleri sunan uçtan uca bir veri bilimi çalışmasıdır.

## 🎯 İş Problemi ve Amaç
Yeni müşteri kazanma maliyetinin mevcut müşteriyi elde tutmaktan çok daha yüksek olduğu telekomünikasyon sektöründe, ayrılma riski taşıyan müşterileri önceden tespit edip proaktif kampanyalarla elde tutmak hedeflenmiştir.

## 🛠️ Metodoloji ve Veri Ön İşleme
* **Veri Temizliği:** `TotalCharges` kolonundaki tip uyumsuzlukları giderilmiş; henüz ilk fatura dönemi dolmamış (`tenure = 0`) 11 yeni müşterinin boş değerleri `0` ile doldurulmuştur. Aynı özelliklere sahip farklı müşteri kayıtlarını kaybetmemek için ID bazlı bütünlük korunmuştur.
* **Veri Sızıntısı (Data Leakage) Önlemi:** Ölçeklendirme (`StandardScaler`) ve kategorik dönüştürme (`OneHotEncoder`) işlemleri, `%80 eğitim / %20 test` ayrımından sonra `scikit-learn Pipeline` mimarisi içinde uygulanmıştır.
* **Modelleme:** Dengesiz veri yapısı (`%26.5 Churn`) nedeniyle sınıf ağırlıklandırması (`class_weight='balanced'`) kullanılarak **Logistic Regression** ve **Random Forest** modelleri 5-katlı çapraz doğrulama ile karşılaştırılmıştır.

## 📊 Temel Bulgular ve Model Performansı
* **Final Model:** Yorumlanabilirliği (hangi özelliğin riski ne kadar artırdığını şeffaf biçimde göstermesi) ve yüksek yakalama başarısı nedeniyle **Logistic Regression** seçilmiştir.
* **Test Metrikleri:** **ROC-AUC: ~0.84** | **Recall (Ayrılanları Yakalama): ~%80**
* **Kritik İçgörüler:** Kayıpların **aylık (`Month-to-month`) sözleşmeli**, **ilk 6 ayındaki** ve **ek güvenlik/teknik destek almayan** müşterilerde yoğunlaştığı tespit edilmiştir.

## 🚀 Kurulum ve Çalıştırma

```bash
# Repoyu klonlayın
git clone https://github.com
cd telco-churn-prediction

# Gerekli kütüphaneleri yükleyin
pip install -r requirements.txt

# Modeli eğitin ve test metriklerini görüntüleyin
python train.py
```

Detaylı iş analizleri ve yönetici önerileri için [RAPOR.md] dosyasına, adım adım keşif ve görselleştirmeler için `analiz.ipynb` defterine göz atabilirsiniz.
