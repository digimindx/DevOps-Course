# 14- Final project | Week 02 | Day 01

# Monitoring, logging and evidence

**الساعات:** 3 ساعات

**Slides:** [Day 01 - Monitoring, logging and evidence.pptx](Day%2001%20-%20Monitoring%2C%20logging%20and%20evidence.pptx)

## المصطلحات في هذا اليوم

### MTTR - Mean Time To Repair

متوسط زمن الإصلاح، المدة بين اكتشاف العطل وعودة الخدمة.


## الجزء النظري

### ما تنفذه اليوم

قياسات وسجلات للخدمة، ولوحة واحدة، وتنبيه واحد، ودليل مكتوب لكل منها.

### MTTR

MTTR

اختصار Mean Time To Repair، أي متوسط زمن الإصلاح.

المدة بين اكتشاف العطل وعودة الخدمة. تقيس جودة الاستجابة لا جودة الكود، وتتحسن بالمراقبة الجيدة والتنبيه المفيد والتوثيق، لا بزيادة عدد الأدوات.

## التدريب العملي

```bash
curl -s 'http://127.0.0.1:9090/api/v1/query?query=up' | python3 -c "import sys,json; print(len(json.load(sys.stdin)['data']['result']))"
```

Example output:

```text
1
```

```bash
curl -s -o /dev/null -w 'grafana=%{http_code}\n' http://127.0.0.1:3000/api/health && curl -s -o /dev/null -w 'loki=%{http_code}\n' http://127.0.0.1:3100/ready
```

Example output:

```text
grafana=200
loki=200
```

```bash
cd ~/lab/final && printf '%s\n' "# Evidence" "- metrics: up=1" "- dashboards: grafana healthy" "- logs: loki ready" > docs/evidence.md && cat docs/evidence.md
```

Example output:

```text
# Evidence
- metrics: up=1
- dashboards: grafana healthy
- logs: loki ready
```

### خلاصة اليوم

ما لا يوجد له دليل مكتوب لا يُحتسب في التقييم.

## اختبار اليوم الأول

**س1:** ما وظيفة MTTR؟

A. قياس متوسط زمن الإصلاح

B. قياس حجم الصور

C. عدد التنبيهات

D. سرعة الشبكة

**س2:** ما دليل أن المراقبة تعمل؟

A. استجابة ناجحة من خدمة القياس واللوحة

B. وجود الملفات

C. عدد الخوادم

D. سرعة القرص

**س3:** لماذا نسجل الدليل في ملف؟

A. ليُراجع ويُثبت في التقييم

B. للشكل

C. لتقليل الوقت

D. لا سبب

**س4:** ما الذي يحسن MTTR؟

A. تنبيه مفيد وتوثيق جيد

B. زيادة الأدوات فقط

C. تقليل السجلات

D. إخفاء الأعطال

**س5:** ما صفة الدليل الجيد؟

أ. طويل

ب. محدد وقابل للتحقق

ج. شفهي

د. بلا تاريخ
