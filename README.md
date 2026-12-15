# کلاس مجازی

کلاس آنلاین فارسی با ویدیو، صدا، چت، وایت‌بورد، نظرسنجی و افکت‌های تصویری.

## معماری استقرار

این پروژه از دو بخش تشکیل شده است:

- **Frontend روی Vercel:** React + Vite؛ فایل‌های استاتیک و رابط کاربری.
- **Realtime/API روی Render یا یک Node.js host دائمی:** Express + WebSocket؛ سیگنالینگ WebRTC، وضعیت اتاق‌ها و حضور کاربران.

ویدیو و صدا مستقیماً بین مرورگرهای شرکت‌کنندگان با WebRTC منتقل می‌شود؛ سرور فقط signaling و رویدادهای کلاس را مدیریت می‌کند.

> نکته: Vercel از اکتبر ۲۰۲۶ WebSocket را در Functions پشتیبانی عمومی می‌کند ([مستندات رسمی](https://vercel.com/docs/functions/websockets))، اما این پروژه وضعیت اتاق و ارتباطات هر شرکت‌کننده را در یک سرور Node.js مشترک نگه می‌دارد. برای اجرای همین معماری روی چند Function توزیع‌شده باید state و fan-out به Redis/سرویس realtime خارجی منتقل شود. در این نسخه، بک‌اند realtime روی یک سرویس Node.js پایدار باقی می‌ماند تا رفتار اتاق‌ها و سیگنالینگ قابل اتکا باشد.

## اجرای محلی

```bash
npm install
npm run dev        # http://localhost:3000
npm test
```

## استقرار بک‌اند (Render)

۱. ریپو را در GitHub قرار دهید.
۲. در [Render](https://render.com) از مسیر **New → Blueprint** ریپو را متصل کنید تا `render.yaml` خوانده شود.
۳. پس از ساخت سرویس، آدرس آن را یادداشت کنید؛ نمونه: `https://your-classroom-api.onrender.com`.

متغیرهای محیطی بک‌اند:

| متغیر | مقدار |
|---|---|
| `NODE_ENV` | `production` |
| `CORS_ORIGINS` | آدرس دامنه Vercel؛ چند دامنه با کاما جدا شوند |
| `TURN_URLS` | آدرس‌های TURN در صورت استفاده |
| `TURN_USERNAME` | نام کاربری TURN |
| `TURN_CREDENTIAL` | رمز TURN |
| `STUN_URLS` | اختیاری؛ آدرس‌های STUN با کاما جدا شوند |

`CORS_ORIGINS` را پس از ساخت دامنه Vercel تنظیم کنید. برای استفاده از Preview Deploymentها، origin دقیق هر دامنه‌ی Preview را نیز به فهرست مجاز اضافه کنید.

## استقرار فرانت‌اند (Vercel)

۱. در [Vercel](https://vercel.com) گزینه **Add New → Project** را بزنید و همان ریپوی GitHub را Import کنید.
۲. Root Directory را ریشه‌ی پروژه بگذارید. فایل `vercel.json` تنظیمات Vite را مشخص کرده است:
   - Framework: Vite
   - Build Command: `npm run build`
   - Output Directory: `dist`
۳. در **Project → Settings → Environment Variables** متغیر زیر را برای Production (و در صورت نیاز Preview) اضافه کنید:

| متغیر | مقدار |
|---|---|
| `VITE_BACKEND_URL` | آدرس کامل بک‌اند Render، مثل `https://your-classroom-api.onrender.com` |

۴. Deploy کنید. بعد از هر تغییر در Environment Variables باید یک Deployment جدید انجام شود تا مقدار در build فرانت‌اند قرار بگیرد.
۵. دامنه‌ی نهایی Vercel را در `CORS_ORIGINS` سرویس Render وارد کنید.

**مهم:** `VITE_BACKEND_URL` متغیر عمومی فرانت‌اند است و نباید رمز یا کلید محرمانه در آن قرار دهید. رمزهای TURN فقط در متغیرهای محیطی بک‌اند قرار می‌گیرند.

## استقرار یک‌پارچه فقط روی Render (جایگزین)

اگر نمی‌خواهید دو سرویس داشته باشید، می‌توانید فقط Blueprint موجود را در Render منتشر کنید. در این حالت بک‌اند و خروجی Vite از یک دامنه سرو می‌شوند و نیازی به `VITE_BACKEND_URL` یا تنظیم CORS بین دو دامنه نیست.

## TURN برای اتصال پایدار ویدیو

بدون TURN، بعضی کاربران پشت NAT یا شبکه‌های محدود به هم وصل نمی‌شوند. یک سرویس TURN تهیه کنید و متغیرهای `TURN_URLS`، `TURN_USERNAME` و `TURN_CREDENTIAL` را در بک‌اند تنظیم کنید. رمز TURN فقط روی سرور می‌ماند و از مسیر `/api/ice` به مرورگر داده می‌شود.

## افکت‌های تصویر

- مدل و فایل‌های wasm مربوط به MediaPipe هنگام `npm install` با اسکریپت `postinstall` به `public/mediapipe` کپی می‌شوند.
- محو پس‌زمینه، پس‌زمینه‌های مجازی، فیلترها، نور استودیو و انیمیشن‌ها روی canvas اعمال می‌شوند.
- افکت‌ها فقط هنگام فعال بودن مصرف CPU دارند.

## محدودیت‌های فعلی

- وضعیت اتاق‌ها در حافظه‌ی سرور realtime نگهداری می‌شود؛ با ری‌استارت بک‌اند، اتاق‌های فعال و پیام‌های ذخیره‌نشده پاک می‌شوند.
- برای مقیاس‌پذیری چند نمونه‌ای بک‌اند یا نگهداری دائمی تاریخچه، باید state اتاق‌ها به دیتابیس/Redis منتقل شود.
- فونت‌ها از npm (`@fontsource`) می‌آیند و درخواست مستقیمی به Google Fonts ارسال نمی‌شود.

## Docker

```bash
docker build -t virtual-classroom .
docker run -p 3000:3000 virtual-classroom
```
