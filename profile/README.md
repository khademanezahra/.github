<div align="center">

# مجمع جهانی خادمان حضرت زهرا (س)
### سامانه یکپارچه مدیریت شبکه خدمت

**«خدمت در غربت» — حرم بی‌نشان خدمت**

<br/>

*A unified service-network management platform — connecting servants, organizations, and resources to real, validated social needs, with transparency at its core.*

<br/>

![Django](https://img.shields.io/badge/Backend-Django%205%20%2B%20DRF-092E20?logo=django&logoColor=white)
![Next.js](https://img.shields.io/badge/Admin-Next.js%2015-000000?logo=nextdotjs&logoColor=white)
![OpenAPI](https://img.shields.io/badge/API%20Contract-OpenAPI%203%20%2F%20Swagger-6BA539?logo=openapiinitiative&logoColor=white)
![openapi--ts](https://img.shields.io/badge/Client-openapi--ts%20(generated)-3178C6?logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/DB-PostgreSQL%2016%20%2B%20PostGIS-4169E1?logo=postgresql&logoColor=white)
![License](https://img.shields.io/badge/Status-MVP%20in%20development-orange)

</div>

---

## 🕊 درباره پروژه

این پلتفرم فراتر از یک «سایت معرفی و ثبت‌نام» است؛ هدف آن ساخت **سامانه یکپارچه مدیریت شبکه خدمت** است که زنجیره کامل خدمت اجتماعی را پوشش می‌دهد:

```
ثبت ظرفیت ← ثبت مسئله ← اعتبارسنجی ← اولویت‌بندی ← تطبیق خادم و سازمان
← طراحی خدمت/پروژه ← تأمین منابع ← اجرا ← ثبت نتیجه ← ارزیابی اثر ← گزارش شفاف
```

یک **هستهٔ مشترک** با چهار محیط اصلی:

| محیط | توضیح |
|---|---|
| 🌐 وب‌سایت عمومی | معرفی، اعتمادسازی، جذب مشارکت و ثبت مسئله مردمی |
| 👤 پنل خادمان، حامیان و سازمان‌ها | پروفایل، کارت دیجیتال خادمی، بانک ظرفیت |
| 🧭 سامانه مدیریت خدمت و پروژه | پرونده‌ها، پروژه‌ها، پویش‌ها، عملیات |
| 🛡 پنل مدیریت، شفافیت و حکمرانی | داشبوردها، گزارش‌ها، شکایات و سوت‌زنی |

---

## 📦 مخزن‌ها (Repositories)

| مخزن | نقش | فناوری |
|---|---|---|
| **`khadem-backend`** | API مرکزی، منطق دامنه، احراز هویت و RBAC | Django 5 · DRF · drf-spectacular · Celery · PostGIS |
| **`khadem-admin`** | پنل ادمین (مدیریت پرونده، پروژه، پویش، محتوا، شکایات) | Next.js 15 · TypeScript · TanStack Query · shadcn/ui |
| **`khadem-web`** | وب‌سایت عمومی مجمع | Next.js (فاز بعد) |
| **`khadem-contracts`** | آرشیو نسخه‌های `schema.yaml` (قرارداد OpenAPI) و changelog | OpenAPI 3 |

---

## 🔗 معماری قرارداد‌محور API

**Schema منبع حقیقت است.** هیچ endpoint ای در فرانت دست‌نویس نمی‌شود:

```
Django + drf-spectacular  ──►  /api/schema/ (OpenAPI 3)  +  /api/docs/ (Swagger UI)
                                        │
                                        ▼
                        @hey-api/openapi-ts  (npm run generate:api)
                                        │
                                        ▼
        types.gen.ts  +  sdk.gen.ts  +  TanStack Query hooks  (کلاینت کاملاً تولیدی)
```

- بک‌اند: `spectacular --validate --fail-on-warn` در CI — schema همیشه تمیز و کامل.
- فرانت: تولید کلاینت در `prebuild` — هر تغییر breaking در API = **خطای TypeScript در compile-time**، نه باگ در production.
- مستندات زندهٔ API: **Swagger UI** روی `/api/docs/` و ReDoc روی `/api/redoc/`.

---

## 🧱 ماژول‌های نسخهٔ اول (MVP)

- ✅ ثبت‌نام و احراز مرحله‌ای خادمان (OTP + سطوح احراز ۰ تا ۴)
- ✅ پروفایل جامع و **کارت دیجیتال خادمی** با استعلام عمومی
- ✅ بانک سازمان‌ها و ظرفیت‌ها
- ✅ ثبت مسئله مردمی با **کد پیگیری** و پروندهٔ اولیه (ماشین وضعیت کامل)
- ✅ پروژه‌ها + گزارش‌های پیشرفت دوره‌ای
- ✅ پویش‌ها و مشارکت (هر پویش متصل به یک پروژهٔ مشخص)
- ✅ اخبار و روایت با گردش تأیید و دعوت به اقدام
- ✅ داشبورد **شفافیت** عمومی (منابع، مصارف، پروژه‌ها)
- ✅ شکایات و سوت‌زنی با رسیدگی مستقل و امکان ثبت ناشناس
- ✅ نقش‌ها و دسترسی‌های جغرافیایی/پروژه‌ای/زمان‌دار + audit log

---

## 🛠 اصول مهندسی

| اصل | یعنی |
|---|---|
| 🔒 **حریم خصوصی و کرامت** | دسترسی محدود، ثبت‌شده و زمان‌دار به پرونده‌های حساس؛ عدم افشای اطلاعات در استعلام‌های عمومی |
| 📖 **شفافیت پیش‌فرض** | هر منبع به حامی، پروژه، مصرف و نتیجه متصل است |
| 🧾 **رد‌پای کامل** | تاریخچهٔ تغییرات روی همهٔ موجودیت‌های حساس (django-simple-history) |
| 🌍 **آمادهٔ چندزبانگی** | fa / en / ar در مدل داده از روز اول |
| 📱 **موبایل و اینترنت ضعیف** | طراحی سبک، skeleton، retry و آپلود مقاوم |
| ♿ **دسترس‌پذیری** | سازگاری با فناوری‌های کمکی، کنتراست AA |

---

## 🤝 مشارکت

1. Issue بردارید یا مسئله/پیشنهاد جدید ثبت کنید.
2. برنچ از `develop` → قرارداد نام: `feat/…`, `fix/…`.
3. قبل از PR: تست‌ها سبز + (بک‌اند) `spectacular --fail-on-warn` + (فرانت) `generate:api && tsc --noEmit`.
4. PR با توضیح فارسی و ارجاع به Issue.

> 🐞 گزارش آسیب‌پذیری امنیتی: لطفاً **به‌صورت خصوصی** از طریق Security Advisory همین سازمان اطلاع دهید، نه Issue عمومی.

---

<div align="center">

**پشت صحنه‌ای کامل، ظاهری ساده.**
زنجیرهٔ «ظرفیت، مسئله، پروژه، منبع، عملیات، نتیجه و شفافیت» — در خدمت مردم.

</div>
