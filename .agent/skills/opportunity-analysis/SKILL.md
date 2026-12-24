---
name: opportunity-analysis
description: Converts Agent 1 hunter_mode_feedback signals (ads_gap, sales_leak, content_gap, complaints) and marketing-strategy constraints into an evidence-bounded, prioritized opportunity chain without inventing financial uplifts, ROAS, or baselines.
metadata:
  version: 1.0.0
  wave: wave-1
  domain: Retail & F&B (B2C — Egypt)
  sources:
    - https://github.com/JaredYin/growth-skills/blob/main/skills/growth-opportunity-sizing/SKILL.md
---

# Opportunity Analysis (Retail & F&B — B2C)

## الوظيفة (Role)
تحويل الفجوات والإشارات المرصودة من **`Agent 1`** (وخصوصاً `hunter_mode_feedback`: `ads_gap`, `sales_leak`, `content_gap`, `complaints`) إلى **قائمة فرص مرتبة بالأولوية وقابلة للتحقق** — بتوضيح سلسلة الأثر المتوقعة بدون تضخيم أو اختراع أرقام مبيعات و`ROAS` غير متاحة.

## المدخلات (Inputs)
- مخرجات **`marketing-strategy`** (الأولويات الـ 2–4، المستبعد، `Brand Tier`، والقيد الحاكم).
- مخرجات **`competitive-intelligence`** و**`consumer-segmentation`** (فين المنافسين سبقونا وفين الفجوات).
- إشارات **`Agent 1`**:
  - `hunter_mode_feedback` (`ads_gap`, `sales_leak`, `content_gap`, `complaints`) من `dashboard/index.html` / الجسر
  - عناصر `Evidence Package` (`meta_ads`, `brand_dna.offers_log`, `brand_dna.top_reels`, `google_maps_data`, `market_events`, و`missing_data_flags`).

## خطوات العمل والمنهجية

### 1. تثبيت عقد الفرصة (`Freeze The Opportunity Contract`)
لكل فرصة مرشحة ثبّت:
- **نوع الإشارة القادمة من `Agent 1`:** `ads_gap` \| `sales_leak` \| `content_gap` \| `complaints` \| `data_gap`
- **الوضع الحالي (`Baseline`):** الرقم المرصود فعلاً فقط (أو `unavailable` — لا تخمّن مبيعات أو `CTR` أو `CVR`).
- **الأفق الزمني والملكية (`Owner` & `Horizon`):** هل هي `Quick Win` (أسبوع–أسبوعين) ولا مبادرة ربع سنوية؟
- **حالة الدليل:** `verified` / `inferred` / `unavailable`.

### 2. سلسلة الفرصة الصادقة (`Draw The Opportunity Chain` — من JaredYin)
```text
eligible audience / demand (`unavailable` إن لم تُقَس)
  × current observed gap / leak (مثلاً: سعر مخفي، غياب ساعات العمل على Maps، ضعف وضوح عرض)
  × bounded reachable action (التدخل العملي المقترح)
  × adoption & execution fit (هل طاقة الفريق والميزانية تسمح؟)
  × expected business lever (مكالمات / رسائل / طلبات / زيارات / ثقة)
  − cost / risk / overlap
  = Qualitative Priority Tier (أو Numeric Range فقط لو العميل وفّر الأرقام الفعلية)
```
- **قاعدة منع التضخيم (`No False Precision`):** طول ما `AOV`, `Margin`, `Ad Spend`, `ROAS`, `Footfall` غير متوفرة من العميل، يُمنع كتابة "الفرصة دي هتجيب +35% مبيعات" أو "+50 ألف جنيه". استخدم تصنيف أولوية نوعي شفاف (`P1 / P2 / P3`) مربوط بقوة الدليل × سرعة التنفيذ × التوافق مع `marketing-strategy`.
- **قاعدة إشارات الردود ضعيفة العينة:** أي إشارة تخص سلوك الرد (`reply_behavior`) مبنية على `insufficient_data` (مثل `< 5` تعليقات مرصودة) تُصنّف **`P2 / verify-first`** فقط ولا تُرفع أبداً إلى `P1` مؤكد قبل التحقق من عيّنة أكبر.

