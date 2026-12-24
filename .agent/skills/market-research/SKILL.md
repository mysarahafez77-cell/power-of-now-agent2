---
name: market-research
description: Egypt-specific Retail & F&B market context, seasonality (Ramadan, Eids, Summer, Back-to-School, Winter & Black/White Friday), consumer shifts, non-Cairo saturation, and purchasing-power risk analysis — strictly refusing unattributed growth rates or market sizes.
metadata:
  version: 1.0.0
  wave: wave-2b-2
  routing: conditional
  trigger_condition: "When framing seasonal Activation Tracks (Ramadan, Eids, Summer, Back-to-School, White Friday) or purchasing-power context"
  domain: Retail & F&B (B2C — Egypt)
  sources:
    - https://github.com/msitarzewski/agency-agents/blob/main/product/product-trend-researcher.md (structural ref only: ### Trend Identification Process)
---

# Market Research (Egypt — Retail & F&B)

> **حوكمة إلزامية (`VoC < 5` & `Fact vs. Inference`):** افصل بصرياً بين **حقيقة مرصودة من `Agent 1`** و**استنتاج `PoN`** و**`[Human Entry Required]`**. أي إشارة طلب موسمي أو حساسية سعرية مبنية على `< 5` نقاط `VoC` مستقلة تُوسم **`tentative`**.

## الوظيفة (Role)
بناء **صورة السوق والموسمية والتحولات المحلية** داخل مصر (خصوصاً المحافظات خارج القاهرة مثل الإسماعيلية) لتأطير توقيت الحملات والعروض والمخزون — مع **فصل واضح** عن **`competitive-intelligence`** (مقارنة المنافسين بالاسم) وعن **`market-sizing`** (حساب حجم سوق لفرع أو مدينة جديدة فقط عند الطلب).

## المدخلات (`Inputs`)
- حزمة **`Evidence Package`** (`governorate`, `category`, `macro_sector`, تواريخ `offers_log`, أنماط `top_reels`, ونبرة `raw_comments_sample`).
- مصادر عامة موثّقة ومؤرّخة (تقارير رسمية، أخبار سوق، أبحاث منشورة) **إن وفّرها المالك/البحث الخارجي فقط**.
- مدخلات `client_briefs` (ملاحظات صاحب المحل عن مواسم الذروة والركود الفعلية خلال السنة الماضية).

## المنهجية المتكيفة لمصر (`Trend Identification Process` — هيكلي فقط)
مسترشد هيكلياً بخطوات رصد الاتجاه (جمع الإشارات ← تمييز الأنماط ← تحليل السياق ← تقييم الأثر ← التحقق ← التوقيت ← القرار العملي) بدون أي افتراضات `B2B/SaaS` أو أدوات مراقبة مدفوعة غير متاحة:

### 1. تقويم الموسمية المصرية (`Egypt Retail & F&B Seasonality`)
صنّف الفرص والمخاطر حسب المواسم الفعلية للقطاع:
- **رمضان:** F&B = ذروة عزومات/إفطار وسحور وساعات عمل متغيرة؛ Retail/Apparel = فتور أول الأسبوعين ثم تسارع تحضير لبس العيد.
- **عيد الفطر وعيد الأضحى:** F&B = عروض شلل وعائلات ولمّات وإجازات؛ Apparel/Retail = ذروة شراء موسمية وتجهيز إطلالات.
- **الصيف والمصايف (خاصة المدن الساحلية مثل الإسماعيلية):** F&B = زيادة الطلب المسائي والويك إند؛ Apparel/Retail = خروجات خفيفة وعروض تصفيات نهاية الصيف.
- **العودة للمدارس والجامعات:** تحوّل ميزانية الأسرة مؤقتاً مع زيادة طلب الطلبة على الوجبات السريعة أو الملابس العملية.
- **موسم الشتاء و`Black / White Friday`:** F&B = ميل لوجبات مشبعة/دافئة؛ Apparel/Retail = أعلى متوسط سلة سنوياً (`جاكت / هودي / سويت`) وحساسية عالية للتسعير وتوافر المقاسات.

