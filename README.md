# مزون کلئو | فروشگاه آنلاین پوشاک

وب‌سایت فارسی و راست‌چین مزون کلئو؛ ساخته‌شده با React، TypeScript و Vite.

## پیش‌نیازها

- Node.js نسخهٔ ۲۰ یا ۲۲
- npm (همراه Node.js نصب می‌شود)

## اجرای پروژه در VS Code

۱. پوشهٔ پروژه را در VS Code باز کنید.
۲. از منوی **Terminal → New Terminal** یک ترمینال باز کنید.
۳. وابستگی‌ها را نصب کنید:

```bash
npm install
```

۴. سرور توسعه را اجرا کنید:

```bash
npm run dev
```

آدرس محلی که Vite در ترمینال نمایش می‌دهد (معمولاً `http://localhost:5173`) را در مرورگر باز کنید.

## ساخت نسخهٔ نهایی

برای بررسی TypeScript و ساخت فایل‌های آمادهٔ انتشار اجرا کنید:

```bash
npm run build
```

خروجی انتشار در پوشهٔ `dist/` ساخته می‌شود. برای مشاهدهٔ نسخهٔ نهایی روی سیستم خودتان:

```bash
npm run preview
```

## انتشار خودکار در GitHub Pages

فایل workflow در مسیر `.github/workflows/deploy.yml` قرار دارد. پس از Push کردن پروژه به شاخهٔ `main`، GitHub Actions به‌صورت خودکار پروژه را می‌سازد و منتشر می‌کند.

۱. در GitHub یک مخزن جدید با نام دلخواه (برای نمونه `maison-cleo`) بسازید. مخزن را هنگام ساخت خالی نگه دارید؛ فایل README یا پروژهٔ دیگری به آن اضافه نکنید.
۲. این پوشه را در VS Code باز کنید و دستورات بخش **ارسال پروژه به مخزن GitHub** را اجرا کنید.
۳. در مخزن GitHub به **Settings → Pages** بروید و در قسمت **Build and deployment**، گزینهٔ **GitHub Actions** را به‌عنوان Source انتخاب کنید.
۴. از زبانهٔ **Actions** اجرای workflow را بررسی کنید. پس از موفقیت، نشانی سایت در بخش Pages نمایش داده می‌شود.

تنظیم `base: './'` در Vite برای مسیرهای نسبی تنظیم شده است؛ بنابراین فایل‌های ساخته‌شده در مخزن پروژه‌ای GitHub Pages نیز با مسیر درست بارگذاری می‌شوند. مسیرهای داخلی سایت از hash routing استفاده می‌کنند و برای صفحات داخلی به تنظیم rewrite سمت سرور نیاز ندارند.

## ارسال پروژه به مخزن GitHub

پس از ساخت مخزن خالی در GitHub، نشانی آن را به‌جای `YOUR-USERNAME` و `maison-cleo` در دستور زیر قرار دهید. این دستورات را در ترمینال VS Code و از ریشهٔ همین پروژه اجرا کنید:

```bash
git init
git add .
git commit -m "feat: prepare Maison Cleo website"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/maison-cleo.git
git push -u origin main
```

اگر قبلاً برای همین پروژه remote ساخته‌اید، قبل از افزودن remote جدید آن را بررسی کنید:

```bash
git remote -v
```

در صورت وجود آدرس اشتباه، آن را اصلاح کنید:

```bash
git remote set-url origin https://github.com/YOUR-USERNAME/maison-cleo.git
```

## ساختار اصلی پروژه

```text
maison-cleo/
├── .github/
│   └── workflows/
│       └── deploy.yml
├── public/
│   ├── .nojekyll
│   └── favicon.svg
├── src/
│   ├── App.tsx
│   ├── index.css
│   └── main.tsx
├── .gitattributes
├── .gitignore
├── index.html
├── package.json
├── package-lock.json
├── tsconfig.json
└── vite.config.ts
```

## نکات پروژه

- رابط کاربری فارسی و راست‌چین است.
- فونت Vazirmatn از Google Fonts بارگذاری می‌شود؛ برای دریافت فونت به اینترنت نیاز است.
- تصاویر محصولات از Unsplash دریافت می‌شوند؛ نمایش آن‌ها نیز به اینترنت نیاز دارد.
- مسیر صفحات و محصولات از hash در نشانی مرورگر استفاده می‌کند؛ مانند `#/page/shop` و `#/product/1`.
- محل قرارگیری نشان اینماد در فوتر آماده است؛ برای نمایش نشان معتبر باید کد رسمی دریافتی از پنل اینماد جای‌گذاری شود.
- پوشه‌های `node_modules/` و `dist/` در Git ذخیره نمی‌شوند؛ با `npm install` وابستگی‌ها نصب و با `npm run build` خروجی انتشار ساخته می‌شود.
