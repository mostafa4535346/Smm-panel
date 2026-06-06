# Mostafa Services — SMM Panel

## الملفات

```
smm-panel/
├── index.html                        ← الـ frontend كامل
├── netlify.toml                      ← إعدادات Netlify
├── netlify/
│   └── functions/
│       └── smm-proxy.js              ← الـ backend (Netlify Function)
```

## خطوات الـ Deploy على Netlify

### 1. ارفع الملفات على GitHub
```bash
git init
git add .
git commit -m "first commit"
git remote add origin https://github.com/YOUR_USERNAME/smm-panel.git
git push -u origin main
```

### 2. اربط GitHub بـ Netlify
- اذهب على netlify.com
- New site from Git
- اختار الـ repo

### 3. ضع الـ Environment Variables في Netlify
- Site settings → Environment variables
- أضف:
  - `SMM_KEY` = الـ API key بتاعك من mtsfoollo

### 4. أول مستخدم (الأدمن)
- اسجل حساب عادي
- اذهب على Supabase → Table Editor → profiles
- غير `is_admin` لـ `true` لحسابك

### 5. مزامنة الخدمات
- سجل دخول كأدمن
- اذهب لـ "لوحة الأدمن" → "مزامنة الخدمات"
- اضغط "مزامنة الآن"

## Supabase Info
- URL: https://fbscpvksofmcthvsiugn.supabase.co
- Project: mostafa-services