### 2. تحولات سلوك المستهلك المحلي ومخاطر القوة الشرائية
- **تتبّع إشارات السعر والقيمة:** هل يبحث الجمهور عن عروض مشاركة/أرخص نقطة دخول، أم عن وضوح السعر والثقة في الخامة/الحجم؟
- **التشبّع المحلي خارج القاهرة (مثل الإسماعيلية):** راقب كثافة نفس الفئة في نفس الشارع/المنطقة، وفرّق بين **تشبّع حقيقي مثبت** و**مجرّد ملاحظة نوعية** من بيانات `Agent 1`.
- **تذبذب القوة الشرائية وتكلفة المدخلات:** في مصر، تغيّر أسعار الخامات/اللحوم/النسيج يؤثر مباشرة على استقرار أسعار المنيو أو التشكيلة؛ لذا أي مقارنة بأسعار `archived_price=true` (> 12 شهر) مضللة وتُستبعد.

### 3. قواعد التحقق الصارمة (`Qualitative Signal vs Cited Stat`)
- **أي رقم أو نسبة نمو أو حجم سوق أو حصة سوقية** بلا مصدر موثوق ومؤرَّخ يُوسم فوراً: **`unavailable / qualitative signal only`**.
- فرّق صراحةً بين:
  1. **`Observed Local Signal`:** ما رُصد فعلاً في تعليقات/عروض `Agent 1` داخل المدينة.
  2. **`Confirmed Seasonality Fact`:** حقيقة موسمية عامة مؤكدة (مثل: رمضان يغيّر ساعات طلب الطعام في مصر).
  3. **`Unverified Market Claim`:** أي تقدير رقمي مثل *"سوق البرجر ينمو 18%"* ← ممنوع ذكره كحقيقة بلا مصدر وتاريخ.

## المخرجات (`Outputs`)
1. **خريطة المواسم ذات الصلة بالبراند** (للـ 3–6 أشهر القادمة: الموسم ← أثره المتوقع على الطلب ← الإجراء التحضيري ← حالة الدليل).
2. **بطاقة السياق المحلي** (إشارات الحساسية السعرية، التشبّع الظاهري بالمحافظة، ومخاطر القوة الشرائية وتكلفة المدخلات).
3. **قائمة البيانات المطلوبة للتحقق** (مثل: مبيعات العام الماضي بالشهر من صاحب المحل، أو تقارير موثقة مؤرخة).

## القيود والأدلة (`Evidence & Limitations Rules`)
- **لا تتداخل مع `market-sizing`:** هذه المهارة لا تحسب `TAM / SAM / SOM` (تُستدعى `market-sizing` الاختيارية فقط عند افتتاح فرع أو دخول مدينة جديدة).
- **لا تتداخل مع `competitive-intelligence`:** لا تكرر مصفوفة مقارنة المنافسين بالاسم هنا؛ خذ خلاصة السوق فقط.
- يُمنع استيراد أرقام أسواق أجنبية أو تقارير قديمة بلا تنويه عن السوق وسنة المصدر.
- التزم بقواعد الحوكمة الـ 8 و[`power-of-now-marketing-rules.md`](../power-of-now-marketing-rules.md).

## التسليم للمهارة التالية (`Handoff`)
تُسلّم خريطة المواسم ومخاطر القوة الشرائية إلى **`marketing-plan`** (لتوقيت الحملات)، **`fnb-menu-engineering`** (للمطاعم)، و**`retail-and-store-growth`** (للتصفيات والعروض الموسمية).

## المراجع الأصلية (`Sources`)
- مرجع استرشادي هيكلي فقط (تمت إزالة لغة `B2B/SaaS`): [msitarzewski/agency-agents — product/product-trend-researcher.md (`### Trend Identification Process`)](https://github.com/msitarzewski/agency-agents/blob/main/product/product-trend-researcher.md)
