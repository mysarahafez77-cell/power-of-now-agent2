---
name: marketing-strategy
description: Defines the foundational B2C Retail & F&B marketing strategy (Strategic Priorities, Brand Tier & Price Positioning, Egypt-adapted Distribution Model, Brand Values with real cost, and Brand Voice) grounded in Agent 1 evidence.
metadata:
  version: 1.0.0
  wave: wave-1
  domain: Retail & F&B (B2C — Egypt)
  sources:
    - https://github.com/sushpadhye6789/retail-marketing-skills/blob/main/skills/marketing-strategy/SKILL.md
    - https://github.com/sushpadhye6789/retail-marketing-skills/blob/main/skills/marketing-strategy/references/brand-tier-guide.md
    - Local Agent 1: .agent/skills/product-marketing/SKILL.md (Brand Values & Brand Voice sections)
---

# Marketing Strategy (Retail & F&B — B2C Egypt)

## الوظيفة (Role)
بناء الطبقة الاستراتيجية الثابتة للبراند: **إحنا مين، بنبيع لمين، ليه بنكسب، شريحتنا السعرية إيه، بنبيع إزاي، وبنركّز على إيه (وبنرفض إيه) دلوقتي؟** *(تدمج `Brand Values` و`Brand Voice` من `product-marketing` وتستغني عن وجود مهارة `product-marketing` منفصلة داخل `Agent 2`).*

## المدخلات (Inputs)
- مخرجات **`positioning`** (فرضيات التموضع، سلسلة القيمة، إطار الفئة).
- مخرجات **`consumer-segmentation`** و**`competitive-intelligence`**.
- بيانات **`Evidence Package`**: `business_profile` (`price_tier`, `price_tier_meta`, `price_transparency`, `sales_channels`), `menu_items`, `meta_ads`, `google_maps_data`, و`client_briefs` (لو فيه أهداف أو ميزانية مؤكدة).

## خطوات العمل والمنهجية المدمجة

### 1. الأولويات الاستراتيجية المقيدة (`Strategic Priorities` — من Retail)
- **2 إلى 4 أولويات فقط** للدورة الحالية — لو القائمة أطول من 4 فهي "قائمة أمنيات" وليست استراتيجية.
- **المُستبعَد صراحةً (`Explicitly Deprioritized`):** سمِّ حاجة واحدة على الأقل هنقول لها "لأ دلوقتي" وليه.
- **القيد الحاكم (`Binding Constraint`):** الميزانية / طاقة التشغيل / وضوح المنيو والأسعار / غياب التتبع (`unavailable` لو مش متوفر من العميل — اسأل العميل قبل الاعتماد).

### 2. شريحة البراند والتسعير (`Brand Tier & Price Positioning` — من `brand-tier-guide.md`)
صنّف البراند بناءً على **السعر الفعلي + قنوات البيع** (مش التقييم الشخصي):
- **`Budget`:** عند أو تحت وسيط الفئة — عروض وخصومات منتظمة ومتوقعة من العميل.
- **`Mid-market`:** حول وسيط الفئة — ينافس بقيمة واضحة، وعروض موسمية/مدروسة.
- **`Premium`:** أعلى بوضوح من الوسيط — خصومات انتقائية ومُؤطَّرة كحدث وليس خصم دائم.
- **`Luxury`:** أعلى بكثير وتجربة منتقاة — الحفاظ على السعر والندرة.
- **قاعدة مصرية حاسمة:** لو `price_tier` راجع `None` من `Agent 1` بسبب قلة العينات النشطة أو وجود `archived_price=true` فقط، تُكتب **`unavailable — يحتاج منيو / كتالوج حالي من العميل`** ولا يُفترض Tier من شكل اللوجو أو الصور!
- **قاعدة تحفظ الثقة للعينات الصغيرة:** أي تصنيف `Brand Tier` مبني على عيّنة أسعار فردية صغيرة (`samples_used < 5`) أو داخل كتالوج أغلبية أصنافه كومبو/عروض مجمّعة (`is_combo=true`) يجب وسمه صراحةً **`tentative / low-confidence`** حتى تتوفر بيانات المنيو/الكتالوج الكامل ومقارنة أسعار فعالة وحالية للمنافسين.

