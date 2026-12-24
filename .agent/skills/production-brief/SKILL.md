---
name: production-brief
description: Unified Egyptian Retail & F&B campaign production brief preventing message/offer/SKU drift across social, ads, branch/POS, and DM/phone scripts, with sector-specific mobile-friendly Shot Lists and T34 multi-campaign readiness.
metadata:
  version: 1.0.0
  wave: wave-2a
  routing: conditional
  trigger_condition: "When drafting a unified single-campaign production brief (Message / Offer / SKU / DM Script) after strategy approval"
  domain: Retail & F&B (B2C — Egypt)
  sources:
    - https://github.com/sushpadhye6789/retail-marketing-skills/blob/main/skills/compound-marketing/references/campaign-brief-template.md
    - Local Agent 1 logical refs (pending Wave 2B Wing 3 migration): video/edit-anatomy, ad-creative/hook-system, ad-creative/short-form-video-specs
---

# Production Brief (Retail & F&B — B2C Egypt)

> **حوكمة إلزامية (`VoC < 5` & `Fact vs. Inference`):** افصل بصرياً بين **حقيقة مرصودة من `Agent 1`** و**استنتاج `PoN`** و**`[Human Entry Required]`**. أي وعد أو `Persona` مبنية على `< 5` نقاط `VoC` مستقلة تُوسم **`tentative`**.
>
> **فصل الملكية (`Shot List`):** تفاصيل اللقطات والزوايا والـ `Beat Sheet` مملوكة حصرياً لمهارة **[`video`](../video/SKILL.md)**؛ يكتفي `production-brief` بتوحيد `The One Message`, `Exact Offer Terms`, `SKUs`, و`DM/POS Script` والإشارة إلى `video` للتنفيذ التصويري.

## الوظيفة (Role)
إنتاج **موجز حملة وتصوير من صفحة واحدة** يضمن **توحيد الرسالة والعرض والصنف (`SKU / Item`)** بين كل القنوات (السوشيال، الإعلانات، الفرع/`POS`، وسكريبت الرد في `DM`/التليفون)، مع **ورقة تصوير ميداني بالموبايل (`Shot List`) بالعامية المصرية** مهيأة للتنفيذ الفوري بدون تعقيد استوديوهات.

## المدخلات (`Inputs`)
- حزمة **`Evidence Package`** (`menu_items`, `offers_log`, `meta_ads`, `top_reels`, `google_maps_data`, `business_profile`).
- مخرجات `Wave 1`: **`positioning`** (`Key Message Hypothesis`), **`marketing-strategy`** (`Brand Voice`, `Brand Tier`, القنوات المثبتة).
- مخرجات `Wave 2A`: **`content-calendar`** (وأهم مخرجات **`fnb-menu-engineering`** للمطاعم فقط).
- ملاحظات نظافة الحساب المرصودة (إن وُجدت، مثل خطأ إملائي في الغلاف أو نقص `opening_hours` على Maps).

## المنهجية والهيكل الموحّد

### 1. قالب موجز الحملة المانع لانجراف الرسالة (`Unified Campaign Brief`)
مستوحى من `campaign-brief-template.md` (`Blank template` & `Fill-in prompts`) ومجهّز لتعدد الحملات (`T34` / `public.brand_campaigns`):

```markdown
### <اسم الحملة> — Campaign Brief (v1)
- **Campaign Metadata (`T34` Ready):** `campaign_id` (مقترح) | `brand_id` | `status: draft_for_client_confirmation` | `parent_strategy_version`
- **Dates:** من <تاريخ البداية> إلى <تاريخ النهاية> (محدّد لا مفتوح)
- **Channels Running:** <سمِّ كل قناة فعلياً بالاسم: Facebook / Instagram / Paid Meta Ads / Branch & POS / DM & Phone Script / Google Maps — لا تفترض TikTok أو Website بلا دليل>
- **The One Message:** <سطر واحد موحد عبر كل القنوات مرتبط بـ positioning و evidence>
- **The Exact Offer Terms:** <السعر، المكونات/القطع المشمولة، مدة العرض، شروط التوصيل/الاستبدال، أو "لا يوجد خصم — حملة بناء ثقة/محتوى">
- **Featured SKUs / Items:** <أسماء وأسعار الأصناف/القطع المحددة بالاسم — ممنوع عبارة "الأكثر مبيعاً" المفتوحة>
- **DM / Phone / POS Reply Script:** <سطرين بالعامية المصرية يوحّدوا رد الموظف مع الإعلان والكابشن>
- **Visual & Brand Hygiene Notes:** <ألوان/هوية + أي خطأ مرصود على حساب العميل يحتاج تصحيحاً قبل الحملة>
- **What's Explicitly NOT in This Campaign (`Scope Boundary`):** <ما لا تشمله الحملة صراحةً لمنع تشتيت الفريق>
```

