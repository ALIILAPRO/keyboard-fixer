# ⌨️ Keyboard Fixer

اگر کیبورد روی انگلیسی باشد و به قصد نوشتن «سلام دنیا!» تایپ کنید، حاصل `sghl nkdh!` می‌شود. Keyboard Fixer متن را بر اساس جای کلیدها به چیدمان موردنظر برمی‌گرداند. این پروژه یک مینی‌اپ ویندوز و یک افزونهٔ مرورگر دارد.

## 🖥️ مینی‌اپ ویندوز · نسخهٔ ۱.۵.۲

<p align="center">
  <img src="screenshots/desktop-converter.png" width="45%" alt="تب تبدیل متن با ورودی sghl nkdh! و خروجی سلام دنیا!" />
  <img src="screenshots/desktop-settings.png" width="45%" alt="تب تنظیمات با میانبرهای پیش‌فرض و چیدمان فارسی استاندارد" />
</p>

فایل `KeyboardFixer.exe` را روی ویندوز با ‎.NET Framework 4.6.1 یا جدیدتر اجرا کنید. برنامه کنار ساعت قابل دسترسی است.

<div align="center">
<table align="center" dir="rtl">
  <thead>
    <tr>
      <th align="right">کار</th>
      <th align="right">روش استفاده</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="right">باز کردن مبدل</td>
      <td align="right"><code dir="ltr">Ctrl + Alt + K</code> را بزنید و متن را تایپ یا جای‌گذاری کنید. خروجی هم‌زمان نمایش داده می‌شود.</td>
    </tr>
    <tr>
      <td align="right">اصلاح متن انتخاب‌شده</td>
      <td align="right">متن را در برنامهٔ مقصد انتخاب کنید و <code dir="ltr">Ctrl + Alt + J</code> را بزنید. متن اصلی و نتیجه در مبدل نمایش داده می‌شوند. در ویرایشگرهای سازگار، نتیجه جایگزین همان انتخاب می‌شود.</td>
    </tr>
    <tr>
      <td align="right">تبدیل فارسی به انگلیسی</td>
      <td align="right">روی دکمهٔ جهت تبدیل بزنید. جهت انتخابی برای پنجره و میانبر اصلاح یکسان است.</td>
    </tr>
    <tr>
      <td align="right">کپی نتیجه</td>
      <td align="right">روی «کپی متن» بزنید. در کادرهای فقط‌خواندنی نیز می‌توانید نتیجه را از مبدل بردارید.</td>
    </tr>
    <tr>
      <td align="right">تغییر میانبر یا چیدمان</td>
      <td align="right">در تب «تنظیمات» گزینه‌ها را انتخاب کنید و «ذخیره» را بزنید. میانبرهای فعال بالای تب «تبدیل متن» نمایش داده می‌شوند.</td>
    </tr>
    <tr>
      <td align="right">اجرای خودکار</td>
      <td align="right">تیک «اجرای کنار ساعت با ورود به ویندوز» را تغییر دهید. این گزینه همان لحظه اعمال می‌شود.</td>
    </tr>
    <tr>
      <td align="right">پنهان کردن و خروج</td>
      <td align="right">«−» پنجره را در نوار وظیفه کوچک می‌کند. «×» یا <code dir="ltr">Esc</code> در تب تبدیل، پنجره را کنار ساعت پنهان می‌کند. برای پایان دادن به برنامه از منوی آیکون کنار ساعت «خروج» را بزنید.</td>
    </tr>
  </tbody>
</table>
</div>

### 🔤 کدام چیدمان را انتخاب کنم؟

در تنظیمات برنامه همان چیدمان فارسی‌ای را انتخاب کنید که با آن تایپ می‌کنید. ویندوز نام این دو را **Persian (Standard)** و **Persian** نشان می‌دهد. «فارسی استاندارد» پیش‌فرض مبدل است. چند نمونه از خروجی واقعی برنامه:

