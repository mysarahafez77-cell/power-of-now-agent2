---
name: marketing-plan
description: Builds a lean, executable 90-day / 12-week AARRR marketing plan for small Egyptian Retail & F&B brands (adapted from retail-marketing-skills 13-section plan + JaredYin campaign-contract discipline), ready for T34 multi-campaign tracking without assuming unproven channels or invented budgets.
metadata:
  version: 1.0.0
  wave: wave-2b-1
  routing: conditional
  trigger_condition: "When converting approved Wave 1 strategy into a Master Campaign Card, Sub-Campaigns, Activation Tracks, or DRASCI plan"
  domain: Retail & F&B (B2C — Egypt)
  sources:
    - https://github.com/sushpadhye6789/retail-marketing-skills/blob/main/skills/marketing-plan/SKILL.md
    - https://github.com/JaredYin/growth-skills/blob/main/skills/campaign-planning/SKILL.md
---

# Marketing Plan (Retail & F&B — B2C Egypt)

## الوظيفة (Role)
تحويل مخرجات `Wave 1` و`Wave 2A` إلى **خطة عمل تنفيذية لمدة `90` يوماً (`Weeks 1–12`)** مرتّبة بمنهجية **`AARRR`** ومرنة لميزانية وفريق محل أو مطعم مصري صغير — مع إمكانية تجميد عقد حملة مفردة (`Campaign Contract`) جاهزة لربط `T34` / `public.brand_campaigns` مستقبلاً.

## المدخلات (`Inputs`)
- حزمة **`Evidence Package`** و`missing_data_flags` من `Agent 1`.
- مخرجات `Wave 1`: **`customer-research`**, **`consumer-segmentation`**, **`competitive-intelligence`**, **`positioning`**, **`marketing-strategy`** (`Strategic Priorities`, `Brand Tier`, القنوات المثبتة), و**`opportunity-analysis`**.
- مخرجات `Wave 2A`: **`fnb-menu-engineering`** (للمطاعم فقط), **`content-calendar`**, و**`production-brief`**.
- مدخلات العميل المؤكدة في `client_briefs` (إن وُجدت: ميزانية، فريق، أهداف، طاقة تشغيل، `Food Cost %` أو هوامش، وقنوات الطلب الفعلية).

## المنهجية المدمجة والمتكيفة لمصر

### 1. المراحل الثلاث (`The Three Phases` — من `retail-marketing-skills`)
1. **`Phase 1 — INIT` (القراءة والفجوات):** اجمع بيانات `Agent 1` و`client_briefs`، واحصر الفجوات الحاكمة (`unavailable`) قبل اقتراح أي إنفاق.
2. **`Phase 2 — REVIEW` (مسودة وتأكيد مع المالك):** اعرض كل قسم للمراجعة والاعتماد البشري (`Approve / Adjust / Defer`)؛ **لا يُعتمد أي هدف أو ميزانية تلقائياً**.
3. **`Phase 3 — FINALIZE` (إصدار موثّق ومؤرَّخ):** جمّع النسخة النهائية برقم إصدار (`v1`, `v2`, ...) دون مسح النسخ المؤكدة السابقة.

### 2. قالب **`Master Campaign Card`** المبسّط (`8` كتل بدلاً من `13` قسماً)
مضغوط ليخدم المحلات والمطاعم الصغيرة في مصر ويغذّي الداشبورد مباشرةً:
1. **بيانات المشروع:** `Campaign Name` / `Owner` / `Markets` / `Start & End Date` / `Agency Lead = Power of Now` / `Sign off`.
2. **`Sub-Campaigns` المرتبطة:** الاسم | الدور | المرحلة في القمع | `Impact / Effort` | وسم `Phase 1: Entry-Wedge Z` مقابل `Phase 2: توسّع لاحق` | وسم `ANSOFF` اختياري *(الافتراضي: `Market Penetration`)*.
3. **الأهداف:** التجارية (`Business Objectives`) + التسويقية المرتّبة (`Ranked Marketing Objectives`).
4. **المحددات الإلزامية (`Mandatories`):** `T's & C's` / `Product Specs` / `Legal Notes` / `Other`.
5. **المخرجات الرئيسية (`Key Deliverables`):** `Creative Strategy & Approach` + `Media Strategy & Flow Plan`.
6. **الجدول الزمني والميزانية (`Timeline & Reverts`):** `1st Revert` / `2nd Revert` / `Sign off` (`Week 1..4` أو تواريخ بشرية) + ميزانيات `Creative / Media / إضافي` ← **`[Human Entry Required]`**.
7. **مؤشرات الأداء (`KPIs`):** `Baseline` (من `Agent 1`) ← طريقة القياس ← `Target` (`[Human Entry Required]`) + `North Star Metric` + `Scoring System`.
8. **خريطة التفعيل (`Activation Tracks`):** فصل صريح بين **`Tentpole`** (حملة قصة وموسم: رمضان، العيدين، الصيف، العودة للمدارس، بلاك/وايت فرايدي) و**`Promo`** (خصم/تصفية/عرض محدد بوقت) + ربطها بـ **`3-Phase Content Cards`** (`Trigger → Engagement → Influence/Conversion`).

