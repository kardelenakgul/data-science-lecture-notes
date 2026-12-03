# Hafta 3: Veriyi Tanımak ve Veri Kalitesi Raporu

Bir veri projesinde ilk teslim edilen belge model değil, her sütunun mevcut durumunu ve sorunlarını ortaya koyan **Veri Kalitesi Raporu (Data Quality Report)** olur.

---

## 1. Veri Kalitesi Raporu Nedir?
Sayısal ve kategorik sütunlar için farklı özet ölçüler çıkarılır:

| Sayısal Sütunlar | Kategorik Sütunlar |
| :--- | :--- |
| Gözlem sayısı ve eksik oranı | Gözlem sayısı ve eksik oranı |
| Farklı değer sayısı (kardinalite) | Farklı değer sayısı (kardinalite) |
| En küçük (min) ve en büyük (max) değer | En sık görülen değer (mod) ve oranı |
| Ortalama, medyan ve standart sapma | İkinci en sık değer ve oranı |
| Birinci ($Q_1$) ve üçüncü ($Q_3$) çeyrek | - |

> **Raporun 4 Temel Parçası:** (1) Özet ölçüler, (2) Tespit edilen sorunlar, (3) Önerilen işlemler ve gerekçeleri, (4) Veriyi üreten birime sorulacak sorular.

---

## 2. Temel Veri Kalitesi Sorunları

### A. Eksik Değerler ve Gizli Eksikler
Eksik değer her zaman boş hücre (`NaN`) olarak görünmez. Sahada sık karşılaşılan **gizli eksik kodları** sayı sanılırsa ortalamayı ve dağılımı bozar:
- **Sayısal alanlarda:** `999`, `-1`, `-99` veya ölçüm yapılmadığında yazılan `0`.
- **Tarih alanlarında:** `1900-01-01`, `1970-01-01` gibi varsayılan tarihler.
- **Metin alanlarında:** `"Bilinmiyor"`, `"-"`, `"N/A"`, boş metin.

### B. Kardinalite (Farklı Değer Sayısı)
Bir sütundaki benzersiz değer sayısıdır (`nunique()`):
- **Kardinalite = 1:** Sütun tek değerlidir, ayırt ediciliği yoktur; elenir.
- **Kardinalite = Satır sayısı:** Kategorik/metin sütunuysa muhtemelen kimlik (ID) sütunudur; modele özellik olarak verilmez.
- **Beklenenden büyük kardinalite:** Büyük olasılıkla yazım tutarsızlığı vardır (örn. `"İstanbul"`, `"istanbul"`, `"İSTANBUL"` veya sondaki boşluklar).

> **Türkçe Harf Tuzağı:** Python'da `"istanbul".upper()` → `"ISTANBUL"`, `"İPTAL".lower()` ise noktalı karakter hatası üretir. Türkçe metinlerde toptan büyük/küçük harf çevirmek yerine açık bir **düzeltme sözlüğü (`replace()`)** kullanmak daha güvenlidir.

### C. Aykırı Değerler (Outliers) ve Özet İstatistikler
- **Ortalama vs. Medyan:** Tek bir uç değer (örn. 4900 TL harcama) ortalamayı yukarı çekerken medyan etkilenmez. Ortalama ile medyan birbirinden uzaksa dağılım çarpıktır; **ikisi birlikte raporlanmalıdır**.
- **Standart Sapma ($s$) ve Varyans ($s^2$):** Değerlerin ortalama etrafındaki yayılımını ölçer (örneklem için $n-1$'e bölünür):

$$s = \sqrt{\frac{\sum_{i=1}^{n}(x_i - \bar{x})^2}{n - 1}}$$

- **Çeyrekler ve Tukey Uç Değer Sınırları:**
  - Konum formülü ($p \in \{0.25, 0.50, 0.75\}$): $\text{Konum} = p \times (n - 1) + 1$
  - Çeyrekler açıklığı: $\text{IQR} = Q_3 - Q_1$
  - **Alt Sınır:** $Q_1 - 1.5 \times \text{IQR}$
  - **Üst Sınır:** $Q_3 + 1.5 \times \text{IQR}$
  - **Kutu Grafiği (Box Plot):** Kutunun kenarları $Q_1$ ve $Q_3$, ortadaki çizgi medyandır. Bıyıklar (*whiskers*), sınırların içinde kalan en uç gözlemlerde biter; sınır dışındakiler ayrı nokta (aykırı değer) olarak çizilir.

---

## 3. Bir Oranın Güvenilirliği: Standart Hata
Bir oranın ($\hat{p}$) örneklemden örnekleme ne kadar oynayacağını standart hata ölçer:

$$SE(\hat{p}) = \sqrt{\frac{\hat{p}(1 - \hat{p})}{n}}$$

- **Kaba %95 Güven Aralığı:** $\hat{p} \pm 2 \times SE$ (Az gözlemde bu aralık 0'ın altına veya 1'in üstüne taşabilir; bu durum gözlem sayısının yetersiz olduğunu gösterir.)
- **Pratik Kural:** $n$ karekök içinde olduğu için,
