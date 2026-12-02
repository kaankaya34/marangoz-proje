# YSM Sandalye – Marangoz Atölyesi Web Sitesi

El yapımı ahşap mobilya (masa, sandalye, tabure, sallanan sandalye) atölyesi için vitrin, teklif/sipariş takibi ve yönetim paneli içeren ASP.NET Core MVC uygulaması.

Canlı site: https://ysmsandalye.com.tr

## Özellikler

- **Vitrin:** kategori bazlı ürün listesi, ürün detayı ve galeri, SEO (sitemap/robots).
- **Teklif talepleri:** müşteriler kayıt olup referans fotoğraf/ölçü ekleyerek özel imalat teklifi ister; talepler kural tabanlı bir analizle (kategori, öncelik, tahmini süre, özet) zenginleştirilir (`Services/QuoteAnalyzer.cs`).
- **Süreç takibi:** atölye teklif fiyatı, teslim tarihi ve not girer; durum geçmişi ve üretim aşaması fotoğrafları tutulur; müşteri teklifi onaylar, revize ister veya reddeder.
- **Yönetim paneli (`/Panel`):** ürünler, kategoriler, teklifler, kullanıcılar, site ayarları ve etkinlik logları.
- **Roller:** `Customer`, `Manager`, `Admin`.
- **Güvenlik:** rate limiting (giriş ve teklif uçları), KVKK onayı, yüklenen görsellerden metadata temizleme, müşteri dosyalarının yetkili erişimli özel klasörde (`App_Data/private-uploads`) saklanması.

## Teknolojiler

- .NET 10, ASP.NET Core MVC (Areas: `Panel`)
- Entity Framework Core 10 + MySQL (`MySql.EntityFrameworkCore`)
- Migration'lar `Migrations/` altında, araç: `dotnet-ef` (`dotnet-tools.json`)

## Hızlı başlangıç

Gereksinimler: [.NET 10 SDK](https://dotnet.microsoft.com/download) ve çalışan bir MySQL sunucusu.

```bash
# 1) Veritabanı ve kullanıcıyı oluşturun (db.md, bölüm 1)
# 2) Bağlantı dizesini user-secrets ile verin
dotnet user-secrets set "ConnectionStrings:DefaultConnection" "Server=127.0.0.1;Port=3306;Database=ysmsandalye;User=ysm_app;Password=SIFRE;"

# 3) Tabloları oluşturun
dotnet tool restore
dotnet ef database update

# 4) Çalıştırın
dotnet run --launch-profile http   # http://localhost:5178
```

İlk açılışta kategoriler, örnek ürünler ve (geliştirme ortamında `appsettings.Development.json` içindeki `Seed:*` değerleriyle) ilk Admin hesabı otomatik oluşturulur. Ayrıntılar için [calistir.md](./calistir.md) ve [db.md](./db.md).

## Yapılandırma

| Ayar | Açıklama |
|------|----------|
| `ConnectionStrings:DefaultConnection` | MySQL bağlantı dizesi |
| `Seed:AdminEmail` / `Seed:AdminPassword` / `Seed:AdminName` | Hiç Admin yoksa oluşturulacak ilk hesap |
| `Site:*` | Atölye adı, sipariş telefonu, e-posta, adres vb. varsayılanları (panelden `SiteSettings` ile ezilir) |

Şifreleri `appsettings.json` içine yazmayın; user-secrets veya ortam değişkeni (`ConnectionStrings__DefaultConnection`) kullanın. Production'da `appsettings.Production.json` sunucuda tutulur, repoya eklemeyin.

## Proje yapısı

```
Areas/Panel/   Yönetim paneli (controller + view)
Controllers/   Genel site: Home, Products, Quotes, Account, Pages, Files, Seo
Data/          AppDbContext, DbSeeder
Migrations/    EF Core migration'ları
Models/        Entity'ler, enum'lar, view model'ler
Services/      Görsel saklama, şifreleme, teklif analizi, log, site ayarları
Views/         Razor görünümleri
wwwroot/       Statik dosyalar ve herkese açık yüklemeler
```

## Dağıtım ve işletim

Sunucu mimarisi, servis yönetimi, yedekleme ve sorun giderme için [sunucu.md](./sunucu.md).

## Dokümanlar

- [calistir.md](./calistir.md) – yerelde çalıştırma rehberi
- [db.md](./db.md) – veritabanı kurulumu, migration, yedekleme
- [sunucu.md](./sunucu.md) – sunucu işletimi
