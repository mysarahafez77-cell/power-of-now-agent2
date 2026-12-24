---
name: sales-enablement
description: Egyptian B2C agency sales enablement skill (Pitch-the-Fix WhatsApp/Call opener, 5-step objection handling table, 6-slide sales narrative arc, and Discovery/WTP questions) strictly scoped to Entry-Wedge Z Only and verified Agent 1 evidence.
metadata:
  version: 1.0.0
  wave: wave-2c
  routing: conditional
  trigger_condition: "When preparing client outreach, discovery call briefs, technical proposals, 6-slide sales decks, or objection handling (Entry-Wedge Z Only)"
  domain: Retail & F&B (B2C — Egypt)
  sources:
    - https://github.com/boringmarketer/boring-marketing-skills/blob/main/skills/pitch-the-fix/SKILL.md (MIT)
    - https://github.com/coreyhaines31/marketingskills/blob/main/skills/sales-enablement/SKILL.md (MIT)
    - https://github.com/Fearofsnakes/pmm-skillset/blob/main/skills/tier-3/sales-narrative/SKILL.md (MIT)
---

# Sales Enablement (Agency Outreach & Discovery — Egypt B2C)

> **حوكمة إلزامية (`VoC < 5` & `Fact vs. Inference`):** افصل دائماً بين **حقيقة مرصودة من `Agent 1`** و**استنتاج `PoN`** و**إدخال بشري مطلوب `[Human Entry Required]`**. أي افتراض عن العميل أو جمهوره مبني على أقل من **`5` نقاط `VoC` مستقلة** يُوسم صراحةً **`tentative`**.

## الوظيفة (Role)
إنتاج حقيبة البيع والتحضير الداخلي لوكالة **Power of Now** (`§2` رسالة الافتتاح، `§3` المقترح الفني، `§4` عرض الـ `6` شرائح، و`§5` أسئلة الاجتماع والاعتراضات) بصياغة **مصرية مهنية مختصرة** مبنية حصرياً على أدلة **`Agent 1`** الموثّقة — وببيع **`Entry-Wedge Z Only`** (إصلاح محدود وواضح) لا الريتينر الكامل في أول تواصل.

## المدخلات (`Inputs`)
- حزمة **`Evidence Package`** وخصوصاً: عطل واحد بارز وموثّق من شاشة العميل أو إعلانه (`sales_leak`, `content_gap`, `ads_gap`, أو `hidden_dm`).
- مخرجات `Wave 1`: **`positioning`** (`TOWS` + بدائل التموضع)، **`opportunity-analysis`** (`Impact / Effort`)، و`demo_asset` جاهز للمعاينة.
- قواعد الوكالة: **`Client ICP`** (من رادار الصيد الداخلي — مفصول تماماً عن **`Buyer Persona`** للعميل النهائي).

## المكونات الـ 4 الإلزامية

### 1. افتتاحية `Pitch-the-Fix Opener` (واتساب / مكالمة — `< 120` كلمة)
مستلهمة من `pitch-the-fix` ومكيّفة لمصر (بدلاً من الإيميل البارد الأجنبي):
- **القاعدة:** لا تبع `"إدارة سوشيال ميديا"` أو `"باقة شهرية"` في أول رسالة. قدّم **عطلاً واحداً مثبتاً بالدليل من شاشة العميل نفسها** وإصلاحاً صغيراً واضحاً.
- **الترتيب:**
  1. **التعريف السريع:** جملة واحدة عنك وماذا فحصت فعلياً (بدون مقدمات عامة).
  2. **العطل الواحد بالدليل:** اقتباس أو ملاحظة رقمية موثّقة من حساب العميل نفسه (`observed_fact`).
  3. **أثره بلغة الزبون:** ماذا يضيّع هذا العطل يومياً بدون إحصائيات مخترعة.
  4. **إصلاح `Entry-Wedge Z`:** خطوة عملية محدودة النطاق والوقت (`[Human Entry Required]` للسعر النهائي).
  5. **السؤال منخفض الجهد:** `"تحب أبعتلك الـ Demo/السكرين شوت اللي جهزته لحسابكم؟"`

### 2. جدول الرد على الاعتراضات (`5-Step Objection Table`)
مستلهم من `coreyhaines31/marketingskills — sales-enablement`:

| # | الفئة | الاعتراض حرفياً (كما يُسمَع) | السبب الحقيقي وراءه | رد مختصر (بالعامية المهنية) | الدليل المساند (من `Agent 1` فقط) | سؤال المتابعة |
|---|---|---|---|---|---|---|
| 1 | السعر | "غالي / مفيش ميزانية دلوقتي" | عدم وضوح العائد أو الخوف من التزام طويل | `[رد مربوط بـ Entry-Wedge Z]` | `[دليل/Demo أو unavailable]` | `[سؤال فتح حوار]` |
| 2 | التوقيت | "مش وقته دلوقتي" | انشغال التشغيل أو موسم | ... | ... | ... |
| 3 | المنافس | "شغالين مع حد تاني" | تكلفة التغيير أو الخوف من تكرار تجربة سيئة | ... | ... | ... |
| 4 | صاحب القرار | "هارجع لشريكي / المدير" | يحتاج ملخصاً مقنعاً في صفحة واحدة | ... | ... | ... |
| 5 | الوضع الحالي | "الدنيا ماشية تمام" | غير مدرك لتسريب الطلبات | ... | ... | ... |

### 3. قوس السرد للعرض التقديمي (`Sales Narrative` — `6` شرائح)
مستلهم من `Fearofsnakes/pmm-skillset — sales-narrative`:
1. **الشريحة 1 — الواقع اتغيّر (`Context`):** إزاي الزبون في الإسماعيلية/المدينة بيقرر يطلب النهاردة من الموبايل.
2. **الشريحة 2 — فين التسريب (`Tension`):** عطل واحد حقيقي مرصود في حساب العميل (`observed_fact`).
3. **الشريحة 3 — ليه الطريقة الحالية مش كفاية (`Status Quo Cost`):** أثر الفجوة على الرسائل والطلبات (بدون أرقام مخترعة).
4. **الشريحة 4 — البديل المبسّط (`Entry-Wedge Z`):** ليه نبدأ بـ `Z` (مرتفع الأثر / قليل المجهود من `Impact/Effort`) قبل أي توسّع.
5. **الشريحة 5 — الدليل (`Demo Asset`):** نموذج عملي مصمّم للبراند نفسه (`Show, Don't Pitch`).
6. **الشريحة 6 — الخطوة الأولى (`Next Step`):** نطاق واضح + مدة + `[Human Entry Required]` للسعر + سؤال الاعتماد.

### 4. أسئلة `Discovery / WTP` لاجتماع الـ `15` دقيقة (`client_briefs` الداخلي فقط)
- **أسئلة سد البيانات (`Missing Data`):** أعلى `5` أصناف مبيعاً، نسبة الصالة vs الدليفري/الشحن، متوسط الطلب الفعلي، وميزانية الإعلان المتاحة (`[Human Entry Required]`).
- **أسئلة استكشاف `WTP` (`Van Westendorp` المكيّفة — استكشاف فقط):**
  1. السعر الذي يعتبره العميل **مرتفعاً جداً** ليرفض الشراء؟
  2. السعر الذي يعتبره **رخيصاً لدرجة الشك في الجودة**؟
  3. السعر **المرتفع لكن قد يجرّبه**؟
  4. السعر الذي يشعر معه أنه **صفقة ممتازة**؟
  - *تنبيه `Zero Assumptions`:* هذه الأسئلة **للاستكشاف الداخلي مع المالك فقط** — ممنوع اختلاق إجاباتها أو اعتبارها إثباتاً لمرونة سعرية أو ربحية.

## القيود والأدلة (`Evidence & Limitations Rules`)
- **لا أسعار نهائية مخترعة:** أي تسعير لخدمات الوكالة أو ميزانية إعلانية يُكتب **`[Human Entry Required]`**.
- **بوابة النظافة:** راجع جميع رسائل الواتساب والعرض عبر `Arabic AI-Tells & Hygiene Gate` في `copywriting` (`ai-tells.md`).
- **اعتماد بشري إلزامي (`Human Approval`):** لا يُرسَل أي عرض أو رسالة لعميل فعلي قبل موافقة المؤسس الصريحة.

## المراجع الأصلية (`Sources`)
- [boringmarketer/boring-marketing-skills — pitch-the-fix/SKILL.md (MIT)](https://github.com/boringmarketer/boring-marketing-skills/blob/main/skills/pitch-the-fix/SKILL.md)
- [coreyhaines31/marketingskills — sales-enablement/SKILL.md (MIT)](https://github.com/coreyhaines31/marketingskills/blob/main/skills/sales-enablement/SKILL.md)
- [Fearofsnakes/pmm-skillset — sales-narrative/SKILL.md (MIT)](https://github.com/Fearofsnakes/pmm-skillset/blob/main/skills/tier-3/sales-narrative/SKILL.md)