> **بوابة الاتساق (`Cross-Channel Consistency Check`):** لو لم تستطع الإجابة على (1) الرسالة الواحدة، (2) شروط العرض بالظبط، و(3) الأصناف المحددة بالاسم بإجابة **مفردة** مش نطاق خيارات — فالبريف **غير جاهز** للتصوير أو النشر.

### 2. هيكل الـ Hook والمونتاج العملي (مرجع منطقي لـ `Wave 2B`)
مسترشد هيكلياً (بدون نسخ حرفي) بـ `hook-system` و`edit-anatomy` و`short-form-video-specs`:
- **الـ Hook الثلاثي (أول 0–3 ثوانٍ — قاعدة عدم التكرار):**
  - `Visual Action` (ماذا يحدث في الصورة) + `Spoken Line` (أول جملة صوت) + `On-Screen Text` (نص الشاشة للمشاهدة الصامتة) — **الثلاثة يكمّلوا بعض، لا يكرروا نفس الجملة**.
- **الـ `Beat Sheet` المختصر للمونتاج (جدول واحد لكل ريل):** `Beat | Time | Shot | On-Screen Text | Audio / SFX | Cut`، بإيقاع قص سريع (`0.5–2s` للقطات التغطية `B-roll`) ووصلة `On-Ramp` منطقية من الـ Hook إلى جسم الفيديو (ثواني `3–15`).
- **مواصفات الموبايل الرأسي (`9:16`):** `1080×1920`، `30fps`، وتثبيت كل النصوص المهمة داخل **المنطقة الآمنة في المنتصف** (بعيد عن الأعلى/الأسفل/اليمين)، ونظام **التصوير بثلاث زوايا** (`Close / Medium / Wide`) لمقاطع قصيرة `2–3` ثوانٍ لتسهيل التقطيع على CapCut.
- **الصوت:** للمحتوى العضوي (`Organic`) يمكن النشر بصوت طبيعي/صوت المنتج وإضافة الصوت الرائج داخل التطبيق؛ وللإعلانات المدفوعة (`Paid`) يُدمَج الصوت والموسيقى المرخّصة داخل الفيديو.
- **سلّم الدقة (`Fidelity Laddering`):** الزوايا الجديدة (`Hunches`) تُختبر بتصوير موبايل سريع ومنخفض التكلفة أولاً؛ الإنتاج العالي يُصرف فقط على زاوية أثبتت تفاعلاً فعلياً.

### 3. ورقتا التصوير الميداني (`Mobile Shot Lists` بالمصري)
> **إطار المدة الكاملة لريلز `15–30` ثانية:** القالب الأساسي هنا يغطي هيكل ريل كامل (`Hook [0–3s]` + **`Body`: `2–3` لقطات توضيح/دليل حقيقية** + `Offer/Proof` + `CTA` واضح) — **وليست** لقطة مقتضبة مدتها `9` ثوانٍ فقط. اضبط مدد اللقطات (`2–5s` للقطة مع تقطيع `B-roll` سريع) لتناسب طول الرسالة الفعلي.

