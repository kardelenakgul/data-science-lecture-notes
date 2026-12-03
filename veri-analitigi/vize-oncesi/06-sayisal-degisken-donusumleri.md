# Hafta 6: Sayısal Değişkenleri Dönüştürmek

Sayısal sütunlarda sık karşılaşılan üç temel sorun vardır: **çok farklı ölçekler** (yaş vs. harcama), **çarpık dağılım** ve **az sayıda uç değer**. Karar ağaçları gibi sıraya bakan modeller bunlardan etkilenmezken, K-en yakın komşu (KNN) veya kümeleme gibi **uzaklık hesaplayan modeller** bunlara son derece duyarlıdır.

---

## 1. Ölçekleme Yöntemleri: Min-Maks ve z-Skor

### Min-Maks Ölçekleme (Range Normalization)
Değerleri hesaplandığı veride **0 ile 1** arasına taşır:

$$x' = \frac{x - x_{\min}}{x_{\max} - x_{\min}}$$

### z-Skor (Standartlaştırma / Standardization)
Her değerin ortalamadan **kaç standart sapma** uzakta olduğunu gösterir (ortalama 0, standart sapma 1 olur; YKS standart puanı da $50 + 10z$ mantığına dayanır):

$$z = \frac{x - \bar{x}}{s}$$

| Özellik | Min-Maks Ölçekleme | z-Skor |
| :--- | :--- | :--- |
| **Sonuç Aralığı** | Hesaplandığı veride $[0, 1]$ | Sabit aralık yok; ortalama 0, standart sapma 1 |
| **Bağlı Olduğu Değerler** | Yalnızca en küçük ve en büyük değer | Ortalama ($\bar{x}$) ve standart sapma ($s$) |
| **Aykırı Değer Etkisi** | Çok duyarlıdır; sıradan değerler bir köşeye sıkışır | Ortalama ve $s$ büyüdüğü için **z-skor da bozulur** |

> **Kritik Sonuç:** Ölçekleme aykırı değer sorununu **çözmez**; yalnızca cetveli değiştirir. Doğru sıra: **Önce aykırı değere karar ver, sonra ölçekle.**

---

## 2. Box-Cox Dönüşüm Ailesi
Çarpık dağılımları simetriğe yaklaştırmak için kullanılan güç dönüşümü ailesidir ($\lambda$ eğitim verisinden *en çok olabilirlik* ile kestirilir):

$$x^{(\lambda)} = \begin{cases} \dfrac{x^\lambda - 1}{\lambda} & \lambda \ne 0 \\ \ln x & \lambda = 0 \end{cases}$$

| $\lambda$ Değeri | Dönüşüm | Etkisi |
| :---: | :--- | :--- |
| **$1$** | $x - 1$ | Dönüşüm yok (yalnızca 1 kayar) |
| **$0.5$** | $2(\sqrt{x} - 1)$ | Karekök; büyük değerleri hafif sıkıştırır |
| **$0$** | $\ln x$ | Logaritma; büyük değerleri güçlü sıkıştırır (L'Hôpital limiti) |
| **$-1$** | $1 - \frac{1}{x}$ | Ters dönüşüm; en güçlü sıkıştırma |

- **Sınır:** Box-Cox yalnızca **sıfırdan büyük ($x > 0$)** değerlerde kullanılır. Sıfır veya negatif değer varsa **Yeo-Johnson** dönüşümü tercih edilir.
- **Yorum Bedeli:** Dönüşüm sonrası orijinal birim (örn. TL) kaybolur; sonuçlar yorumlanırken geri dönüştürülmeli veya ölçek değişimi belirtilmelidir.

---

## 3. Uç Değer Kırpma (Clamp Transformation) ve Karar Akışı
Kırpma, alt sınırın altındaki değerleri alt sınıra, üst sınırın üstündeki değerleri üst sınıra çeker (satır silinmez, ancak uç değerin tam büyüklüğü kaybedilir):
- Sınırlar genellikle **Tukey sınırları** ($Q_1 - 1.5 \times \text{IQR}$ ve $Q_3 + 1.5 \times \text{IQR}$) ile belirlenir ve **yalnızca eğitim verisinden** hesaplanır.

### Aykırı Değer Karar Akışı
1. **Kayıt hatası mı?** Önce veriyi üreten birime sor. Hata ise doğrusunu al; alınamıyorsa eksik say.
2. **Değer gerçekse:** Özellikle küçük örneklemlerde aceleyle silme veya değiştirme.
3. **Model etkileniyorsa:** Kırpılmış ve kırpılmamış veriyle kurulan modelleri karşılaştır.

---

## 4. Öklid Uzaklığı ve Doğru İşlem Sırası
İki gözlem ($a$ ve $b$) arasındaki Öklid uzaklığı:

$$d(a, b) = \sqrt{\sum_{j=1}^{p} (a_j - b_j)^2}$$

- **Ölçeksiz uzaklıkta:** Büyük ölçekli sütun (harcama: 420–4900) küçük ölçekli sütunu (yaş: 23–60) tamamen bastırır.
- **Aykırı değer varken ölçeklemede:** Aykırı değer diğer tüm harcamaları 0'a sıkıştırdığı için bu kez harcama neredeyse hiç sayılmaz.
- **Önce kırp, sonra ölçekle:** İki sütun da uzaklık hesabında dengeli şekilde söz sahibi olur.

---

## 5. Altın Kural ve Test Verisinde $[0, 1]$ Dışına Çıkan Değerler
Min-maks sınırları, ortalama, standart sapma, kırpma sınırları ve Box-Cox $\lambda$ değeri **yalnızca eğitim verisinden** öğrenilir ve test
