# 12- Prometheus | Week 01 | Day 02

# PromQL and alerting rules

**الساعات:** 4 ساعات

**Slides:** [Day 02 - PromQL and alerting rules.pptx](Day%2002%20-%20PromQL%20and%20alerting%20rules.pptx)

## المصطلحات في هذا اليوم

### SLI - Service Level Indicator

مؤشر مستوى الخدمة، قياس فعلي لما يختبره المستخدم كزمن الاستجابة ونسبة النجاح.

### SLO - Service Level Objective

هدف مستوى الخدمة، حد تلتزم به على مؤشر محدد مثل نسبة نجاح 99.9 بالمئة.


## الجزء النظري

### PromQL

PromQL

لغة الاستعلام الخاصة بـ Prometheus، تعمل على السلاسل الزمنية وتسمح بالتجميع والنسب.

### SLI وSLO

SLI

اختصار Service Level Indicator، أي مؤشر مستوى الخدمة.

مقياس فعلي لما يختبره المستخدم: زمن استجابة، أو نسبة نجاح، أو توافر. يُقاس من بيانات حقيقية لا من رأي الفريق، ولهذا يصلح أساسا لأي قرار.

SLO

اختصار Service Level Objective، أي هدف مستوى الخدمة.

حد تلتزم به الخدمة على مؤشر محدد، مثل نسبة نجاح 99.9 بالمئة في ثلاثين يوما. الفرق بين المؤشر والهدف هو الفرق بين القياس والوعد، والتنبيه الجيد يبنى على الهدف لا على رقم عشوائي.

### قاعدة التنبيه

Alerting rule

تعبير PromQL مع مدة استمرار، ينشئ تنبيها عند تجاوزه.

## التدريب العملي

```bash
curl -s 'http://127.0.0.1:9090/api/v1/query?query=count(up)' | python3 -c "import sys,json; d=json.load(sys.stdin); print(d['data']['result'][0]['value'][1])"
```

Example output:

```text
1
```

```bash
mkdir -p ~/lab/prom && cat > ~/lab/prom/rules.yml <<'EOF'
groups:
  - name: lab
    rules:
      - alert: TargetDown
        expr: up == 0
        for: 1m
        labels: {severity: warning}
        annotations: {summary: "target down"}
EOF
docker run --rm -v ~/lab/prom:/etc/prometheus prom/prometheus:latest promtool check rules /etc/prometheus/rules.yml 2>&1 | tail -1
```

Example output:

```text
SUCCESS: 1 rule found
```

### خلاصة اليوم

التنبيه على هدف واضح، لا على رقم مخترع.

## اختبار اليوم الثاني

**س1:** ما وظيفة PromQL؟

A. الاستعلام عن السلاسل الزمنية

B. بناء الصور

C. إدارة الشبكة

D. تشغيل الحاويات

**س2:** ما الفرق بين SLI وSLO؟

A. الأول قياس والثاني هدف

B. لا فرق

C. الثاني قياس

D. الأول هدف

**س3:** ما وظيفة for: 1m في القاعدة؟

A. الانتظار قبل التنبيه لمنع الضجيج

B. تسريع التنبيه

C. حذف القاعدة

D. تغيير المقياس

**س4:** ما دليل صحة القاعدة؟

A. نجاح promtool

B. وجود الملف

C. حجم الملف

D. عدد الأسطر

**س5:** ما الذي يجعل التنبيه مفيدا؟

أ. حساسية عالية دائما

ب. شرط مرتبط بهدف ومالك وإجراء

ج. بلا مدة انتظار

د. بلا وصف
