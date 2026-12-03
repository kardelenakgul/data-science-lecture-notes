# R ile Veri Görselleştirme: Base R ve Lattice Rehberi

Bu doküman, R programlama dilinde temel veri yapıları, **Base R** grafik fonksiyonları ve **Lattice** paketi ile veri görselleştirme uygulamalarını içerir.

---

## 1. Temel Veri Yapıları (Matris, Data Frame ve Factor)

Grafik çizmeden önce verileri düzenli hale getirmek için kullanılan temel yapılar:

```r
# Matris oluşturma ve eleman çekme
degerler <- c(2, 8, 4,
              10, 12, 6,
              14, 16, 18)

A <- matrix(degerler, nrow = 3, ncol = 3, byrow = TRUE)

A[2, 3]  # 2. satır, 3. sütun
A[2, ]   # 2. satırın tamamı
A[, 3]   # 3. sütunun tamamı
t(A)     # Matrisin transpozu (devriği)

# Data Frame oluşturma
urunler_tablosu <- data.frame(
  urun_adi = c("Süt", "Ekmek", "Peynir"),
  fiyat = c(45, 15, 180),
  stok_durumu = c(TRUE, FALSE, TRUE)
)

# Factor ile kategorik verilerde özel sıralama belirleme
boy <- c(12, 45, 23, 18, 50, 27)
doz <- c("Orta", "Yüksek", "Düşük", "Düşük", "Yüksek", "Orta")
deney_tablosu <- data.frame(boy, doz)

deney_tablosu$doz <- factor(deney_tablosu$doz,
                            levels = c("Düşük", "Orta", "Yüksek"))
```

---

## 2. Saçılım ve Çizgi Grafikleri (`plot()`)

### Temel Argümanlar, Izgara (`grid`) ve Referans Çizgileri (`abline`)
- `main`: Grafik başlığı
- `xlab` / `ylab`: Yatay (X) ve dikey (Y) eksen isimleri
- `pch`: Nokta şekli (*plotting character*, örn. `19` içi dolu daire)
- `type`: `"p"` nokta, `"l"` çizgi, `"b"` hem nokta hem çizgi
- `lty` / `lwd`: Çizgi türü (*line type*) ve kalınlığı (*line width*)

```r
hiz <- c(40, 50, 60, 70, 80, 90, 100, 110, 120)
yakit <- c(5.8, 5.2, 4.9, 5.0, 5.4, 5.9, 6.5, 7.3, 8.2)

plot(hiz, yakit,
     type = "b",
     main = "Hız ve Yakıt Tüketimi Analizi",
     xlab = "Hız (km/saat)",
     ylab = "Yakıt Tüketimi (L/100 km)",
     pch = 19,
     col = "blue",
     ylim = c(4, 10))

grid()  # Arka plana kılavuz çizgileri ekler

# Yatay (h) ve dikey (v) referans çizgileri
abline(h = 6, col = "red", lty = 2, lwd = 2)             # Kritik 6L sınırı
abline(v = mean(hiz), col = "darkgreen", lty = 3, lwd = 2) # Ortalama hız
```

### Özel Eksen Etiketleri (`xaxt = "n"` ve `axis()`)
```r
gun <- 1:7
sicaklik <- c(18, 20, 22, 21, 24, 26, 25)

plot(gun, sicaklik,
     type = "b",
     main = "Haftalık Sıcaklık Değişimi",
     xlab = "Gün",
     ylab = "Sıcaklık (°C)",
     pch = 19,
     col = "blue",
     lwd = 2,
     xaxt = "n")  # Varsayılan X eksenini gizle

axis(1, at = 1:7, labels = c("Pzt", "Salı", "Çrş", "Prş", "Cuma", "Cmt", "Pzr"))
grid(col = "gray", lty = 3)
```

### Gruplara Göre Renklendirme ve Lejant (`legend()`)
```r
silindir <- factor(mtcars$cyl)
renkler <- c("red", "blue", "darkgreen")

plot(mtcars$hp, mtcars$mpg,
     col = renkler[silindir],
     pch = 19,
     main = "Motor Gücü ve Yakıt Verimliliği",
     xlab = "Motor Gücü (hp)",
     ylab = "Galon Başına Mil (mpg)")

legend("topright",
       legend = levels(silindir),
       col = renkler,
       pch = 19,
       title = "Silindir")
```

