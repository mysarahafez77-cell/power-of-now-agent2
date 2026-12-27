---
name: compound-learning
description: Closes the BDEAO + Compound loop (Brief -> Draft -> Execute -> Analyse -> Optimise -> Compound) for Egyptian Retail & F&B with structured learning entries, freshness/expiry governance, and strict Client Isolation.
metadata:
  version: 1.1.0
  wave: wave-2b-1
  routing: conditional
  trigger_condition: "Step 0 (read existing brand learning_log.json if present) and post-campaign closeout after performance-analysis"
  domain: Retail & F&B (B2C — Egypt)
  sources:
    - https://github.com/sushpadhye6789/retail-marketing-skills/blob/main/skills/compound-marketing/SKILL.md
    - https://github.com/sushpadhye6789/retail-marketing-skills/blob/main/skills/compound-marketing/references/learning-entry-template.md
    - https://github.com/JaredYin/growth-skills/blob/main/skills/growth-learning-system/SKILL.md
---

# Compound Learning (Retail & F&B — B2C Egypt)

## الوظيفة (Role)
إغلاق حلقة التعلّم التراكمي للوكالة والعميل بحيث **كل حملة أو اختبار أو خطأ تشغيلي يخلي الحملة اللي بعدها تبدأ أذكى مش من الصفر** — مع حفظ مصدر الدليل وحالته وصلاحيته وعزل كل عميل عن الآخر بالكامل (`Client Isolation`).

## المدخلات (`Inputs`)
- **ملف الذاكرة المحلي المعزول (خطوة `0` — قراءة إلزامية إن وُجد):** `clients/<brand_slug>/learning_log.json` *(git-ignored — يحمل `brand_id`, `preferences`, `learnings[]` append-only، و`checks[]` yes/no من تعديلات المالك)*. مستلهم من نمط `boringmarketer/boring-marketing-skills — _system/brand-memory.md` (`MIT`).
- مخرجات **`performance-analysis`** (بما فيها النتائج الإيجابية والسلبية والمحيرة `inconclusive`).
- الـ **`Campaign Contract`** الأصلي من `marketing-plan` و`production-brief` (الهدف المعلَن وقت البدء، لا تعديله بأثر رجعي!).
- **هيكل `learning_log.json` القياسي:**
```json
{
  "brand_id": "<UUID>",
  "brand_slug": "<slug>",
  "preferences": { "banned_words": [], "refused_channels": [], "tone_notes": [] },
  "learnings": [ { "learning_id": "LRN-BRAND-001", "scope": "client_only", "status": "verified|inferred|inconclusive", "lesson": "", "apply_next_time": "", "review_by": "YYYY-MM-DD" } ],
  "checks": [ { "check_id": "CHK-001", "rule": "", "passed": true, "source_edit": "" } ]
}
```
*(القاعدة: `learnings[]` تُضاف بنمط `append-only` ولا يُحذف أي سجل فشل أو تعارض.)*

### بروتوكول الخطوة 0 وحلقة الـ Delta (`Mandatory Step-0 & Delta-Loop`)
1. **فحص/إنشاء إلزامي في الخطوة 0 (`Read or Create`):** قبل تشغيل أي مهارة من `Wave 1` أو `Wave 2`، افحص وجود `clients/<brand_slug>/learning_log.json`.
   - **إذا وُجد:** اقرأ `preferences` و`learnings[]` النشطة (غير المنتهية `review_by`) و`checks[]`، واذكر في سطر واحد أي درس تم تطبيقه فعلاً في المهمة الحالية.
   - **إذا لم يوجد:** أنشئ الملف فوراً (بعد موافقة مسار العميل) بالهيكل القياسي أعلاه وقيم ابتدائية فارغة مربوطة بـ `brand_id` محدد فقط (`Client Isolation`). ممنوع نسخ دروس من مجلد عميل آخر.
