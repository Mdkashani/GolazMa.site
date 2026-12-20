# معماری کم‌هزینه و قابل انتقال به زیرساخت ایران

## محدودیت قطعی
تا زمان تأمین بودجه، هیچ دامنه، VPS، سرویس SaaS پولی، API پولی یا اشتراک خریداری نشود. انتشار آنلاین دائمی رایگان تضمین‌شده فرض نشود. مخزن Public است؛ secret و داده واقعی مشتری نباید در آن باشد.

## معماری پیشنهادی قابل انتقال
- Frontend/Backend: Next.js + TypeScript؛ ابتدا modular monolith با مرز دامنه روشن، نه microservices.
- UI: Tailwind CSS و Design System مستقل پس از دریافت مرجع بصری.
- Database: PostgreSQL.
- ORM: انتخاب پس از prototype و بررسی migration؛ از قفل‌شدن به provider خاص جلوگیری شود.
- Media: abstraction سازگار با S3؛ در توسعه local storage، در استقرار آینده storage داخلی یا MinIO روی زیرساخت تحت کنترل.
- Background jobs: ابتدا job table/worker ساده؛ صف جداگانه فقط با اثبات نیاز.
- Cache: ابتدا بدون Redis؛ فقط در صورت نیاز اندازه‌گیری‌شده اضافه شود.
- Auth: session server-side با cookie امن؛ provider خارجی اجباری نباشد.
- Logging: ساخت‌یافته و بدون ثبت رمز/اطلاعات شخصی غیرضروری.
- Deployment: Dockerfile و compose برای محیط محلی؛ استقرار نهایی روی VPS داخلی پس از خرید و ارزیابی.

## ابزارهای رایگان توسعه
- Git و GitHub برای version control؛ Actions فقط در سهمیه رایگان و با کنترل مصرف.
- Node.js LTS و package manager با lockfile.
- PostgreSQL محلی و Docker/Podman برای محیط تکرارپذیر.
- تست: Vitest یا Jest برای unit، Playwright برای مسیرهای end-to-end در محیط محلی.
- lint/format/typecheck در CI.
- مستندات OpenAPI و migrationهای نسخه‌بندی‌شده.

## اصول ضدقفل‌شدن
- متغیرهای محیطی برای URL، storage، پیامک و درگاه.
- adapter interface برای SMS، payment، storage و AI.
- export منظم PostgreSQL و فایل‌ها با روش restore مستند.
- نگهداری داده در فرمت‌های استاندارد و قابل انتقال.
- عدم وابستگی حیاتی به serverless خارجی یا CDN خاص.
- همه کلیدها فقط در secret store محیط اجرا؛ هرگز در repository.

## محیط‌ها
- local: توسعه و تست با داده ساختگی.
- preview/staging: فقط پس از فراهم‌شدن میزبان مناسب؛ بدون داده واقعی مگر با کنترل دسترسی.
- production: VPS داخلی، TLS، firewall، backup خارج از میزبان، مانیتورینگ و آزمون restore.

## ریسک‌های زیرساخت ایران
دسترسی به registryها، بسته‌های npm، مخازن مدل، پیامک و سرویس‌های پرداخت ممکن است محدود یا ناپایدار باشد. پیش از انتخاب باید از داخل شبکه هدف تست شود. cache کردن dependencyها و نگهداری artifactهای مجاز می‌تواند ریسک build را کم کند؛ دور زدن محدودیت‌های قانونی/سرویس‌ها مبنای معماری نیست.

## هزینه‌های پنهان که باید پیش از خرید برآورد شوند
دامنه و تمدید، VPS و ترافیک، backup، storage، TLS/پشتیبانی، پیامک OTP، درگاه و کارمزد، پشتیبانی امنیتی، GPU، ارسال و عملیات انسانی.
این سند قیمت جاری اعلام نمی‌کند و خریدی انجام نمی‌دهد.

## معیار آماده‌بودن برای انتقال
- build تکرارپذیر با lockfile.
- migration از صفر روی PostgreSQL تمیز.
- backup و restore موفق در محیط آزمایشی.
- فایل‌ها از طریق storage adapter قابل انتقال.
- هیچ secret در git history.
- راهنمای استقرار و rollback.
- تست سلامت، لاگ و هشدار قابل اجرا.