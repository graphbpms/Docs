---
id: 1487
title: "معرفی Service Bus و فهرست سرویس‌های یک Provider"
englishTitle: "Enterprise Service Bus Overview"
category: "04-provider/service-bus-api"
wikiPath: "1450/1486/1487"
wikiUrl: "https://wiki.graphbpms.ir/1450/1486/1487"
breadcrumbs: ["مدیریت منابع داده Provider","Service Bus و انتشار API","معرفی Service Bus و فهرست سرویس‌های یک Provider"]
priority: 1
isCanonical: true
updatedAt: "2026-12-05T09:13:45.776Z"
---

# معرفی Service Bus و فهرست سرویس‌های یک Provider

> [!NOTE]
> 🧭 **سلسله‌مراتب موضوعی:** `مدیریت منابع داده Provider` ❯ `Service Bus و انتشار API` ❯ `معرفی Service Bus و فهرست سرویس‌های یک Provider`  
> 🔗 **نسخه برخط در سامانه دانشنامه:** [https://wiki.graphbpms.ir/1450/1486/1487](https://wiki.graphbpms.ir/1450/1486/1487)

# معرفی Service Bus و فهرست سرویس‌های یک Provider

در این آموزش

-   [92\. Service Bus چیست؟](#wiki-servicebus-intro-section-01)
-   [93\. فهرست Service Busهای یک Provider](#wiki-servicebus-intro-section-02)

## 92\. Service Bus چیست؟

تصاویر Service Bus، تنظیمات API و اسناد تولیدشده

![فهرست Service Busهای یک Provider در حالت بدون رکورد؛ نقطه ورود برای افزودن سرویس جدید.](https://panel.graphbpms.com/Archive/GetFileAnonymous?id=BB5AFCA5-3965-459D-BFE0-539A76EE92EE)

![نمونه سند تولیدشده Service Bus شامل درخواست، خروجی، خطاها و دریافت Token.](https://panel.graphbpms.com/Archive/GetFileAnonymous?id=FA63E7F4-1B51-4D14-897C-BF3EE9A0787A)

![نمای فشرده Service Bus متصل به Provider در Grid مدیریت منابع داده.](https://panel.graphbpms.com/Archive/GetFileAnonymous?id=20E1DC5C-47FE-4D14-B8A9-AEBB1BFBF9E9)

![Provider دارای چند Service Bus؛ نمایش سرویس‌های وابسته در زیر رکورد Provider.](https://panel.graphbpms.com/Archive/GetFileAnonymous?id=5BE7F59C-C7C7-4175-B408-FB7C4BD98574)

![نمونه سند Service Bus از نوع GET با خروجی application/json.](https://panel.graphbpms.com/Archive/GetFileAnonymous?id=874AC140-B772-4334-B896-2120132B2860)

![نمای Service Bus زیر Provider پس از پاک‌سازی نشانه‌گذاری دستی.](https://panel.graphbpms.com/Archive/GetFileAnonymous?id=873F9321-9F26-4421-83AF-B7148BD55F9B)

![فرم Service Bus با خروجی application/json و حالت Anonymous.](https://panel.graphbpms.com/Archive/GetFileAnonymous?id=C9F6B1B0-55DA-4D3C-87B9-11B7AA5967A5)

![فرم Service Bus با خروجی text/plain و کاربران مجاز.](https://panel.graphbpms.com/Archive/GetFileAnonymous?id=EF0C877B-12AA-47A7-9676-09C17D4B27FA)

![تعریف Static Input Parameter در Service Bus؛ نمونه FromUserId با مقدار ثابت.](https://panel.graphbpms.com/Archive/GetFileAnonymous?id=936A1977-734F-42C0-9C61-0B486127C217)

![نمای یک Service Bus متصل به Provider در Grid.](https://panel.graphbpms.com/Archive/GetFileAnonymous?id=7F481F5E-DBA8-4F93-8F57-9084722FFA22)

![لیست دو Service Bus مستقل روی یک Provider.](https://panel.graphbpms.com/Archive/GetFileAnonymous?id=706011D9-4E05-40D8-911C-644F740A8D12)

![نمونه کامل سند Service Bus با بخش دریافت Token و خطاهای دسترسی.](https://panel.graphbpms.com/Archive/GetFileAnonymous?id=FA63E7F4-1B51-4D14-897C-BF3EE9A0787A)

![فرم Service Bus با انتخاب text/plain در Response Content Type.](https://panel.graphbpms.com/Archive/GetFileAnonymous?id=EF0C877B-12AA-47A7-9676-09C17D4B27FA)

![پنجره لیست Web Service/Service Bus برای Provider.](https://panel.graphbpms.com/Archive/GetFileAnonymous?id=BB5AFCA5-3965-459D-BFE0-539A76EE92EE)

![نمای Service Bus زیر Provider پس از پاک‌سازی نشانه‌گذاری دستی.](https://panel.graphbpms.com/Archive/GetFileAnonymous?id=873F9321-9F26-4421-83AF-B7148BD55F9B)

![نمونه سند استفاده از Web Service تولیدشده توسط GraphBPMS.](https://panel.graphbpms.com/Archive/GetFileAnonymous?id=874AC140-B772-4334-B896-2120132B2860)

![Service Bus از نوع GET با خروجی application/json و Static Parameter.](https://panel.graphbpms.com/Archive/GetFileAnonymous?id=C9F6B1B0-55DA-4D3C-87B9-11B7AA5967A5)

![Service Bus از نوع POST با خروجی application/json.](https://panel.graphbpms.com/Archive/GetFileAnonymous?id=706011D9-4E05-40D8-911C-644F740A8D12)

![لیست Service Busهای ساخته‌شده برای یک Provider.](https://panel.graphbpms.com/Archive/GetFileAnonymous?id=5BE7F59C-C7C7-4175-B408-FB7C4BD98574)

![نمای Provider با یک Service Bus فعال در Grid.](https://panel.graphbpms.com/Archive/GetFileAnonymous?id=7F481F5E-DBA8-4F93-8F57-9084722FFA22)

Service Bus در این بخش لایه‌ای برای انتشار Provider به‌صورت یک API قابل مصرف است. هر Provider می‌تواند یک یا چند Service Bus / Web Service مستقل داشته باشد. هر سرویس نام، Method، نوع خروجی، دسترسی و سند مصرف خودش را دارد.

به این ترتیب:

```text
Provider
   ↓
Service Bus / API
   ↓
HTTP GET / POST
   ↓
Consumer داخلی یا خارجی
   ↓
اجرای همان Provider در Backend
```

طراح می‌تواند برای یک Provider چند API مختلف بسازد؛ برای مثال یکی عمومی و GET، دیگری محدود به کاربران مشخص و POST.

## 93\. فهرست Service Busهای یک Provider

در صفحه مدیریت Provider، ستون تعداد Web Serviceها و بخش مربوط به «لیست وب سرویس‌ها» وجود دارد. با باز کردن این بخش، تمام Service Busهای ساخته‌شده برای همان Provider نمایش داده می‌شوند.

هر سرویس دارای شناسه مستقل و نام لاتین مستقل است و از همان فهرست می‌توان آن را ایجاد، ویرایش و سند مصرف آن را مشاهده کرد.
