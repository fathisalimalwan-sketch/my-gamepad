# دليل بناء Android Virtual Gamepad على Android 11

هذه حزمة **المصدر المعدّل** لمشروع Android Virtual Gamepad، وليست ملف APK جاهزاً.

## مواصفات المشروع المستهدفة
- الهاتف المستهدف: TCL 20L / Android 11.
- يقرأ مدخلات يد التحكم من نظام Android، مع تعديلات لتحسين التعامل مع أجهزة PS3 وXbox.
- يستخدم Shizuku عند الحاجة إلى تشغيل المساعد بصلاحية Shell.
- لا يحتاج إلى استيراد PUBG أو COD Mobile، ولا يضيف ملف اللعبة إلى المشروع ولا يعدّل ملفاتها.

## تنبيه مهم قبل البناء
التعديلات الموجودة في هذه الحزمة لم تُثبت صحتها على يدك الفعلية أو داخل PUBG/COD. في آخر اختبار معروف، كان Shizuku متصلاً (UID 2000) وظهر جهاز الإدخال، لكن نافذة Input Test لم تكن تعرض ضغطات الأزرار. لذلك لا أستطيع أن أعدك بأن المشكلة حُلّت أو أن الألعاب ستتعرف على يد التحكم.

كذلك، عدم استيراد اللعبة أو تعديل ملفاتها لا يضمن عدم الحظر؛ قبول أجهزة الإدخال الافتراضية يعتمد على اللعبة وطريقة عملها.

## المتطلبات
- كمبيوتر يعمل بنظام Windows أو Linux أو macOS.
- Android Studio حديث.
- JDK 17.
- Android SDK Platform 34.
- Android NDK `26.3.11579264`.
- CMake `3.22.1`.

## طريقة إنشاء APK تجريبي
1. فك ضغط الملف.
2. افتح Android Studio واختر **Open**.
3. اختر المجلد `AndroidVirtualGamepad-main` (المجلد الذي يحتوي `settings.gradle.kts`).
4. انتظر اكتمال Gradle Sync وثبّت أي مكونات SDK/NDK/CMake يطلبها Android Studio.
5. من قائمة **Build** اختر **Build Bundle(s) / APK(s) → Build APK(s)**.
6. عند نجاح البناء، سيظهر خيار **Locate** للوصول إلى APK. غالباً يكون في:
   `app/build/outputs/apk/debug/app-debug.apk`

## ملاحظات
- المشروع يستخدم Gradle 8.6 وفق `gradle/wrapper/gradle-wrapper.properties`.
- إذا لم يتوفر Gradle Wrapper في بيئتك، افتح المشروع عبر Android Studio ودعه يهيئ Gradle، أو استخدم Gradle 8.6.
- لا تفعّل Accessibility mode إلا إذا كنت تحتاجه وتفهم صلاحياته؛ البناء الافتراضي لا يضم خدمة Accessibility.
- بعد التثبيت، اختبر أولاً في شاشة تشخيص التطبيق ونافذة Input Test قبل تجربة أي لعبة.
