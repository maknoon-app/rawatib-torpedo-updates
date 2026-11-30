# rawatib-torpedo-updates

تحديثات طبقة الويب لتطبيق «رواتب توربيدو» (Android).

التطبيق بيسحب من هنا نسخة الواجهة الجديدة:

- `version.json` — رقم النسخة ومعلوماتها.
- `bundle.html` — ملف الواجهة الكامل (HTML + CSS + JS + الخطوط) في ملف واحد.

التحقق: التطبيق بيقرأ `version.json` ويقارن `version` بالنسخة المثبتة جواه، ولو لقى أحدث بينزّل `bundle.html` ويحفظه ويستخدمه من المرة الجديدة. لو الملفات مش موجودة، التطبيق بيعتبر إنه على أحدث إصدار.

روابط مباشرة:

- https://raw.githubusercontent.com/maknoon-app/rawatib-torpedo-updates/main/version.json
- https://raw.githubusercontent.com/maknoon-app/rawatib-torpedo-updates/main/bundle.html
