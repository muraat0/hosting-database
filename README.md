# hosting-database

Basit bir hosting firması için hazırlanmış MySQL / MariaDB veritabanı şeması. phpMyAdmin ile dışa aktarılmış tek bir SQL dosyasından oluşur.

## Tablolar

| Tablo | İçerik |
|---|---|
| `users` | Müşteriler: ad, soyad, yaş, telefon, bakiye, e-posta (benzersiz), adres ve sahip olduğu hizmetler (`Domain`, `Vds`, `Gameserver`) |
| `servers` | VDS sunucuları: kullanıcı, IP, bitiş tarihi, özellikler |
| `domains` | Alan adları: kullanıcı, alan adı, kalan süre |
| `gameservers` | Oyun sunucuları: kullanıcı, sunucu, kalan süre, özellikler |

## Tetikleyiciler

`servers`, `domains` ve `gameservers` tablolarına kayıt eklendiğinde, ilgili kullanıcının `users` tablosundaki `Vds` alanı `var` olarak güncellenir (kullanıcı `Ad` alanından eşleştirilir).

## Kurulum

```bash
mysql -u root -p -e "CREATE DATABASE hosting CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci"
mysql -u root -p hosting < hosting.sql
```

phpMyAdmin kullanıyorsanız `hosting` adında bir veritabanı oluşturup **İçe Aktar** sekmesinden `hosting.sql` dosyasını seçmeniz yeterlidir.

Dosyadaki örnek kayıtlar yalnızca deneme amaçlıdır.
