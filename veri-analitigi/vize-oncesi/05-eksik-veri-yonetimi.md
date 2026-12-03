# Hafta 5: Eksik Veriyle Ne Yapılır?

Eksik bir hücreyi doğrudan silmek veya doldurmak yerine, önce **eksikliğin neden oluştuğunu** ve **hedef değişkenle ilişkili olup olmadığını** anlamak gerekir.

---

## 1. Eksikliğin Üç Kaynağı
Kuhn ve Johnson eksik veriyi oluşma biçimine göre üç türe ayırır:

| Eksiklik Türü | Anlamı | Örnek | Doğru Yaklaşım |
| :--- | :--- | :--- | :--- |
| **Yapısal Eksiklik** *(Structural Deficiency)* | Orada bir değer olması zaten mümkün değildir ("bilinmiyor" değil, **"yok"** demektir). | Kampanyaya dahil olmayan müşterinin indirim hücresinin boş olması. | Veri sözlüğüne göre `0` yazılır veya `"Yok"` kategorisi açılır. |
| **Rastgele Oluşan Eksiklik** *(MCAR / MAR)* | Kayıt sürecindeki bir aksaklıktan (sistem hatası, cihaz arızası vb.) kaynaklanır. | Faturalandırma sisteminde o ay tek bir kaydın oluşmaması. | Oran çok düşükse silinebilir veya eğitimden öğrenilen değerle doldurulur. |
| **Belirli Sebebe Bağlı Eksiklik** *(Specific Cause / NMAR)* | Eksik olmanın kendisi ölçülen olguyla ilişkilidir ve bilgi taşır. | Memnun olmayan müşterilerin memnuniyet anketini doldurmaması. | Satır silinmez; doldurulur ve **eksiklik göstergesi** sütunu eklenir. |

---

## 2. Silme Kararından Önce İki Kritik Kontrol

### A. Eksiklik Hedefle İlişkili mi?
Silme kararından önce hedefin her grubunda (örn. Ayrıldı = Evet / Hayır) eksik oranı ayrı ayrı hesaplanır:
- Ayrılanlarda memnuniyet eksikliği **%50**, ayrılmayanlarda **%16,7** ise eksiklik rastgele değildir.
- Bu satırları silmek, hedef değişkenin dağılımını (ayrılma oranını) çarpıtır ve modele yanlış bir dünya öğretir.

### B. Tam Vaka Analizinin (Complete Case Analysis) Bedeli
Eksiği olan tüm satırları silmek (`dropna()`) en kolay yol gibi görünse de çok pahalı olabilir:
- Üç sütundaki eksiklik, 10 satırlık bir tabloda satırların **%60'ını** götürebilir.
- Önce **yapısal eksiklikleri** (`0` veya ayrı kategori ile) düzeltmeden satır silmek gereksiz veri kaybına yol açar.

---

## 3. Doldurma (Imputation) ve Matematiksel Etkisi

### Ortalama ile Doldurmanın Varyansa Etkisi
Boş hücreleri gözlenen değerlerin ortalamasıyla ($\bar{x}$) doldurduğumuzda:
- **Ortalama değişmez.**
- **Varyans ve standart sapma her zaman küçülür**, çünkü eklenen değerlerin ortalamadan farkı sıfırdır ($(\bar{x} - \bar{x})^2 = 0$), kareler toplamı ($SS$) sabit kalırken payda ($k-1 \to n-1$) büyür:

$$s_{\text{yeni}}^2 = s_{\text{eski}}^2 \times \frac{k - 1}{n - 1}$$

*(Burada $k$ dolu gözlem sayısı, $n$ toplam gözlem sayısıdır. $k < n$ olduğu sürece çarpan 1'den küçüktür.)*

### Ortalama mı, Medyan mı?
- Sütunda **aykırı değer** varsa (örn. 4900 TL harcama), ortalama çarpılır (977,78 TL) ve boş hücreye gerçekçi olmayan bir değer yazılır.
- **Kural:** Aykırı değer veya çarpıklık varsa **medyan** ile doldurmak daha güvenlidir (500 TL).

---

## 4. Eksikliği İşaretleme ve Altın Kural
- **Eksiklik Göstergesi (Missing Indicator):** Eksik olmanın kendisi bilgi taşıyorsa, doldurmaya ek olarak hücrenin orijinalde boş olup olmadığını tutan yeni bir sütun (`1` = boştu, `0` = doluydu) eklenir.
- **Alt