<div align="center">
<table align="center" dir="rtl">
  <thead>
    <tr>
      <th align="right">ورودی روی کیبورد انگلیسی</th>
      <th align="right">فارسی استاندارد</th>
      <th align="right">فارسی ویندوز</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="right"><code dir="ltr">123</code></td>
      <td align="right">۱۲۳</td>
      <td align="right"><code dir="ltr">123</code></td>
    </tr>
    <tr>
      <td align="right"><code dir="ltr">m</code></td>
      <td align="right">پ</td>
      <td align="right">ئ</td>
    </tr>
    <tr>
      <td align="right">کلید بک‌اسلش (<code dir="ltr">\</code>)</td>
      <td align="right"><code dir="ltr">\</code></td>
      <td align="right">پ</td>
    </tr>
    <tr>
      <td align="right"><code dir="ltr">Shift + B</code></td>
      <td align="right">نیم‌فاصله (U+200C)</td>
      <td align="right">إ</td>
    </tr>
    <tr>
      <td align="right"><code dir="ltr">sghl</code></td>
      <td align="right">سلام</td>
      <td align="right">سلام</td>
    </tr>
  </tbody>
</table>
</div>

در کادر انگلیسی‌به‌فارسیِ خود مبدل، `Shift + Space` هم نیم‌فاصله درج می‌کند. در تبدیل معکوس، اگر چند کلید یک نویسه بسازند، برنامه کلید بدون شیفت را در اولویت می‌گذارد. [نقشهٔ فارسی استاندارد مایکروسافت](https://learn.microsoft.com/en-us/globalization/keyboards/kbdfar) · [نقشهٔ فارسی ویندوز](https://learn.microsoft.com/en-us/globalization/keyboards/kbdfa)

## 🧩 افزونهٔ مرورگر · نسخهٔ ۱.۰

افزونه متن تایپ‌شده با چیدمان انگلیسی را به فارسی برمی‌گرداند و حالت روشن و تاریک دارد. انتخاب تم در `localStorage` ذخیره می‌شود. افزونه برای نمایش متن از فونت‌های موجود روی دستگاه استفاده می‌کند.

<p align="center">
  <img src="screenshots/dark.png" width="45%" alt="افزونه در حالت تاریک" />
  <img src="screenshots/light.png" width="45%" alt="افزونه در حالت روشن" />
</p>

### 🦊 نصب در فایرفاکس

افزونهٔ «تبدیل به فارسی» در فروشگاه رسمی موزیلا منتشر شده است. [نصب افزونه برای فایرفاکس](https://addons.mozilla.org/en-US/firefox/addon/%D8%AA%D8%A8%D8%AF%DB%8C%D9%84-%D8%A8%D9%87-%D9%81%D8%A7%D8%B1%D8%B3%DB%8C/)

### 🧩 نصب دستی در کروم

1. سورس پروژه را دریافت کنید. بستهٔ منتشرشدهٔ نسخهٔ ۱.۰ افزونه نیز در دسترس است. [دریافت بستهٔ افزونه](https://github.com/ALIILAPRO/keyboard-fixer/releases/download/V1.0/keyboard-fixer.zip)
2. در کروم به `chrome://extensions/` بروید و **Developer mode** را فعال کنید.
3. **Load unpacked** را بزنید. برای نصب از سورس، پوشهٔ `Extension` را انتخاب کنید. برای بستهٔ ZIP، پوشهٔ استخراج‌شده‌ای را انتخاب کنید که `manifest.json` در آن است.
4. روی آیکون افزونه کلیک کنید، متن را وارد کنید و «تبدیل کن» را بزنید.

## 👤 توسعه‌دهنده و مجوز

توسعه‌دهنده **ALIILAPRO** است. برای گزارش مشکل یا پیشنهاد، از بخش Issues مخزن استفاده کنید. [پروفایل توسعه‌دهنده](https://github.com/ALIILAPRO) · [Issues](https://github.com/ALIILAPRO/keyboard-fixer/issues)

مجوز پروژه GNU GPL نسخهٔ ۳ و مجوز فونت وزیرمتن SIL Open Font License نسخهٔ ۱.۱ است. [مجوز پروژه](LICENSE) · [پروژهٔ وزیرمتن](https://github.com/rastikerdar/vazirmatn)
