# Churn Projesi — Rapor

> Bu şablonu doldur ve dosyayı `RAPOR.md` olarak kaydet. Teknik olmayan bir yöneticinin
> anlayacağı **iş diliyle** yaz. Kısa ve net olması yeterli — uzunluk değil, netlik önemli.
> Başlıkları silme; altlarını kendi cümlelerinle doldur.

## 1. Özet (3-4 cümle)
Ne yaptın, ne buldun, sonuç ne? Yönetici sadece bunu okusa fikir sahibi olabilmeli.

TelcoTR'nin 7.043 müşterisine ait geçmiş verilerini analiz ederek, hangi müşterilerin ayrılma (churn) riski taşıdığını önceden tahmin eden bir makine öğrenmesi modeli geliştirdim. Kurduğum model gerçekten ayrılacak müşterilerin yaklaşık %80'ini önceden tespit edebilmektedir (ROC-AUC: ~0.84). Analizler kayıpların özellikle aylık sözleşmeli, ilk 6 ayındaki ve ek güvenlik/destek hizmeti almayan müşterilerde yoğunlaştığını göstermektedir.

## 2. Veriyi tanıma ve temizlik
Veride hangi sorunları (eksik/bozuk/tutarsız değerler, tip uyumsuzlukları, dengesizlik vb.)
fark ettin? Her birini **nasıl** ve **neden** öyle çözdün?

Tip Uyumsuzluğu ve Eksik Değerler (TotalCharges): Müşterilerin toplam ödeme tutarını gösteren TotalCharges kolonu, içinde boşluk karakterleri barındırdığı için sayı yerine metin formatındaydı. Sayısala çevirdiğimde 11 müşterinin değerinin boş (NaN) olduğunu gördüm. İncelediğimde bu 11 kişinin tamamının tenure = 0 (henüz ilk ayı dolmamış yeni müşteriler) olduğunu fark ettim. Veri kaybı yaşamamak için bu satırları silmek yerine 0 ile doldurdum.
Gereksiz Kimlik Bilgisi (customerID): Her müşteriye özel atanan kimlik numarası tahmin gücüne katkı sağlamadığı ve modelin ezber yapmasına yol açabileceği için veri setinden çıkardım.
Tekrar Eden Kayıtlar: Veri bütünlüğünü korumak adına olası tekrar eden satırları kontrol ettim.
Sınıf Dengesizliği (Churn): Müşterilerin %73.5'i şirkette kalırken sadece %26.5'i ayrılmış durumdadır. Bu dengesizliği model eğitiminde özel ağırlıklandırma (class_weight='balanced') kullanarak dengeledim.

## 3. Kurduğun modeller ve karşılaştırma
Hangi modelleri denedin? Nasıl karşılaştırdın? Hangisini seçtin, neden?

Veri sızıntısını (data leakage) önlemek için tüm ölçeklendirme ve kategorik dönüştürme işlemlerini veriyi %80 eğitim / %20 test olarak ayırdıktan sonra kurduğum bir Pipeline yapısı içinde gerçekleştirdim. İki farklı algoritma ailesini 5 katlı çapraz doğrulama (Cross-Validation) ile şekilde karşılaştırdım.

Logistic Regression: Hem yüksek ayırt edicilik (ROC-AUC: ~0.845) hem de ayrılacak müşterileri yakalama oranında (Recall: ~%80) en yüksek performansı gösterdi.
Random Forest: Karmaşık ilişkileri yakalamada başarılı olsa da (ROC-AUC: ~0.840), ayrılacak müşterileri yakalama oranı (Recall: ~%75) Logistic Regression'ın gerisinde kaldı.

Seçimim: İş hedefimiz ayrılacak müşteriyi gözden kaçırmamak olduğu için daha yüksek Recall ve ROC-AUC skoru üreten Logistic Regression modelini final model olarak seçtim.

## 4. Model ne kadar güvenilir?
Hangi metrik(ler)e baktın ve **neden** onları seçtin? "Accuracy yüksek" demek burada neden
tek başına yeterli/yanıltıcı olabilir? Sonuçları sayılarla ver.

