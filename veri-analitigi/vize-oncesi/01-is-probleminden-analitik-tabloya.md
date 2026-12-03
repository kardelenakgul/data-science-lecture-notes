# Hafta 1: İş Probleminden Analitik Tabloya

Veri analitiği projelerinde en çok zaman ve emek isteyen aşama model kurmak değil, modele girecek **Analitik Temel Tabloyu (ABT)** doğru şekilde hazırlamaktır.

---

## 1. Veri, Enformasyon, Bilgi ve Analitik
- **Veri (Data):** Ham gerçekler, ölçümler ve kayıtlar (örn. `38`, `Aylık`, `5`).
- **Enformasyon (Information):** Bağlama yerleştirilmiş işlenmiş veri (örn. *"M06 numaralı müşteri 38 yaşında, aylık sözleşmeli ve son 3 ayda destek hattını 5 kez aramış"*).
- **Bilgi (Knowledge):** Karara dönüşebilen genelleşmiş enformasyon (örn. *"Aylık sözleşmeli ve çok arayan müşterilerin ayrılma oranı yüksektir"*).
- **Analitik (Analytics):** Veriden enformasyona, oradan bilgiye geçmek için kullanılan istatistiksel, matematiksel ve hesaplamalı yöntemlerin bütünü.

---

## 2. Üç Temel Soru Türü
Analitik problemler kanıt türüne göre üç ana başlıkta ayrılır:

| Soru Türü | Temel Soru | Örnek | Nasıl Cevaplanır? |
| :--- | :--- | :--- | :--- |
| **Tahmin (Prediction)** | Ne olacak? | *"Bu müşteri önümüzdeki 3 ayda ayrılacak mı?"* | Gözlemsel veri + Tahmin modeli |
| **Betimleme (Description)** | Neye benziyor? | *"Ayrılan müşterilerin ortak özellikleri neler?"* | Oranlar, özet istatistikler, tanımlayıcı modeller |
| **Etki / Nedensellik (Causality)** | Bir şey yaparsam ne değişir? | *"İndirim teklifi gönderirsek ayrılma azalır mı?"* | **Deney (A/B testi)** gerekir; tek başına tablo yetmez |

> **Kritik Uyarı:** "Neden oldu?" (teşhis) sorusu betimleme ile etki arasındaki en tehlikeli bölgedir. Gözlemsel verideki oran farkları tek başına neden-sonuç ilişkisi kanıtlamaz.

---

## 3. Temel Terimler ve Matematiksel Gösterim
Bir veri tablosu $n \times d$ boyutlu bir matris olarak düşünülebilir:
- **$n$:** Gözlem (satır / *instance*) sayısı.
- **$d$:** Özellik (sütun / *feature*) sayısı.
- **$x_i$:** $i$. gözlemin özellikler vektörü; $x_{ij}$ ise $i$. gözlemin $j$. özelliğidir.
- **$y_i$:** $i$. gözlemin gerçek hedef (*target*) değeri.
- **$\hat{y} = f(x)$:** Modelin ($f$) özelliklere ($x$) bakarak ürettiği tahmin ($\hat{y}$).

### Problem Türleri
- **Denetimli (Supervised):** Geçmiş veride kayıtlı bir hedef değişken ($y$) vardır. Hedef kategorik ise **sınıflandırma** (*classification*), sayısal ise **regresyon** (*regression*) problemidir.
- **Denetimsiz (Unsupervised):** Hedef değişken yoktur; verideki doğal gruplar/örüntüler aranır.

---

## 4. Oran ve Koşullu Oran
Model kurmadan önce veriden bilgi çıkarmanın en temel yolu orandır:

$$\hat{P}(\text{Evet}) = \frac{k}{n} \qquad \text{ve} \qquad \hat{P}(\text{Evet} \mid A) = \frac{k_A}{n_A}$$

- **Karıştırıcı Değişken Tuzağı:** İki grup arasındaki ayrılma oranı farkı (örn. destek hattını çok arayanlar %60, az arayanlar %20), başka bir değişkenden (sözleşme türü) kaynaklanıyor olabilir. Sözleşme türü sabit tutulduğunda fark küçülebilir.
- **Örneklem Büyüklüğü:** Az sayıda gözleme (örn. 2 veya 4 müşteri) dayanan oranlar çok oynaktır; oran raporlanırken mutlaka kaç gözleme dayandığı belirtilmelidir.

---

## 5. Analitik Temel Tablo (ABT) ve Özellikler
**Analitik Temel Tablo (Analytics Base Table - ABT):** Modele verilecek, her satırı tek bir **tahmin öznesine** (örn. müşteri) ait olan tekil tablodur.
- **Ham Özellik (Raw Feature):** Kaynak veride doğrudan bulunan sütunlar (yaş, sözleşme türü).
- **Türetilmiş Özellik (Derived Feature):** Ham veriden hesaplanan sütunlar (örn. son 6 ay ortalama fatura, son 3 ay / ilk 3 ay fatura değişim oranı).

---

## 6. Zaman Disiplini ve Veri Sızıntısı (Data Leakage)
Tahmin yapılan ana **$t_0$** denir:
- **Gözlem Dönemi ($t \le t_0$):** Özelliklerin hesaplandığı geçmiş dönem.
- **Sonuç Dönemi ($t > t_0$):** Hedef değişkenin belirlendiği gelecek dönem.

**Veri Sızıntısı (Data Leakage):** Karar anında ($t_0$) gerçekte bilinemeyecek bir bilginin (sonuç döneminden gelen bir kaydın) modele özellik olarak girmesidir.
- **Kontrol Sorusu:** *"Tahmini yapacağım gün ($t_0$) bu bilgiyi gerçekten bilebilir miyim?"* Cevap hayırsa o sütun sızıntıdır ve tabloya alınmaz.
- *Not:* Hedef değişkenin **geçmiş** dönemdeki değerleri (örn. *"Son 1 yıldaki geç ödeme sayısı"*) özellik olarak kullanılabilir.

### Veri Hazırlamada Denetlenecek Üç İlişki
1. **Sütun – Hedef:** Veri sızıntısı, hedefin kılık değiştirmiş hali, geriye dönük güncellenen alanlar.
2. **Sütun – Sütun:** İki sütunun aynı bilgiyi taşıması (**çoklu bağlantı / multicollinearity**).
3. **Satır – Satır:** Aynı gözlem biriminin birden fazla satırda yer alması (eğitim-test karışması riski).

---

## ⚠️ Sık Yapılan Hatalar
- İşe soru türünü ve tabloyu belirlemeden doğrudan model/yöntemle başlamak.
- Koşullu oran farklarını neden-sonuç (nedensellik) gibi yorumlamak.
- Bir kuralın başarısını, kuralın çıkarıldığı aynı veride ölçüp gerçek başarı sanmak.
- Tahmin anında ($t_0$) bilinemeyecek bir sütunu modele dahil etmek.