### 3. كشف التداخل (`Overlap Check`)
- لا تجمع أثر فرصتين بيتكلموا عن نفس العميل ونفس العرض كأنهم أثرين منفصلين.
- وضّح لو كانت فرصة **`Quick Fix` بيانات/ثقة** (زي إضافة `opening_hours` وتفاصيل المنيو / الكتالوج والأسعار على Maps) تسبق أي فرصة إنفاق إعلاني.

### 4. مصفوفة `Impact / Effort` + وسم `ANSOFF` الاختياري
صنّف كل فرصة في مربع واحد قبل الترتيب النهائي:
- **`Quick Win` (أثر عالٍ / مجهود قليل):** الأولوية الأولى (`Phase 1: Entry-Wedge Z`).
- **`Major Project` (أثر عالٍ / مجهود عالٍ):** مؤجّل لـ `Phase 2` أو يُقسّم لخطوات.
- **`Fill-in` (أثر منخفض / مجهود قليل):** يُنفّذ فقط إذا توفّر فائض وقت.
- **`Deprioritize` (أثر منخفض / مجهود عالٍ):** يُرفض صراحةً الآن.
- **وسم `ANSOFF` (اختياري):** الافتراضي هو **`Market Penetration`** (زيادة المبيعات من نفس السوق والمنتج)؛ لا تُفتح باقي الخانات (`Market Development / Product Development / Diversification`) إلا في `Phase 2` بقرار المالك.

### 5. بوابة التحقق قبل الصرف (`Validate Before Commitment`)
لكل فرصة `P1` حدّد:
- **البيان الناقص اللي لازم نطلبه من العميل قبل ما نصرف جنيه** (مثلاً: هامش ربح عرض رئيسي / قطعة أساسية، معدل الرد على واتساب/`DM`، عدد الطلبات أو الزيارات اليومية).
- **أرخص تجربة اختبار (`Low-cost Test`)** ومؤشر القياس الحقيقي.

## المخرجات (Outputs)
1. **جدول ترتيب الفرص (`Prioritized Opportunity Matrix`):**
   `| Priority | Signal (Agent 1) | Opportunity & Action | Evidence & Source | Missing Financial Input | Overlap / Risk | First Test |`
2. **أعلى 1–2 فرص نبدأ بيهم فوراً (`Immediate Focus`)** + ما يُؤجّل احتراماً للقيد الحاكم.
3. **قائمة "لا يُنصح بقياسه/الافتراض بشأنه الآن"** (الأرقام المالية غير المتوفرة + `data_gaps`).

## القيود والأدلة (Evidence & Limitations Rules)
- إعلان `meta_ads` نشط بدون `Spend`/`ROAS` **لا يُبنى عليه افتراض ربحية** — يُعالج كفرصة قياس أو مقارنة عرض فقط.
- **لا تفعّل `market-sizing`** تلقائياً هنا (تُطلب فقط عند افتتاح فرع/مدينة جديدة).
- افصل بوضوح بين **فرصة نمو تسويقي** و**فجوة بيانات تشغيلية** (مثلاً `reviews_count=null` أو غياب `client_briefs`).

## التسليم للمهارة التالية (Handoff)
يُعدّ هذا المخرج **نقطة نهاية `Wave 1` (MVP)**، ويُسلّم بعد موافقة المالك والعميل (`Human Approval`) إلى مهارات **`Wave 2`** (عند تفعيلها: `marketing-plan`, `fnb-menu-engineering`, `production-brief`, `content-calendar`, `performance-analysis`).

## المراجع الأصلية (Sources)
- [JaredYin/growth-skills — growth-opportunity-sizing/SKILL.md](https://github.com/JaredYin/growth-skills/blob/main/skills/growth-opportunity-sizing/SKILL.md)
