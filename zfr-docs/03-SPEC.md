# SPEC فنی و منطقی

## ۱. قراردادها
- تاریخ لحظه‌ای: UTC. تاریخ دوره: رشته `YYYY-MM-DD` میلادی به وقت تهران. نمایش: شمسی.
- پایان دوره شامل همان روز است (تا ۲۳:۵۹ تهران).
- مبلغ: عدد صحیح به ریال در دیتابیس، تومان در UI.
- حذف: نرم (`archivedAt`). سوابق مالی و نسخه منتشرشده حذف یا ویرایش نمی‌شوند.
- موبایل: یکتا و نرمال‌شده؛ ارقام فارسی به انگلیسی تبدیل می‌شوند.

## ۲. مدل داده
| مجموعه | فیلدهای اصلی |
|---|---|
| users | mobile*, passwordHash, role(coach/assistant/student), permissions[], status, mustChangePassword |
| studentProfiles | userId*, name, avatarFileId, birthDate?, type(in_person/online), goal, level, limitations, feeOverride?, defaultDuration |
| coachNotes | studentId, text, authorId |
| exercises | nameFa, nameEn, primaryMuscle, secondaryMuscles[], kind, difficulty, equipment[], instructions, mistakes, media[], videoUrl |
| programTemplates | title, days[] |
| programAssignments | studentId, title, goal, startDate, endDate, draft{days[]}, state(draft/ready/none), currentVersionId |
| programVersions | assignmentId, number, days[] (snapshot), publishedAt, publishedBy, pdfFileId, pdfStatus, status(published/superseded) |
| accessGrants | studentId, versionId, billingPeriodId, grantedAt |
| billingPeriods | studentId, startDate, endDate, amountDue, discount{value,reason,by}, kind(paid/free), status(pending/active/expired), paymentId |
| payments | studentId, amount, amountDueSnapshot, paidAt, trackingNo?, cardLast4?, receiptFileId?, method(card/manual), status, rejectReason, reviewedBy, reviewedAt |
| files | ownerStudentId?, kind(receipt/pdf/avatar/media), key, mime, size |
| notifications | userId, type, payload, readAt, dedupeKey* |
| downloadLogs / auditLogs | actorId, action, target, meta, at |
| settings | card{number,holder,bank,note}, defaultFee, reminderDays[], branding, messageTemplates |

`*` = یکتا

ساختار روز:
```
day { id, order, title, isRest, date?, note,
  items[] { id, order, exerciseId?, nameSnapshot, sets, reps, weight?, restSec?, tempo?, note, mediaRef? } }
```

### ایندکس‌های حیاتی
- `billingPeriods(studentId, startDate)` یکتا
- `payments`: برای هر شاگرد حداکثر یک رکورد `pending` (ایندکس یکتای partial)
- `programVersions(assignmentId, number)` یکتا
- `accessGrants(studentId, versionId)` یکتا

## ۳. ماشین‌های وضعیت
**برنامه:** `draft → ready → published → ended`؛ انتشار نسخه جدید، نسخه قبلی را `superseded` می‌کند. ویرایش برنامه منتشرشده، پیش‌نویس تازه می‌سازد و نسخه قبلی دست نمی‌خورد.

**پرداخت:** `pending → approved | rejected | partial`
- وضعیت «پرداخت‌نشده» یعنی دوره‌ای بدون پرداخت تأییدشده.
- `rejected` نهایی است؛ شاگرد رکورد جدید ارسال می‌کند.
- `partial` دوره را فعال نمی‌کند، مگر استثنای مربی با دلیل.

**عضویت (محاسبه‌شده از تاریخ):** `none / active / expiring (≤۳ روز) / expired`
وضعیت کاربر (فعال، غیرفعال، آرشیو) مستقل از عضویت است.

## ۴. قوانین کسب‌وکار
- **BR-1** آپلود رسید هیچ دسترسی‌ای باز نمی‌کند.
- **BR-2** تأیید، در یک تراکنش: تغییر وضعیت پرداخت (فقط اگر هنوز pending است)، ساخت دوره، ساخت grantها، ثبت audit و اعلان.
- **BR-3** شروع دوره: اگر عضویت فعال است `endDate قبلی + ۱`، وگرنه تاریخ تأیید. `[فرض]`
- **BR-4** مبلغ موقع ساخت درخواست snapshot می‌شود؛ تغییر شهریه دوره‌های قبلی را عوض نمی‌کند.
- **BR-5** دسترسی دائمی است: وقتی نسخه‌ای برای شاگرد دارای دوره معتبر منتشر شود، grant می‌گیرد. اگر منقضی باشد، grant هنگام تمدید ساخته می‌شود.
- **BR-6** نسخه جدیدِ برنامه قدیمی که بعد از انقضا منتشر شود، محتوای جدید است و قفل می‌ماند.
- **BR-7** کدام برنامه‌های معوق با تمدید باز می‌شوند: فقط آخرین نسخه برنامه‌هایی که `endDate` آن‌ها از شروع دوره جدید به بعد است. `[فرض]`
- **BR-8** درآمد = جمع مبلغ واقعاً دریافت‌شده در پرداخت‌های تأییدشده (و مبلغ دریافتی استثناهای partial).
- **BR-9** معافیت و تخفیف بدون دلیل ثبت نمی‌شود.

