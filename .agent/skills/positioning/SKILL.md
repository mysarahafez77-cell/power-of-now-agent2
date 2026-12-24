---
name: positioning
description: Builds an evidence-backed Retail & F&B positioning hypothesis using JaredYin's choice logic chain and the 5-step April Dunford "so what?" methodology, grounded strictly in Agent 1 Supabase data and real Egyptian buying situations.
metadata:
  version: 1.0.0
  wave: wave-1
  domain: Retail & F&B (B2C — Egypt)
  sources:
    - https://github.com/JaredYin/growth-skills/blob/main/skills/positioning/SKILL.md
    - https://github.com/sushpadhye6789/retail-marketing-skills/blob/main/skills/marketing-strategy/references/positioning-methodology.md
---

# Positioning (Retail & F&B — B2C)

## الوظيفة (Role)
تحويل أدلة العملاء والشرائح والمنافسة إلى **سبب واضح وموثّق يخلي شريحة محددة تختار البراند ده تحديداً في موقف شراء محدد** (`Positioning Hypothesis` قابلة للاختبار، وليس شعاراً تسويقياً أو `Tagline`).

## المدخلات (Inputs)
- مخرجات **`customer-research`** (`VoC`, `JTBD`, `Counterevidence`).
- مخرجات **`consumer-segmentation`** (الشرائح المغيّرة للقرار وقواعد الاستبعاد).
- مخرجات **`competitive-intelligence`** (البدائل الحقيقية في `local_battlefield` ونقاط القوة/الفجوات).
- بيانات **`Evidence Package`** الفعلية (الأسعار النشطة، شفافية الأسعار، تجربة الصالة/التيك أواي/الدليفري، `meta_ads`, `brand_dna.business_profile`، و`client_briefs` إن وُجدت).

## خطوات العمل والمنهجية المدمجة

### 1. اختيار الوضع (`Select One Mode`)
- **`build`:** بناء فرضية تموضع جديدة من الأدلة الحالية.
- **`audit`:** مراجعة تموضع قائم (مثل رسالة الغلاف `cover_hero_message` أو الإعلان النشط).
- **`reposition`:** مقارنة التموضع الحالي بتموضع مقترح وتكلفة ومخاطر التحويل.

### 2. خطوات التموضع الـ 5 (`positioning-methodology.md`) + سلسلة منطق الاختيار (`JaredYin`)
1. **البدائل التنافسية الحقيقية (`True Competitive Alternatives`):** لو البراند مش موجود النهاردة، عميل الإسماعيلية (أو المدينة المستهدفة) هيروح لمين فعلاً في نفس الموقف؟ (يشمل البديل المباشر، غير المباشر، أو عدم الشراء/الطبخ في البيت).
2. **الصفات الفريدة المثبتة (`Unique Attributes`):** حقائق فعلية فقط (تركيبة عرض، سعر حالي، سرعة/قنوات توصيل، موقع، خامة، تنوّع منيو). *ممنوع الصفات الإنشائية الفاضية مثل "أعلى جودة" أو "أحلى طعم" أو "مودرن" بلا دليل.*
3. **سلسلة `"So What?"` ومنطق الاختيار (`Build The Choice Logic`):**
   لكل ميزة مقترحة ابني السلسلة دي كاملة:
   ```text
   available capability → operational consequence → differentiated customer value → proof (`source` + `captured_at`) → conditions & limits
   ```
   أي صفة لا تصمد أمام سؤال **"يعني إيه بالنسبة للعميل؟"** تُحذف فوراً باعتبارها `Trivia`.
4. **مين اللي بيفرق معاه الكلام ده فعلاً (`Who Cares a Lot`):** اربط القيمة بشريحة محددة من `consumer-segmentation` (بموقف شراء محدد ومُثبَت، مش "الشباب من 18–35").
5. **إطار الفئة السوقية (`Market Category Frame`):** اختار الفئة اللي تخلي المقارنة في صالح البراند (مثلاً: "برجر ووجبات مشاركة اقتصادية/قيمة عالية" مقابل "برجر فاخر" أو "مطعم عائلي صالة") عشان ما يتحسبش غلط بسعر فئة تانية.

### 3. تعدد الاتجاهات (`Multiple Strategy Directions`) ومصفوفة **`TOWS` المبنية على الحقائق**
قبل طرح البدائل الـ 2–3، اربط **حقائق الداخل (`S / W` من `Agent 1`)** بـ **حقائق السوق (`O / T` من `competitive-intelligence` و`market-research`)**:
- **`SO` (هجومي):** استخدام نقطة قوة مثبتة لاقتناص فرصة مرصودة.
- **`WO` (علاجي):** سد فجوة داخلية (مثل `hidden_dm` أو `opening_hours`) للاستفادة من طلب قائم.
- **`ST` (دفاعي):** توظيف ميزة مثبتة لتقليل أثر منافس أو حساسية سعرية.
- **`WT` (تقليص مخاطر):** خطوة حماية عاجلة تقلل تسريب الطلب قبل أي توسّع.
قدّم **2–3 خيارات تموضع متمايزة** ناتجة عن `TOWS` مع توضيح الدليل المتاح لكل اتجاه والمقايضة اللي بتقبلها في كل خيار.

## المخرجات (Outputs)
1. فرضية تموضع أساسية (**`Scoped Positioning Thesis`**) + **1–2 بدائل تموضع** للمقارنة والاعتماد البشري.
2. جدول **سلسلة القيمة والدليل (`Capability → Value → Proof → Limits`)**.
3. حدود الملاءمة والاستبعاد (`Best-fit vs. Not-for`).
4. رسالة القيمة المبدئية (`Key Message Hypothesis` موسومة `draft_for_client_confirmation`) جاهزة لتحديث `client_briefs` بعد موافقة العميل.

## القيود والأدلة (Evidence & Limitations Rules)
- افصل بوضوح بين **`verified` / `inferred` / `unavailable`**.
- **البيانات العامة وحدها لا تثبت** "ليه العميل اشترى فعلاً" أو استعداده للدفع (`Willingness to Pay`)؛ صِغها كفرضية (`Hypothesis`) تحتاج تأكيداً من العميل أو اختباراً سوقياً.
- ممنوع اقتباس شعارات أو وعود من `inspiration_lab` كدليل على تميّز البراند المحلي.

## التسليم للمهارة التالية (Handoff)
تُسلّم فرضيات التموضع الـ 2–3، وسلسلة القيمة والدليل، وإطار الفئة السوقية إلى **`marketing-strategy`**.

## المراجع الأصلية (Sources)
- [JaredYin/growth-skills — positioning/SKILL.md](https://github.com/JaredYin/growth-skills/blob/main/skills/positioning/SKILL.md)
- [sushpadhye6789/retail-marketing-skills — positioning-methodology.md](https://github.com/sushpadhye6789/retail-marketing-skills/blob/main/skills/marketing-strategy/references/positioning-methodology.md)
