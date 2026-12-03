# Hafta 4: Süreç, Bölme ve Veri Sızıntısı

> **Haftanın İlkesi:** Test verisi, geleceğin provasıdır. Modelin gerçek hayatta karşılaşacağı yeni veriye ne kadar benzerse, ölçtüğümüz başarı da o kadar dürüst olur.

---

## 1. Eğitim ve Test Verisi Ayrımı
Modeli kurduğumuz veride ölçmek, kendi hazırladığımız sınav sorularını çözmeye benzer. Bu yüzden veri ikiye ayrılır:
- **Eğitim Verisi (Training Set):** Modelin kurulduğu ve kuralların çıkarıldığı kısım.
- **Test Verisi (Test Set):** Model kurulurken hiç gösterilmeyen, yalnızca tarafsız ölçüm için ayrılan kısım.
- **Aşırı Öğrenme (Overfitting):** Eğitim doğruluğu ile test doğruluğu arasındaki farkın çok büyük olması; modelin eğitim verisinin kendine özgü ayrıntılarını ezberlemesidir.
- **Ne Kadarını Teste Ayırmalıyız?** Sabit bir yüzde kuralı (%70-%30 veya %80-%20 sadece alışkanlıktır) yoktur. Önemli olan yüzde değil, **testte kalan gözlem sayısıdır** (standart hata $SE = \sqrt{\hat{p}(1-\hat{p})/n}$ ile ölçülür).
- **Tabakalı Bölme (Stratified Split):** Hedef değişkenin sınıflarını eğitim ve test verisine aynı oranda dağıtarak bölme yöntemidir.

---

## 2. Çapraz Doğrulama (Cross-Validation)
Tek bir bölme şansa bağlıdır. **$k$-katlı çapraz doğrulamada** veri $k$ eşit parçaya (kat / *fold*) bölünür:
1. Her turda bir kat test, kalan $k-1$ kat eğitim olur.
2. Model her turda kalan katlardan **yeniden kurulur** ve test katında ölçülür.
3. Tüm turlar bitince doğrulukların **ortalaması** ve turlar arası oynaklığı gösteren **standart sapması** hesaplanır.

---

## 3. Verinin Yapısına Göre Bölme Kararı
Bölme yöntemi, verinin yapısına ve modelin kullanım amacına göre seçilir:

| Verinin Yapısı | Model Ne İçin Kullanılacak? | Doğru Bölme Yöntemi |
| :--- | :--- | :--- |
| **Yatay Kesit** (her birim 1 satır, zaman yok) | Yeni birimler için tahmin | **Rastgele bölme** |
| **Panel Veri** (aynı birim birden çok satırda) | Yeni birimler için tahmin | **Birim bazında bölme** (aynı birim iki tarafta olamaz) |
| **Panel Veri** | Aynı birimlerin gelecek dönemleri | **Zamana göre bölme** (eski eğitim, yeni test) |
| **Zaman Serisi** (tek birim, çok zaman) | Gelecek dönemler için tahmin | **Zamana göre bölme** |

---

## 4. Veri Sızıntısının İki Türü

### Tür 1: Geleceğe Ait Sütun
Tahmin anında ($t_0$) gerçekte mevcut olmayan bir bilginin tabloya girmesidir (örn. geriye dönük güncellenen durum alanları, iptal nedeni kodu, şirketin geçmiş kampanya kararları).
- **Kritik Uyarı:** Test verisi bu sızıntıyı **yakalamaz**, çünkü sızıntılı sütun testte de vardır. Tek çözüm her sütuna *"Bu bilgi $t_0$ anında elimde olacak mı?"* sorusunu sormaktır.

### Tür 2: Yanlış Aşamada Yapılan Hazırlık (Bilgi Sızması)
Doldurma (medyan/ortalama), ölçekleme veya kırpma gibi işlemlerin bölmeden önce **bütün veride** yapılmasıdır.
- **Altın Kural:** Veriden bir sayı öğrenen her işlem, o sayıyı **yalnızca eğitim verisinden** öğrenir; öğrenilen sayı sonra hem eğitim hem test verisine uygulanır.

