# Prompts جاهزة — Power BI MCP Server

قوالب جاهزة للاستخدام مع السيرفر. كل prompt ليه ملف خاص فيه الوصف والـ arguments والنص.

## الفهرس

| Prompt | بيعمل إيه | الملف |
|---|---|---|
| `build-dashboard` | يبني داشبورد كامل من وصف بالعربي (الـ pipeline كله A–E) | `build-dashboard.md` |
| `ask-data` | يجاوب سؤال بالعربي عن الداتا بـ DAX، ويعرض chart لو مناسب | `ask-data.md` |
| `add-visual` | يضيف chart واحد لصفحة موجودة | `add-visual.md` |
| `audit-model` | يراجع الموديل (BPA + DAX lint + star schema) ويطلع تقرير بالعربي | `audit-model.md` |
| `explain-dax` | يشرح measure أو formula بـ DAX بلغة بسيطة | `explain-dax.md` |
| `rebuild-arsenal` | الديمو: يعيد بناء داشبورد Arsenal كامل بالـ agent | `rebuild-arsenal.md` |

## إزاي تستخدمهم

- **من MCP client:** اختار الـ prompt من قائمة الـ prompts (بعد تسجيلهم في `src/server.py` — شوف الملاحظة تحت)، واملأ الـ arguments.
- **أو يدويًا:** انسخ نص الـ prompt من ملفه، وبدّل اللي بين `{{}}` بالقيم بتاعتك، والصقه للـ agent.

## ملاحظة

الـ prompts دي قوالب جاهزة. تسجيلهم كـ MCP prompts في `src/server.py` هييجي مع طبقة الـ gating، بعد ما الـ tests تبقى خضرا — عشان التسجيل بيلمس الكود، والـ parity tests بتفرض إن الـ prompts والأدوات والـ docs متطابقين.
