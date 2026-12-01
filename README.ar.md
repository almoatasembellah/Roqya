[English](README.md) | العربية

<div dir="rtl">

# Roqya · رقية

REST API (backend بس) لمنصة جلسات رقية. المستخدمين بيعملوا حساب ويدوّروا على الجلسات؛ والمعالجين بينشروا جلساتهم (conclaves) بالتاريخ والساعة والمدة والسعر؛ والأدمن بيراجع مستندات المعالجين وبيحدد نوع كل حساب.

## المميزات

- إنشاء حساب وتسجيل دخول بالموبايل/الإيميل والباسورد، وكمان الدخول بـ Google وFacebook (Laravel Socialite).
- البروفايل: عرض وتعديل، وتغيير الباسورد، ورفع أو مسح صورة البروفايل (صورة افتراضية من laravolt/avatar).
- المعالجين: يضيفوا ويعدّلوا ويمسحوا جلساتهم (الاسم، الصورة، التاريخ، الساعة، المدة، السعر، ملاحظات)، ويشوفوا جلساتهم، والبحث في الجلسات بالاسم أو باسم المعالج.
- المستندات: المعالج بيرفع ملف CV للمراجعة، والأدمن بيشوف المستندات.
- الأدمن: دخول لوحده، وعرض المستخدمين، وتغيير نوع المستخدم (معالج أو مستخدم عادي). الأدمن مايقدرش يغيّر نوع حسابه هو.
- جدول تقييمات لتقييم الجلسة (تقييم + تعليق).

## التقنيات المستخدمة

- **التقنيات:** Laravel 10 · PHP 8.1 · Laravel Sanctum · Laravel Socialite · laravolt/avatar · MySQL
- **الـ Pattern:** MVC، API بس (الـ Controllers بترجّع JSON)
- **أهم الجداول:** `users`, `documents`, `conclaves`, `ratings`, `personal_access_tokens`

## التشغيل على جهازك

المطلوب: PHP، وComposer، وMySQL.

```bash
composer install
cp .env.example .env
php artisan key:generate
```

اعمل داتابيز MySQL وحط اسمها وبيانات الدخول بتاعتها في مفاتيح `DB_*` في `.env`، وبعدها:

```bash
php artisan migrate
php artisan serve
```

عشان الدخول بـ Google/Facebook، حط `GOOGLE_CLIENT_ID` و`GOOGLE_CLIENT_SECRET` و`FACEBOOK_CLIENT_ID` و`FACEBOOK_CLIENT_SECRET` في `.env` (بيتقروا في `config/services.php`).

وبعدها افتح http://127.0.0.1:8000.

</div>
