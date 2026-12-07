کلمه باز - پروژه اندروید
========================

این پروژه یک پوسته اندرویدی WebView برای اجرای آفلاین بازی کلمه باز است.
فایل بازی در app/src/main/assets/index.html قرار دارد.

ساخت APK با Android Studio:
1) Android Studio را نصب کنید.
2) این پوشه را با گزینه Open باز کنید.
3) منتظر بمانید Gradle Sync کامل شود.
4) از منوی Build > Build Bundle(s) / APK(s) > Build APK(s) را انتخاب کنید.
5) APK آزمایشی در مسیر زیر ساخته می‌شود:
   app/build/outputs/apk/debug/app-debug.apk

ساخت نسخه قابل انتشار:
1) در Android Studio به Build > Generate Signed Bundle / APK بروید.
2) برای انتشار در Google Play گزینه Android App Bundle (AAB) را انتخاب کنید.
3) یک keystore اختصاصی بسازید و آن را در جای امن نگه دارید.
4) نسخه Release را بسازید و فایل AAB را در Play Console بارگذاری کنید.

مشخصات:
- نام: کلمه باز
- شناسه برنامه: com.kalamebaz.game
- حداقل اندروید: Android 6.0 (API 23)
- نسخه اولیه: 1.0

نکته مهم:
این فایل ZIP سورس پروژه Android Studio است، نه APK آماده نصب.
برای تولید APK/AAB باید پروژه با Android Studio و Android SDK ساخته و امضا شود.
پیش از انتشار عمومی، بازی را روی چند گوشی آزمایش و سیاست‌های فروشگاه مقصد را بررسی کنید.
