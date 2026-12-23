# پلن پیاده‌سازی

## ۱. اصول
- برش عمودی: هر فاز بک‌اند، فرانت و تست خودش را دارد و قابل نمایش است.
- قوانین دسترسی و مالی فقط در بک‌اند تصمیم‌گیری می‌شوند.
- طراحی UI هر فاز قبل از کدنویسی آن تأیید می‌شود.

## ۲. معماری
```
مرورگر ── Reverse proxy (یک دامنه)
             ├── /      → Next.js (App Router, TS, Tailwind, shadcn/ui)
             └── /api   → Express (TS, Zod, Mongoose)
                             ├── MongoDB (replica set، برای تراکنش)
                             ├── Object Storage خصوصی (سازگار با S3)
                             ├── Job scheduler + outbox (Agenda)
                             ├── SSE / Web Push / SMS adapter
                             └── PDF worker (Playwright/Chromium)
```
یک دامنه باعث می‌شود Cookie امن بدون دردسر CORS کار کند.

## ۳. ساختار مخزن
```
zfr/
  apps/web/            Next.js
  apps/api/src/
    modules/{auth,students,exercises,programs,membership,payments,files,notifications,reports,settings,audit}
    core/{db,errors,middleware,jobs,dates,money}
  packages/shared/     اسکیماهای Zod و تایپ‌ها و enumها
```

## ۴. فازها
| فاز | عنوان | وابستگی | خروجی قابل نمایش |
|---|---|---|---|
| ۱ | تحلیل و طراحی | — | تصمیم‌ها، UI، نمونه PDF فارسی |
| ۲ | زیرساخت و کاربران | ۱ | ورود و پوسته دو پنل |
| ۳ | مدیریت شاگردان | ۲ | لیست و پروفایل |
| ۴ | برنامه تمرینی | ۳ | ساخت، انتشار و PDF |
| ۵ | پرداخت و عضویت | ۳ | رسید، تأیید و قفل دسترسی |
| ۶ | پنل شاگرد و آرشیو | ۴ و ۵ | تجربه کامل شاگرد |
| ۷ | داشبورد، گزارش، اعلان | ۶ | ابزار مدیریتی |
| ۸ | تست، امنیت، استقرار | ۷ | نسخه عملیاتی |

فازهای ۴ و ۵ با دو توسعه‌دهنده می‌توانند موازی پیش بروند.

## ۵. روش کار
- برنچ کوتاه، PR و بازبینی؛ CI شامل lint، typecheck و test
- سه محیط: local، staging، production
- دموی پایان هر فاز برای کارفرما
- هر فاز فقط با پاس شدن معیار پذیرش بسته می‌شود

## ۶. استراتژی تست
| نوع | ابزار | تمرکز |
|---|---|---|
| Unit | Vitest | تاریخ دوره، مبلغ، دسترسی |
| Integration | Supertest | API، مالکیت، تراکنش |
| E2E | Playwright | پرداخت تا دانلود |