### Doğru İşlem Sırası
1. Veriyi tanı, veri kalitesi raporunu çıkar.
2. Veriyi yapısına ve amacına uygun yöntemle **eğitim ve test** olarak böl.
3. Hazırlık değerlerini (medyan, sınırlar, ölçekler) **yalnızca eğitimden** öğren.
4. Öğrenilen değerleri hem eğitim hem test verisine uygula.
5. Modeli yalnızca eğitim verisinde kur.
6. Test verisinde **bir kez** ölç ve raporla.

---

## 5. Sınıf Dengesizliği ve Taban Oranı
- **Sınıf Dengesizliği (Class Imbalance):** Bir sınıfın diğerinden çok daha sık görülmesidir (örn. %95 kalıyor, %5 ayrılıyor).
- **Taban Oranı (Base Rate):** En sık görülen sınıfı her seferinde tahmin eden "tembel" modelin doğruluğudur.
- **Kural:** Bir doğruluk değeri mutlaka taban oranıyla karşılaştırılmalıdır. Taban oranı %95 iken %93 doğruluk veren model başarısızdır.

---

## 6. Hazırlık Kararı Kartı: Veriyi Eğitim ve Test Olarak Bölmek
1. **Hangi sorunu çözer?** Başarının modelin kurulduğu veride ölçülmesini önler; tarafsız ölçüm sağlar.
2. **Neyi varsayar?** Test verisinin gerçek hayattaki yeni verilere benzediğini ve doğru yöntemle bölündüğünü.
3. **Veriyi nasıl değiştirir?** Eğitim için daha az satır kalır; hazırlık istatistikleri (medyan, sınırlar) eğitim kümesine göre değişir.
4. **Nasıl yanıltır?** Panel/zaman verisi rastgele bölünürse veya test verisine bakıp model tekrar tekrar değiştirilirse sonuç yapay olarak iyimser çıkar. Tür 1 sızıntıyı yakalamaz.

---

## 7. Python (`pandas`) ile Bölme, Doğruluk ve Doğru Doldurma

```python
import pandas as pd

musteri = pd.read_csv("telekomtr_ham.csv")

# 1. Sıralı bölme (iloc bitişi dahil etmez: 0-6 eğitim, 7-9 test)
egitim = musteri.iloc[0:7].copy()
test = musteri.iloc.copy()

# 2. Kural tanımlama ve doğruluk hesabı
def kural(satir):
    if satir["sozlesme"] == "Aylık" and satir["destek_arama_3ay"] >= 3:
        return "Evet"
    return "Hayır"

egitim_tahmin = egitim.apply(kural, axis=1)
test_tahmin = test.apply(kural, axis=1)

print("Eğitim doğruluğu:", round((egitim_tahmin == egitim["ayrildi"]).mean(), 3))
print("Test doğruluğu:", round((test_tahmin == test["ayrildi"]).mean(), 3))

# 3. Altın Kural: Doldurma değerini YALNIZCA eğitimden öğrenme
egitim_medyan = egitim["aylik_harcama"].median()
egitim["aylik_harcama"] = egitim["aylik_harcama"].fillna(egitim_medyan)
test["aylik_harcama"] = test["aylik_harcama"].fillna(egitim_medyan)

# 4. Panel veride bölme yöntemleri
# Rastgele bölme (Tekrarlanabilirlik için random_state kullanılır)
test_rastgele = panel.sample(frac=0.3, random_state=42)
egitim_rastgele = panel.drop(test_rastgele.index)

# Birim (müşteri) bazında bölme
test_musteriler = ["M08", "M09", "M10"]
test_grup = panel[panel["musteri_no"].isin(test_musteriler)]
egitim_grup = panel[~panel["musteri_no"].isin(test_musteriler)]

# Zaman temelli bölme
sira = {"Nisan": 1, "Mayıs": 2, "Haziran": 3}
panel["ay_no"] = panel["ay"].map(sira)
egitim_zaman = panel[panel["ay_no"] <= 2]
test_zaman = panel[panel["ay_no"] == 3]
```

---

## ⚠️ Sık Yapılan Hatalar
- Başarıyı eğitim verisinde ölçüp raporlamak.
- Panel veriyi veya zaman serisini rastgele bölmek.
- Doldurma, ölçekleme gibi işlemleri bölmeden önce bütün veriye uygulamak.
- Doğruluğu taban oranıyla karşılaştırmadan yorumlamak.
- Test verisine bakıp modeli değiştirerek aynı testte tekrar tekrar ölçmek.
