---
id: 1002967
title: "راهنمای اتصال به سرویس MCP"
englishTitle: "graphbpmsmcp"
category: "12-graphbpmsmcp"
wikiPath: "modules/graphbpmsmcp"
wikiUrl: "https://wiki.graphbpms.ir/modules/graphbpmsmcp"
breadcrumbs: ["راهنمای اتصال به سرویس MCP"]
priority: 0
isCanonical: true
updatedAt: "2026-12-27T23:30:40.250Z"
---

# راهنمای اتصال به سرویس MCP

> [!NOTE]
> 🧭 **سلسله‌مراتب موضوعی:** `راهنمای اتصال به سرویس MCP`  
> 🔗 **نسخه برخط در سامانه دانشنامه:** [https://wiki.graphbpms.ir/modules/graphbpmsmcp](https://wiki.graphbpms.ir/modules/graphbpmsmcp)

# راهنمای اتصال به سرویس MCP دانشنامه GraphBPMS

سرویس **Model Context Protocol (MCP)** دانشنامه GraphBPMS به دستیارهای هوش مصنوعی، محیط‌های برنامه‌نویسی (IDE) و ایجنت‌های سازمانی امکان می‌دهد به‌صورت مستقیم، ساختاریافته و لحظه‌ای در مستندات رسمی پلتفرم جستجو کنند و متن دقیق صفحات را بخوانند. این راهنما مشخصات فنی سرویس، ابزارهای در دسترس، شیوهٔ پیکربندی اتصال در ابزارهای مختلف، ساخت پلاگین اختصاصی و اتصال برنامه‌نویسی را شرح می‌دهد.

## MCP دانشنامه گراف چیست و چه کاربردی دارد؟

**Model Context Protocol (MCP)** یک استاندارد باز برای اتصال مدل‌ها و ایجنت‌های هوش مصنوعی به منابع داده و ابزارهای بیرونی است. بدون MCP، برای اینکه یک دستیار کدنویسی یا ایجنت پاسخ دقیقی دربارهٔ APIها، `absoluteMethodHelper`، پیکربندی Provider، قوانین کسب‌وکار (DMN) یا مدل‌سازی فرآیند در GraphBPMS بدهد، مجبور هستید متن صفحات مستندات را به‌صورت دستی کپی کنید.

با معرفی آدرس سرور MCP دانشنامه به ایجنت یا IDE خود، مدل هوش مصنوعی هر زمان که به اطلاعات تخصصی GraphBPMS نیاز داشته باشد، به‌صورت خودکار ابزارهای جستجو و خواندن صفحهٔ ویکی را فراخوانی می‌کند و پاسخ یا کد خود را دقیقاً مطابق آخرین نسخهٔ مستندات رسمی تولید می‌کند.

> [!NOTE]
> **مزایای کلیدی اتصال مستقیم به MCP دانشنامه:**
>
> -   **بدون نیاز به نصب محلی:** سرویس به‌صورت Remote (Streamable HTTP) میزبانی شده است و تنها با وارد کردن یک آدرس URL فعال می‌شود.
> -   **فقط‌خواندنی و ایمن (Read-Only):** تمامی ابزارها صرفاً برای جستجو و مطالعهٔ مستندات طراحی شده‌اند و هیچ تغییری در سامانه یا داده‌ها ایجاد نمی‌کنند.
> -   **دسترسی لحظه‌ای به مستندات به‌روز:** هر تغییری که در صفحات دانشنامه ثبت شود، بلافاصله در دسترس ایجنت‌ها قرار می‌گیرد.
> -   **کاهش خطا و توهم مدل (Hallucination):** ایجنت به‌جای حدس‌زدن نام متدها، پارامترها یا ساختار پاسخ APIهای گراف، مستندات واقعی را می‌خواند و به لینک صفحهٔ مرجع ارجاع می‌دهد.

## مشخصات فنی سرویس و نقطهٔ اتصال

برای اتصال از هر سیستم یا ایجنت سازگار با استاندارد MCP، از مشخصات جدول زیر استفاده کنید:

| ویژگی | مقدار | توضیح |
| --- | --- | --- |
| آدرس سرویس (Production Endpoint) | `https://wiki.graphbpms.ir/api/mcp` | نقطهٔ اتصال رسمی MCP دانشنامه GraphBPMS |
| آدرس محیط توسعه (محلی) | `http://localhost:3000/api/mcp` | صرفاً هنگام اجرای لوکال پروژهٔ دانشنامه |
| پروتکل انتقال (Transport) | `Streamable HTTP` | استاندارد جدید MCP روی HTTP (جایگزین SSE قدیمی) |
| مدل نشست (Session Mode) | `Stateless` | هر درخواست به‌صورت مستقل پردازش می‌شود و نیازی به مدیریت Session پایدار سمت سرور نیست |
| متدهای HTTP پشتیبانی‌شده | `POST`، `GET`، `DELETE`، `OPTIONS` | سازگار با کلاینت‌های استاندارد MCP و درخواست‌های مرورگری (CORS فعال) |
| احراز هویت (Authentication) | عمومی (بدون نیاز به کلید) | دسترسی آزاد و فقط‌خواندنی به مستندات عمومی دانشنامه |
| نام و نسخهٔ سرور | `graphbpms-wiki` (نسخه `1.0.0`) | شناسهٔ گزارش‌شده در مرحلهٔ `initialize` |
| حالت دسترسی ابزارها | `Read-Only` | دارای Annotationهای `readOnlyHint: true` و `destructiveHint: false` |

> [!WARNING]
> **نکته دربارهٔ کلاینت‌های قدیمی (فقط `stdio`):** این سرویس از پروتکل **Streamable HTTP** پشتیبانی می‌کند. اگر کلاینت یا ایجنت شما هنوز اتصال مستقیم HTTP را پشتیبانی نمی‌کند و فقط سرورهای محلی `stdio` می‌پذیرد، می‌توانید با استفاده از پل `npx -y mcp-remote https://wiki.graphbpms.ir/api/mcp` (نیازمند Node.js) به آن متصل شوید.

## ابزارهای ارائه‌شده (Tools Reference)

پس از برقراری اتصال، سرور MCP دانشنامه سه ابزار تخصصی را در اختیار ایجنت قرار می‌دهد. ایجنت بسته به سؤال کاربر، یک یا ترکیبی از این ابزارها را فراخوانی می‌کند:

| نام ابزار | کاربرد | پارامترهای ورودی |
| --- | --- | --- |
| `search_wiki_docs` | جستجوی معنایی و کلیدواژه‌ای (Hybrid RAG) در میان تمامی بخش‌های مستندات دانشنامه؛ مناسب زمانی که نام دقیق صفحه مشخص نیست. | `query` (اجباری، رشتهٔ جستجو)<br>`topK` (اختیاری، عدد ۱ تا ۳۰، پیش‌فرض: `15`)<br>`language` (اختیاری، پیش‌فرض: `1` برای فارسی) |
| `list_wiki_navs` | دریافت و فیلتر ساختار درختی منو و صفحات دانشنامه برای پیدا کردن `navId`، عنوان فارسی/انگلیسی و مسیر صفحه (`path`). | `query` (اختیاری، متن فیلتر روی عنوان و مسیر)<br>`parentId` (اختیاری، شناسهٔ والد یا `"root"` برای ماژول‌های ریشه)<br>`language` (اختیاری، پیش‌فرض: `1`)<br>`limit` (اختیاری، ۱ تا ۵۰۰، پیش‌فرض: `150`) |
| `get_wiki_page` | دریافت متن کامل و تمیز (Markdown/Text) یک صفحهٔ مشخص از دانشنامه با شناسهٔ صفحه یا مسیر URL. در صورت طولانی بودن صفحه، از خواندن تکه‌ای (Pagination) پشتیبانی می‌کند. | `navId` (اختیاری\*، شناسهٔ عددی صفحه)<br>`path` (اختیاری\*، مسیر URL مانند `/Process/1627/1628`)<br>`language` (اختیاری، پیش‌فرض: `1`)<br>`maxChars` (اختیاری، ۵۰۰ تا ۴۰۰۰۰، پیش‌فرض: `16000`)<br>`offset` (اختیاری، از ۰ به بالا، پیش‌فرض: `0`) |

\* در ابزار `get_wiki_page` وارد کردن حداقل یکی از دو پارامتر `navId` یا `path` الزامی است. اگر صفحهٔ انتخاب‌شده یک دسته‌بندی بدون بدنهٔ متنی باشد، فهرست زیرصفحه‌های آن برگردانده می‌شود.

### الگوی پیشنهادی فراخوانی توسط ایجنت

اگر در حال نوشتن System Prompt یا تعریف دستورالعمل برای ایجنت سازمانی خود هستید، توصیه می‌شود جریان زیر را به مدل معرفی کنید:

1.  برای پرسش‌های مفهومی، خطاها یا یافتن نام متدها، ابتدا `search_wiki_docs` را صدا بزند تا بخش‌های مرتبط و منابع دقیق را پیدا کند.
2.  برای مرور ساختار یک ماژول (مثلاً کل زیرمجموعه‌های فرم‌ساز یا فرآیند)، از `list_wiki_navs` با `parentId: "root"` یا فیلتر `query` استفاده کند.
3.  پس از یافتن `navId` یا `path` صفحهٔ هدف، برای مطالعهٔ کامل جزئیات و نمونه‌کدها، ابزار `get_wiki_page` را فراخوانی کند و در صورت وجود پیام `Truncated` با پارامتر `offset` ادامهٔ صفحه را بخواند.

## اتصال در IDEها، ایجنت‌ها و دستیارهای هوش مصنوعی

اکثر محیط‌های توسعه، ابزارهای خط فرمان و دستیارهای هوش مصنوعی به‌صورت مستقیم از **Streamable HTTP** پشتیبانی می‌کنند. بسته به ابزار مورد استفاده، پیکربندی زیر را در فایل تنظیمات آن اضافه کنید:

### ۱. Google Antigravity

در **Google Antigravity** می‌توانید به دو روش از سرور MCP دانشنامه GraphBPMS استفاده کنید: **اتصال مستقیم MCP** برای راه‌اندازی سریع، یا **ساخت پلاگین اختصاصی (Plugin)** (روش پیشنهادی برای تیم‌ها و استفادهٔ روزمره).

#### روش اول: اتصال مستقیم MCP (`mcp_config.json`)

برای اتصال سریع بدون ساخت پلاگین، کافی است تنظیمات زیر را در پنل مدیریت MCP یا فایل پیکربندی `mcp_config.json` خود قرار دهید:

```json
{
  "mcpServers": {
    "graphbpms-wiki": {
      "url": "https://wiki.graphbpms.ir/api/mcp"
    }
  }
}
```

#### روش دوم: ساخت پلاگین اختصاصی GraphBPMS Wiki (پیشنهادی)

در Antigravity یک **Plugin** بسته‌ای یکپارچه است که می‌تواند سرور MCP، قوانین (`rules/AGENTS.md`)، مهارت‌ها (`skills/`)، لوگو و پرامپت‌های پیشنهادی را در یک واحد واحد مدیریت کند.

> [!NOTE]
> **چرا ساخت Plugin از تعریف مستقل MCP بهتر است؟**
>
> -   **فعال‌سازی و غیرفعال‌سازی یکپارچه:** با یک کلید در بخش Customizations / Plugins کل بسته را روشن یا خاموش می‌کنید.
> -   **فراخوانی سریع با `@` در چت:** پلاگین با نام و لوگوی اختصاصی در فهرست Plugins نمایش داده می‌شود و مستقیماً قابل اشاره است.
> -   **پرامپت‌های آماده (`suggestedPrompts`):** تا ۳ پرسش پیشنهادی روی کارت پلاگین قرار می‌گیرد.
> -   **تجمیع قوانین و مهارت‌ها:** می‌توانید در کنار MCP، دستورالعمل‌های همیشه فعال (`rules/AGENTS.md`) و مهارت‌های تیمی (`skills/`) را همراه با آن نگه دارید.
> -   **اشتراک‌گذاری ساده در تیم:** با قرار دادن پوشهٔ پلاگین در مسیر پروژه (`.agents/plugins/`)، کل اعضای تیم به همان نسخه دسترسی پیدا می‌کنند.

**مسیر ایجاد پوشهٔ پلاگین:** بسته به اینکه پلاگین را برای تمام پروژه‌های سیستم خود یا فقط یک مخزن تیمی می‌سازید، یکی از مسیرهای زیر را انتخاب کنید:

-   **سراسری در Windows:** `%USERPROFILE%\.gemini\config\plugins\graphbpms-wiki\`
-   **سراسری در macOS / Linux:** `~/.gemini/config/plugins/graphbpms-wiki/`
-   **سطح پروژه (مناسب اشتراک‌گذاری با تیم):** `.agents/plugins/graphbpms-wiki/`

**ساختار فایل‌های پلاگین:**

```text
graphbpms-wiki/
├── plugin.json             # (الزامی) مشخصات پلاگین، لوگو و پرامپت‌های پیشنهادی
├── mcp_config.json         # (اختیاری) پیکربندی سرور MCP دانشنامه
├── assets/
│   └── logo.svg            # (اختیاری) لوگوی مربعی پلاگین
├── rules/
│   └── AGENTS.md           # (اختیاری) قوانین همیشه فعال هنگام روشن بودن پلاگین
└── skills/
    └── <skill-name>/
        └── SKILL.md        # (اختیاری) مهارت‌های تخصصی قابل فراخوانی
```

**گام اول — ساخت فایل `plugin.json`:** در ریشهٔ پوشهٔ پلاگین، فایل `plugin.json` را با محتوای زیر ایجاد کنید (فرمت JSONC هم پشتیبانی می‌شود):

```json
{
  "name": "graphbpms-wiki",
  "displayName": "GraphBPMS Wiki",
  "description": "Search, browse navigation, and read clean documentation pages from the GraphBPMS Wiki over MCP.",
  "version": "1.0.0",
  "logo": "assets/logo.svg",
  "suggestedPrompts": [
    "لیست ماژول‌های اصلی ویکی GraphBPMS را بگیر و ساختار فرم‌ساز را توضیح بده",
    "صفحه مدیریت فرم‌ها را از ویکی بخوان و عملیات مهمش را خلاصه کن",
    "در مستندات GraphBPMS درباره DataProvider جست‌وجو کن"
  ]
}
```

| فیلد | کاربرد | نکته |
| --- | --- | --- |
| `name` | شناسهٔ یکتای پلاگین (حروف کوچک و kebab-case) | نباید با نام پلاگین نصب‌شدهٔ دیگری تداخل داشته باشد؛ در غیر این صورت یکی به‌صورت خاموش نادیده گرفته می‌شود. |
| `displayName` | نام خوانای نمایش‌داده‌شده در کارت‌ها و منوی `@` | اختیاری، برای نمایش تمیزتر در رابط کاربری. |
| `description` | توضیح کوتاه دربارهٔ کاربرد پلاگین | در جستجو و فهرست Plugins زیر نام نمایش داده می‌شود. |
| `version` | نسخهٔ پلاگین (Semantic Version) | مثلاً `1.0.0`. |
| `logo` | مسیر نسبی فایل لوگو نسبت به پوشهٔ پلاگین | فقط مسیر نسبی (`.svg`، `.png`، `.jpg`، `.jpeg` یا `.webp`) معتبر است؛ URL یا مسیر مطلق رد می‌شود. |
| `suggestedPrompts` | تا ۳ پرامپت آغازین برای کارت پلاگین | پیشنهاد می‌شود دقیقاً ۳ مورد کوتاه و کاربردی قرار دهید؛ موارد بیشتر از ۳ نادیده گرفته می‌شوند. |

**نکته مهم:** فیلدهای ناشناخته در سطح ریشهٔ `plugin.json` توسط Antigravity بدون خطا نادیده گرفته می‌شوند؛ بنابراین فقط از فیلدهای استاندارد بالا (و در صورت نیاز `author`، `homepage`، `repository` و `disabled`) استفاده کنید.

**گام دوم — ساخت فایل `mcp_config.json`:** در کنار `plugin.json`، فایل `mcp_config.json` را بسازید و آدرس سرویس MCP دانشنامه را ثبت کنید:

```json
{
  "mcpServers": {
    "graphbpms-wiki": {
      "url": "https://wiki.graphbpms.ir/api/mcp"
    }
  }
}
```

**گام سوم — افزودن لوگو (`assets/logo.svg`):** یک فایل تصویری مربعی با حداقل ابعاد **128×128** پیکسل و پس‌زمینهٔ شفاف داخل `assets/logo.svg` (یا `.png`) قرار دهید. بهتر است کنتراست مناسبی داشته باشد تا در هر دو تم روشن و تاریک واضح دیده شود و حدود ۱۰٪ حاشیهٔ خالی اطراف لوگو رعایت شود.

**گام چهارم (اختیاری) — افزودن قوانین همیشه فعال (`rules/AGENTS.md`):** اگر می‌خواهید ایجنت در طول فعال بودن پلاگین همیشه قبل از پاسخ به سؤالات تخصصی GraphBPMS مستندات ویکی را بررسی کند، فایل `rules/AGENTS.md` را بدون Frontmatter بسازید:

```markdown
هنگام پاسخ به پرسش‌های مرتبط با APIها، فرم‌ساز، فرآیندها، Provider یا
موتور قواعد (DMN) در GraphBPMS، پیش از نوشتن کد یا توضیح نهایی، ابتدا با
ابزارهای سرور MCP دانشنامه (`search_wiki_docs` و سپس `get_wiki_page`)
مستندات رسمی را بررسی کن و در پاسخ به لینک صفحهٔ مرجع ارجاع بده.
```

**گام پنجم — فعال‌سازی و فراخوانی پلاگین با `@` در چت:** پس از ذخیرهٔ فایل‌ها، Antigravity پوشهٔ جدید را به‌صورت خودکار شناسایی می‌کند. می‌توانید از بخش **Customizations / Plugins** (یا با فرمان `/plugin`) وضعیت آن را مشاهده و فعال یا غیرفعال کنید. همچنین در کادر چت، با تایپ علامت `@` پلاگین **GraphBPMS Wiki** در فهرست **Plugins** نمایش داده می‌شود و با انتخاب آن می‌توانید مستقیماً روی مستندات دانشنامه پرس‌وجو بزنید:

[

![نمایش پلاگین GraphBPMS Wiki در منوی Plugins هنگام تایپ @ در Google Antigravity](https://panel.graphbpms.com/Archive/GetFileAnonymous?id=3ED7D82E-C83C-425B-86B2-554CE2030885)

](graphbpms-wiki-antigravity-plugin.png "بازکردن تصویر در اندازه اصلی")

*نمایش پلاگین **GraphBPMS Wiki** در فهرست Plugins پس از تایپ `@` در محیط چت Google Antigravity*

> [!NOTE]
> **میانبر ساخت سریع پلاگین در Antigravity:** به‌جای ایجاد دستی فایل‌ها، می‌توانید داخل چت فرمان `/plugin` را اجرا کنید و از خود Antigravity بخواهید پلاگین `graphbpms-wiki` را با آدرس `https://wiki.graphbpms.ir/api/mcp` برای شما ایجاد و بررسی کند.

### ۲. Claude Code (CLI)

برای افزودن سریع از طریق خط فرمان، دستور زیر را اجرا کنید:

```bash
claude mcp add --transport http graphbpms-wiki https://wiki.graphbpms.ir/api/mcp
```

همچنین برای اشتراک‌گذاری تنظیمات در مخزن پروژه، می‌توانید فایل `.mcp.json` را در ریشهٔ پروژه قرار دهید:

```json
{
  "mcpServers": {
    "graphbpms-wiki": {
      "type": "http",
      "url": "https://wiki.graphbpms.ir/api/mcp"
    }
  }
}
```

برای اطمینان از اتصال، دستور `claude mcp list` را اجرا کنید یا داخل محیط Claude Code فرمان `/mcp` را وارد نمایید.

### ۳. Claude Desktop و Claude Web

**روش پیشنهادی (Custom Connector):** در نسخهٔ وب یا نسخه‌های جدید Claude Desktop به مسیر **Settings → Connectors → Add custom connector** بروید و مقادیر زیر را ثبت کنید:

-   **Name:** `GraphBPMS Wiki`
-   **Remote MCP Server URL:** `https://wiki.graphbpms.ir/api/mcp`

**روش جایگزین (فایل `claude_desktop_config.json` با `mcp-remote`):** در نسخه‌هایی که تنظیم سرور از طریق فایل محلی انجام می‌شود (در ویندوز مسیر `%APPDATA%\Claude\claude_desktop_config.json` و در macOS مسیر `~/Library/Application Support/Claude/claude_desktop_config.json`)، پیکربندی زیر را اضافه کرده و برنامه را مجدداً اجرا کنید:

```json
{
  "mcpServers": {
    "graphbpms-wiki": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://wiki.graphbpms.ir/api/mcp"]
    }
  }
}
```

### ۴. ChatGPT (Connectors)

در حساب‌هایی که قابلیت MCP / Connectors فعال است، مراحل زیر را انجام دهید:

1.  وارد بخش **Settings → Apps & Connectors** شوید (در صورت نیاز حالت **Developer Mode** را در تنظیمات پیشرفته فعال کنید).
2.  گزینهٔ **Create / Add Custom Connector** را انتخاب کنید.
3.  نام سرویس را `GraphBPMS Wiki` و آدرس **MCP Server URL** را `https://wiki.graphbpms.ir/api/mcp` وارد کنید.
4.  نوع احراز هویت (Authentication) را روی **No Authentication** قرار دهید و ذخیره کنید.

### ۵. Gemini CLI

در فایل `~/.gemini/settings.json` (یا `.gemini/settings.json` در سطح پروژه)، بلوک زیر را اضافه کنید:

```json
{
  "mcpServers": {
    "graphbpms-wiki": {
      "httpUrl": "https://wiki.graphbpms.ir/api/mcp"
    }
  }
}
```

### ۶. OpenAI Codex CLI

می‌توانید از طریق دستور زیر یا ویرایش مستقیم فایل `~/.codex/config.toml` سرویس را معرفی کنید:

```bash
codex mcp add graphbpms-wiki --url https://wiki.graphbpms.ir/api/mcp
```

معادل تنظیمات در فایل `~/.codex/config.toml`:

```toml
[mcp_servers.graphbpms_wiki]
url = "https://wiki.graphbpms.ir/api/mcp"
```

### ۷. Cursor

برای فعال‌سازی در سطح کل سیستم، فایل `~/.cursor/mcp.json` و برای فعال‌سازی در سطح یک پروژه، فایل `.cursor/mcp.json` را ایجاد یا ویرایش کنید (یا از مسیر **Settings → Tools & Integrations → MCP Servers** اقدام کنید):

```json
{
  "mcpServers": {
    "graphbpms-wiki": {
      "url": "https://wiki.graphbpms.ir/api/mcp"
    }
  }
}
```

### ۸. Visual Studio Code (GitHub Copilot)

در VS Code کلید ریشهٔ فایل پیکربندی `servers` است (نه `mcpServers`). در پوشهٔ پروژه، فایل `.vscode/mcp.json` را بسازید یا از Command Palette دستور `MCP: Add Server` را اجرا کنید:

```json
{
  "servers": {
    "graphbpms-wiki": {
      "type": "http",
      "url": "https://wiki.graphbpms.ir/api/mcp"
    }
  }
}
```

### ۹. Windsurf

در Windsurf از بخش **Settings → Cascade → MCP Servers** (فایل `~/.codeium/windsurf/mcp_config.json`) پیکربندی زیر را اضافه کنید:

```json
{
  "mcpServers": {
    "graphbpms-wiki": {
      "serverUrl": "https://wiki.graphbpms.ir/api/mcp"
    }
  }
}
```

### ۱۰. Cline و Roo Code

در تنظیمات افزونه (در VS Code)، بخش **MCP Servers → Configure MCP Servers** را باز کرده و سرور زیر را در فایل تنظیمات اضافه کنید:

```json
{
  "mcpServers": {
    "graphbpms-wiki": {
      "type": "streamableHttp",
      "url": "https://wiki.graphbpms.ir/api/mcp",
      "disabled": false
    }
  }
}
```

## اتصال سیستمی، برنامه‌نویسی و تست مستقیم

علاوه بر ابزارهای آماده، می‌توانید سرور MCP دانشنامه را به‌صورت مستقیم در ایجنت‌های اختصاصی، چت‌بات‌های سازمانی یا خطوط پردازش CI/CD یکپارچه کنید.

### ۱. تست سریع اتصال با MCP Inspector و cURL

ساده‌ترین راه برای بررسی گرافیکی ابزارها و اجرای تست تعاملی، استفاده از ابزار رسمی **MCP Inspector** است:

```bash
npx -y @modelcontextprotocol/inspector
```

در صفحهٔ بازشده، نوع انتقال را روی **Streamable HTTP** قرار دهید، آدرس `https://wiki.graphbpms.ir/api/mcp` را وارد کرده و روی **Connect** کلیک کنید.

برای آزمون مستقیم از ترمینال با `curl` (درخواست JSON-RPC 2.0 برای دریافت فهرست ابزارها):

```bash
curl -X POST https://wiki.graphbpms.ir/api/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "tools/list",
    "params": {}
  }'
```

نمونهٔ فراخوانی مستقیم ابزار `search_wiki_docs` با `curl`:

```bash
curl -X POST https://wiki.graphbpms.ir/api/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{
    "jsonrpc": "2.0",
    "id": 2,
    "method": "tools/call",
    "params": {
      "name": "search_wiki_docs",
      "arguments": {
        "query": "runProvider",
        "topK": 5
      }
    }
  }'
```

### ۲. اتصال از کد Node.js / TypeScript

پس از نصب بستهٔ رسمی `@modelcontextprotocol/sdk`، می‌توانید با `StreamableHTTPClientTransport` به سرویس متصل شوید:

```typescript
import { Client } from "@modelcontextprotocol/sdk/client/index.js";
import { StreamableHTTPClientTransport } from "@modelcontextprotocol/sdk/client/streamableHttp.js";

const transport = new StreamableHTTPClientTransport(
  new URL("https://wiki.graphbpms.ir/api/mcp")
);

const client = new Client({
  name: "my-graphbpms-agent",
  version: "1.0.0",
});

await client.connect(transport);

// دریافت فهرست ابزارها
const { tools } = await client.listTools();
console.log("Tools:", tools.map((t) => t.name));

// جستجو در مستندات دانشنامه
const searchResult = await client.callTool({
  name: "search_wiki_docs",
  arguments: {
    query: "شروع فرآیند از فرم با Custom JS",
    topK: 5,
  },
});

console.log(searchResult.content);
await client.close();
```

### ۳. اتصال از کد Python

با نصب کتابخانهٔ رسمی `mcp` (از طریق `pip install mcp`)، نمونهٔ زیر نحوهٔ اتصال و خواندن یک صفحه از ویکی را نشان می‌دهد:

```python
import asyncio
from mcp import ClientSession
from mcp.client.streamable_http import streamablehttp_client

MCP_URL = "https://wiki.graphbpms.ir/api/mcp"

async def main():
    async with streamablehttp_client(MCP_URL) as (read_stream, write_stream, _):
        async with ClientSession(read_stream, write_stream) as session:
            await session.initialize()

            # دریافت ماژول‌های اصلی دانشنامه
            navs = await session.call_tool(
                "list_wiki_navs",
                arguments={"parentId": "root", "language": 1},
            )
            print(navs.content[0].text)

            # مطالعه یک صفحه با مسیر آن
            page = await session.call_tool(
                "get_wiki_page",
                arguments={"path": "/Process/1627/1628", "maxChars": 8000},
            )
            print(page.content[0].text)

asyncio.run(main())
```

## نمونه پرامپت‌های کاربردی برای آزمون اتصال

پس از پیکربندی کلاینت، برای اطمینان از اینکه ایجنت واقعاً به سرور MCP دانشنامه گراف متصل شده و ابزارها را فراخوانی می‌کند، یکی از پرسش‌های زیر را امتحان کنید:

> [!NOTE]
> **نمونه پرسش‌های تست:**
>
> -   «با استفاده از MCP دانشنامه GraphBPMS، فهرست ماژول‌های اصلی ویکی را نمایش بده.»
> -   «از طریق مستندات GraphBPMS بررسی کن چطور در Custom JS فرم می‌توان یک Provider را با پارامتر ورودی و صفحه‌بندی (Paging) فراخوانی کرد و نمونه کد آن را بنویس.»
> -   «مستندات SharedApi و سطوح Verbose در شروع فرآیند GraphBPMS را از ویکی بخوان و تفاوت سطح ۳ و سطح ۶ را خلاصه کن.»
> -   «در دانشنامه گراف دربارهٔ تفاوت Provider و Public API جستجو کن و لینک صفحهٔ مرتبط را هم بده.»

## عیب‌یابی و پرسش‌های متداول

پلاگین جدیدی که در Antigravity ساختم نمایش داده نمی‌شود یا لوگوی آن لود نمی‌شود؛ علت چیست؟

سه مورد را بررسی کنید: (۱) مقدار `name` در `plugin.json` باید یکتا باشد؛ در صورت تداخل با یک پلاگین دیگر، دومی بدون خطا کنار گذاشته می‌شود. (۲) مقدار `logo` باید حتماً مسیر نسبی درون پوشهٔ پلاگین (مانند `assets/logo.svg`) و با پسوند مجاز باشد؛ URL یا مسیر مطلق نمایش داده نمی‌شود. (۳) اگر رابط دسکتاپ هنوز پوشهٔ جدید را کش نکرده است، صفحه را تازه‌سازی یا برنامهٔ Antigravity را یک بار مجدداً راه‌اندازی کنید.

در تست با cURL خطای 406 Not Acceptable دریافت می‌کنم؛ علت چیست؟

پروتکل MCP Streamable HTTP نیازمند ارسال هدر `Accept: application/json, text/event-stream` همراه با `Content-Type: application/json` است. نبود هر یک از این دو مقدار در هدر `Accept` باعث رد شدن درخواست توسط لایهٔ Transport می‌شود.

تفاوت کلیدهای `url`، `serverUrl` و `httpUrl` در فایل‌های تنظیمات چیست؟

پروتکل سرور برای همهٔ کلاینت‌ها یکسان است، اما نام کلید در فایل JSON هر ابزار متفاوت است: در **Google Antigravity**، **Cursor**، **VS Code** و **Claude Code** از `url`، در **Windsurf** از `serverUrl` و در **Gemini CLI** از `httpUrl` استفاده می‌شود. همچنین در **VS Code** کلید ریشه `servers` است، نه `mcpServers`.

کلاینت من فقط سرورهای محلی (stdio) را قبول می‌کند؛ چطور وصل شوم؟

اطمینان حاصل کنید Node.js روی سیستم نصب است، سپس در تنظیمات کلاینت دستور `npx` را با آرگومان‌های `["-y", "mcp-remote", "https://wiki.graphbpms.ir/api/mcp"]` تعریف کنید. ابزار `mcp-remote` به‌صورت شفاف ارتباط stdio محلی را به Streamable HTTP تبدیل می‌کند.

در شبکهٔ سازمانی (پشت پروکسی یا فایروال) اتصال برقرار نمی‌شود؛ چه مواردی را بررسی کنم؟

مطمئن شوید دسترسی خروجی HTTPS (پورت ۴۴۳) به دامنهٔ `wiki.graphbpms.ir` باز است. اگر از پروکسی سازمانی استفاده می‌کنید، متغیرهای محیطی `HTTPS_PROXY` و `NO_PROXY` را در محیط IDE یا ترمینال بررسی کنید و اتصال پایه را ابتدا با دستور `curl` بخش قبل تست نمایید.

چرا متن برخی صفحات بسیار طولانی به‌طور کامل در یک پاسخ برنمی‌گردد؟

ابزار `get_wiki_page` برای جلوگیری از پر شدن ناگهانی پنجرهٔ زمینهٔ مدل (Context Window)، به‌صورت پیش‌فرض حداکثر `16000` کاراکتر (تا سقف `40000` کاراکتر) برمی‌گرداند. در انتهای پاسخ برش‌خورده، پیام `Truncated` همراه با مقدار `offset` بعدی درج می‌شود تا ایجنت در صورت نیاز ادامهٔ صفحه را بخواند.
