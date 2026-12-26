# AreKoçluk

Ankara'daki bir sınav koçluğu için web sitesi ve yönetim paneli. Öğrenciler ve veliler sunulan hizmetleri görüp iletişime geçiyor, koç da içeriği koda dokunmadan yönetiyor.

**Canlı site: [arekocluk.com](https://arekocluk.com)**

![AreKoçluk ana sayfası](screenshots/home.png)

> Bu repo projeyi tanıtır. Site bir müşteri tarafından kullanıldığı için kaynak kod gizlidir.

## Sorun

Koçun web sitesi yoktu ve her işi elle yürütüyordu. İlk sürüm, hizmetleri tanıtan basit bir sayfaydı. Zamanla tam bir yönetim paneline dönüştü. Artık blog yazısı, duyuru ve kamp eklemek için yazılımcı gerekmiyor.

## Neler içeriyor?

**Ziyaretçiler için**

- Kategori filtreli hizmetler ve sınav rehberleri
- Yaklaşan, devam eden ve tamamlanan kamplar
- Paylaşım önizlemeli blog ve duyurular
- Verileri tarayıcıda tutan Pomodoro zamanlayıcı ve etüt takibi
- CAPTCHA korumalı iletişim formu ve öğrenci yorumları
- Açık ve koyu tema, mobil uyumlu tasarım

**Koç için**

- Hizmet, kamp, blog, duyuru, sınav rehberi, yorum ve istatistikler için yönetim paneli
- Yapıştırılan içeriği kaydetmeden önce temizleyen metin editörü
- Kapak görsellerini otomatik olarak 1200x630 boyutuna getirme
- Durum takipli mesaj kutusu ve anlık Telegram bildirimi
- Yalnızca onaydan sonra yayınlanan yorumlar

## Ekran görüntüleri

| Hizmetler | Sınav rehberi |
|---|---|
| ![Hizmetler sayfası](screenshots/services.png) | ![Sınav rehberi sayfası](screenshots/exam-guide.png) |

| Kamplar | Çalışma araçları |
|---|---|
| ![Kamplar sayfası](screenshots/camps.png) | ![Pomodoro zamanlayıcı](screenshots/tools.png) |

## Kullanılan teknolojiler

| Alan | Teknoloji |
|---|---|
| Backend | ASP.NET Core 10 MVC, C# |
| Veritabanı | SQL Server, Entity Framework Core |
| Ön yüz | Razor, HTML, CSS, JavaScript |
| Görsel işleme | SkiaSharp |
| Bildirimler | Telegram Bot API |
| Barındırma | Windows Server, IIS, Plesk |

## Nasıl çalışıyor?

```
Tarayıcı → IIS → ASP.NET Core MVC → Entity Framework Core → SQL Server
                        |
                        └→ Telegram (yeni mesaj bildirimi)
```

## Çözdüğüm sorunlar

- **Paylaşım önizlemesi çıkmıyordu:** WebP kapaklar WhatsApp'ta görünmüyordu. 1200x630 JPEG olarak kaydedince düzeldi.
- **Güvenlik kuralı kodları engelledi:** Sıkı Content Security Policy, sayfa içine yazılmış olay kodlarını bozdu. Hepsini `addEventListener` ile yeniden bağladım.
- **Formlar sayfayı başa atıyordu:** Yanlış CAPTCHA sayfayı yeniliyordu. Formları AJAX ile gönderince ziyaretçi kaldığı yerde kalıyor.

## Sonuçlar

Aralık 2026'da ölçüldü. Puanlar zamanla değişebilir.

| Test | Mobil | Masaüstü |
|---|---|---|
| PageSpeed performans | 99 | 97 |
| PageSpeed erişilebilirlik | 96 | 97 |
| PageSpeed SEO | 100 | 100 |

Security Headers ve Mozilla Observatory testlerinin ikisinde de sitenin notu **A+**.

## Yazar

**Şeyma Kelleci** tarafından tasarlandı ve geliştirildi.

[Portfolyo](https://seymakelleci.com) · [LinkedIn](https://www.linkedin.com/in/%C5%9Feyma-k-411530249) · [GitHub](https://github.com/symkllci)

## Lisans ve notlar

Bu proje AreKoçluk için yapıldı. Kaynak kod, müşteri bilgileri ve sunucu ayarları gizlidir, burada paylaşılmaz. Marka adı, logo ve görseller AreKoçluk'a aittir.
