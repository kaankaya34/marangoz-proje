# Programı Çalıştırma Rehberi

## 1) Gereksinimler

- [.NET 10 SDK](https://dotnet.microsoft.com/download) — kontrol: `dotnet --version` (10.x görmelisiniz)
- MySQL sunucusu (ve isteğe bağlı phpMyAdmin / `mysql` istemcisi)

## 2) Veritabanını kurun

1. [db.md](./db.md) dosyasını açın.
2. **1) Veritabanı ve kullanıcı oluşturma** bölümündeki SQL'i çalıştırın (`ysmsandalye` veritabanı ve `ysm_app` kullanıcısı).
3. Proje klasöründe `dotnet tool restore` ve `dotnet ef database update` çalıştırın (tablolar oluşur). Kategoriler ve örnek ürünler uygulama ilk açıldığında kendiliğinden eklenir.

## 3) Bağlantı dizesini ayarlayın

[appsettings.json](./appsettings.json) içindeki `ConnectionStrings:DefaultConnection` değerini kendi MySQL sunucunuza göre düzenleyin (şifreyi user-secrets ile verin, bkz. db.md 6):

```
Server=127.0.0.1;Port=3306;Database=ysmsandalye;User=ysm_app;Password=SIFRE;
```

Aynı dosyada `Site` bölümünden **sipariş telefonunu**, e-postayı ve adresi de değiştirin (`OrderPhone`, `Email`, `Address`).

## 4) Uygulamayı başlatın

Proje klasöründe (`web.csproj` dosyasının olduğu yer) terminal açın:

```powershell
cd C:\Users\abdur\Desktop\web
dotnet run --launch-profile http
```


dotnet run --launch-profile http --urls http://0.0.0.0:5178


Tarayıcıda açın: **http://localhost:5178**

Visual Studio / VS Code kullanıyorsanız `F5` ile de başlatabilirsiniz (http profilini seçin).

## 5) İlk giriş (Admin)

Uygulama açılırken veritabanında Admin yoksa otomatik oluşturur. Geliştirme ortamındaki varsayılan hesap
(`appsettings.Development.json`):

| Alan   | Değer                  |
|--------|------------------------|
| E-posta | `admin@marangoz.local` |
| Şifre  | `Admin#12345`          |

Giriş yaptıktan sonra:

1. Sağ üstteki menüden **Yönetim Paneli**'ne girin (`/Panel`).
2. **Kategoriler** ekranında kategorileri kontrol edin (ilk açılışta 4 tane eklenir).
3. **Ürünler → Yeni Ürün** ile ürün ekleyin.
4. **Kullanıcılar → Kullanıcı Ekle** ile Yönetici (Manager) hesapları açın.

> ⚠️ Admin e-posta/şifresini kendi bilgilerinizle değiştirin. Canlı ortamda şifreyi dosyaya yazmayın:
>
> ```powershell
> dotnet user-secrets init
> dotnet user-secrets set "Seed:AdminEmail" "siz@alanadiniz.com"
> dotnet user-secrets set "Seed:AdminPassword" "GucluBirSifre!"
> ```
>
> Admin hesabı bir kez oluştuktan sonra bu ayarlar tekrar kullanılmaz; şifre değiştirmek için Panel'den yeni Admin ekleyip eskisini silebilirsiniz.

## 6) Kullanım özeti

| Rol | Yapabilecekleri |
|-----|-----------------|
| Ziyaretçi | Ürünleri gezer, arar. Sipariş telefonunu göremez. |
| Müşteri | Kayıt/giriş yapar, telefonu görür, teklif talebi oluşturur, **Profil → Taleplerim** sekmesinden durumu rozetlerle izler. |
| Yönetici (Manager) | Panelde ürün/kategori ekler, müşteri ekler/siler, teklif durumunu tek tıkla günceller. |
| Admin | Yöneticinin her şeyi + yönetici/admin ekleme-silme + **Admin Log Sayfası**. |

## 7) Sık karşılaşılan sorunlar

| Sorun | Çözüm |
|-------|-------|
| `Unable to connect` / `Unknown database 'ysmsandalye'` / `Table 'ysmsandalye.Users' doesn't exist` | MySQL çalışmıyor, veritabanı açılmamış, `dotnet ef database update` çalıştırılmamış veya bağlantı dizesi yanlış. |
| Konsolda "Admin hesabı oluşturulmadı" uyarısı | `Seed:AdminEmail` / `Seed:AdminPassword` ayarlanmamış (Production ortamında bu normaldir, user-secrets ile verin). |
| Port zaten kullanımda | `Properties\launchSettings.json` içindeki portu değiştirin. |
| Görsel yüklenmiyor | Yalnızca jpg/png/webp ve en fazla 5 MB kabul edilir. |

## 8) Yayına alma (kısaca)

```powershell
dotnet publish -c Release -o publish
```

`publish` klasörünü sunucuya kopyalayın; sunucuda `ASPNETCORE_ENVIRONMENT=Production` kalsın, bağlantı dizesini ve admin bilgilerini ortam değişkeni / user-secrets ile verin. `wwwroot/uploads` klasörü yüklenen ürün görsellerini tutar, yedeğini alın.
