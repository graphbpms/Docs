---
id: 53
title: "نصب سامانه گراف"
englishTitle: "Enterprise Installation & Deployment"
category: "07-installation"
wikiPath: "modules/install"
wikiUrl: "https://wiki.graphbpms.ir/modules/install"
breadcrumbs: ["نصب و بروزرسانی سامانه","نصب سامانه گراف"]
priority: 1
isCanonical: true
updatedAt: "2026-12-05T09:13:46.572Z"
---

# نصب سامانه گراف

> [!NOTE]
> 🧭 **سلسله‌مراتب موضوعی:** `نصب و بروزرسانی سامانه` ❯ `نصب سامانه گراف`  
> 🔗 **نسخه برخط در سامانه دانشنامه:** [https://wiki.graphbpms.ir/modules/install](https://wiki.graphbpms.ir/modules/install)

# نصب سامانه گراف

ابتدا سامانه را دریافت می کنیم و سپس آن را در مسیر مشخص استخراج می کنیم

![install2.png](https://panel.graphbpms.com/Archive/GetFileAnonymous?id=CA04A969-A0F4-4137-8713-DF29549D16B2.png)

*استخراج فایل‌های سامانه در مسیر مشخص*

حالا باید در Sql Server، پایگاه داده مربوط به سامانه را ایجاد کرد. برای این کار می توانید از لینک زیر Backup تهیه شده را دانلود کنیم و آن را بر روی پایگاه داده Sql Server خود Restore کنیم.

---

پایگاه داده خالی را از حالت فشرده خارج می کنیم

![installnulldb.png](https://panel.graphbpms.com/Archive/GetFileAnonymous?id=85F0E27F-FDEB-4AC2-AD64-3E788D62E54A.png)

*خارج کردن پایگاه داده خالی از حالت فشرده*

---

سپس باید پایگاه داده در Sql Server که می خواهیم سامانه را بر روی آن نصب کنیم Restore کنیم

![restoredb.png](https://panel.graphbpms.com/Archive/GetFileAnonymous?id=CFB81B03-43D1-43F8-8233-ED1AAFEAF45A.png)

*Restore کردن پایگاه داده در Sql Server*

پس از Restore کردن باید تمام جدول های مربوط به سامانه نمایش داده شود

---

در Internet Information Service باید تنظیمات مربوط به اضافه کردن سامانه را انجام داد

![internetis1.png](https://panel.graphbpms.com/Archive/GetFileAnonymous?id=7799E1C3-EF77-47C5-80F3-749A507E529D.png)

*افزودن سامانه در IIS*

در قسمت `Physical Path` باید آدرس پوشه مربوط به فایل های سامانه را انتخاب کرد تا در محتوا اضافه شود

---

در مرحله بعد باید در فایل `web.config` تنظیمات اتصال به پایگاه داده را انجام داد. برای این کار باید به پوشه سامانه مراجعه کنید و سپس `web.config` را باز کنید

![webconfig1.png](https://panel.graphbpms.com/Archive/GetFileAnonymous?id=33212508-5AE4-4C4D-9BBC-F33A8771281E.png)

*باز کردن فایل web.config*

اگر می خواهید هم زمان چند کاربر با یک نام کاربری در سامانه وارد شوند باید `SessionMultiple` را برابر با `true` قرار دهید

```
key="SessionMultiple" value="true"
```

---

برای اتصال پایگاه داده به بانک اطلاعاتی باید `ConnectionString` مورد نظر در این قسمت درج شود

![webconfigimage.png](https://panel.graphbpms.com/Archive/GetFileAnonymous?id=6A1B5D60-CE90-4A5F-B2F9-30976D3327E8.png)

*درج ConnectionString در web.config*

**نمونه ConnectionString :**

```
<add name="BPMS" connectionString="Data Source=(localhost);Initial Catalog=bpms; user id=sa;password=123; MultipleActiveResultSets=True;" providerName="System.Data.SqlClient" />
```

```
Data Source : آدرس سرور پایگاه داده
Initial Catalog : نام پایگاه داده
user id : شناسه
password : رمز عبور
```

---

![sqlscriptdirectoryimage.png](https://panel.graphbpms.com/Archive/GetFileAnonymous?id=851E8BB4-C6FE-4750-8B21-BD6A37D7B193.png)

*پوشه SQLScript در سورس کد پروژه*

بعد از ویرایش و ذخیره کردن `web.config` باید اسکریپت‌های مربوط به نسخه همان سامانه در بانک اطلاعاتی ایجاد شده اجرا شود

> [!WARNING]
> **توجه**
>
> توجه داشته باشید که باید نسخه سورس پروژه با نسخه اسکریپت یکسان باشد

> [!NOTE]
> **نکته**
>
> نسخه هر اسکریپت در اول کد های آن درج شده و نام فایل اسکریپت شامل نسخه اسکریپت است

> [!NOTE]
> **نکته**
>
> اسکریپت های مربوط به سامانه در سورس کد پروژه و در شاخه `SQLScript` قرار دارد

![script2.png](https://panel.graphbpms.com/Archive/GetFileAnonymous?id=119095AC-7504-4EB8-8C5D-C3F93B1F14F1.png)

*اجرای اسکریپت‌های SQL در بانک اطلاعاتی*

---

در Internet Information Service و در قسمت Permission فایل های سامانه باید جهت آپلود فایل ها و عکس کاربران سامانه، اخبار، گالری دسترسی را مطابق مراحل زیر اضافه نمود

ابتدا باید بر روی `Edit Permission` کلیک کرد

![permissioniis.png](https://panel.graphbpms.com/Archive/GetFileAnonymous?id=975CF1F0-F083-4220-A50E-35099E7A4B71.png)

*کلیک بر روی Edit Permission در IIS*

سپس باید در قسمت Security و در `Group or UserNames` مجوز های `Full control` و `Modify` را داد

![permissioniis2.png](https://panel.graphbpms.com/Archive/GetFileAnonymous?id=129DCEEE-EDD7-4805-827E-3B221D598DF5.png)

*تنظیم دسترسی Full control و Modify*

![permissioniis3.png](https://panel.graphbpms.com/Archive/GetFileAnonymous?id=975CF1F0-F083-4220-A50E-35099E7A4B71.png)

*تایید مجوزهای دسترسی*

---

در قسمت `Manage Website` باید `Browse` را انتخاب کنید تا وارد سامانه شوید

![managewebsiteiis.png](https://panel.graphbpms.com/Archive/GetFileAnonymous?id=C64E33A5-47CA-4AD0-BB44-122F630F8DCE.png)

*انتخاب Browse برای ورود به سامانه*