Modelimizin güvenilirliğini ölçerken tek başına Accuracy metriğine bakmadım. Çünkü verimizin %73.5'i "kalır" sınıfından oluştuğu için, hiçbir analiz yapmadan herkese "kalır" diyen basit bir tahmin bile %73.5 Accuracy elde eder. Ancak ayrılacak tek bir müşteriyi bile yakalayamaz.

Bu nedenle iş hedeflerimizle örtüşen şu metriklere odaklandım:
ROC-AUC (~0.84): Modelin ayrılacak bir müşteri ile kalacak bir müşteriyi birbirinden ayırt etme gücüdür. 0.50'nin rastgele tahmin olduğu ölçekte 0.84 oldukça güvenilir bir seviyedir.
Recall (~%80): Gerçekte ayrılan 372 müşterinin 289 tanesini modelimiz önceden yakalamayı başarmıştır.
Precision (~%52): Modelin ayrılacak diye alarm verdiği her 100 müşteriden yaklaşık 52'si gerçekten ayrılma eğilimindedir.


## 5. Model nerede yanılıyor?
Hangi tür müşterilerde hata yapıyor? Ayrılacak bir müşteriyi kaçırmanın (yanlış "kalır" demenin)
işe maliyeti ne olur?

Kaçırılan Müşteriler (False Negative): Gerçekte ayrıldığı halde modelin kalır dediği kitledir. İncelediğimde bu kişilerin uzun süredir (ortalama 30+ ay) müşterimiz olan ve düzenli ödeme yapan kişiler olduğunu gördüm. Model yeni müşterilerdeki riski çok iyi yakalarken, sadık görünümlü eski müşterilerin ani ayrılık kararlarını öngörmekte zorlanıyor. 
İşe Maliyeti: Bu müşterileri kazanma fırsatını kaçırdığımız için doğrudan abonelik geliri kaybı yaşanır.
Yanlış Alarmlar (False Positive): Gerçekte kalacak olduğu halde modelin ayrılır riski verdiği kitledir. 
İşe Maliyeti: Bu müşterilere elde tutma kampanyası kapsamında sunacağımız küçük indirim veya hediyelerin pazarlama maliyetidir. Ancak bir müşteriyi tamamen kaybetmenin maliyeti küçük bir kampanya maliyetinden yüksek olduğu için bu hata payı iş açısından kabul edilebilir düzeydedir.


## 6. Tavsiyen
Bu modelle/analizle yönetime **ne yapmasını** öneriyorsun? Somut bir aksiyon yaz.

Aylık Sözleşmelilere Taahhüt Geçiş Kampanyası: Ayrılma oranının %42'yi aştığı aylık (Month-to-month) sözleşmeli müşterilerden modelimizin yüksek riskli işaretlediklerine 1 yıllık taahhüt vermeleri karşılığında indirim teklif edilebilir.
İlk 6 Ay Hoş Geldin Paketi: Kayıpların büyük çoğunluğu aboneliğin ilk aylarında yaşanmaktadır. Yeni müşterilere ilk 6 ay boyunca Teknik Destek (TechSupport) ve Online Güvenlik (OnlineSecurity) hizmetleri ücretsiz tanımlanabilir.
Fiber Optik ve Elektronik Çek Segmenti İncelemesi: Fiber optik internet kullanan ve faturasını elektronik çekle ödeyen müşterilerde kayıp oranı ortalamanın çok üzerindedir. Bu segmentteki müşterilere otomatik ödeme talimatı karşılığında fatura indirimi sunulabilir ve fiber altyapı şikayetleri teknik ekiplerce incelenebilir.

## 7. (Opsiyonel) Daha fazla zamanın olsa
Neyi denerdin / neyi geliştirirdin?

Karar Eşiği (Threshold) Optimizasyonu: Pazarlama bütçemize ve müşteri kaybı maliyetimize göre standart 0.50 olasılık eşiğini 0.40 seviyesine çekerek kaçırılan müşteri sayısını daha da azaltmayı denerdim.
Yeni Veri Kaynakları Ekleme: Eski müşterilerin ani ayrılıklarını daha iyi yakalayabilmek için müşteri hizmetleri arama kayıtları, şikayet sayıları ve son aylardaki internet kullanım bilgileri gibi davranışsal verileri modele dahil ederdim.