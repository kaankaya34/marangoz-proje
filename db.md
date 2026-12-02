# Veritabanı (MySQL) Kurulumu

Uygulama **MySQL** (`MySql.EntityFrameworkCore`) + EF Core kullanır. Şema `Migrations/` klasöründeki EF Core migration'larıyla yönetilir.
Tablo ve kolon adları `Data/AppDbContext.cs` ve `Models/Entities.cs` ile birebir uyumludur; modeli değiştirirseniz yeni migration ekleyin (bkz. 3. bölüm).

Bağlantı dizesi: `appsettings.json` → `ConnectionStrings:DefaultConnection`
(varsayılan: `127.0.0.1:3306` üzerinde `ysmsandalye` veritabanı, `ysm_app` kullanıcısı).

## 1) Veritabanı ve kullanıcı oluşturma

MySQL'e yönetici olarak bağlanın (`sudo mysql` veya phpMyAdmin) ve çalıştırın:

```sql
CREATE DATABASE IF NOT EXISTS ysmsandalye CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER IF NOT EXISTS 'ysm_app'@'localhost' IDENTIFIED BY 'GucluBirSifre!';
GRANT ALL PRIVILEGES ON ysmsandalye.* TO 'ysm_app'@'localhost';
FLUSH PRIVILEGES;
```

## 2) Şemayı oluşturma

Tablolar uygulama açılışında **kendiliğinden oluşmaz**; migration'ları uygulayın:

```bash
dotnet tool restore
dotnet ef database update
```

Boş `ysmsandalye` veritabanında bu komut tüm tabloları, indeksleri ve yabancı anahtarları oluşturur (`__EFMigrationsHistory` tablosu da eklenir).
Uygulama kullanıcısının (`ysm_app`) tablo oluşturma yetkisi (`ALL PRIVILEGES`) olmalıdır.

### Tablolar

| Tablo | Açıklama |
|-------|----------|
| `Users` | Kullanıcılar. `Role`: `Customer` \| `Manager` \| `Admin`. `Email` benzersizdir. `KvkkAcceptedAt`: KVKK onay zamanı (panelden eklenen hesaplarda boş). |
| `Categories` | Ürün kategorileri. |
| `Products` | Ürünler (`CategoryId` → `Categories`, `CreatedByUserId` → `Users`, silinirse `NULL`). |
| `ProductImages` | Ürün galerisi (`ProductId` → `Products`, `CASCADE`, `SortOrder` ile sıralı). |
| `QuoteRequests` | Teklif / sipariş talepleri; atölye teklifi (`QuotedPrice`, `EstimatedDeliveryDate`, `WorkshopNote`), müşteri yanıtı (`CustomerResponse`, `CustomerResponseNote`, `CustomerRespondedAt`) ve yapay zeka analizi (`Ai*`) alanlarını içerir. |
| `QuoteAttachments` | Müşterinin yüklediği referans fotoğraf / krokiler (`CASCADE`). |
| `QuoteStatusHistories` | Durum geçmişi, atölye notları ve üretim aşaması fotoğrafları (`CASCADE`). |
| `SiteSettings` | Panelden düzenlenen tek satırlık site/iletişim ayarı (`Id = 1`). |
| `ActivityLogs` | Admin log tablosu. Kullanıcı silinse bile kayıt korunsun diye `UserId` üzerinde FK **yoktur**; kullanıcı adı ve rolü anlık görüntü olarak saklanır. |

`QuoteRequests.Status`: `0` Beklemede, `1` Keşif/Ölçü Alındı, `2` Atölyede Üretimde, `3` Cila/Boya, `4` Tamamlandı, `5` İptal.
`QuoteRequests.CustomerResponse`: `0` Yanıt yok, `1` Onayladı, `2` Revize istedi, `3` Reddetti.

