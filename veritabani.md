# Veritabanı 

Veritabanı, bilgilerin düzenli şekilde saklandığı bir sistemdir.  
Bir uygulamada kullanıcılar, ürünler, siparişler, yorumlar gibi tüm veriler burada tutulur. SQL ise bu verileri yönetmek için kullanılan dildir.

En yaygın yapı **relational database (ilişkisel veritabanı)** modelidir.

---

# Relational Database Nedir?

Relational database, verileri **tablolar halinde** saklayan sistemdir.
relational database mantığı:
- Veriyi parçalara ayırır
- Düzenli saklar
- Tablolar arasında ilişki kurar
- Tekrar eden veriyi azaltır

Bu yapı sayesinde veri yönetimi daha güvenli ve kontrollü olur.

---

# Primary Key Nedir?

Bir tablodaki her satırı benzersiz yapan alandır.

Genelde `id` kullanılır.

Örnek:

| id | ad |
|---|---|
| 1 | Ayşe |
| 2 | Ali |

Burada:
- `id = 1` sadece bir kişiye ait olabilir
- Aynı id tekrar edemez

Bu yüzden primary key:
- kayıtları ayırır
- veri karışmasını önler
- hızlı erişim sağlar

---

# Foreign Key Nedir?

Bir tablonun başka tabloyla bağlantı kurmasını sağlayan alandır.

---

# SELECT Nedir?

Veri çekmek için kullanılır.

```sql
SELECT ad,email FROM kullanicilar;
```

---

# WHERE Nedir?

Filtreleme yapar.

```sql
SELECT * FROM kullanicilar
WHERE id = 1;
```

Sadece id’si 1 olan kullanıcı gelir.

---

# JOIN Nedir?

Birden fazla tabloyu birleştirir.

Veritabanının en önemli mantıklarından biridir.

Örnek:

## Kullanıcılar

| id | ad |
|---|---|
| 1 | Hazal |

## Siparişler

| id | kullanici_id | urun |
|---|---|---|
| 1 | 1 | Laptop |

Şimdi hem kullanıcı adını hem ürünü görmek istiyoruz.

```sql
SELECT kullanicilar.ad, siparisler.urun
FROM siparisler
JOIN kullanicilar
ON siparisler.kullanici_id = kullanicilar.id;
```

Sonuç:

| ad | urun |
|---|---|
| Hazal | Laptop |

JOIN sayesinde tablolar birleştirilir.
---

# GROUP BY Nedir?

Verileri gruplamak için kullanılır.

Örnek:
Her kullanıcının kaç siparişi var?

```sql
SELECT kullanici_id, COUNT(*) 
FROM siparisler
GROUP BY kullanici_id;
```

Sonuç:

| kullanici_id | siparis_sayisi |
|---|---|
| 1 | 5 |
| 2 | 3 |

Yani:
- aynı kullanıcıya ait kayıtlar gruplanır
- analiz yapılır

---

# Index Nedir?

Index, veriye daha hızlı ulaşmak için kullanılan yapıdır.

Mantığı kitap indeksine benzer.

Bir kitapta indeks olmazsa:
- tek tek sayfa ararsın

İndeks varsa:
- direkt sayfaya gidersin

Veritabanında da aynı mantık vardır.

Örneğin milyonlarca kullanıcı olsun:

```sql
SELECT * FROM kullanicilar
WHERE email = 'ayse@gmail.com';
```

Eğer email alanında index yoksa:
- sistem tüm satırları tek tek kontrol eder

Index varsa:
- direkt ilgili veriye gider

Bu yüzden:
- sorgular hızlanır
- performans artar

Ama fazla index de:
- veri ekleme/güncelleme işlemlerini yavaşlatabilir

Çünkü index yapısı da güncellenir.

---


