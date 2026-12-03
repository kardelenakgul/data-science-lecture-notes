# Hafta 2: Verinin Kaynağı, Yapısı ve İlk Bakış

Bir analitik temel tablo kurmadan önce sorulması gereken ilk soru şudur: **Elimizdeki veri nereden geldi ve hangi süreçle üretildi?**

---

## 1. Verinin Doğum Belgesi: Dört Temel Soru
Analize başlamadan önce her veri seti için şu dört soru sorulmalıdır:
1. **Kim topladı?** (Hangi birim veya sistem üretti?)
2. **Neden topladı?** (Analiz için mi, yoksa fatura kesmek / şikâyet kaydetmek gibi operasyonel bir iş için mi?)
3. **Nasıl ölçüldü?** (Sütundaki değer hangi kuralla üretildi?)
4. **Kimler dışarıda kaldı?** (Bu veride hiç görünmeyen gruplar kimler?)

---

## 2. İşlemsel Tanım ve Veri Sözlüğü
- **İşlemsel Tanım (Operational Definition):** Bir ölçümün hangi kuralla üretildiğinin yazılı tanımıdır. Tanım değiştiğinde sonuç ve modelin tahmin ettiği şey de değişir.
  - *Örnek:* "Ayrıldı mı?" sütunu; (A) resmi iptal, (B) numara taşıma veya (C) 90 gün kullanım yapmama şeklinde tanımlanabilir. Üçü farklı müşteri kümeleri üretir.
- **Veri Sözlüğü (Data Dictionary):** Her sütunun adını, anlamını, veri türünü, olası değerlerini ve işlemsel tanımını içeren ilk referans belgesidir. Veri kalitesi kontrolü sözlüğe göre yapılır.

---

## 3. Gözlem Birimi ve Anahtar Sütun
- **Gözlem Birimi (Unit of Observation):** Tablodaki tek bir satırın neyi temsil ettiğidir (örn. müşteri tablosunda 1 satır = 1 müşteri; çağrı kayıtlarında 1 satır = 1 çağrı).
- **Anahtar Sütun (Key Column):** Her satırı benzersiz (tekil) yapan sütun veya sütun grubudur (örn. `musteri_no`).
- **Kritik Notlar:**
  - Gözlem birimleri farklı iki tablo (örn. 10 satırlık müşteri tablosu ile 27 satırlık çağrı tablosu) doğrudan birleştirilemez; önce aynı düzeye indirilmelidir.
  - Bir müşterinin çağrı tablosunda hiç görünmemesi "bilgi eksik" değil, **hiç aramamış (0)** anlamına gelir.
  - Yinelenen kayıtlar görülür görülmez silinmemeli; gerçekten kopya mı yoksa farklı bir döneme ait kayıt mı olduğu kontrol edilmelidir.

---

## 4. Verinin Üç Yapısı
Tabloda zaman boyutu olup olmamasına göre veriler üçe ayrılır ve bu yapı **eğitim-test bölme yöntemini** doğrudan belirler:

| Veri Yapısı | Tanım | Örnek | Doğru Bölme Yöntemi |
| :--- | :--- | :--- | :--- |
| **Yatay Kesit (Cross-Section)** | Birçok birim, tek bir zaman noktası | 30 Haziran 2026 itibarıyla 10 müşteri | Rastgele bölme |
| **Zaman Serisi (Time Series)** | Tek birim, birçok zaman noktası | Şirketin 2015–2026 aylık toplam cirosu | Zamana göre bölme (eski eğitim, yeni test) |
| **Panel (Boylamsal) Veri** | Aynı birimler, birçok zaman noktası | 10 müşterinin her biri için 6 aylık fatura | Yeni birimler için **birim bazında**; gelecek dönemler için **zamana göre** |

> **Not:** *Havuzlanmış yatay kesit* ile *panel veri* karıştırılmamalıdır. Panel veride aynı birimler tekrar gözlenir; havuzlanmış yatay kesitte her dönem farklı birimler vardır.

---

## 5. Düzenli Veri (Tidy Data)
Wickham ve Grolemund'a göre bir tablonun düzenli sayılması için üç kuralı sağlaması gerekir:
1. Her **değişken** kendi sütununda olmalıdır.
2. Her **gözlem** kendi satırında olmalıdır.
3. Her **değer** kendi hücresinde olmalıdır (örn. `"İstanbul/Kadıköy"` yerine `il` ve `ilce` ayrı sütunlarda tutulmalıdır).

- **Geniş Biçim (Wide Format):** Ayların ayrı sütunlar olduğu tablo (insan gözüyle okumaya uygundur).
- **Uzun Biçim (Long Format):** `musteri_no`, `ay`, `fatura` şeklinde her satırın tek gözlem olduğu düzenli biçim (hesaplama ve analiz için uygundur).

---

## 6. Seçim Yanlılığı (Selection Bias)
Analiz edilen verinin, genelleme yapılmak istenen kitleden rastgele değil belirli bir süreçle seçilmiş olması ve bu sürecin incelenen sonuçla ilişkili olmasıdır.
- **Kendi Kendini Seçme (Self-Selection):** Memnuniyet anketine yalnızca müşterilerin %6'sı yanıt vermişse ve yanıt verenlerin %85'i memnunsa, bu oran tüm müşterilere genellenemez. Anketi yanıtlayanların ayrılma oranı (%4), yanıtlamayanlara (%12,5) göre çok daha düşük olabilir.

---

## 7. Python (`pandas`) ile Veriye İlk Bakış
Tek seferlik bakışlar için Excel pratik olsa da **tekrarlanabilirlik**, **denetlenebilirlik** ve **sızıntı disiplini** için kod kullanılır.

```python
import pandas as pd

# 1. CSV dosyasını okuma
musteri = pd.read_csv("telekomtr_musteri.csv")

# 2. Tablo boyutu: (satır sayısı, sütun sayısı) -> Parantezsiz (özellik)
print(musteri.shape)

# 3. İlk 5 satıra bakma -> Parantezli (fonksiyon)
print(musteri.head())

# 4. Sütun adları ve veri türleri (int64, float64, str/object)
print(musteri.dtypes)
```

---

## ⚠️ Sık Yapılan Hatalar
- Sütun adına bakıp işlemsel tanımını (nasıl ölçüldüğünü) sorgulamamak.
- İki tablonun satır sayısı farklı diye hata sanmak (gözlem birimi farkını atlamak).
- Anket veya şikâyet verisinden çıkan oranı tüm kitleye genellemek.
- Geniş biçimdeki tabloyu düzenli sanıp doğrudan hesaba sokmak.
- Panel veriyi veya zaman serisini rastgele bölerek eğitim-test verisini karıştırmak.
