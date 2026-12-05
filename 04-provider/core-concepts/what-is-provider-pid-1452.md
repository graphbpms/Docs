---
id: 1452
title: "Provider چیست و مسیر دسترسی"
englishTitle: "What is a Data Provider?"
category: "04-provider/core-concepts"
wikiPath: "1450/1451/1452"
wikiUrl: "https://wiki.graphbpms.ir/1450/1451/1452"
breadcrumbs: ["مدیریت منابع داده Provider","آشنایی و شروع کار","Provider چیست و مسیر دسترسی"]
priority: 1
isCanonical: true
updatedAt: "2026-12-05T09:13:45.756Z"
---

# Provider چیست و مسیر دسترسی

> [!NOTE]
> 🧭 **سلسله‌مراتب موضوعی:** `مدیریت منابع داده Provider` ❯ `آشنایی و شروع کار` ❯ `Provider چیست و مسیر دسترسی`  
> 🔗 **نسخه برخط در سامانه دانشنامه:** [https://wiki.graphbpms.ir/1450/1451/1452](https://wiki.graphbpms.ir/1450/1451/1452)

# Provider چیست و مسیر دسترسی

در این آموزش

-   [بخش اول — شناخت Provider](#part-01)
-   [1\. Provider چیست؟](#wiki-provider-overview-section-03)
-   [2\. مسیر دسترسی و صفحه مدیریت منابع داده](#wiki-provider-overview-section-04)

## بخش اول — شناخت Provider

## 1\. Provider چیست؟

Provider یا «منبع داده» در GraphBPMS لایه‌ای برای اتصال اجزای پلتفرم به داده‌های داخلی یا خارجی است. این داده می‌تواند از پایگاه داده، REST، WSDL/SOAP یا سایر انواع منبع داده‌ای که در ماژول پشتیبانی می‌شوند تأمین شود.

```text
Input Parameters
      ↓
Provider
      ↓
Execution / Data Source
      ↓
Output Fields
```

Provider باعث می‌شود منطق دسترسی به داده از Form/UI جدا شود، یک منبع داده در چند نقطه قابل استفاده باشد، پارامترها و خروجی‌ها قرارداد مشخص داشته باشند، و تست منبع داده قبل از مصرف انجام شود.

## 2\. مسیر دسترسی و صفحه مدیریت منابع داده

نماهای مدیریت منابع داده و شروع ساخت Provider

![انتخاب خانواده Web Service و نوع WSDL/REST هنگام ساخت Provider.](https://panel.graphbpms.com/Archive/GetFileAnonymous?id=A68A913B-25D6-4D2B-B5C7-6EB2A233986C)

![صفحه اصلی مدیریت منابع داده و انواع Providerهای موجود.](https://panel.graphbpms.com/Archive/GetFileAnonymous?id=24E282EF-AAB2-424F-B560-79507721ECFE)

![انتخاب Database Connection هنگام ایجاد Query Provider.](https://panel.graphbpms.com/Archive/GetFileAnonymous?id=88AB7100-D3E6-4173-A21D-4DA90050A247)

![فرم اطلاعات پایه Query Provider با انتخاب Database.](https://panel.graphbpms.com/Archive/GetFileAnonymous?id=2ABFEA0D-F661-4DFA-BA3C-244ADAF89E39)

![انتخاب نوع Provider بانک اطلاعاتی یا Web Service پس از پاک‌سازی نشانه‌گذاری دستی.](https://panel.graphbpms.com/Archive/GetFileAnonymous?id=818C0030-E9E5-4E55-AAD6-0F4FF4BBDFEF)

مسیر عمومی:

```text
مدیریت منابع اطلاعاتی
    └── مدیریت منابع داده
```

در UI جاری ستون‌هایی مانند شناسه، عنوان، نوع، تعداد Web Service/Service Bus مرتبط، تاریخ ایجاد و عملیات دیده می‌شوند. عملیات رکورد با توجه به سطح دسترسی می‌تواند شامل مشاهده جزئیات، ویرایش، مدیریت سطح دسترسی، ارتباط Service Bus و نمایش Providerهای سیستمی باشد.

`ProviderId` شناسه محیطی است. شناسه Development الزاماً در Test/Production یکسان نیست. در مستند عمومی از `PROVIDER_ID` استفاده کنید.