#### نموذج (أ) — لقطاع المطاعم (`F&B`)
| # | اللقطة (`Shot`) | الزاوية والمدة | الهدف الصوتي/البصري | ملاحظة سريعة |
|---|---|---|---|---|
| 1 | لحظة التجهيز الساخنة / الشواية أو القلي | Close (`2–3s`) | صوت الطشة / القرمشة / بخار | إضاءة قريبة من مصدر طبيعي أو Ring Light |
| 2 | تجميع الطبق / الساندوتش أو الكومبو كامل | Medium (`2–3s`) | إبراز الحجم والمكونات والصوص | لا تخفي أي مكون غير مشمول بالعرض |
| 3 | لحظة الكسر / الجبنة / القطعة الأولى | Close (`2–3s`) | لقطة `Money Shot` للـ Hook | تثبيت الموبايل تماماً أثناء الحركة |
| 4 | الطاولة أو باكدج التسليم + كارت السعر/العرض | Wide (`2–3s`) | إثبات المكان/التغليف ووضوح العرض | كتابة السعر داخل المنطقة الآمنة |

#### نموذج (ب) — لقطاع الملابس والريتيل (`Apparel / Retail`)
| # | اللقطة (`Shot`) | الزاوية والمدة | الهدف البصري | ملاحظة سريعة |
|---|---|---|---|---|
| 1 | لقطة الـ Fit الكامل بالحركة (مشي أو لفّة داخل الفرع) | Wide/Medium (`2–3s`) | إبراز شكل التلبيس الحقيقي | توضيح طول/وزن الموديل إن متاح |
| 2 | `Close-up` على الخامة والتقفيل والسوستة/التطريز | Close (`2–3s`) | إثبات جودة الخامة للعميل | لا تذكر ضمان خامة إلا لو مؤكد من العميل |
| 3 | جدول/لقطة عرض المقاسات والألوان المتاحة | Medium (`2–3s`) | تقليل أسئلة `"مقاساته ايه؟"` | على استاند واضح أو تتابع سريع للألوان |
| 4 | نص الشاشة للسعر والمقاس + واجهة الفرع/عنوانه | Medium/Text (`2–3s`) | إزالة احتكاك `hidden_dm` وتوجيه الشراء | نص واضح داخل المنطقة الآمنة |

## المخرجات (`Outputs`)
1. **صفحة واحدة `Campaign Brief`** (تشمل `T34 Metadata` + `Channels` + `Message` + `Offer` + `SKUs` + `DM/POS Script` + `Scope Boundary`).
2. **مصفوفة `Hook` ثلاثية** (1–2 هوك متمايزين مرتبطين بلغة الجمهور الفعلية).
3. **`Beat Sheet` مختصر** + **`Shot List`** مطابقة للقطاع الصحيح فقط (`F&B` **أو** `Apparel/Retail`).
4. **قائمة تدقيق ما قبل التصوير/النشر (`Hygiene Checklist`)**: تصحيح الأخطاء الإملائية المرصودة، تحديث `opening_hours` على Maps، تأكيد السعر/المخزون من العميل.

## القيود والأدلة (`Evidence & Limitations Rules`)
- **لا تخلط نماذج التصوير:** استدعِ نموذج `F&B` للمطاعم فقط ونموذج `Apparel/Retail` للملابس فقط.
- **لا وعود أو أسعار غير مثبتة**؛ أي سعر/ضمان/مدة عرض ناقصة تُكتب `[يُؤكَّد مع العميل قبل النشر]`.
- لا تضع مسارات محلية ثابتة (`C:\...`) داخل أي بريف مُسلَّم للعميل.
- التزم بقواعد الحوكمة الـ 8 وخاصة `Human Approval` قبل أي تصوير أو إنفاق إعلاني.

## التسليم للمهارة التالية (`Handoff`)
جاهز للتسليم مباشرة لفريق التصوير والمونتاج والفرع، ومهيّأ للربط مستقبلاً بمهارات **`Wave 2B`** (`marketing-plan`, `performance-analysis`, `compound-learning`, وهجرة أدوات `Wing 3` للنسخ الإعلاني والفيديو).

## المراجع الأصلية (`Sources`)
- [sushpadhye6789/retail-marketing-skills — campaign-brief-template.md](https://github.com/sushpadhye6789/retail-marketing-skills/blob/main/skills/compound-marketing/references/campaign-brief-template.md)
- مراجع منطقية محلية (بانتظار هجرة `Wave 2B` من `Wing 3`): `video/edit-anatomy`, `ad-creative/hook-system`, `ad-creative/short-form-video-specs`.