2. **تثبيت تعديلات المالك في `checks[]`:** كل تعديل بشري يصحّح نبرة أو عرضاً أو كلمة مرفوضة يتحوّل تلقائياً إلى `1–3` فحوص `yes/no` داخل `checks[]` (مع `source_edit`) وتُفحص بصمت قبل تسليم أي جولة تالية.
3. **خطاف `Delta-Loop` بعد كل جولة تنفيذية:** قبل إغلاق أي جولة (`vN`) والانتقال لـ `vN+1`، أضف قسماً من 3 سطور داخل مخرج الإغلاق:
   - `Applied Priors`: أي سجل `LRN-*` أو `CHK-*` غيّر مخرج هذه الجولة.
   - `Observed Delta`: الفرق الحقيقي مقابل الجولة السابقة بنفس النافذة والمقياس (أو `unavailable`).
   - `Next Brief Change`: تعديل تشغيلي واحد يدخل `learnings[]` (بنمط `append-only`) ليطبّقه الـ `Brief` القادم.

## الحلقة الإلزامية (`The BDEAO + Compound Loop`)
```text
Brief → Draft → Execute → Analyse → Optimise → Compound
```
1. **`Brief`:** اقرأ الدروس السابقة الخاصة **بنفس العميل** أولاً + حدد المقياس الحقيقي للنجاح (مش مقياس ثانوي سهل).
2. **`Draft`:** أنتج الأصول عبر `content-calendar` و`production-brief`.
3. **`Execute`:** بوابة موافقة بشرية (`Human Approval`) قبل أي نشر أو صرف — راجع اتساق الرسالة والعرض و`POS`/`DM`.
4. **`Analyse`:** اقرأ النتيجة عبر `performance-analysis` بنفس النافذة الزمنية وهدف الـ `Brief`.
5. **`Optimise`:** قرّر بصدق: **`keep` | `kill` | `iterate` | `inconclusive`** (لا تُجبر نفسك على حكم حاسم على عيّنة ضعيفة).
6. **`Compound`:** اكتب **سجل تعلّم (`Learning Entry`)** منظّم **قبل الانتقال للحملة التالية** — الفشل الموثّق قيمته أعلى من نجاح منسي.

> **متى لا نُشغّل الحلقة كاملة؟** التعديلات الصغيرة القابلة للتراجع (تصحيح حرف إملائي بسيط داخل نص جارٍ) تكتفي بـ `Draft → Execute`، لكن أي حملة بميزانية أو عرض أو خطأ متكرر أثر على البراند يجب أن تغلق بمرحلة **`Compound`**.

## قالب سجل التعلّم الإلزامي (`Learning Entry Template`)
مستوحى من `learning-entry-template.md` ومضاف إليه حقول **العزل والصلاحية (`Freshness & Transfer`)** من `growth-learning-system`:

```markdown
### <YYYY-MM-DD> — <عنوان قصير ومحدد>
- **learning_id / version:** <LRN-BRAND-NNN | v1>
- **brand_id & sector:** <UUID | F&B أو Apparel/Retail>
- **client_isolation_scope:** `client_only` (افتراضي إلزامي) | `cross-client hypothesis` (يتطلب موافقة وشروط انتقال)
- **status:** `verified` | `inferred` | `inconclusive` | `review-required` | `stale` | `retired`
- **Channel / skill:** <المهارة والقناة>
- **Outcome metric (from Brief):** <المقياس الأصلي الحقيقي، مع وسم `unavailable` إن تعذر قياسه>
- **What we tried:** <الفرضية أو التغيير في جملة أو جملتين>
- **What happened:** <النتيجة الفعلية + حجم العينة + النافذة الزمنية + قرار keep/kill/iterate/inconclusive>
- **Counterevidence / limitations:** <أي دليل معاكس أو فجوة قياس>
- **The lesson (1 sentence):** <الخلاصة الواحدة القابلة للتنفيذ>
- **Apply next time:** <أمر تنفيذي محدد يغيّر خطوة في الـ Brief القادم>
- **Transfer rules (`if cross-client`):** <الشروط اللازمة للنقل + الحالات المحظورة للنقل>
- **Freshness & review_by:** <نوع المعلومة: آلية دائمة vs سعر/تكتيك متقلب + تاريخ المراجعة/الانتهاء + سبب الإبطال المبكر>
```

## حوكمة الصلاحية وعزل العملاء (`Govern Freshness And Transfer`)

### 1. قاعدة عزل العملاء الصارمة (`Client Isolation`)
- **دروس عميل واحد لا تُعمَّم أبداً كحقيقة ثابتة على عميل آخر.**
  - مثال: ما ينجح أو يفشل في `Burger House` (`F&B`) لا يُنقل تلقائياً إلى `Sun Men's Wear` (`Apparel / Retail`) ولا حتى إلى مطعم آخر مختلف الشريحة السعرية أو نموذج التشغيل.
