# 🃏 Diablo7Card v4.0

لعبة UNO أونلاين كاملة — HTML + Supabase + Vercel

## 📁 هيكل المشروع (3 ملفات بس!)
```
diablo7card/
├── index.html          ← اللعبة كلها
├── vercel.json         ← إعدادات Vercel
└── README.md           ← هذا الملف
```

---

## 🚀 خطوات الرفع (15 دقيقة)

### الخطوة 1 — أنشئ مشروع Supabase
1. روح **[supabase.com](https://supabase.com)** → Sign Up مجاني
2. **New Project** → اختار اسم (مثلاً `diablo7card`) → اختار region قريب → Create
3. استنى نص دقيقة لحد ما يتجهز

### الخطوة 2 — شغّل الـ SQL
1. من القائمة الجانبية: **SQL Editor** → **New Query**
2. الصق محتوى ملف `supabase_setup.sql` بالكامل
3. اضغط **Run** ✅

### الخطوة 3 — احضر مفاتيح Supabase
1. من القائمة: **Settings** → **API**
2. انسخ:
   - **Project URL** (مثلاً `https://xxxx.supabase.co`)
   - **anon / public key** (المفتاح الطويل)

### الخطوة 4 — حط المفاتيح في index.html
ابحث عن هذا السطر في `index.html`:
```javascript
const SUPA_URL = 'https://xxxxxxxxxxxxxxxxxxxx.supabase.co';
const SUPA_KEY = 'eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.YOUR_ANON_KEY';
```
واستبدله بمفاتيحك الحقيقية.

### الخطوة 5 — ارفع على GitHub
```
1. github.com → New Repository → اسمه: diablo7card → Public → Create
2. ارفع الـ 3 ملفات:
   - index.html
   - vercel.json
   - README.md
```

### الخطوة 6 — اربط بـ Vercel
```
1. vercel.com → Log in with GitHub
2. New Project → Import → اختار repo "diablo7card"
3. Framework Preset: Other
4. اضغط Deploy ✅
```

**بعد دقيقتين — اللعبة شغالة على النت! 🎮🔥**

---

## ✅ اختبار الأونلاين
1. افتح اللينك على جهازين مختلفين (أو متصفحين)
2. سجل حسابين مختلفين
3. الأول: اضغط 🌐 أونلاين → إنشاء غرفة
4. التاني: اضغط 🌐 أونلاين → تحديث → انضم للغرفة
5. يلا نلعب! 🃏

---

## 🔧 مشاكل شائعة

| المشكلة | الحل |
|---------|------|
| "Supabase غير مُعد" | تأكد من SUPA_URL و SUPA_KEY صح |
| الغرف مش بتظهر | شغّل الـ SQL من جديد |
| الـ Realtime مش شغال | تأكد إن Realtime enabled في Supabase → Database → Replication |