---

## 3. Histogram ve Yoğunluk Grafikleri (`hist()`, `density()`)

### Özelleştirilmiş Histogram
```r
notlar <- c(45, 55, 60, 65, 70, 72, 75, 78, 80, 82,
            85, 68, 74, 77, 81, 83, 88, 90, 92, 98)

hist(notlar,
     breaks = seq(40, 100, by = 5),
     labels = TRUE,
     main = "Sınav Notlarının Dağılımı",
     xlab = "Sınav Notu",
     ylab = "Öğrenci Sayısı",
     col = "lightblue",
     border = "black",
     ylim = c(0, 5),
     xaxt = "n")

axis(side = 1, at = seq(40, 100, by = 5))
abline(v = mean(notlar), col = "red", lwd = 2, lty = 2)
```

### Çoklu Grafik Ekranı (`par(mfrow)`) ve Eksen Ölçeği (`ylim`) Karşılaştırması
Farklı örneklem büyüklüklerine sahip iki grubu karşılaştırırken aynı `ylim` değerini kullanmak yanıltıcı yorumları önler:

```r
hastane_A <- c(5, 8, 12, 15, 18, 22, 25, 28, 33, 38, 45, 55)
hastane_B <- rep(hastane_A, times = 4)

par(mfrow = c(2, 2))  # Ekranı 2 satır, 2 sütuna böl

hist(hastane_A, breaks = seq(0, 60, by = 10), main = "Hastane A (ylim yok)", col = "lightblue")
hist(hastane_B, breaks = seq(0, 60, by = 10), main = "Hastane B (ylim yok)", col = "lightpink")

hist(hastane_A, breaks = seq(0, 60, by = 10), main = "Hastane A (ylim = 0-14)", col = "lightblue", labels = TRUE, ylim = c(0, 14))
hist(hastane_B, breaks = seq(0, 60, by = 10), main = "Hastane B (ylim = 0-14)", col = "lightpink", labels = TRUE, ylim = c(0, 14))

par(mfrow = c(1, 1))  # Ekranı tek grafiğe döndür
```

### Yoğunluk Grafiği (`polygon`) ve Histogram Üzerine Eğri Ekleme (`lines`)
```r
# 1. Dolgulu yoğunluk grafiği
d <- density(notlar)
plot(d,
     main = "Sınav Notlarının Yoğunluk Grafiği",
     xlab = "Sınav Notu",
     ylab = "Yoğunluk")

polygon(d, col = "pink", border = "purple")
abline(v = mean(notlar), col = "red", lty = 2)
# Not: Kuyruk sola uzandığı için dağılım sola çarpıktır.

# 2. Histogram üzerine yoğunluk eğrisi ekleme
# Önemli: freq = FALSE yazılmazsa yoğunluk eğrisi grafiğin dibinde kalır.
hist(notlar,
     freq = FALSE,
     main = "Not Dağılımı ve Yoğunluk Eğrisi",
     xlab = "Sınav Notları",
     ylab = "Yoğunluk Oranı",
     col = "lightblue",
     border = "black")

lines(density(notlar), col = "red", lwd = 2)
```

---

## 4. Sütun Grafikleri (`barplot()`)

### Frekans Tablosu ve Yatay Sütun Grafiği
```r
kan <- c(rep(1, 18), rep(2, 10), rep(3, 5), rep(4, 17))
etiketler <- c("A", "B", "AB", "0")

barplot(table(kan),
        names = etiketler,
        col = "orange",
        main = "Kan Gruplarının Dağılımı",
        xlab = "Kişi Sayısı",
        ylab = "Kan Grupları",
        xlim = c(0, 20),  # horiz = TRUE olduğunda değer ekseni xlim olur
        horiz = TRUE)
```

### Matris ile Gruplu Sütun Grafiği (`beside = TRUE`)
```r
sayilar <- matrix(c(42, 40,  2,  0,
                    34, 64, 46,  6,
                     2, 14, 28, 22),
                  nrow = 3, byrow = TRUE)

rownames(sayilar) <- c("İyi", "Çok İyi", "Mükemmel")
colnames(sayilar) <- c("10-19", "20-29", "30-39", "40-49")

barplot(sayilar,
        beside = TRUE,
        col = c("lightblue", "steelblue", "darkblue"),
        main = "Fiyat Aralığına Göre Restoran Değerlendirmeleri",
        xlab = "Yemek Fiyatı ($)",
        ylab = "Restoran Sayısı",
        legend.text = TRUE,
        ylim = c(0, 70))
```

