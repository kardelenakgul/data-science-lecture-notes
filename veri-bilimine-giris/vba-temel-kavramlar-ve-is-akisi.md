# Veri Bilimi ve Analitiğine Giriş (Bölüm 1–4 Özet Rehber)

Bu doküman, *Veri Bilimi ve Analitiğine Giriş* dersinin ilk dört bölümündeki temel kavramları, makine öğrenmesi temellerini, uçtan uca model geliştirme döngüsünü (MLOps dahil) ve veri yapılarını bir araya getirir.

---

## Bölüm 1: Ölçmenin Gücü ve Verinin Yolculuğu

> *"Eğer bir şeyi ölçemiyorsanız, onu iyileştiremezsiniz."* — Lord Kelvin / Peter Drucker

### 1. Ölçmenin Dört Temel Prensibi (POTA)
- **Power (Bilgi Güçtür):** Olayları anlama ve yönlendirme yeteneği, sahip olunan bilginin kalitesine bağlıdır.
- **Ölçüm (Ölçemediğini Yönetemezsin):** Performans rakamlara dökülmeden iyileştirme adımlarının işe yarayıp yaramadığı bilinemez.
- **Tek Göz (Sınırlı Veri > Hiç Veri):** Kısıtlı veya eksik veri bile tamamen sezgisel hareket etmeye göre rekabet avantajı sağlar.
- **Aralık (Belirsiz Tahmin > Tahminsizlik):** Belirsizliği kabul edilebilir bir aralığa indirgemek risk yönetimini mümkün kılar.

### 2. Bilgi Piramidi (DIKW Modeli)
1. **Veri (Data):** Ham, bağlamsız sinyaller (örn. nabız: `85, 135, 90`).
2. **Enformasyon (Information):** Veri + Bağlam (örn. *"Saat 15:30'da koşarken nabız 135 oldu"*).
3. **Bilgi (Knowledge):** Enformasyon + Tecrübe/Değer (örn. *"Bu yaş için koşuda 135 nabız normaldir"*).
4. **Bilgelik (Wisdom):** Bilgi + Geleceğe Yönelik Karar (örn. *"Mevcut egzersiz programına devam edilmesi önerilir"*).

### 3. Temel Kavramlar ve Hiyerarşi
- **Yapay Zeka (AI):** İnsan zekası gerektiren görevleri yerine getiren sistemler (kural tabanlı uzman sistemler + veriden öğrenen sistemler).
- **Makine Öğrenmesi (ML):** AI'ın alt kümesidir; açıkça kurallar yazılmadan verideki desenleri öğrenen algoritmalardır. *(Klasik Programlama: Kural + Veri → Cevap | ML: Veri + Cevap → Kural)*
- **Derin Öğrenme (DL):** ML'in alt alanıdır; çok katmanlı yapay sinir ağlarıyla özellikle görüntü, ses ve metin gibi yapılandırılmamış verilerde yüksek başarı sağlar.
- **Veri Bilimi (DS):** Bilgisayar bilimleri, matematik/istatistik ve alan bilgisinin kesişiminde; verinin toplanmasından iş hedefine uygun yorumlanmasına kadar tüm süreci kapsar.

### 4. Veri Biliminin Yükselişi ve Sınırları
- **4 Tetikleyici Faktör:** Veri patlaması (IoT, sosyal medya), hesaplama gücü (GPU, bulut), gelişmiş açık kaynak araçlar (Python, R, PyTorch, TensorFlow) ve yüksek yetenek talebi.
- **Sınırlar:** Matematiksel olarak çözümsüz problemler (Euler-Königsberg), optimalite garantisinin olmaması ve **Model Kırılganlığı / Kara Kuğu Olayları** (eğitim verisi dışındaki beklenmedik şoklarda modellerin çökmesi, örn. 2010 Flash Crash).

---

## Bölüm 2: Makine Öğrenmesi ve Temel Kavramları

