RFM Müşteri Segmentasyonu ve K-Means Kümeleme

Bu proje, e-ticaret işlem verilerini kullanarak müşterilerin satın alma davranışlarını RFM (Recency, Frequency, Monetary) metrikleriyle analiz etmeyi, K-Means kümeleme algoritması ile veri odaklı müşteri segmentleri oluşturmayı ve elde edilen çıktıları Power BI üzerinde etkileşimli bir dashboard aracılığıyla görselleştirmeyi amaçlamaktadır.
Veri Seti ve Ön İşleme Adımları

Analizde kullanılan ham veri seti (2009-2010_year.csv), fatura numaraları, ürün kodları, açıklamalar, sipariş adetleri, fatura tarihleri, birim fiyatlar, müşteri numaraları ve ülke bilgilerini içeren 541.910 işlem satırından oluşmaktadır.

Modelleme öncesinde uygulanan veri temizleme ve özellik mühendisliği adımları:

Eksik Veri Temizliği: Müşteri bazlı segmentasyon yapılabilmesi için Customer ID değeri eksik (NaN) olan kayıtlar veri setinden çıkarıldı (kalan kayıt: 406.830).

Veri Tipi Dönüşümleri: Virgül ondalık ayırıcısına sahip Price sütunu float tipine dönüştürüldü; InvoiceDate sütunu tarih (datetime.date) formatına çevrildi.

Aykırı ve İade Kayıtlarının Filtrelenmesi: Sipariş iptalleri ve hatalı girişleri temsil eden negatif veya sıfır değerli Quantity (<= 0) ve Price (<= 0) satırları filtrelendi (analize giren net işlem: 397.885).

Özellik Mühendisliği: Her satır için toplam işlem tutarını ifade eden Total_Price = Quantity * Price değişkeni türetildi.

Metodoloji: RFM Analizi ve K-Means Kümeleme1. RFM Metriklerinin HesaplanmasıAnaliz tarihi (snapshot_date), veri setindeki en son fatura tarihine 2 gün eklenerek belirlendi. 4.338 tekil müşteri için üç temel metrik hesaplandı:Recency (Yenilik): Müşterinin son alışverişinden analiz tarihine kadar geçen gün sayısı.Frequency (Sıklık): Müşterinin gerçekleştirdiği toplam tekil fatura (Invoice) sayısı.Monetary (Parasal Değer): Müşterinin toplam harcama tutarı.2. Dağılım Düzeltme ve ÖlçeklendirmeHam RFM değişkenlerinde tespit edilen yüksek sağa çarpıklık (skewness — Recency: 1.25, Frequency: 12.07, Monetary: 19.32), mesafe tabanlı K-Means algoritmasının yanlı sonuçlar üretmesini engellemek amacıyla np.log1p logaritmik dönüşümü ile dengelendi. Ardından tüm değişkenler StandardScaler ile standartlaştırıldı.3. Küme Sayısı Seçimi ve Modelleme$k \in \{3, 4, 5\}$ aralığında yapılan Silhouette Skoru değerlendirmesi sonucunda en yüksek ayrışma kalitesini veren $k = 4$ (Silhouette Skoru: 0.332) optimal küme sayısı olarak seçildi ve random_state=42 ile nihai K-Means modeli eğitildi.

Segment Bazlı Aksiyon ve Pazarlama Stratejileri

Champions (Şampiyonlar): Müşteri tabanının yalnızca %17'sini oluşturmasına rağmen toplam gelirin %65'inden fazlasını üretmektedir. Bu gruba özel VIP sadakat programları, yeni ürünlere erken erişim ayrıcalıkları ve marka elçiliği kurguları uygulanmalıdır.

Loyal Customers (Sadık Müşteriler): Düzenli alışveriş yapan ve toplam gelirin %23,6'sını sağlayan bu kitleye yönelik çapraz satış (cross-sell) önerileri ve sepet tutarını artırmaya odaklı kampanyalar kurgulanmalıdır.

Promising / Recent (Umut Vadeden / Yeni Müşteriler): Yakın zamanda alışveriş yapmış ancak sipariş sıklığı henüz düşük olan bu gruba ikinci siparişi teşvik edecek hoş geldin indirimleri sunulmalıdır.

Hibernating (Uykudaki Müşteriler): Uzun süredir etkileşim kurmayan en kalabalık gruptur (%34,6). Yüksek bütçeli reklamlar yerine düşük maliyetli otomatik hatırlatma e-postaları ve dönemsel indirim bildirimleri ile geri kazanım hedeflenmelidir.