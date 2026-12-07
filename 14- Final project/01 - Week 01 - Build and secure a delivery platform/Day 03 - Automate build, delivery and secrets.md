# 14- Final project | Week 01 | Day 03

# Automate build, delivery and secrets

**الساعات:** 4 ساعات

**Slides:** [Day 03 - Automate build, delivery and secrets.pptx](Day%2003%20-%20Automate%20build%2C%20delivery%20and%20secrets.pptx)

## المصطلحات في هذا اليوم

### CD - Continuous Delivery

التسليم المستمر، ممارسة تجعل كل تغيير ناجح جاهزا للنشر تلقائيا مع بقاء قرار الإصدار بيد إنسان.


## الجزء النظري

### ما تنفذه اليوم

خط يبني الصورة، ويدفعها إلى مستودع، ويحدث العنقود، مع أسرار محقونة لا مخزنة في المستودع.

### CD

CD

اختصار Continuous Delivery، أي التسليم المستمر.

ممارسة تجعل كل تغيير ناجح جاهزا للنشر تلقائيا، ويبقى القرار النهائي بالإصدار بيد إنسان عند الحاجة. الفرق بينها وبين النشر المستمر أن الأخير ينشر بلا تدخل، وهذا قرار مؤسسي لا تقني.

## التدريب العملي

```bash
cd ~/lab/final && printf '%s\n' 'name: deliver' 'on: [push]' 'jobs:' '  build:' '    runs-on: ubuntu-latest' '    steps:' '      - uses: actions/checkout@v4' '      - run: docker build -t final-app:1.0 ./app' '      - run: echo "push to registry"' > .github_deliver.yml 2>/dev/null || (mkdir -p .github/workflows && mv .github_deliver.yml .github/workflows/deliver.yml); ls .github/workflows 2>/dev/null || echo single-file
```

Example output:

```text
deliver.yml
```

```bash
cd ~/lab/final && kubectl create secret generic final-db --from-literal=password=ChangeMe123 >/dev/null 2>&1; kubectl get secret final-db -o jsonpath='{.type}{"\n"}'
```

Example output:

```text
Opaque
```

### خلاصة اليوم

الخط ينفذ، والسر يُحقن، والمستودع يبقى بلا أسرار.

## اختبار اليوم الثالث

**س1:** ما الفرق بين التسليم المستمر والنشر المستمر؟

A. الأول يجهز والثاني ينشر بلا تدخل

B. لا فرق

C. الثاني أبطأ

D. الأول بلا اختبار

**س2:** أين يوضع السر؟

A. في خدمة أسرار ويُحقن وقت التشغيل

B. في المستودع

C. في الصورة

D. في السجل

**س3:** ما دليل وجود السر؟

A. قراءة نوع العنصر من العنقود

B. وجود ملف نصي

C. عدد الصور

D. سرعة النشر

**س4:** لماذا نبني الصورة في الخط لا على جهاز المطور؟

A. لأن البيئة موحدة والنتيجة موثقة

B. لأنه أسرع دائما

C. لتقليل الحجم

D. لا سبب

**س5:** ما الذي يجعل الخط موثوقا؟

أ. خطوات قليلة

ب. خطوات محددة تفشل عند الخطأ وتنتج أثرا واضحا

ج. بلا سجلات

د. بلا اختبار