## ۵. API (پیشوند `/api/v1`)
| متد و مسیر | نقش |
|---|---|
| POST /auth/login, /auth/logout, /auth/change-password · GET /auth/me | همه |
| GET,POST /students · GET,PATCH /students/:id | مربی |
| POST /students/:id/{activate,deactivate,archive,reset-password} | مربی |
| GET,POST /students/:id/notes | مربی |
| GET,POST /exercises · PATCH /exercises/:id | مربی |
| GET,POST /templates · POST /templates/:id/apply | مربی |
| GET,POST /programs · GET,PATCH /programs/:id | مربی |
| POST /programs/:id/{ready,publish,copy} · GET /programs/:id/versions | مربی |
| GET /calendar | مربی |
| GET /me/dashboard, /me/programs, /me/versions/:id, /me/membership, /me/payments | شاگرد |
| POST /me/payments | شاگرد |
| GET /payments · POST /payments/manual | مربی |
| POST /payments/:id/{approve,reject,partial} | مربی |
| POST /students/:id/periods (رایگان/استثنا) | مربی |
| POST /files · GET /files/:id/url (لینک ۵ دقیقه‌ای) | با کنترل مالکیت |
| GET /notifications · POST /notifications/:id/read | همه |
| GET /reports/{dashboard,income,students,programs} · /reports/export | مربی |
| GET,PUT /settings | مربی |

قالب خطا: `{ error: { code, message, fields? } }`
کدها: `UNAUTHENTICATED 401`، `FORBIDDEN 403`، `NOT_FOUND 404` (برای منبع متعلق به دیگری هم)، `MEMBERSHIP_EXPIRED 403`، `ALREADY_REVIEWED 409`، `PENDING_EXISTS 409`، `VALIDATION 422`، `RATE_LIMITED 429`.

اعلان، OTP و سرویس‌های پشت‌صحنه: [04-technical-features.md](04-technical-features.md)

## ۶. PDF
- HTML راست‌چین با فونت embed‌شده ← Chromium ← A4
- محتوا: لوگو، مربی، شاگرد، عنوان، تاریخ‌ها، روزها و جلسات، حرکت‌ها، تصویر (اختیاری)، شماره نسخه و تاریخ انتشار
- تولید ناهمزمان: `queued / ready / failed` با تلاش مجدد؛ خطا در هشدارهای مربی
- فایل هر نسخه بازنویسی نمی‌شود.

## ۷. کارهای زمان‌بندی‌شده
- روزانه ۰۹:۰۰ تهران: یادآوری ۳ روز، ۱ روز و روز پایان با `dedupeKey`
- روزانه: به‌روزرسانی دوره‌ها و برنامه‌های پایان‌یافته
- شبانه: بکاپ دیتابیس
- صحت دسترسی به اجرای job وابسته نیست و از تاریخ محاسبه می‌شود.

## ۸. امنیت
argon2id برای رمز · Cookie با HttpOnly، Secure، SameSite=Lax · محافظت CSRF · rate limit روی ورود و آپلود · آپلود فقط jpg/png/webp/pdf تا ۵MB با بررسی نوع واقعی · بررسی مالکیت در هر کوئری · audit برای عملیات مالی و عضویت.

## ۹. سناریوهای پذیرش
1. شاگرد منقضی برنامه جدید را نمی‌بیند و دانلود نمی‌کند.
2. شاگرد منقضی PDFهای قبلی را می‌گیرد.
3. آپلود رسید عضویت را فعال نمی‌کند.
4. پرداخت ردشده دسترسی باز نمی‌کند.
5. دو تأیید همزمان فقط یک دوره و یک درآمد می‌سازد.
6. تغییر شناسه در URL داده شاگرد دیگر را نشان نمی‌دهد.
7. تغییر شهریه مبلغ قبلی را تغییر نمی‌دهد.
8. نسخه جدید، PDF قبلی را از بین نمی‌برد.
9. تمدید زودهنگام روزهای باقی‌مانده را حفظ می‌کند.
10. یادآوری تکراری ارسال نمی‌شود.
