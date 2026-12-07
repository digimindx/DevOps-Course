# 14- Final project | Week 02 | Day 02

# Documentation and final defence

**الساعات:** 3 ساعات

**Slides:** [Day 02 - Documentation and final defence.pptx](Day%2002%20-%20Documentation%20and%20final%20defence.pptx)

## المصطلحات في هذا اليوم

### CI - Continuous Integration

الدمج المستمر، ممارسة تجعل كل تغيير يمر ببناء وفحص آليين قبل الدمج. الفائدة أن الخطأ يظهر في دقائق لا بعد أسبوع.


## الجزء النظري

### ما تنفذه اليوم

README للمشروع، وقائمة قرارات، وحدود معلنة، وعرض شفهي قصير.

### حدود المشروع

Limits

ما لم يُختبر وما لا يغطيه الحل، وتُكتب صراحة لأن إخفاءها يضعف المصداقية.

### العرض

Defence

خمس دقائق: المشكلة، والتصميم، والدليل، والحدود، والخطوة التالية.

## التدريب العملي

```bash
cd ~/lab/final && printf '%s\n' "# Final project" "" "## Architecture" "- app and database in cluster" "" "## Delivery" "- CI builds image, ArgoCD syncs" "" "## Evidence" "- see docs/evidence.md" "" "## Limits" "- no production traffic tested" > README.md && wc -l README.md
```

Example output:

```text
11 README.md
```

```bash
cd ~/lab/final && printf '%s\n' "1 problem" "2 design" "3 evidence" "4 limits" "5 next step" > docs/defence.txt && cat docs/defence.txt
```

Example output:

```text
1 problem
2 design
3 evidence
4 limits
5 next step
```

### خلاصة اليوم

العرض الجيد يقول ما فعلت، وما أثبتته، وما لم تفعله.

## اختبار اليوم الثاني

**س1:** ماذا يجب أن يحتوي README المشروع؟

A. البنية والتشغيل والدليل والحدود

B. الشعار فقط

C. الصور فقط

D. لا شيء

**س2:** لماذا نعلن الحدود؟

A. لأن إخفاءها يضعف المصداقية

B. لتقصير التقرير

C. لتقليل الوقت

D. لا سبب

**س3:** ما ترتيب العرض الجيد؟

A. مشكلة وتصميم ودليل وحدود وخطوة تالية

B. أدوات ثم أسماء

C. سجلات خام

D. بلا ترتيب

**س4:** ما الذي يقيس نجاح العرض؟

A. فهم الحاضرين للقرار والدليل

B. عدد الشرائح

C. طول الكلام

D. عدد الأدوات

**س5:** ما أهم صفة في التوثيق؟

أ. الطول

ب. الدقة والقابلية للتحقق

ج. اللغة الصعبة

د. بلا أمثلة
