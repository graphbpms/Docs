---
id: 156
title: "Login"
englishTitle: "Authentication & Session Token API (Login)"
category: "06-services/authentication"
wikiPath: "modules/services"
wikiUrl: "https://wiki.graphbpms.ir/modules/services"
breadcrumbs: ["سرویس های عمومی گراف","Login"]
priority: 2
isCanonical: true
updatedAt: "2026-12-05T09:13:46.577Z"
---

# Login

> [!NOTE]
> 🧭 **سلسله‌مراتب موضوعی:** `سرویس های عمومی گراف` ❯ `Login`  
> 🔗 **نسخه برخط در سامانه دانشنامه:** [https://wiki.graphbpms.ir/modules/services](https://wiki.graphbpms.ir/modules/services)

# سرویس ورود به سیستم (Login)

**آدرس سرویس:** `https://UrlAddress/SharedApi/login`

قبل از ارسال هرگونه درخواستی به سرویس های داخلی گراف ابتدا باید وارد سیستم شوید. این سرویس امکان لاگین و دریافت Token را فراهم می آورد.

## مقادیر ورودی

| توضیحات | Position | Allow Null | Parameter Type | Parameter Name |
| --- | --- | --- | --- | --- |
| نام کاربری که در سامانه فعال است. | Body | False | String | `username` |
| کلمه عبور | Body | False | String | `password` |
| مقدار پیش فرض این ورودی false است، در صورتی که کاربران سامانه از طریق ldap به سیستم وارد می شوند این مقدار باید true باشد. | Body | False | Boolean | `networkUser` |

## مقادیر خروجی

| توضیحات | Nullable | Result property type | Result property name |
| --- | --- | --- | --- |
| Token اصلی که باید در ارسال درخواست های بعد از ورود به سیستم ارسال شود. | True | String | `PrivateToken` |
| می تواند ارسال نشود. | True | String | `PublicToken` |
| در صورتی که عملیات ورود با خطا مواجه شود مقدار این خروجی true می شود. | True | String | `PublicToken` |
| نتیجه موفقیت یا عدم موفقیت عملیات ورود در این خروجی قرار می گیرد. | False | String | `Message` |

> [!NOTE]
> **نکات**
>
> 1.  مقادیر خروجی فوق در قالب یک Json Object استاندارد بازگشت داده می شود.
> 2.  جهت ادامه سایر سرویس ها فقط از Private token استفاده نمایید
> 3.  براساس تنظیمات سیستم Private token دارای اعتبار زمانی است.

جهت مشاهده مستندات استفاده از سرویس های عمومی گراف بر روی لینک زیر کلیک کنید

[مستندات سرویس های عمومی گراف](https://documenter.getpostman.com/view/29502528/2sAXqv3fFN#493e0e02-cda4-4093-90d9-8c6956fe4c04)
