# MonoAI — Android APK Project

پروژه کامل اندروید **MonoAI** (نسخه بومی WebView با پشتیبانی کامل از تم مشکی سوخته و خاکستری شیشه‌ای، آپلود فایل، میکروفون، ذخیره محلی و اتصال مستقیم به تمام پروایدرهای API از جمله Google AI، OpenAI، DeepSeek، OpenRouter، Groq، Anthropic، xAI، Bionic و Ollama).

---

## روش ۱: خروجی گرفتن APK با Android Studio (روی سیستم شخصی)

1. فایل ZIP را Extract کنید.
2. برنامه **Android Studio** را باز کنید و پوشه `MonoAI-Android` را از طریق **Open** انتخاب کنید.
3. صبر کنید Gradle Sync تمام شود.
4. از منوی بالا مسیر زیر را بزنید:
   `Build → Build Bundle(s) / APK(s) → Build APK(s)`
5. فایل نهایی در مسیر زیر ساخته می‌شود:
   `app/build/outputs/apk/debug/app-debug.apk`

---

## روش ۲: خروجی گرفتن خودکار APK بدون نصب Android Studio (با GitHub Actions)

1. یک ریپازیتوری جدید (عمومی یا خصوصی) در GitHub بسازید.
2. محتویات داخل پوشه `MonoAI-Android` (شامل پوشه مخفی `.github`) را در آن آپلود یا Push کنید.
3. به تب **Actions** در ریپازیتوری بروید و روی ورک‌فلو **Build MonoAI APK** کلیک کنید (یا دکمه **Run workflow** را بزنید).
4. پس از حدود ۲ دقیقه، در بخش **Artifacts** فایل آماده **`MonoAI-APK`** (شامل `MonoAI.apk`) را دانلود و روی گوشی نصب کنید.

---

## جایگزینی یا آپدیت فایل HTML
اگر نسخه جدیدتری از `monoai.html` دارید، کافی است آن را جایگزین فایل زیر کنید و دوباره خروجی APK بگیرید:
```
app/src/main/assets/monoai.html
```
