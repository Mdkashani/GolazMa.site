# مدل داده و ERD مفهومی — گل از ما

## قواعد پایه
- PostgreSQL؛ کلید اصلی UUID؛ زمان‌ها UTC و نمایش شمسی در لایه رابط.
- مبالغ integer در کوچک‌ترین واحد ثبت‌شده همراه currency_code و money_unit؛ تبدیل ریال/تومان فقط در مرز ورودی/نمایش و با ثبت واحد.
- اطلاعات مالی و رویدادهای ممیزی حذف فیزیکی نمی‌شوند.
- قیمت و شرح سفارش snapshot می‌شوند تا تغییر کاتالوگ تاریخچه را عوض نکند.
- داده‌های شخصی و رسانه‌ای از داده عمومی کاتالوگ جدا باشند.

## موجودیت‌ها
- users(id, phone, phone_verified_at, status, created_at)
- roles(id, key, name); permissions(id, key); user_roles(user_id, role_id); role_permissions(role_id, permission_id)
- customer_profiles(user_id, name, preferences)
- addresses(id, user_id, title, recipient, phone, province, city, address_text, postal_code, geo_optional)
- partners(id, user_id, business_name, verification_status, reviewed_by, reviewed_at)
- suppliers(id, name, contact_private, status)
- categories(id, parent_id, title, slug, active)
- products(id, category_id, title, description, active, fulfillment_type)
- product_media(id, product_id, storage_key, alt, sort_order, visibility)
- price_quotes(id, product_id, price_type, amount, currency_code, unit, supplier_id, valid_from, valid_until, recorded_by)
- inventory_observations(id, product_id, supplier_id, quantity_estimate, observed_at, expires_at, status)
- service_requests(id, public_reference, customer_id nullable, request_type, payload_json, status, desired_at, address_id nullable)
- orders(id, public_reference, customer_id, service_request_id nullable, status, fulfillment_status, payment_status, currency_code, money_unit, subtotal, delivery_fee, discount, total, created_at)
- order_items(id, order_id, product_id nullable, title_snapshot, description_snapshot, quantity, unit, unit_price, line_total)
- order_price_terms(id, order_id, pricing_mode, quote_valid_until, fluctuation_acknowledged_at, terms_version, customer_accepted_at)
- order_events(id, order_id, from_status, to_status, actor_id, reason, metadata_json, created_at)
- payments(id, order_id, provider, provider_reference, amount, currency_code, status, idempotency_key, verified_at)
- refunds(id, payment_id, amount, reason, status, provider_reference, requested_by, approved_by, completed_at)
- ledger_accounts(id, code, name, account_type); ledger_entries(id, transaction_group_id, account_id, debit, credit, currency_code, source_type, source_id, created_at)
- designs(id, service_request_id, version, brief_json, preview_key nullable, material_estimate_json, estimate_range_json, human_review_status, reviewed_by)
- assignments(id, order_id, assignee_id, role, scheduled_start, scheduled_end, status)
- media_assets(id, owner_user_id nullable, storage_key, mime_type, byte_size, checksum, retention_until, access_level)
- consent_records(id, user_id nullable, purpose, terms_version, granted_at, revoked_at)
- audit_logs(id, actor_id, action, entity_type, entity_id, before_json, after_json, created_at)

## روابط کلیدی
- user 1:N addresses؛ user N:M roles.
- partner 1:1 user؛ partner و supplier دو مفهوم جدا هستند.
- category 1:N products؛ product 1:N price_quotes و inventory_observations.
- service_request 0..1 customer؛ service_request 0..N designs؛ order می‌تواند از service_request ساخته شود.
- order 1:N order_items، order_events، payments، assignments؛ payment 0..N refunds.
- ledger_entries به گروه تراکنش و منبع عملیاتی ارجاع می‌دهند؛ تراز هر گروه باید صفر باشد.
- media_assets مالک و سطح دسترسی دارند؛ فایل خصوصی از URL عمومی دائمی ارائه نشود.

## قیود و ایندکس‌ها
- unique(users.phone) برای شماره نرمال‌شده.
- unique(public_reference) و حدس‌ناپذیر بودن آن.
- unique(payments.idempotency_key) در دامنه مناسب.
- CHECK amount >= 0؛ debit و credit همزمان در یک سطر مثبت نباشند.
- CHECK مجموع debit و credit در هر گروه دفترکل برابر باشد (در تراکنش/لایه سرویس).
- index روی status, created_at، desired_at، supplier_id و order_id.
- soft-delete فقط برای داده‌های غیرمالی و با سیاست retention؛ حذف حساب کاربر باید با ناشناس‌سازی/الزامات قانونی سازگار باشد.

## نکات باز
- تعریف دقیق واحد پایه پول، مالیات، فاکتور رسمی، هزینه ارسال و سیاست نگهداری داده نیازمند تصمیم کسب‌وکار/حسابداری/حقوقی است.
- payload_json فقط برای فیلدهای متغیر درخواست است؛ داده‌های پرتکرار و گزارش‌گیری باید ستون ساخت‌یافته داشته باشند.
- ERD تصویری و migration واقعی در مرحله طراحی دیتابیس پس از تأیید مدل تهیه می‌شود.