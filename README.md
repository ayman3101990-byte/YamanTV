# Yaman TV

تطبيق Yaman TV (حزمة `pp.ua.yamanclean`) — نسخة 0.3.0 مبنية فوق سورس 0.2.9 مع كتالوج يمان الموحّد.

- الكتالوج المدمج: `src/main/assets/yaman-tv-catalog.json` — 1029 قناة، حتى 8 سيرفرات لكل قناة مرتبة (الأسرع/الأخف أولاً)، تصنيف بالفئة/النوع والدولة والشركة/الشبكة، وقنوات أنيس المشفّرة بـClearKey.
- المصادر: Drama Live + Sinbad + PITA TV + روابط Yaman FM الحالية + قنوات أنيس المشفّرة فقط.
- التطبيق: Java + media3 (ExoPlayer HLS/DASH + ClearKey) + Cast، RTL، بحث، مفضلة، آخر مشاهدة، ثلاث نوافذ تصنيف (أقسام/دول/شركات)، تبديل تلقائي للسيرفر عند الفشل.
- البناء: `./gradlew assembleRelease` مع JDK 17 وAndroid SDK 35 (التوقيع من متغيرات YTV_KEYSTORE/YTV_PASS_FILE/YTV_ALIAS).
- `source-0.3.0.tar.gz` نسخة مضغوطة من السورس داخل المستودع.

تنزيل/أرشيف: مجلد الإصدار على Google Drive «Yaman TV» ← «0.3.0».