- **فصل مهم بين قاعدة النظافة التشغيلية وأثر الأداء:**
  - **قواعد `QA / Hygiene` التشغيلية** (مثل بوابة مراجعة الكابشن قبل النشر لمنع تسرب نصوص AI أو أخطاء الغلاف) قابلة للتعميم كـ **`Agency SOP`** داخل الوكالة.
  - **أثر الأداء والتسعير والعروض** يظل صارماً **`client_only`** و**`inconclusive`** ما لم تتوفر بيانات مقارنة فعلية ومتطابقة.
- إذا ظهرت فكرة تستحق الاختبار لدى عميل ثانٍ: تُوسم صراحةً **`cross-client hypothesis`** مع كتابة: (أ) **سبب التشابه**، (ب) **الاختلافات اللي ممكن تمنع نجاحها**، و(ج) **تاريخ صلاحية لإعادة الاختبار** (لا تُعامل كـ "أفضل ممارسة مؤكدة").

### 2. إدارة الصلاحية والتناقض (`Freshness & Contradiction Ledger`)
- فرّق بين **الآليات المستقرة** (مثل بوابة مراجعة الكابشن قبل النشر) وبين **المتغيرات السريعة** (الأسعار، العروض، خوارزمية منصة، ساعات العمل، تكتيك موسمي) — المتغيرات السريعة تحتاج **`review_by`** قصير (`30–90` يوماً) أو إبطال فوري عند تغيّر السوق/السعر.
- عند تحديث درس جديد (`v2`): **احتفظ بـ `v1` وتاريخها وحالة عدم اليقين القديمة** (لا تعد كتابة التاريخ بأثر رجعي). إذا تعارض درسان، أبقِ التناقض ظاهراً ووسم السجل `review-required`.
- **تجنّب مقاييس الزينة في القياس:** عدد السجلات المكتوبة ليس نجاحاً؛ النجاح الحقيقي هو **تكرار خطأ تم منعه فعلاً** أو **تعديل ملموس في `Brief` لاحق**.

## المخرجات (`Outputs`)
1. **سجلات `Learning Entry`** جديدة (فوز / خسارة / `inconclusive`) مربوطة صراحةً بـ `brand_id`.
2. **تحديث حالة السجلات القديمة** (`fresh / stale / review-required / superseded / retired`) دون مسح صامت.
3. **ملخص "ما يجب تطبيقه في الـ `Brief` القادم"** (1–3 تعليمات محددة فقط، مع فصل صارم بين `client_only` و`cross-client hypothesis`).

## القيود والأدلة (`Evidence & Limitations Rules`)
- **لا تحذف سجلات الفشل أو التعارض**؛ ولا تسمح بانحياز الفائزين فقط (`Winner Bias`).
- **لا تخلط بيانات أو اقتباسات أو أسرار عميل في سجل عميل آخر** تحت أي ظرف.
- **حارس `Goodhart's Law`:** إذا ارتفع مؤشر ثانوي (مثل `Clicks` أو عدد بوستات) بينما ظل الهدف الأصلي راكداً أو `unavailable`، وثّق هذه الفجوة كـ `Learning Entry` بذاتها.
- التزم بقواعد الحوكمة الـ 8 و`Human Approval` قبل ترقية أي فرضية إلى قاعدة تشغيل.

## التسليم للمهارة التالية (`Handoff`)
تُسلّم السجلات المحدّثة مباشرة إلى **بداية الدورة التالية** (`marketing-plan` و`production-brief` و`content-calendar`) ليبدأ الـ **`Brief`** القادم من خبرة موثّقة لا من الصفر.

## المراجع الأصلية (`Sources`)
- [sushpadhye6789/retail-marketing-skills — compound-marketing/SKILL.md](https://github.com/sushpadhye6789/retail-marketing-skills/blob/main/skills/compound-marketing/SKILL.md)
- [sushpadhye6789/retail-marketing-skills — learning-entry-template.md](https://github.com/sushpadhye6789/retail-marketing-skills/blob/main/skills/compound-marketing/references/learning-entry-template.md)
- [JaredYin/growth-skills — growth-learning-system/SKILL.md](https://github.com/JaredYin/growth-skills/blob/main/skills/growth-learning-system/SKILL.md)
