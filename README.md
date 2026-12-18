# بناء APK

## الطريقة 1: GitHub Actions (بدون تثبيت أي شيء)
1. أنشئ مستودعاً جديداً على GitHub وارفع محتويات هذا المجلد (بما فيه .github).
2. افتح تبويب Actions ثم Build APK ثم Run workflow.
3. بعد دقائق نزّل app-debug-apk من قسم Artifacts.

## الطريقة 2: على جهازك (Node 18+ و JDK 17 و Android Studio)
npm install
npx cap add android
npx cap sync android
npx cap open android   # ثم Build > Build APK(s)
