# 12- Prometheus | Week 01 | Day 01

# Prometheus: القياس

**الساعات:** 4 ساعات

**Slides:** [Day 01 - Prometheus metrics model.pptx](Day%2001%20-%20Prometheus%20metrics%20model.pptx)

## الجزء النظري

### النموذج

Pull

Prometheus يسحب القياسات من نقطة نهاية، ويخزنها بوسوم، ويستعلم عنها بلغة خاصة.

### الأنواع

| Type | Use |
| --- | --- |
| counter | يزيد فقط |
| gauge | يزيد وينقص |
| histogram | توزيع القيم |

## التدريب العملي

```bash
docker run -d --name prom -p 9090:9090 prom/prometheus:latest >/dev/null && sleep 8 && curl -s -o /dev/null -w 'code=%{http_code}\n' http://127.0.0.1:9090/-/ready
```

Example output:

```text
code=200
```

```bash
curl -s 'http://127.0.0.1:9090/api/v1/query?query=up' | head -c 120; echo
```

Example output:

```text
{"status":"success","data":{"resultType":"vector","result":[{"metric":{"__name__":"up"
```



## اختبار اليوم الأول

**س1:** ما نموذج جمع القياسات في Prometheus؟

أ. السحب من نقطة نهاية

ب. الدفع فقط

ج. القراءة من الملفات

د. الاستعلام اليدوي

**س2:** أي نوع يزيد فقط؟

A. counter

B. gauge

C. histogram

D. summary

**س3:** ما وظيفة الوسوم؟

أ. تمييز القياس بأبعاد مثل الخدمة والبيئة

ب. تسريع القراءة

ج. تقليل الحجم

د. تشفير البيانات

**س4:** ماذا يعني up بقيمة 1؟

أ. الهدف متاح

ب. الهدف متوقف

ج. لا بيانات

د. خطأ استعلام

**س5:** لماذا نراقب القياسات لا الحالة فقط؟

أ. لأن الحالة لا تكفي لكشف التدهور

ب. لأنها أسرع

ج. لتقليل التخزين

د. لا سبب

## مفتاح الإجابات

**1** أ
السحب هو النموذج الأساسي.

**2** A
counter لا ينقص.

**3** أ
الوسوم تعطي أبعادا للتحليل.

**4** أ
1 تعني نجاح السحب.

**5** أ
التدهور يظهر في الاتجاه قبل التوقف.
