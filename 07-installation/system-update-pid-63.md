---
id: 63
title: "بروزرسانی سامانه گراف"
englishTitle: "Rolling Upgrades & Migration Guide"
category: "07-installation"
wikiPath: "modules/install"
wikiUrl: "https://wiki.graphbpms.ir/modules/install"
breadcrumbs: ["نصب و بروزرسانی سامانه","بروزرسانی سامانه گراف"]
priority: 2
isCanonical: true
updatedAt: "2026-12-05T09:13:46.581Z"
---

# بروزرسانی سامانه گراف

> [!NOTE]
> 🧭 **سلسله‌مراتب موضوعی:** `نصب و بروزرسانی سامانه` ❯ `بروزرسانی سامانه گراف`  
> 🔗 **نسخه برخط در سامانه دانشنامه:** [https://wiki.graphbpms.ir/modules/install](https://wiki.graphbpms.ir/modules/install)

# بروزرسانی سامانه گراف

ابتدا سامانه را از طریق Internet Information Service متوقف می کنیم

![update1.png](https://panel.graphbpms.com/Archive/GetFileAnonymous?id=7E1EB27F-0F26-404E-97E7-820AB188EE72.png)

*توقف سامانه از طریق IIS*

پس از دریافت نسخه جدید سامانه باید آن را بر روی سرور و یا سیستم مد نظر خود بارگذاری کنیم و سپس وارد پوشه نسخه قدیمی سامانه بشویم. برای اطمینان از محل پوشه نسخه قدیمی سامانه می توانیم از قسمت explore وارد آن شویم

![update2.png](https://panel.graphbpms.com/Archive/GetFileAnonymous?id=89B2F9D8-F22F-4ADB-B0F8-344EDEC98A6C.png)

*یافتن پوشه نسخه قدیمی از طریق Explore*

![update4.png](https://panel.graphbpms.com/Archive/GetFileAnonymous?id=D29990AC-13F3-4351-B082-A0887C45D20B.png)

*مشاهده پوشه نسخه قدیمی*

برای بروز کردن سامانه باید پوشه های `bin`، `content`، `Mobile_PWA` و فایل های `notification-sw`، `service-worker` و `Web.Config` را از نسخه جدید جایگزین نسخه قدیمی کرد

> [!WARNING]
> **توجه**
>
> قبل از جایگزین کردن web.config بهتر است نسخه قدیمی را تغییر نام داد تا اطلاعات connection string را از نسخه قدیمی به نسخه جدید منتقل کنیم

![update3.png](https://panel.graphbpms.com/Archive/GetFileAnonymous?id=A3B8573C-A601-4EF9-8A68-309C783BD342.png)

*جایگزینی پوشه‌ها و فایل‌های نسخه جدید*

![update5.png](https://panel.graphbpms.com/Archive/GetFileAnonymous?id=62339F6F-A965-4BAA-9CDE-666FFCCDA7FF.png)

*نمای پوشه‌های جایگزین‌شده*

پس از جایگزین کردن فایل ها باید connection string را از web.config نسخه قدیمی در نسخه جدید کپی کرد

![webconfigimage.png](https://panel.graphbpms.com/Archive/GetFileAnonymous?id=62EA703C-20CB-42A5-948C-4DB0B2C18400.png)

*کپی ConnectionString از web.config قدیمی به جدید*

**نمونه ConnectionString :**

```
<add name="BPMS" connectionString="Data Source=(localhost);Initial Catalog=bpms; user id=sa;password=123; MultipleActiveResultSets=True;" providerName="System.Data.SqlClient" />
```

> [!NOTE]
> **نکته**
>
> در نسخه های جدید سامانه باید در ConnectionString عبارت `MultipleActiveResultSets=True` باشد

```
Data Source : آدرس سرور پایگاه داده
Initial Catalog : نام پایگاه داده
user id : شناسه
password : رمز عبور
```

سپس باید کوئری که در پوشه sql script نسخه جدید می باشد را اجرا کرد

![sqlscriptdirectoryimage.png](https://panel.graphbpms.com/Archive/GetFileAnonymous?id=851E8BB4-C6FE-4750-8B21-BD6A37D7B193.png)

*پوشه SQL Script نسخه جدید*

باید دقت داشته باشید که در قسمت message نباید خطایی باشد

![updatescript2.png](https://panel.graphbpms.com/Archive/GetFileAnonymous?id=62EA703C-20CB-42A5-948C-4DB0B2C18400.png)

*اجرای اسکریپت SQL بدون خطا*

> [!WARNING]
> **توجه**
>
> توجه داشته باشید که باید نسخه سورس پروژه با نسخه اسکریپ یکسان باشد

> [!NOTE]
> **نکته**
>
> نسخه هر اسکریت در اول کد های آن درج شده و نام فایل اسکریت شامل نسخه اسکریت است

> [!NOTE]
> **نکته**
>
> اسکریپت های مروبط به سامانه در سورس کد پروژه و در شاخه SQLScript قرار دارد

پس از اجرای کوئری ها می توانید سامانه را start کنید

![update8.png](https://panel.graphbpms.com/Archive/GetFileAnonymous?id=13857BF9-4D2E-49E4-89ED-5F20AE3C3D53.png)

*راه‌اندازی مجدد سامانه*