### 3. نموذج التوزيع والبيع الفعلي في مصر (`Egypt Retail & F&B Distribution Model`)
*(ممنوع افتراض وجود Online Store أو Wholesale/Dealers لكل عميل!)* — علّم على الموجود فقط بالدليل من `Agent 1` أو مدخل العميل:
- **فرع فعلي / صالة (`Dine-in / Physical Store`)**
- **تيك أواي (`Takeaway / Pickup`)**
- **دليفري داخلي (`Own Delivery — Phone / WhatsApp`)**
- **تطبيقات التوصيل (`Aggregators` — عند رصدها فقط)**
- **بيع أونلاين / DM (`Social Inbox / WhatsApp Catalog / Website` — عند إثباته فقط)**
- **تجزئة/جملة (`Wholesale`):** `not applicable` افتراضياً إلا لو البراند بيبيع جملة فعلاً.

### 4. قيم البراند بالتكلفة الفعلية (`Brand Values` — مدمج من `product-marketing`)
- **3–5 قيم** بجملة بسيطة تتقال في السوق (مش كلمات فارغة زي "الجودة والابتكار").
- **كل قيمة لازم معها سطر `What it costs us:`** (الحاجة اللي القيمة بتمنعنا نعملها أو بتكلفنا فعلاً). لو مفيش دليل من بيانات البراند، سيبها مسودة مقترحة لاعتماد العميل.

### 5. صوت البراند (`Brand Voice` — مدمج من `product-marketing`)
- **3–4 صفات صوت**، كل صفة بجدول: `Means` \| `Doesn't mean` \| `Real line` (مأخوذة من بوستات/كابشن/إعلانات حقيقية من `Agent 1`).
- ضبط الـ Tone بالعامية المصرية حسب السياق (`عروض وبيع`, `رد على شكوى/سؤال سعر`, `ريلز وتوعية`).

## المخرجات (Outputs)
1. **ملخص الاستراتيجية (صفحة واحدة قابلة للاعتماد):**
   - `Strategic Priorities` (2–4 + المستبعد + القيد الحاكم)
   - `Brand Tier & Price Positioning` (بالدليل أو `unavailable`)
   - `Egypt B2C Distribution Model` (القنوات المثبتة فقط)
   - `Brand Values` (بالتكلفة الفعلية — مسودة لاعتماد العميل)
   - `Brand Voice` (بالعامية المصرية + أمثلة حقيقية)
2. **2–3 اتجاهات استراتيجية** متمايزة بالمقايضة الواضحة (`Multiple Strategy Directions`).
3. قائمة القرارات المعلّقة على العميل (ميزانية، طاقة المطبخ / مخزون المقاسات والفرع، هامش الربح، هدف الشهر).

## القيود والأدلة (Evidence & Limitations Rules)
- لا تضع خطة تنفيذ أسبوعية أو تقويم بوستات هنا (مكانها `Wave 2`: `marketing-plan` و`content-calendar`).
- لا تحدد `Brand Tier` من أسعار `archived_price=true` أو إعلان واحد معزول.
- كل قسم قيمي أو قراري غير مؤكد يُوسم **`draft_for_client_confirmation`**.

## التسليم للمهارة التالية (Handoff)
تُسلّم الأولويات الاستراتيجية و`Brand Tier` والقنوات المثبتة والقيود الحاكمة إلى **`opportunity-analysis`** لترتيب الفرص العملية بناءً عليها.

## المراجع الأصلية (Sources)
- [sushpadhye6789/retail-marketing-skills — marketing-strategy/SKILL.md](https://github.com/sushpadhye6789/retail-marketing-skills/blob/main/skills/marketing-strategy/SKILL.md)
- [sushpadhye6789/retail-marketing-skills — brand-tier-guide.md](https://github.com/sushpadhye6789/retail-marketing-skills/blob/main/skills/marketing-strategy/references/brand-tier-guide.md)
- المرجع المحلي المدمج: `power-of-now-os/.agent/skills/product-marketing/SKILL.md`
