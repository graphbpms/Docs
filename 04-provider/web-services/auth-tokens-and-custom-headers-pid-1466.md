---
id: 1466
title: "REST Output Fields و Output Field Script"
englishTitle: "Authentication Headers & Bearer Tokens"
category: "04-provider/web-services"
wikiPath: "1450/1462/1466"
wikiUrl: "https://wiki.graphbpms.ir/1450/1462/1466"
breadcrumbs: ["مدیریت منابع داده Provider","اتصال به Web Service","REST Output Fields و Output Field Script"]
priority: 4
isCanonical: true
updatedAt: "2026-12-05T09:13:46.334Z"
---

# REST Output Fields و Output Field Script

> [!NOTE]
> 🧭 **سلسله‌مراتب موضوعی:** `مدیریت منابع داده Provider` ❯ `اتصال به Web Service` ❯ `REST Output Fields و Output Field Script`  
> 🔗 **نسخه برخط در سامانه دانشنامه:** [https://wiki.graphbpms.ir/1450/1462/1466](https://wiki.graphbpms.ir/1450/1462/1466)

# REST Output Fields و Output Field Script

در این آموزش

-   [14.7. گام «لیست فیلدهای خروجی سرویس»](#wiki-rest-output-script-section-01)
-   [14.8. Output Field Script در REST](#wiki-rest-output-script-section-02)
-   [مثال‌های تکمیلی برای Output Field Script](#wiki-rest-output-script-section-03)

## 14.7. گام «لیست فیلدهای خروجی سرویس»

در این مرحله ابتدا «نوع محتوای پاسخ» یا `Response Content Type` تعیین می‌شود. این انتخاب مشخص می‌کند که سامانه پاسخ سرویس را چگونه تفسیر کند. نمونه‌های متداول شامل `text/plain`، `application/json` و در برخی سناریوها محتوای فایل است.

اگر پاسخ JSON باشد، امکان تعریف فیلدهای ساختاریافته خروجی وجود دارد. همچنین اگر بدنه پاسخ یک آرایه باشد، گزینه «محتوی بدنه خروجی آرایه است؟» باید متناسب با قرارداد سرویس تنظیم شود.

هر ردیف فیلد خروجی معمولاً می‌تواند این ویژگی‌ها را داشته باشد:

-   **script**: آیا این فیلد از طریق اسکریپت محاسبه می‌شود؟
-   **nullable**: آیا مقدار این فیلد می‌تواند تهی باشد؟
-   **نوع داده**: مثل String یا Boolean
-   **نام فیلد**: مانند `IsOk` یا `A_ResponseHeader`
-   **منبع مقدار**: از `body` یا `header`

![نمونه خروجی با Response Content Type برابر text/plain. در این حالت خروجی ساختاریافته‌ای از نوع JSON تعریف نشده و معمولاً پاسخ متنی خام مبنا قرار می‌گیرد.](https://panel.graphbpms.com/Archive/GetFileAnonymous?id=4D4676B2-EA99-439E-9347-F9DB1E4B3185)

![نمونه دیگری از گام «لیست فیلدهای خروجی سرویس» که نوع محتوای پاسخ در آن File تنظیم شده است. این تصویر برای تکمیل مستندات تصویری این مرحله افزوده شده است.](https://panel.graphbpms.com/Archive/GetFileAnonymous?id=8DD87D90-69B5-43D6-B7D5-B86E6013651C)

![نمونه تعریف فیلدهای خروجی برای پاسخ application/json. در این مثال فیلد IsOk از body و فیلد A_ResponseHeader از header استخراج می‌شود و گزینه «محتوی بدنه خروجی آرایه است؟» نیز قابل تنظیم است.](https://panel.graphbpms.com/Archive/GetFileAnonymous?id=F34ED973-C8F5-4BB8-828E-1AE3A77F5E70)

*نمونه تعریف فیلدهای خروجی برای پاسخ application/json. در این مثال فیلد IsOk از body و فیلد A\_ResponseHeader از header استخراج می‌شود و گزینه «محتوی بدنه خروجی آرایه است؟» نیز قابل تنظیم است.*

![منوی انتخاب محل خواندن فیلد خروجی. در پاسخ JSON می‌توان فیلد خروجی را از body یا header دریافت کرد.](https://panel.graphbpms.com/Archive/GetFileAnonymous?id=4D712E2F-35CC-4B93-B19D-466AA9184FCC)

![نمونه ساخت Output Field محاسباتی در REST. با فعال‌سازی Script و استفاده از دکمه IDE می‌توان فیلدی سفارشی مثل IsNotOk را بر اساس سایر خروجی‌ها تعریف کرد.](https://panel.graphbpms.com/Archive/GetFileAnonymous?id=CABE95AB-8F21-4433-92B8-F03F766AEE1F)

![محیط Script IDE برای Output Field Script. در نمونه حاضر مقدار فیلد IsNotOk از روی args.IsOk محاسبه شده و در متغیر result قرار می‌گیرد.](https://panel.graphbpms.com/Archive/GetFileAnonymous?id=CFEB6CB3-06E0-4CC9-8ED0-FB4936DB8C4F)

## 14.8. Output Field Script در REST

یکی از قابلیت‌های مهم REST Provider تعریف فیلد خروجی محاسباتی است. این همان بخشی است که قبلاً تصویر کافی نداشت و اکنون با تصاویر کامل مستند شده است. برای استفاده از این قابلیت:

1.  یک ردیف خروجی جدید اضافه کنید.
2.  گزینه `script` را فعال کنید.
3.  نوع داده و نام فیلد محاسباتی را مشخص کنید؛ مثلاً `IsNotOk`.
4.  از دکمه **IDE** وارد محیط Script Editor شوید.
5.  منطق محاسبه را با استفاده از خروجی‌های دیگر بنویسید و نتیجه نهایی را در متغیر `result` قرار دهید.

در نمونه موجود، فیلد محاسباتی `IsNotOk` بر اساس فیلد `IsOk` ساخته شده است:

result = !(args.IsOk);

در این الگو، `args` شامل سایر فیلدهای خروجی همان رکورد است و سامانه انتظار دارد مقدار نهایی فیلد محاسباتی در متغیر `result` ذخیره شود. بنابراین این قابلیت برای ساخت فیلدهای مشتق‌شده، پرچم‌های کمکی و نرمال‌سازی خروجی بسیار کاربردی است.

**توجه:** Output Field Script برای تعریف ستون‌های سفارشی (Custom / Derived Fields) به‌کار می‌رود؛ یعنی فیلدی که الزاماً مستقیماً از پاسخ خام سرویس نیامده، بلکه از روی سایر خروجی‌ها محاسبه شده است.

**★ تکمیل لازم قبل از انتشار نهایی**

متن کامل راهنمایی که داخل Script IDE / UI همین بخش نمایش داده می‌شود باید از Build مقصد استخراج و **کامل و بدون خلاصه‌سازی ناقص** در همین محل قرار گیرد. تصویر واقعی IDE که در سند اولیه وجود دارد در بالا حفظ شده است؛ اما متن راهنما نیز باید به‌صورت قابل جست‌وجو در Wiki درج شود.

## مثال‌های تکمیلی برای Output Field Script

مثال‌های زیر **\[راهکار عمومی JavaScript\]** هستند و فقط از قرارداد مستند همین بخش (`args` برای خروجی‌های همان رکورد و `result` برای مقدار نهایی) استفاده می‌کنند. نام فیلدها نمونه است و باید با Schema واقعی Provider جایگزین شود.

### مثال ۱ — تبدیل Boolean به Status متنی

```js
result = args.IsOk ? 'OK' : 'NOT_OK';
```

### مثال ۲ — ترکیب دو خروجی متنی

```js
result = [args.FirstName, args.LastName]
    .filter(Boolean)
    .join(' ');
```

### مثال ۳ — محاسبه مقدار عددی

```js
result =
    Number(args.Price || 0) *
    Number(args.Quantity || 0);
```

### مثال ۴ — مدیریت مقدار Null / خالی

```js
result =
    args.Value == null
        ? ''
        : String(args.Value).trim();
```

**تست الزامی:** هر مثال قبل از انتشار باید در Script IDE همان Build مقصد اجرا شود. Syntax یا Helper آزمایش‌نشده نباید به‌عنوان API اختصاصی GraphBPMS معرفی شود.