> Not: Zamanlar **UTC** saklanır (`datetime(6)`), arayüzde Türkiye saati (UTC+3) olarak gösterilir.
> Kolonlarda veritabanı varsayılanı/CHECK kısıtı yoktur; varsayılan değerleri uygulama (EF Core) verir. Elle kayıt eklerken `CreatedAt`, `Role`, `Status` vb. alanları kendiniz doldurun.

## 3) Şema güncellemesi (EF Core Migrations)

Modeli (`Models/Entities.cs`) değiştirdiğinizde:

```bash
dotnet ef migrations add DegisiklikAdi
dotnet ef database update
```

Mevcut migration: `20261125144151_InitialCreate` (tüm şemayı tek seferde kurar). Canlıda güncellemeden önce yedek alın (bkz. 7. bölüm).

## 4) Başlangıç verisi

Kategoriler ve örnek ürünler elle eklenmez. Uygulama her açılışta (`Data/DbSeeder.cs`) **hiç ürün yoksa**
4 kategoriyi (Masa, Sandalye, Tabure, Sallanan Sandalye) ve `wwwroot/img/samples` görselleriyle 8 örnek ürünü ekler.
Örnek ürünler panelden silinebilir; ürün olmadığı sürece uygulama yeniden başlatıldığında tekrar eklenir.

`SiteSettings` tablosu boşsa site ayarları `appsettings.json` içindeki varsayılanlardan okunur; panelden kaydedilince satır oluşur.

## 5) İlk Admin hesabı

Şifre hash'i SQL ile üretilemediği için ilk Admin hesabını uygulama açılışında kendisi oluşturur
(`Data/DbSeeder.cs`): veritabanında hiç `Admin` yoksa `Seed:AdminEmail` / `Seed:AdminPassword` (ve isteğe bağlı `Seed:AdminName`) ayarlarını kullanır.

- Geliştirme ortamı için `appsettings.Development.json` içinde örnek değerler vardır
  (`admin@marangoz.local` / `Admin#12345`) — **ilk girişten sonra kendi bilgilerinizle değiştirin.**
- Canlıda şifreyi dosyaya yazmayın; ortam değişkeni veya user-secrets kullanın:

```bash
dotnet user-secrets init
dotnet user-secrets set "Seed:AdminEmail" "siz@alanadiniz.com"
dotnet user-secrets set "Seed:AdminPassword" "GucluBirSifre!"
```

Yönetici (Manager) hesaplarını Admin olarak giriş yapıp **Panel → Kullanıcılar → Kullanıcı Ekle** ekranından oluşturabilirsiniz.

## 6) Gizli bilgiler (user-secrets)

Bağlantı dizesindeki veritabanı şifresini `appsettings.json` içine yazmayın:

```bash
dotnet user-secrets set "ConnectionStrings:DefaultConnection" "Server=127.0.0.1;Port=3306;Database=ysmsandalye;User=ysm_app;Password=SIFRE;"
```

Sunucuda (Production) aynı değer ortam değişkeniyle de verilebilir: `ConnectionStrings__DefaultConnection`.

## 7) Faydalı sorgular ve yedekleme

```sql
-- Son 50 log kaydı
SELECT CreatedAt, UserName, UserRole, `Action`, Details FROM ActivityLogs ORDER BY CreatedAt DESC LIMIT 50;

-- Duruma göre talep sayıları
SELECT `Status`, COUNT(*) AS Adet FROM QuoteRequests GROUP BY `Status`;
```

```bash
mysqldump -u ysm_app -p ysmsandalye > ~/ysmsandalye-yedek.sql      # yedek alma
mysql -u ysm_app -p ysmsandalye < ~/ysmsandalye-yedek.sql          # geri yükleme
```

Yüklenen görseller veritabanında değil dosya sisteminde tutulur; `wwwroot/uploads` (ürün görselleri) ve `App_Data/private-uploads` (müşteri teklif fotoğrafları) klasörlerini de yedekleyin. Sunucu işletimi için bkz. [sunucu.md](./sunucu.md).
