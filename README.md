# SANAY3Y Admin

لوحة إدارة عربية RTL لمشروع صنايعي، متصلة بمشروع Supabase الخاص بالتطبيق.

## التشغيل والنشر
- الواجهة في `index.html`.
- يتم النشر تلقائيًا إلى GitHub Pages عند كل push إلى `main` أو `master` من خلال GitHub Actions.
- فعّل GitHub Pages من Settings → Pages → Build and deployment → Source: GitHub Actions إذا لم يبدأ النشر تلقائيًا.

## الأمان
- المفتاح الموجود في الواجهة هو Supabase publishable key، ومخصص للاستخدام في المتصفح.
- لا تضع service_role أو secret key في هذا المستودع.
- الدخول مقصور على حساب يحمل `app_metadata.role = admin`.
- يجب أن تظل سياسات RLS مفعلة على جداول Supabase وStorage.

## الوظائف الحالية
- تسجيل دخول الإدارة.
- عرض وإضافة وتعديل ملفات الصنايعية.
- رفع صورة شخصية إلى bucket: artisan-media.
- نشر/إخفاء ملف الصنايعي.
- تسجيل اشتراك شهري بقيمة 500 جنيه.
- عرض الاشتراكات والتقييمات.
- إضافة المحافظات والمناطق.


تم إعداد GitHub Pages من إعدادات المستودع.
