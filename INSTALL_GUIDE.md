# دليل تثبيت تطبيق منصور بن نونة للأسفار

## طريقة 1: تثبيت مباشر من المتصفح (PWA) ✅ الأسهل

### على هاتف أندرويد:
1. افتح ملف `index.html` في متصفح Chrome
2. ستظهر لافتة "ثبّت التطبيق" أسفل الشاشة → اضغط **تثبيت**
3. أو اضغط قائمة Chrome (⋮) → "إضافة إلى الشاشة الرئيسية"
4. التطبيق يظهر على الشاشة الرئيسية بأيقونة مستقلة ✅
5. يعمل بدون إنترنت بعد التثبيت ✅

### على iPhone:
1. افتح `index.html` في Safari
2. اضغط زر المشاركة (□↑) → "إضافة إلى الشاشة الرئيسية"
3. اضغط "إضافة" ✅

---

## طريقة 2: بناء APK باستخدام PWABuilder (مجاني)

### الخطوات:
1. ارفع محتويات المجلد على أي استضافة (GitHub Pages مجاني)
2. اذهب إلى: https://www.pwabuilder.com
3. أدخل رابط موقعك → اضغط **Build My PWA**
4. اختر **Android** → تحميل APK ✅

---

## طريقة 3: بناء APK باستخدام Bubblewrap (Google)

```bash
# تثبيت المتطلبات
npm install -g @bubblewrap/cli

# بناء APK
bubblewrap init --manifest=https://your-site.com/manifest.json
bubblewrap build
```

---

## طريقة 4: رفع على GitHub Pages (مجاني وسريع)

1. أنشئ حساب على https://github.com
2. أنشئ repository جديد
3. ارفع جميع ملفات المجلد
4. اذهب Settings → Pages → اختر main branch
5. الموقع يصبح متاحاً على: `https://username.github.io/mansour-app`
6. شارك الرابط مع العملاء — يثبّتونه كتطبيق! ✅

---

## محتويات المجلد

```
mansour-app/
├── index.html      ← التطبيق الرئيسي
├── manifest.json   ← إعدادات PWA
├── sw.js           ← Service Worker (وضع أوفلاين)
├── icons/          ← أيقونات التطبيق بجميع الأحجام
│   ├── icon-72.png
│   ├── icon-96.png
│   ├── icon-128.png
│   ├── icon-144.png
│   ├── icon-152.png
│   ├── icon-192.png
│   ├── icon-384.png
│   └── icon-512.png
└── INSTALL_GUIDE.md ← هذا الملف
```

---

## مميزات التطبيق

- ✅ يثبّت على الهاتف مثل أي تطبيق أندرويد
- ✅ يعمل بدون إنترنت (Offline Mode)
- ✅ أيقونة مستقلة على الشاشة الرئيسية
- ✅ شاشة تحميل مخصصة (Splash Screen)
- ✅ لا يحتاج Google Play Store
- ✅ تحديث تلقائي عند الاتصال بالإنترنت
- ✅ مساعد ذكي بالذكاء الاصطناعي
- ✅ لوحة تحكم مخفية (كلمة المرور: mansour2025)

---

## للدعم الفني
📞 0672 02 14 27
📧 benomans@gmail.com
