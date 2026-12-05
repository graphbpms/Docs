---
id: 1458
title: "StoredProcedure و Function"
englishTitle: "Stored Procedures & User Functions"
category: "04-provider/database-providers"
wikiPath: "1450/1456/1458"
wikiUrl: "https://wiki.graphbpms.ir/1450/1456/1458"
breadcrumbs: ["مدیریت منابع داده Provider","Providerهای بانک اطلاعاتی","StoredProcedure و Function"]
priority: 2
isCanonical: true
updatedAt: "2026-12-05T09:13:45.790Z"
---

# StoredProcedure و Function

> [!NOTE]
> 🧭 **سلسله‌مراتب موضوعی:** `مدیریت منابع داده Provider` ❯ `Providerهای بانک اطلاعاتی` ❯ `StoredProcedure و Function`  
> 🔗 **نسخه برخط در سامانه دانشنامه:** [https://wiki.graphbpms.ir/1450/1456/1458](https://wiki.graphbpms.ir/1450/1456/1458)

# StoredProcedure و Function

در این آموزش

-   [8\. Provider از نوع StoredProcedure](#wiki-sp-function-section-01)
-   [9\. Provider از نوع Function](#wiki-sp-function-section-04)

## 8\. Provider از نوع StoredProcedure

در این نوع Provider یک Stored Procedure موجود در Database انتخاب می‌شود. Stored Procedure می‌تواند پارامتر ورودی داشته باشد، عملیات خواندن یا تغییر داده انجام دهد و Result Set برگرداند.

### 8.1. مراحل

1.  عنوان Provider را مشخص کنید.
2.  Database Connection را انتخاب کنید.
3.  Stored Procedure را انتخاب کنید.
4.  GraphBPMS پارامترهای Procedure را دریافت می‌کند.
5.  برای تست، مقدار پارامترها را وارد کنید.
6.  Procedure تست می‌شود.
7.  Schema خروجی استخراج می‌شود.
8.  Provider ذخیره می‌شود.

### 8.2. Paging در StoredProcedure

در UI فعلی Paging StoredProcedure از طریق پارامترهای خود Procedure پیکربندی می‌شود.

پارامترهای معمول:

```text
PageSize
PageNumber
GlobalFilter
FilterColumn
SortColumn
SortValue
```

اگر Procedure پارامتر مناسب نداشته باشد، Paging پارامتری قابل تعریف نیست.

## 9\. Provider از نوع Function

تصاویر StoredProcedure و Function Provider

![ایجاد Provider از نوع Function و انتخاب Database پایه.](https://panel.graphbpms.com/Archive/GetFileAnonymous?id=594C9B97-8980-4A45-998F-241658FC6154)

![تنظیمات Paging و Test در StoredProcedure Provider.](https://panel.graphbpms.com/Archive/GetFileAnonymous?id=4F4D1D4E-7125-4EEC-B149-364A17AF2030)

![مرحله اطلاعات پایه StoredProcedure Provider.](https://panel.graphbpms.com/Archive/GetFileAnonymous?id=0CF8964C-1565-47EE-A309-B8D05BA69341)

![خروجی فیلدهای StoredProcedure پس از Test.](https://panel.graphbpms.com/Archive/GetFileAnonymous?id=A3615E82-F5CA-47AB-BFE2-5395B28B1ABA)

![صفحه Summary یک StoredProcedure Provider.](https://panel.graphbpms.com/Archive/GetFileAnonymous?id=B83A6D79-4629-4F46-93B8-E1965C3E3C7E)

![مرحله انتخاب Stored Procedure موجود در Database.](https://panel.graphbpms.com/Archive/GetFileAnonymous?id=C4DBF13A-EA87-4B00-8B53-BB448FA302F3)

برای استفاده از Function موجود در Database، نوع Function انتخاب می‌شود.

### 9.1. ترتیب پارامترها

در Function Provider پارامترها دارای اولویت/ترتیب هستند. تمام پارامترها باید Priority داشته باشند و Priority تکراری نداشته باشند. این موضوع برای Functionهایی که ترتیب آرگومان‌ها در اجرای آن‌ها اهمیت دارد ضروری است.
