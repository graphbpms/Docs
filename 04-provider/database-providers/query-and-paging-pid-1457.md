---
id: 1457
title: "Query و Paging"
englishTitle: "SQL Queries & Grid Paging"
category: "04-provider/database-providers"
wikiPath: "1450/1456/1457"
wikiUrl: "https://wiki.graphbpms.ir/1450/1456/1457"
breadcrumbs: ["مدیریت منابع داده Provider","Providerهای بانک اطلاعاتی","Query و Paging"]
priority: 1
isCanonical: true
updatedAt: "2026-12-05T09:13:45.758Z"
---

# Query و Paging

> [!NOTE]
> 🧭 **سلسله‌مراتب موضوعی:** `مدیریت منابع داده Provider` ❯ `Providerهای بانک اطلاعاتی` ❯ `Query و Paging`  
> 🔗 **نسخه برخط در سامانه دانشنامه:** [https://wiki.graphbpms.ir/1450/1456/1457](https://wiki.graphbpms.ir/1450/1456/1457)

# Query و Paging

در این آموزش

-   [6\. Provider از نوع Query](#wiki-query-paging-section-01)
-   [7\. Paging در Query Provider](#wiki-query-paging-section-05)

## 6\. Provider از نوع Query

Query Provider برای واکشی اطلاعات استفاده می‌شود و این نوع Provider برای Queryهای `SELECT` است؛ دستورات `INSERT`، `UPDATE` و `DELETE` برای این نوع در نظر گرفته نشده‌اند.

برای عملیات تغییردهنده داده، از روش مناسب‌تری مانند StoredProcedure یا ویرایشگر پیشرفته استفاده شود.

### 6.1. ساخت Query

در مرحله مدیریت Query، QueryBuilder گرافیکی نمایش داده می‌شود. در UI جاری می‌توان Database و Table/View را انتخاب کرد، Fieldها را به Query اضافه کرد، Filter و Sort تعریف کرد، Query تولیدشده را مشاهده و آن را تست کرد.

### 6.2. پارامتر Query

اگر Query حاوی پارامتر باشد، سیستم پارامترها را استخراج کرده و در مرحله «لیست پارامترها» نمایش می‌دهد.

مثال:

```sql
SELECT
    Id,
    CityName
FROM Abfa_City
WHERE StateId = @StateId;
```

پارامتر:

```text
StateId
```

هنگام Test باید مقدار آزمایشی مناسب وارد شود.

### 6.3. فیلدهای خروجی

پس از تست موفق، GraphBPMS Schema خروجی را استخراج می‌کند و فیلدهای Provider ثبت می‌شوند.

مثال:

```text
Id
CityName
StateId
```

## 7\. Paging در Query Provider

تصاویر Query Builder، Paging و خروجی Query

![تنظیم Paging در Query Provider و نمایش نتیجه تست رکوردها.](https://panel.graphbpms.com/Archive/GetFileAnonymous?id=6EDEB0CF-27DE-4C22-AFBB-F93CE331ACC5)

![Query Provider با Paging غیرفعال و نمایش نتیجه تست.](https://panel.graphbpms.com/Archive/GetFileAnonymous?id=31BC278F-F4FD-45DB-AC2F-DB19FAB2847C)

![تنظیمات Paging پارامتری Query پس از پاک‌سازی نشانه‌گذاری دستی.](https://panel.graphbpms.com/Archive/GetFileAnonymous?id=E4BD5CA8-F917-44B5-9366-FE0C504EA549)

![Query Builder و محیط طراحی Query پیشرفته.](https://panel.graphbpms.com/Archive/GetFileAnonymous?id=32794905-CF8D-47EE-9A93-F23DDE9ADE28)

![مرحله تنظیم/مشاهده فیلدهای خروجی Query.](https://panel.graphbpms.com/Archive/GetFileAnonymous?id=42BEA670-DFC7-44E5-ABA5-90708888146D)

![Query Builder پس از پاک‌سازی خطوط نشانه‌گذاری دستی.](https://panel.graphbpms.com/Archive/GetFileAnonymous?id=5A785B17-68F3-468D-8749-D6D2127F857B)

![صفحه Summary/Details یک Query Provider.](https://panel.graphbpms.com/Archive/GetFileAnonymous?id=88BFF3D7-C899-4529-9565-A82E49B22666)

در UI جاری Query Provider تنظیمات اصلی زیر دیده می‌شوند:

-   فعال‌سازی Paging
-   Page Size پیش‌فرض
-   نام ستون کلید
-   استفاده از پارامترها برای Paging
-   پارامتر Page Number
-   پارامتر Page Size
-   پارامتر Global Filter
-   پارامترهای فیلتر ستونی
-   پارامترهای Sort

### 7.1. Paging بدون پارامترهای Query

در این حالت Provider از Paging داخلی استفاده می‌کند و Key Column لازم است.

```text
Paging Enabled: true
Default Page Size: 10
Key Column: Id
```

### 7.2. Paging مبتنی بر پارامتر

در این حالت Query خودش پارامترهای Paging را دریافت می‌کند.

```text
@PageNumber
@PageSize
@GlobalFilter
@FilterColumn
@SortColumn1
@SortValue1
```

نمونه SQL Server:

```sql
SELECT
    Id,
    CityName,
    StateId
FROM Abfa_City
WHERE
    (
        @GlobalFilter IS NULL
        OR CityName LIKE N'%' + @GlobalFilter + N'%'
    )
ORDER BY Id
OFFSET ((@PageNumber - 1) * @PageSize) ROWS
FETCH NEXT @PageSize ROWS ONLY;
```

مبنای Page Number/Index باید با قرارداد Provider مقصد تست شود؛ API Client فعلی `runProviderPaging` از `pageIndex` استفاده می‌کند و نمونه تولیدشده مقدار `0` را برای صفحه اول می‌فرستد.
