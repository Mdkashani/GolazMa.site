# قرارداد API پیشنهادی — گل از ما

## قرارداد عمومی
- پیشوند نسخه: /api/v1
- JSON و UTF-8؛ زبان پیش‌فرض fa-IR.
- احراز هویت با نشست امن HttpOnly/Secure/SameSite یا سازوکار معادل پس از انتخاب نهایی؛ token حساس در localStorage ذخیره نشود.
- تمام endpointهای تغییردهنده نیازمند CSRF protection در معماری cookie-based، اعتبارسنجی ورودی، rate limit و مجوز سمت سرورند.
- خطا: {code, message, field_errors, request_id}; جزئیات داخلی/stack trace به کاربر نشت نکند.
- صفحه‌بندی cursor-based برای فهرست‌های قابل رشد.
- مبالغ: {amount, currency, unit}; مبلغ اعشاری شناور ممنوع.
- درخواست تکراری در عملیات ایجاد سفارش/پرداخت با Idempotency-Key کنترل شود.

## عمومی
- GET /catalog/categories
- GET /catalog/products?category=&q=&cursor=
- GET /catalog/products/{slug}
- POST /service-requests
- GET /tracking/{public_reference} با اثبات مالکیت/OTP یا توکن پیگیری امن و حداقل داده افشاشده
- POST /auth/otp/request و POST /auth/otp/verify (پس از انتخاب provider و محدودیت ضدسوءاستفاده)

## مشتری
- GET /me
- GET/POST /me/addresses
- GET /me/orders
- GET /me/orders/{id}
- POST /orders (ساخت پیش‌نویس/درخواست، نه تأیید خودکار قیمت)
- POST /orders/{id}/accept-quote
- POST /orders/{id}/cancel-request
- GET /me/payments
- POST /media/upload-intents برای بارگذاری امن و محدودشده

## همکار
- POST /partners/applications
- GET /partner/profile
- GET /partner/catalog
- POST /partner/orders
- GET /partner/orders
- GET /partner/statements
تمام endpointهای partner باید partner.status=approved را سمت سرور کنترل کنند.

## عملیات/مدیریت
- GET /admin/requests
- PATCH /admin/requests/{id}
- POST /admin/requests/{id}/quotes
- POST /admin/orders/{id}/confirm
- POST /admin/orders/{id}/assignments
- POST /admin/orders/{id}/events
- POST /admin/payments/manual-records
- POST /admin/refunds/{id}/approve
- GET /admin/reports/daily
- GET /admin/audit-logs
مجوزها باید به عملیات و محدوده داده محدود باشند؛ نقش admin به معنی مجوز نامحدود برای همه کارکنان نیست.

## پرداخت
- POST /payments/intent فقط پس از انتخاب درگاه مجاز.
- POST /payments/webhook/{provider}: امضای callback، مبلغ، شناسه پذیرنده، وضعیت و تکراری نبودن بررسی شود؛ منبع حقیقت callback معتبر/استعلام server-to-server است، نه redirect مرورگر.
- POST /payments/{id}/verify برای استعلام server-to-server در سناریوی timeout.
- POST /refunds درخواست؛ تأیید و اجرای بازپرداخت در گردش‌کار مجزا.
- هیچ endpoint عمومی نباید وضعیت payment را مستقیماً به succeeded تغییر دهد.

## قواعد وضعیت
- state transition در backend و داخل transaction کنترل شود.
- هر تغییر وضعیت رویداد ممیزی ایجاد کند.
- optimistic concurrency با version یا updated_at برای جلوگیری از overwrite همزمان.
- پاسخ mutation شامل resource نهایی و request_id باشد.

## امنیت و نسخه‌بندی
- مالکیت resource برای هر درخواست بررسی شود؛ UUID به‌تنهایی مجوز نیست.
- فیلدهای قابل تغییر allowlist شوند؛ mass assignment ممنوع.
- CORS فقط originهای واقعی و موردنیاز.
- webhookها rate-limited و امضاشده باشند؛ IP allowlist فقط کنترل مکمل است.
- OpenAPI 3 در مرحله پیاده‌سازی از همین قرارداد تولید و در CI اعتبارسنجی شود.

## موارد باز
درگاه، OTP/SMS، روش session، سقف upload، SLA و سیاست rate-limit باید با سرویس منتخب و تهدیدسنجی نهایی شوند.