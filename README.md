# دفتر مشاعري: تحويل التطبيق إلى APK

## تجربة سريعة
افتحي الملف www/index.html في متصفح الموبايل أو الكمبيوتر.

## بناء ملف APK (مرة واحدة)
1. نزّلي Node.js من nodejs.org ونزّلي Android Studio.
2. افتحي الـ Terminal داخل هذا المجلد ونفذي:
   npm install
   npx cap add android
   npx cap sync
   npx cap open android
3. في Android Studio: Build > Build Bundle(s) / APK(s) > Build APK(s).
4. هتلاقي الملف في android/app/build/outputs/apk/debug/app-debug.apk

## بدون برمجة
ارفعي مجلد www على موقع PWABuilder.com أو أي خدمة مثل AppsGeyser لتحويل الصفحة إلى APK.

## بعد أي تعديل في www/index.html
npx cap sync ثم أعيدي البناء.

## ملاحظات
- الخط (Cairo) بيتحمل من الإنترنت. للعمل بدون إنترنت حمّلي ملف الخط وضعيه داخل www.
- كل البيانات محفوظة على نفس الجهاز فقط (لا يوجد سيرفر بعد).
- قبل النشر على Google Play: سياسة خصوصية واضحة، وموافقة ولي الأمر، ومراجعة أخصائي نفسي أطفال لكل النصوص والتنبيهات.

## بناء APK تلقائياً من GitHub
1. ارفعي محتويات هذا المجلد على مستودع GitHub (فرع main).
2. افتحي تبويب Actions، وشغلي Build APK (أو يشتغل تلقائياً مع كل رفع).
3. بعد انتهائه (5-10 دقايق) افتحي التشغيل ونزلي app-debug-apk من قسم Artifacts.
ملحوظة: ده APK تجريبي (debug) للتثبيت على موبايلك. للنشر على Google Play محتاجة نسخة موقّعة (release).

## الإدخال بالصوت
بيستخدم إضافة @capacitor-community/speech-recognition (بتتثبت تلقائياً مع npm install). الموبايل بيطلب إذن الميكروفون أول مرة. خدمة التعرف على الكلام في أندرويد بتشتغل غالباً عبر خدمات Google وبتحتاج إنترنت، فاذكري ده في سياسة الخصوصية. التطبيق نفسه مبيحفظش الصوت.
