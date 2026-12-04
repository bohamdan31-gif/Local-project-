Daily Checklist V3 — نسخة اختبار iPad PWA
تاريخ التجهيز: 4 ديسمبر 2026

الهدف
=====
هذه نسخة اختبار قبل استبدال V2. زر Download PDF لا يستخدم window.print().
ينشئ التطبيق ملف PDF فعلياً داخل الجهاز، حتى بدون إنترنت، ثم يفتح Share Sheet لاختيار Save to Files.

ما تم الحفاظ عليه
=================
- نفس تصميم الواجهة ومعاينة التقرير.
- بيانات المناوبة والتاريخ وShift In-Charge والحالة والملاحظات والتوقيع.
- Export CSV (Excel).
- Backup JSON وRestore JSON.
- كلمة مرور Setup & Ranges.
- نفس مفاتيح localStorage؛ لم يتم تغيير بنية البيانات أو مفاتيح التخزين.
- Safe Area والشريط العلوي وإعدادات PWA.

ملفات V3
========
index.html
sw.js
manifest.json
pdf-lib.min.js      (محرك PDF محلي؛ ضروري للعمل بدون إنترنت)
icon-192.png
icon-512.png
apple-touch-icon.png
README-V3-TEST-AR.txt
THIRD-PARTY-NOTICES.txt

طريقة الاختبار الآمنة قبل استبدال V2
=====================================
1) لا تحذف V2 ولا أيقونته من iPad.
2) أنشئ Repository أو مسار GitHub Pages منفصلاً للاختبار، مثلاً daily-checklist-v3-test.
3) ارفع كل الملفات أعلاه إلى المستوى الرئيسي، ولا ترفع ملف ZIP نفسه.
4) افتح رابط V3 في Safari مرة واحدة وأضفه إلى Home Screen مع Open as Web App = ON.
5) داخل V3 استخدم Restore JSON لاستيراد نسخة احتياطية تجريبية من V2.
6) افتح Data Hub & Compare ثم View / PDF ثم Download PDF.
7) في Share Sheet اختر Save to Files. افتح الملف من تطبيق Files وتأكد من الصفحات والتوقيع.
8) افصل Wi-Fi بالكامل، أغلق V3، افتحه من الأيقونة، وكرر Download PDF.

ملاحظات مهمة
=============
- أول فتح بعد الرفع يجب أن يكون مع الإنترنت حتى يخزن Service Worker جميع الملفات، ومنها pdf-lib.min.js.
- عند الاختبار على رابط منفصل، بيانات localStorage منفصلة عن V2؛ استخدم Restore JSON للاختبار.
- لا تستبدل V2 قبل نجاح قائمة الاختبار أدناه.

قائمة التحقق
============
[ ] الواجهة والشريط العلوي طبيعيان.
[ ] Setup & Ranges يطلب كلمة المرور.
[ ] Restore JSON يعمل وتظهر المناوبات.
[ ] CSV يعمل.
[ ] Download PDF ينشئ ملفاً بامتداد .pdf.
[ ] PDF يحتوي Shift وShift In-Charge والتاريخ/الوقت وجميع الأقسام والملاحظات.
[ ] التوقيع ظاهر في PDF عند وجوده.
[ ] Save to Files يعمل من Share Sheet.
[ ] العملية تعمل بعد فصل الإنترنت وإعادة فتح التطبيق.
