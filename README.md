# AreKoçluk

Website and admin panel for an exam coaching practice in Ankara, Türkiye. Students and parents see what is offered and get in touch, and the coach manages the content without touching code.

**Live site: [arekocluk.com](https://arekocluk.com)**

![AreKoçluk home page](screenshots/home.png)

> This repository presents the project. The site is in use by a client, so the source code is private.

## The problem

The coach had no website and handled everything by hand. The first version was a simple page to introduce the services. It grew into a full admin panel, so blog posts, announcements and camps no longer need a developer.

## What it includes

**For visitors**

- Services and exam guides with category filters
- Camps grouped as upcoming, ongoing and completed
- Blog and announcements with share previews
- Pomodoro timer and study tracker that keep their data in the browser
- Contact form and student reviews, both protected by a CAPTCHA
- Light and dark theme, responsive layout

**For the coach**

- Admin panel for services, camps, blog, announcements, exam guides, reviews and statistics
- Rich text editor that cleans pasted content before it is saved
- Cover images resized to 1200x630 automatically
- Contact inbox with status tracking, plus instant Telegram notifications
- Reviews go live only after approval

## Screenshots

| Services | Exam guide |
|---|---|
| ![Services page](screenshots/services.png) | ![Exam guide page](screenshots/exam-guide.png) |

| Camps | Study tools |
|---|---|
| ![Camps page](screenshots/camps.png) | ![Pomodoro timer](screenshots/tools.png) |

## Built with

| Area | Technology |
|---|---|
| Backend | ASP.NET Core 10 MVC, C# |
| Database | SQL Server, Entity Framework Core |
| Frontend | Razor, HTML, CSS, JavaScript |
| Images | SkiaSharp |
| Notifications | Telegram Bot API |
| Hosting | Windows Server, IIS, Plesk |

## How it works

```
Browser → IIS → ASP.NET Core MVC → Entity Framework Core → SQL Server
                       |
                       └→ Telegram (new message alerts)
```

## Problems I solved

- **Missing share previews:** WebP covers did not appear in WhatsApp. Saving them as 1200x630 JPEG files fixed it.
- **Scripts blocked by the security policy:** A strict Content Security Policy broke every inline event handler, so I moved them to `addEventListener`.
- **Forms jumping to the top:** A wrong CAPTCHA reloaded the page. Sending the forms with AJAX keeps visitors where they were.

## Results

Measured in December 2026. Scores can change over time.

| Test | Mobile | Desktop |
|---|---|---|
| PageSpeed performance | 99 | 97 |
| PageSpeed accessibility | 96 | 97 |
| PageSpeed SEO | 100 | 100 |

Security Headers and Mozilla Observatory both rate the site **A+**.

## Author

Designed and developed by **Şeyma Kelleci**.

[Portfolio](https://seymakelleci.com) · [LinkedIn](https://www.linkedin.com/in/%C5%9Feyma-k-411530249) · [GitHub](https://github.com/symkllci)

## License and notes

This project was made for AreKoçluk. The source code, client information and server configuration are private and not shared here. The brand name, logo and images belong to AreKoçluk.