### 1. Yapısal Özelliklere Göre ML Algoritmaları
- **Yapılandırılmış (Tabular) Veri:** ML algoritmaları (Doğrusal/Lojistik Regresyon, Karar Ağaçları, Random Forest, GBM, SVM, KNN) bu verilerde çok başarılı ve daha yorumlanabilirdir.
- **Yapılandırılmamış Veri (Görsel, Ses, Metin):** Genellikle Derin Öğrenme (DL) tercih edilir.

| Özellik | Doğrusal / Esnek Olmayan / Parametrik | Doğrusal Olmayan / Esnek / Non-Parametrik |
| :--- | :--- | :--- |
| **Yorumlanabilirlik** | Yüksek, basit, çıkarım için güçlü | Düşük ("Black Box"), karmaşık |
| **Tahmin Gücü** | Sınırlı ön tahmin performansı | Güçlü ön tahmin performansı |
| **Hata Profili** | Düşük Varyans, Yüksek Bias | Düşük Bias, Yüksek Varyans |

### 2. İki Temel Amaç: Ön Tahmin (Prediction) vs. Çıkarım (Inference)
- **Ön Tahmin:** Hedef değişkeni en yüksek doğrulukla tahmin etmek (model *Black Box* olabilir).
- **Çıkarım:** Her bir değişkenin hedef üzerindeki etkisini ve aralarındaki ilişkiyi detaylıca anlamak.

### 3. Model Hatası ve Bias–Varyans Dengesi
$$\text{Model Hatası} = \text{Varyans} + \text{Bias}^2 + \text{Azaltılamaz Hata Varyansı}$$

- **Zayıf Uyum (Underfitting):** Yüksek Bias, düşük varyans. Model verideki örüntüyü yakalayamayacak kadar basittir.
- **Aşırı Uyum (Overfitting):** Yüksek Varyans, düşük bias. Model eğitim verisindeki gürültüyü ezberler; yeni veride başarısız olur.
- **Amaç:** İkisinin dengede olduğu ve test hatasını (MSE) minimize eden noktayı bulmaktır.

### 4. ML Algoritmalarının 4 Boyutta Sınıflandırılması
1. **Eğitmen Durumu:** Eğitmenli (*Supervised*: etiketli veri), Eğitmensiz (*Unsupervised*: etiketsiz veri), Yarı Eğitmenli (*Semi-Supervised*), Destekleyici (*Reinforcement*: ödül/ceza politikası).
2. **Süreç Odaklılık:** Yığın (*Batch*) öğrenme vs. Çevrimiçi (*Online / Out-of-core*) öğrenme (veriyi akış halinde/mini-batch ile işler; kötü veriyle bozulma riski taşır).
3. **Birim Temellilik:** Birim temelli (*Instance-Based*, örn. KNN) vs. Model temelli (*Model-Based*).
4. **Amaç:** Regresyon, Sınıflama, Kümeleme, Birliktelik Kuralları (sıra/birliktelik) ve Ardışık Zamanlı Örüntüler (zaman ve döneme bağlı sıra).

---

## Bölüm 3: Model Geliştirme Döngüsü ve MLOps İş Akışı

### 1. Süreç Metodolojileri
- **Akademik Süreç:** Seçim → Ön İşleme → Dönüştürme → Veri Madenciliği → Yorumlama.
- **SEMMA (SAS):** Sample, Explore, Modify, Model, Assess.
- **CRISP-DM (Sektör Standardı):** İşin Anlaşılması → Verinin Anlaşılması → Veri Hazırlama → Modelleme → Değerlendirme → Dağıtım (döngüsel süreç).