### 3. تجميد عقد الحملة المفردة (`Freeze The Campaign Contract` — من `JaredYin`)
عند تخطيط أي حملة منفردة، ثبّت: القرار والمالك، التواريخ المحدّدة، الشريحة وموقف الشراء، العرض وشروطه بالظبط، القناة ودورها، نقطة الدخول (`Branch / Phone / DM / WhatsApp / Verified Link`)، قاعدة التوقف (`Stop / Kill Criterion`)، وتاريخ مراجعة النتائج (`Postmortem`).

### 4. جدول **`DRASCI` المبسّط + `Team Roster`** (بدلاً من `Agency 1..4`)
*(قاعدة صارمة: حرف **`A`** واحد فقط لكل صف)*:
| النشاط | العميل (`Client`) | الوكالة (`Power of Now`) | اختياري (`Shooter / Media Buyer`) |
|---|---|---|---|
| `Briefing` | **`A / C`** | **`R`** | `I` |
| `Budget allocation` | **`A / R`** | `C` | `I` |
| `Media Strategy` | `A` | **`R`** | `C` |
| `Media & Channel Selection (incl. Influencers)` | `A` | **`R`** | `C` |
| `Digital Strategy` | `A` | **`R`** | `I` |
| `Digital Channel Selection` | `A` | **`R`** | `I` |
| `Content Calendar sign off` | **`A`** | **`R`** | `I` |

**`Team Roster` مبسّط:** `Name | Role` (يُملأ بشرياً: **`[Human Entry Required]`**).

## المخرجات (`Outputs`)
1. **`Master Campaign Card`** (الـ `8` كتل شاملة `Sub-Campaigns` وفصل `Tentpole / Promo` — موسومة `draft_for_client_confirmation`).
2. **عقد حملة مفردة (`Campaign Contract`)** جاهز للربط مع `production-brief` و`3-Phase Content Cards`.
3. **جدول `DRASCI` المبسّط + `Team Roster`** + قائمة القرارات المفتوحة (`[Human Entry Required]`: الميزانية، الهوامش، `Targets`).

## القيود والأدلة (`Evidence & Limitations Rules`)
- **لا تفترض قنوات غير مثبتة:** ممنوع إدراج `Email Automation` أو `Online Store` أو تطبيقات توصيل (مثل `Talabat`) كمهام تنفيذية فعلية قبل التحقق من وجودها وموافقة العميل.
- **لا تخترع ميزانيات أو عوائد:** أي رقم ميزانية/مبيعات/`CAC`/`ROAS` غير وارد من العميل يُكتب **`unavailable — open decision`** (لا يُخمَّن).
- التزم بتوزيع `70 / 20 / 10` للجهد (الأولوية للأساس المثبت، ثم الخطوة التالية، ثم تجريب محدود) وبقدرة فريق المحل الصغير فعلاً.
- التزم بقواعد الحوكمة الـ 8 وبقاعدة `Human Approval` قبل أي إنفاق أو إطلاق.

## التسليم للمهارة التالية (`Handoff`)
تُسلّم المراحل والمواعيد والـ `Campaign Contract` إلى التنفيذ الميداني (`content-calendar` + `production-brief`)، ثم تُراجَع مخرجاتها في **`performance-analysis`**.

## المراجع الأصلية (`Sources`)
- [sushpadhye6789/retail-marketing-skills — marketing-plan/SKILL.md](https://github.com/sushpadhye6789/retail-marketing-skills/blob/main/skills/marketing-plan/SKILL.md)
- [JaredYin/growth-skills — campaign-planning/SKILL.md](https://github.com/JaredYin/growth-skills/blob/main/skills/campaign-planning/SKILL.md)
