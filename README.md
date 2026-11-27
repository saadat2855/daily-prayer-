# شکرگزاری روزانه

اپ وب دعا و شکرگزاری روزانه مسیحی به زبان فارسی

## ویژگی‌ها
- کاملاً راست‌چین و مناسب فارسی
- ۱۴ روز نمونه محتوا (صبح، ظهر، شب)
- آیات کتاب مقدس (عهد عتیق و جدید)
- بخش‌هایی از امثال سلیمان
- قابل نصب به عنوان PWA
- کار آفلاین

## انتشار روی GitHub Pages (خیلی سریع)

### روش ۱: از طریق سایت گیت‌هاب (ساده‌ترین)

1. برو به [github.com/new](https://github.com/new)
2. یک ریپوی جدید بساز (مثلاً `daily-prayer` یا `shokrgozari`)
3. تیک **Add a README file** را نزن
4. روی **Create repository** بزن
5. حالا روی **uploading an existing file** کلیک کن
6. تمام فایل‌های داخل این پوشه را بکش و رها کن (drag & drop)
7. پایین صفحه **Commit changes** را بزن
8. برو به **Settings** → **Pages** (از منوی سمت چپ)
9. در قسمت Source گزینه **Deploy from a branch** را انتخاب کن
10. Branch را روی `main` و پوشه را `/ (root)` بگذار و Save کن
11. بعد از ۱-۲ دقیقه لینک سایت آماده می‌شود (مثلاً `https://YOUR-USERNAME.github.io/daily-prayer/`)

### روش ۲: با Git (اگر روی کامپیوتر Git داری)

```bash
git init
git add .
git commit -m "اولین نسخه شکرگزاری روزانه"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPO.git
git push -u origin main
```

بعد همان مراحل Settings → Pages را انجام بده.

## تبدیل به APK با PWA Builder

1. بعد از اینکه لینک GitHub Pages آماده شد
2. برو به [pwabuilder.com](https://www.pwabuilder.com)
3. آدرس سایت را وارد کن
4. Package for Android را بساز و دانلود کن

## ساختار فایل‌ها
- `index.html` — صفحه اصلی
- `styles.css` — استایل راست‌چین
- `app.js` — منطق و محتوای دعاها
- `manifest.json` — تنظیمات PWA
- `sw.js` — سرویس ورکر برای کار آفلاین
- `icon-192.png` و `icon-512.png` — آیکون‌ها