### 2. Aşama 1: Proje Kapsamı ve Veri Temeli
- **İş Problemini Anlama:** Somut iş hedefi, problem çerçeveleme (sınıflandırma/regresyon), başarı metriği, **Temel Model (Baseline)** belirleme ve kısıtlar (gizlilik, gecikme, maliyet).
- **Veri Toplama ve Yanlılık (Bias):** Yasal/etik erişim (KVKK/GDPR) ve temsil gücü kontrolü.
  - *Seçim Yanlılığı:* Yalnızca belirli bir grubun verisinin olması.
  - *Hayatta Kalma Yanlılığı:* Yalnızca başarılı/ayakta kalan örneklerin incelenmesi.
  - *Örnekleme Yanlılığı:* Verinin gerçek kullanım koşullarını yansıtmaması.
- **Veri Keşfi (İlk EDA):** Kalite kontrolü, veri versiyonlama (DVC) ve eğitim–canlı dağılım uyumsuzluğu kontrolü.

### 3. Aşama 2: Veri Hazırlama ve Özellik Mühendisliği (%60 Emek)
- **Veri Temizleme:** Tutarsızlıklar, çifte kayıtlar, aykırı değer yönetimi (boxplot, z-skoru), kayıp veri yönetimi (MCAR, MAR, MNAR → silme, atama, MICE), kategorik kodlama (One-Hot, Label) ve standardizasyon.
- **Derinlemesine EDA ve Özellik Mühendisliği:** Alan bilgisiyle yeni anlamlı özellikler üretme, özellik seçimi (Filtre, Wrapper, Gömülü), ölçeklendirme (`StandardScaler`, `MinMaxScaler`) ve boyut indirgeme (PCA, t-SNE).

### 4. Aşama 3: Modelleme ve Değerlendirme
- **Veri Parçalama:** Veri sızıntısını önlemek için ön işlemeden önce yapılır.
  - *Eğitim (%60–80)*, *Doğrulama / Validation (%10–20)*, *Test (%10–20, yalnızca bir kez kullanılır)*.
  - Küçük veride **Çapraz Doğrulama (k-Fold CV, LOOCV)**; dengesiz veride **Tabakalı (Stratified)**; zaman serisinde **Zamana Dayalı** bölme yapılır.
  - *İnterpolasyon:* Eğitim aralığındaki yeni örnekleri test etme. *Ekstrapolasyon:* Eğitim aralığı dışındaki örnekleri test etme (daha zor).
- **Hiperparametre Optimizasyonu:** Öğrenme oranı, ağaç derinliği, $K$ gibi eğitim öncesi belirlenen parametreler doğrulama/CV ile aranır (**Test seti asla kullanılmaz**):
  - *Grid Search:* Tüm kombinasyonları dener (yavaş).
  - *Random Search:* Rastgele kombinasyonlar dener (daha verimli).
  - *Bayesian Optimization:* Önceki denemelerden öğrenerek akıllı arama yapar.
- **Nihai Seçim:** Baseline ile karşılaştırma, **No Free Lunch Teoremi** (her probleme uyan tek en iyi model yoktur) ve hata analizi (Confusion Matrix).

### 5. Aşama 4 & 5: Üretim (MLOps) ve Değer Yaratma
- **Paketleme & Versiyonlama:** Model serileştirme (`pickle`, `joblib`), ön işleme + model bütünlüğü için `Pipeline`, ortam kilitleme (`requirements.txt`, `Docker`) ve model kayıt defteri (`MLflow`, `W&B`).
- **Dağıtım (Deployment):** Toplu tahmin (*Batch Scoring*) veya gerçek zamanlı tahmin (*Online Scoring* – REST API: Flask, FastAPI, R `plumber`). Risk azaltma stratejileri: Mavi-Yeşil, Kanarya, Gölge dağıtım.
- **İzleme ve Bakım:**
  - *Data Drift (Veri Kayması):* Canlıya gelen girdi verisinin dağılımının değişmesi.
  - *Concept Drift (Kavram Kayması):* Girdi ile hedef arasındaki temel ilişkinin değişmesi.
  - *Yeniden Eğitim:* Performans düşüşünde (*model decay*) çevrimdışı (tam veya artımlı) ya da çevrimiçi yeniden eğitim.
