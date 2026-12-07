# 14- Final project | Week 01 | Day 01

# Project scope, architecture and criteria

**الساعات:** 4 ساعات

**Slides:** [Day 01 - Project scope, architecture and criteria.pptx](Day%2001%20-%20Project%20scope%2C%20architecture%20and%20criteria.pptx)

## المصطلحات في هذا اليوم

### CI - Continuous Integration

الدمج المستمر، ممارسة تجعل كل تغيير يمر ببناء وفحص آليين قبل الدمج. الفائدة أن الخطأ يظهر في دقائق لا بعد أسبوع.


## الجزء النظري

### المشروع

تسليم واحد متكامل: بنية موثقة، وخط بناء ونشر، ومراقبة، ودليل، وعرض شفهي.

### معايير التقييم

| Area | Weight |
| --- | --- |
| Architecture and justification | 25 |
| Build and delivery automation | 25 |
| Security and secrets | 20 |
| Monitoring and evidence | 15 |
| Documentation and defence | 15 |

### النطاق

Scope

ما ستبنيه وما لن تبنيه، مكتوبا قبل أول سطر، لأن كل توسع لاحق يستهلك وقت المراجعة.

## التدريب العملي

```bash
mkdir -p ~/lab/final/{docs,manifests,scripts} && cd ~/lab/final && printf '%s\n' "# Final project scope" "- platform: web app + database" "- delivery: CI to cluster" "- observability: metrics and logs" > docs/scope.md && cat docs/scope.md
```

Example output:

```text
# Final project scope
- platform: web app + database
- delivery: CI to cluster
- observability: metrics and logs
```

```bash
cd ~/lab/final && printf '%s\n' "| Area | Weight |" "| --- | --- |" "| Architecture | 25 |" "| Delivery | 25 |" "| Security | 20 |" "| Monitoring | 15 |" "| Documentation | 15 |" > docs/criteria.md && wc -l docs/criteria.md
```

Example output:

```text
6 docs/criteria.md
```

### خلاصة اليوم

بلا نطاق مكتوب، المشروع يتوسع حتى يتوقف.

## اختبار اليوم الأول

**س1:** ما أول مخرج في المشروع؟

A. وثيقة النطاق

B. العرض النهائي

C. لقطة الشاشة

D. النسخ الاحتياطي

**س2:** لماذا نكتب ما لن نبنيه؟

A. لمنع التوسع الذي يستهلك الوقت

B. لتقليل الصفحات

C. لتسريع الشبكة

D. لا سبب

**س3:** أي معيار يحمل أكبر وزن في التقييم؟

A. البنية والبناء الآلي

B. عدد الأدوات

C. طول التقرير

D. عدد الشرائح

**س4:** ما دليل وجود النطاق؟

A. ملف مكتوب في المستودع

B. الرأي الشفهي

C. صورة ذهنية

D. لا دليل

**س5:** ما الذي يجعل المشروع قابلا للتقييم؟

أ. تعقيده

ب. معايير مكتوبة وأدلة لكل معيار

ج. عدد الأسطر

د. الأدوات الغالية
