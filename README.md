# مشروع تطبيق أندرويد لمتجر mokastore

هذا المشروع جاهز لفتحه في **Android Studio** أو بنائه عبر سطر الأوامر لإخراج ملف **APK** لتطبيق **mokastore** (العملة: الجنيه المصري `ج.م`).

## طريقة استخراج ملف APK في Android Studio
1. افتح **Android Studio** واختر **Open** ثم حدد مجلد `mokastore_android_project`.
2. انتظر انتهاء مزامنة Gradle.
3. من القائمة العلوية اختر:
   - لملف تجريبي سريع: **Build > Build Bundle(s) / APK(s) > Build APK(s)**
   - لملف موقّع للنشر: **Build > Generate Signed Bundle / APK > APK**
4. بعد انتهاء البناء، سيظهر إشعار في الأسفل يحتوي على زر **Locate** لفتح مجلد ملف `app-debug.apk` أو `app-release.apk`.

## ربط التطبيق برابط موقع مباشر (اختياري)
في الملف `app/src/main/java/com/mokastore/app/MainActivity.java` يمكنك تغيير السطر:
`private static final String ASSET_URL = "file:///android_asset/index.html";`
إلى رابط موقعك المنشور إذا أردت تحميله من الإنترنت مباشرة.