- **Raporlama:** Özellik önemliliği (SHAP, LIME) ile iş odaklı (etki/maliyet) ve teknik odaklı (metodoloji/limitler) şeffaf raporlama. *(Unutma: **GIGO** – Garbage In, Garbage Out.)*

---

## Bölüm 4: Veri Yapıları ve Değişken Kavramı

### 1. İstatistiksel Yaklaşımlar
- **Kitle (Popülasyon) vs. Örneklem (Sample):** Büyük veriyle bazen kitlenin tamamına ($N = \text{All}$) yaklaşılabilse de çıkarımlar çoğunlukla örneklemden kitleye yapılır.
- **Betimsel (Tanımlayıcı) İstatistik:** Mevcut veriyi özetler, genelleme yapmaz (Veri bilimindeki karşılığı: **EDA**).
- **Çıkarımsal İstatistik:** Örneklemden kitle hakkında tahmin yapar (hipotez testleri, güven aralıkları).

### 2. Değişken Türleri ve Kodlama (Encoding)
- **Nicel (Sayısal) Değişkenler:**
  - *Kesikli (Discrete):* Sayma yoluyla elde edilen tam sayılar (çocuk sayısı, sipariş adedi).
  - *Sürekli (Continuous):* Ölçüm yoluyla elde edilen, ondalıklı değer alabilenler (boy, sıcaklık, fiyat).
- **Nitel (Kategorik) Değişkenler:**
  - *Sıralı (Ordinal):* Hiyerarşi vardır (Eğitim seviyesi, Düşük/Orta/Yüksek) → **Label Encoding** (`0, 1, 2...`) uygundur.
  - *Sırasız (Nominal):* Sıralama yoktur (Kan grubu, renk, marka) → **One-Hot Encoding** (her kategori için 0/1 sütunu) uygundur.
- **Analizdeki Rolü:** Bağımlı (*Hedef / Target*) vs. Bağımsız (*Öznitelik / Feature*). Bağımsız değişkenler **kontrol edilebilir** (ilaç dozu, buton rengi) veya **kontrol edilemeyen** (yaş, hava durumu) olabilir.

### 3. Veri Yapıları ve Büyük Veri (3V)
| Veri Yapısı | Özellik | Örnek / Depolama |
| :--- | :--- | :--- |
| **Yapılandırılmış (Structured)** | Sabit şema, satır ve sütunlar | İlişkisel veritabanları (SQL), müşteri/hasta tabloları |
| **Yarı Yapılandırılmış (Semi-Structured)** | Esnek şema, hiyerarşik etiketler | JSON, XML, e-postalar, sunucu logları (NoSQL) |
| **Yapılandırılmamış (Unstructured)** | Sabit formatı yok (dünyadaki verinin ~%80'i) | Görsel, video, ses, PDF/Word (Derin Öğrenme gerektirir) |

- **Büyük Veri 3V Kuralı:** **Volume** (Hacim: TB/PB/ZB), **Velocity** (Hız: anlık akış/streaming), **Variety** (Çeşitlilik: tablo + metin + görüntü bir arada).

### 4. Problem Türlerine Göre Veri Örnekleri
- **Gözetimli:** *Regresyon* (yatış süresi, araç fiyatı tahmini) ve *Sınıflama* (kredi riski, müşteri kaybı/churn).
- **Gözetimsiz:** *Kümeleme* (müşteri segmentasyonu, suç sıcak bölge tespiti) ve *Birliktelik Kuralları* (market sepet analizi, film tavsiyesi).
- **İleri Analitik:** *Ardışık Zamanlı Örüntüler* (web gezinti sırası, hastalık seyri) ve *Boyut İndirgeme* (PCA ile 50 ekonomik göstergeyi 2–3 bileşene indirme).
