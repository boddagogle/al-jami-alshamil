<div align="center">

# الجامع الشامل

**تطبيق إسلامي متكامل لنظام Android**

القرآن الكريم · مواقيت الصلاة · الأذكار · الحديث · القبلة · المجتمع

[![Release](https://img.shields.io/github/v/release/boddagogle/al-jami-alshamil?label=%D8%A2%D8%AE%D8%B1%20%D8%A5%D8%B5%D8%AF%D8%A7%D8%B1)](https://github.com/boddagogle/al-jami-alshamil/releases/latest)
[![Platform](https://img.shields.io/badge/platform-Android-3DDC84)](https://github.com/boddagogle/al-jami-alshamil/releases/latest)
[![Flutter](https://img.shields.io/badge/built%20with-Flutter-02569B)](https://flutter.dev)

[**⬇ تحميل آخر إصدار**](https://github.com/boddagogle/al-jami-alshamil/releases/latest)

</div>

---

## نبذة

«الجامع الشامل» تطبيق إسلامي عربي بتصميم عصري يجمع احتياجات المسلم اليومية في مكان واحد، دون إعلانات مزعجة، ويعمل معظمه دون اتصال بالإنترنت. الواجهة تدعم الكتابة من اليمين إلى اليسار، وتتوفر بست لغات.

## المميزات

### القرآن الكريم
- مصحف كامل من 604 صفحة بنص تنزيل (tanzil.net)، مع اختيار الخط والثيم والإطار والوضع الليلي.
- بحث في جميع الآيات، وعند اختيار نتيجة يفتح المصحف على الآية مظللة.
- التفسير الميسر والاستماع إلى الآية من نافذة الآية.
- فهرس السور والأجزاء، وحفظ آخر صفحة قُرئت.
- الصوتيات وقراءات متعددة، وخطة ختمة شخصية، وقرآن للأطفال.

### الصلاة والقبلة
- مواقيت الصلاة بحسب الموقع، مع اختيار طريقة الحساب والمذهب.
- أذان وتنبيهات قابلة للضبط، ومؤذنون متعددون وصوت مخصص.
- بوصلة القبلة، وجدول مواقيت، وتتبّع أداء الصلوات.
- خريطة حيّة للأذان حول العالم، وصلاة المسافر في الطيران.
- البحث عن المساجد القريبة.

### الأذكار والحديث
- أذكار الصباح والمساء وما بعد الصلاة مع تذكيرات، ومسبحة إلكترونية.
- حصن المسلم، والأسماء الحسنى.
- البحث في الحديث الشريف مع الحكم والراوي والمصدر.

### رمضان والمناسبات
- شاشة رمضان، وتقويم هجري مع المناسبات، والصدقة.

### مجتمع الجامع الشامل
- منشورات وصور وريلز بمراجعة من الإدارة قبل النشر.
- تسجيل الدخول، والإبلاغ عن المحتوى المخالف.
- قسم «الزواج الصالح» بلوحة إدارة مستقلة.

### اللغات
العربية · English · Bahasa Indonesia · Türkçe · اردو · Français

يختار التطبيق لغة الجهاز تلقائياً، ويمكن تغييرها من الإعدادات. نصوص القرآن والتفسير والحديث والأذكار والأسماء الحسنى تبقى بالعربية.

## التثبيت

1. افتح صفحة [الإصدارات](https://github.com/boddagogle/al-jami-alshamil/releases/latest).
2. نزّل ملف `app-release.apk`.
3. ثبّته على جهازك (قد يطلب منك السماح بالتثبيت من مصدر غير معروف).

**المتطلبات:** Android 5.0 أو أحدث.

**التحديث:** يتحقق التطبيق من الإصدارات الجديدة ويعرض التحديث من داخله، أو نزّل الملف الجديد وثبّته فوق النسخة الحالية دون فقدان بياناتك.

## البناء من المصدر

المتطلبات: [Flutter](https://docs.flutter.dev/get-started/install) (Dart 3.3 أو أحدث) وAndroid SDK.

```bash
git clone https://github.com/boddagogle/al-jami-alshamil.git
cd al-jami-alshamil
flutter pub get
flutter build apk --release
```

الملف الناتج: `build/app/outputs/flutter-apk/app-release.apk`

> ميزات المجتمع وتسجيل الدخول تحتاج إعداد مشروع Firebase خاص بك (ملف `google-services.json` وقواعد Firestore).

## التقنيات

- **Flutter** و**Material 3** مع واجهة RTL كاملة.
- **Firebase** (Auth وFirestore) للمجتمع والمصادقة.
- حزمة `adhan` لحساب المواقيت، و`flutter_local_notifications` و`workmanager` للإشعارات.
- نظام ترجمة مدمج بقواميس JSON لكل لغة.

## هيكل المشروع

```
lib/
├── core/        الثيم والتخزين والأدوات العامة
├── data/        بيانات القرآن والأذكار وغيرها
├── l10n/        نظام الترجمة واختيار اللغة
├── screens/     شاشات التطبيق
├── community/   المجتمع والريلز ولوحة الإدارة
├── marriage/    قسم الزواج الصالح
├── services/    الإشعارات والأذان والتحديثات
└── widgets/     مكوّنات واجهة مشتركة
assets/
├── i18n/        ملفات الترجمة
├── quran/       نص المصحف
└── audio/       الأصوات
```

## المساهمة

الملاحظات والاقتراحات مرحّب بها عبر [Issues](https://github.com/boddagogle/al-jami-alshamil/issues). عند الإبلاغ عن مشكلة اذكر إصدار التطبيق ونوع الجهاز وخطوات تكرار المشكلة.

لتصحيح أو إضافة ترجمة: عدّل الملف المناسب في `assets/i18n/` (المفتاح هو النص العربي، والقيمة هي الترجمة، مع الإبقاء على المتغيرات مثل `{0}` كما هي).

## الترخيص

جميع الحقوق محفوظة © الجامع الشامل. (عدّل هذا القسم حسب الترخيص الذي تختاره.)

---

<div align="center">

**English summary:** Al-Jami' Al-Shamil is a comprehensive Arabic Islamic app for Android — Quran mushaf with tafsir and search, prayer times and adhan, qibla, adhkar, hadith, community, and more — available in Arabic, English, Indonesian, Turkish, Urdu and French. Download the latest APK from [Releases](https://github.com/boddagogle/al-jami-alshamil/releases/latest).

</div>
