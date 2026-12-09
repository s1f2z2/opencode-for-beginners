# 🚀 دليل تثبيت وتشغيل OpenCode Terminal على Windows (للمبتدئين)

<div align="center">

[![License: MIT](https://img.shields.io/badge/License-MIT-emerald.svg)](https://opensource.org/licenses/MIT)
[![Node.js](https://img.shields.io/badge/Node.js-LTS%20Required-brightgreen?logo=node.js)](https://nodejs.org/)
[![OpenCode](https://img.shields.io/badge/OpenCode-CLI%20Tool-sky.svg)](https://opencode.ai/)
[![TailwindCSS](https://img.shields.io/badge/Tailwind-CSS-38bdf8?logo=tailwind-css)](https://tailwindcss.com/)

**دليل تفاعلي مرئي مصمم خصيصاً للطلبة والمبتدئين الذين ليست لديهم خلفية تقنية سابقة في سطر الأوامر (Terminal/CMD).**

[🌐 معاينة النسخة الحية (Live Demo)](#-كيفية-تفعيل-الموقع-مباشرة-عبر-github-pages) • [📖 المميزات](#-مميزات-هذا-الدليل) • [⚡ خطوات التثبيت السريعة](#-ملخص-خطوات-التثبيت-السريعة)

</div>

---

## 📌 عن المشروع

يواجه العديد من طلبة الجامعات والمبتدئين صعوبة في التعامل مع أدوات الذكاء الاصطناعي التي تعمل عبر سطر الأوامر (CLI Agents). تم تصميم هذا الدليل المستقل (Single-File Web App) لتبسيط الخطوات إلى أقصى حد بأسلوب **Explain Like I'm 5**:
1. تنزيل وتثبيت بيئة تشغيل **Node.js** عبر حزمة `.msi`.
2. تثبيت أداة **OpenCode CLI** بنقرة واحدة عبر `npm`.
3. تطبيق **قاعدة العزل الأمني (Workspace Isolation)** عبر فتح مجلد نظيف واستدعاء `cmd` من شريط المسار لمنع الأداة من التعديل على الملفات الشخصية.
4. تبسيط مفهوم النماذج اللغوية (Flagship vs Fast Models) والبدائل المحلية المجانية مثل **Ollama**.

---

## ✨ مميزات هذا الدليل

- **خطوط كبيرة وقراءة مريحة:** أحجام خطوط ومسافات مناسبة للعرض على أجهزة العرض (Data Show) وشاشات الحواسيب.
- **تفاعلي بالكامل وبدون إنترنت:** يحتوي على أزرار نسخ للأوامر بنقرة واحدة مع تغذية بصرية (`✓ تم النسخ`).
- **تصدير سهل:** زر مدمج لتحميل ملف الـ HTML كاملاً، وزر للطباعة أو الحفظ ككتيب `PDF` منسق.
- **صفر تبعيات خارجية معقدة:** صفحة واحدة تعمل فورياً على أي متصفح بمجرد النقر عليها.

---

## ⚡ ملخص خطوات التثبيت السريعة

| الخطوة | الإجراء | الأمر / الإجراء في الويندوز |
| :--- | :--- | :--- |
| **01** | تنزيل Node.js | الدخول إلى [nodejs.org/en/download](https://nodejs.org/en/download) والضغط على **Windows Installer (.msi)** ثم التثبيت الافتراضي. |
| **02** | تثبيت OpenCode | فتح `CMD` ولصق الأمر: `npm install -g @opencode/cli` والانتظار حتى ينتهي. |
| **03** | إنشاء مجلد معزول | عمل مجلد جديد على سطح المكتب (مثلاً `my-project`) والدخول إليه. |
| **04** | فتح الطرفية داخل المجلد | الضغط على شريط العنوان (Path Bar) في الأعلى وكتابة `cmd` ثم الضغط على `Enter`. |
| **05** | تشغيل الأداة | كتابة `opencode` داخل الشاشة السوداء والضغط على `Enter`. |

---

## 💻 كيفية التشغيل محلياً (Local Setup)

لا تحتاج إلى تثبيت أي مكتبات أو خوادم لتشغيل هذا الدليل:

1. استنسخ المستودع (أو حمّله بصيغة ZIP):
   ```bash
   git clone https://github.com/YOUR_USERNAME/opencode-windows-guide.git
   ```
2. ادخل إلى المجلد:
   ```bash
   cd opencode-windows-guide
   ```
3. افتح ملف `index.html` في أي متصفح (Chrome, Edge, Firefox, Brave) بالنقر المزدوج عليه.

---

## 🌐 كيفية تفعيل الموقع مباشرة عبر GitHub Pages

لإعطاء طلبتك رابطاً مباشراً يتصفحونه من هواتفهم أو حواسيبهم دون تحميل أي ملفات:

1. ارفع المشروع إلى مستودعك على GitHub.
2. اذهب إلى تبويب **Settings** في المستودع.
3. من القائمة الجانبية، اختر **Pages**.
4. تحت قسم **Build and deployment**:
   - **Source:** اختر `Deploy from a branch`.
   - **Branch:** اختر `main` واجعل المجلد `/ (root)`.
5. اضغط **Save**، وخلال دقيقة سيعطيك GitHub رابطاً حياً مثل:  
   `https://YOUR_USERNAME.github.io/opencode-windows-guide/`

---

## 🛠️ التقنيات المستخدمة

- **HTML5 & Vanilla JavaScript**
- **Tailwind CSS (CDN)** — تصميم متجاوب بنظام الألوان الداكن (Dark Obsidian Theme).
- **Lucide Icons** — أيقونات عصرية وخفيفة.
- **Google Fonts** — خطوط `Tajawal` للعربية، و `JetBrains Mono` للأكواد البرمجية.

---

## 📄 الترخيص (License)

هذا المشروع متاح مجاناً كعمل مفتوح المصدر تحت رخصة **[MIT License](LICENSE)**. يمكنك استخدامه، تعديله، وإعادة نشره للأغراض التعليمية والأكاديمية بكل حرية.