---

## 5. Pasta Grafiği (`pie()`)

```r
ogrenci_sayisi <- c(40, 55, 35, 60)
bolumler <- c("Biyoloji", "Kimya", "Fizik", "Matematik")

# Yüzde hesaplama ve etiket birleştirme
yuzde <- round(ogrenci_sayisi / sum(ogrenci_sayisi) * 100, 1)
etiketler <- paste0(bolumler, " (%", yuzde, ")")

pie(ogrenci_sayisi,
    labels = etiketler,
    main = "Bölümlere Göre Öğrenci Dağılımı",
    col = c("lightblue", "lightgreen", "lightpink", "lightyellow"))

legend("topright",
       legend = bolumler,
       fill = c("lightblue", "lightgreen", "lightpink", "lightyellow"))
```

---

## 6. Kutu Grafiği (`boxplot()`) ve Aykırı Değerler

```r
harcama <- c(80, 95, 100, 110, 115, 120, 125, 130, 135, 140,
             145, 150, 155, 160, 165, 170, 180, 190, 210, 450)

boxplot(harcama,
        main = "Müşteri Harcamalarının Dağılımı",
        ylab = "Harcama Tutarı (TL)",
        col = "lightblue",
        border = "blue",
        pch = 19)

median(harcama)            # Medyan: 142.5
min(harcama)               # Minimum: 80
max(harcama)               # Maksimum: 450
boxplot.stats(harcama)$out # Aykırı değerleri listeler (450)
```

---

## 7. Lattice Paketi ile Panelli Grafikler (`library(lattice)`)

`lattice` paketinde formül yapısı `sayısal_değişken ~ kategorik_değişken | panel_değişkeni` şeklindedir.

```r
library(lattice)

# 1. Türlere göre panelli histogram
histogram(~ Petal.Length | Species,
          data = iris,
          layout = c(3, 1),  # 3 sütun, 1 satır
          main = "Türlere Göre Taç Yaprağı Uzunluğu",
          xlab = "Taç Yaprağı Uzunluğu (cm)",
          ylab = "Yüzde")

# 2. Cinsiyete göre panelli saçılım grafiği (xyplot)
kisiler <- data.frame(
  height = c(155, 160, 162, 165, 168, 170, 170, 174, 178, 180, 183, 186),
  weight = c(50, 54, 56, 58, 61, 63, 68, 72, 76, 79, 83, 88),
  cinsiyet = rep(c("Kadın", "Erkek"), each = 6)
)

xyplot(height ~ weight | cinsiyet,
       data = kisiler,
       main = "Cinsiyete Göre Kilo ve Boy İlişkisi",
       xlab = "Kilo (kg)",
       ylab = "Boy (cm)",
       pch = 19,
       layout = c(2, 1))

# 3. Gruplu kutu grafiği (bwplot)
hiz <- c(49, 50, 52, 53, 55, 30, 32, 35, 38, 75, 65, 70, 75, 80, 90)
firma <- rep(c("A", "B", "C"), each = 5)
internet <- data.frame(hiz, firma)

bwplot(hiz ~ firma,
       data = internet,
       main = "Firmalara Göre İnternet İndirme Hızları",
       xlab = "Firma",
       ylab = "Hız (mbps)",
       col = "orange")

# 4. Panellenmiş kutu grafiği (| operatörü ile)
bitki <- data.frame(
  boy = c(15, 22, 12, 18, 25, 30, 14, 28),
  gubre = c("Yok", "Var", "Yok", "Var", "Yok", "Var", "Yok", "Var"),
  toprak = c("Kumlu", "Kumlu", "Kumlu", "Kumlu", "Killi", "Killi", "Killi", "Killi")
)

bwplot(boy ~ gubre | toprak,
       data = bitki,
       main = "Toprak Türüne Göre Panellenmiş Boy Grafiği",
       xlab = "Gübre Durumu",
       ylab = "Bitki Boyu",
       col = "lightblue")
```
