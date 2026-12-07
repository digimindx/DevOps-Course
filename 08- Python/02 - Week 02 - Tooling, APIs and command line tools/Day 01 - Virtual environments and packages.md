# 08- Python | Week 02 | Day 01

# البيئات والمكتبات

**الساعات:** 4 ساعات

**Slides:** [Day 01 - Virtual environments and packages.pptx](Day%2001%20-%20Virtual%20environments%20and%20packages.pptx)

## المصطلحات في هذا اليوم

### JSON - JavaScript Object Notation

صيغة بيانات نصية خفيفة للمفاتيح والقيم، أشهر صيغة لتبادل البيانات بين الخدمات.

### YAML - YAML Ain't Markup Language

صيغة بيانات مقروءة للبشر تعتمد المسافات البادئة، وهي صيغة ملفات Kubernetes وAnsible وCompose.

### HTTP - HyperText Transfer Protocol

بروتوكول نقل النصوص، اللغة التي يتكلمها المتصفح مع الخادم. رموز الحالة فيه هي لغة التشخيص اليومية: 200 نجاح، و403 منع، و404 غير موجود، و500 خطأ خادم.


## الجزء النظري

### لماذا بيئة معزولة

venv

مجلد يحتوي نسخة Python ومكتبات المشروع، فلا يتعارض مشروعان على إصدار مكتبة.

### الإنشاء والتفعيل

```bash
python3 -m venv ~/lab/venv && source ~/lab/venv/bin/activate && python -V && which python
```

Example output:

```text
Python 3.12.3
/home/devops/lab/venv/bin/python
```

### التثبيت والتثبيت المثبت

```bash
source ~/lab/venv/bin/activate && pip install -q pyyaml requests && pip freeze | head -3
```

Example output:

```text
certifi==2026.11.17
charset-normalizer==3.4.4
idna==3.11
```

### ملف المتطلبات

```bash
source ~/lab/venv/bin/activate && pip freeze > ~/lab/requirements.txt && head -2 ~/lab/requirements.txt
```

Example output:

```text
certifi==2026.11.17
charset-normalizer==3.4.4
```

### خلاصة اليوم

البيئة المعزولة والملف المثبت يجعلان التشغيل قابلا للتكرار.

## الجزء النظري

### JSON

```bash
python3 -c 'import json; d=json.loads("{\"name\":\"api\",\"port\":8080}"); print(d["name"], type(d["port"]).__name__)'
```

Example output:

```text
api int
```

### YAML

```bash
source ~/lab/venv/bin/activate && python3 -c 'import yaml; print(yaml.safe_load("svc:\n  name: api\n  port: 8080"))'
```

Example output:

```text
{'svc': {'name': 'api', 'port': 8080}}
```

### قراءة HTTP

```bash
source ~/lab/venv/bin/activate && python3 - <<'EOF'
import requests
r = requests.get("https://example.com", timeout=5)
print(r.status_code, len(r.text))
EOF
```

Example output:

```text
200 1256
```

### معالجة الاستجابة

| Field | Meaning |
| --- | --- |
| status_code | رمز الحالة |
| json() | تحويل الجسم إلى قاموس |
| headers | الرؤوس |
| elapsed | الزمن |

### خلاصة اليوم

معظم الأتمتة قراءة واجهة، وتحويل بيانات، واتخاذ قرار.



## اختبار اليوم الأول

**س1:** ما وظيفة venv؟

A. عزل مكتبات المشروع

B. تسريع Python

C. تشغيل الحاويات

D. إدارة Git

**س2:** لماذا نثبت الإصدارات في ملف؟

أ. لتكرار نفس البيئة لاحقا

ب. لتقليل الحجم

ج. لتسريع التثبيت

د. لا سبب

**س3:** ما وظيفة pip freeze؟

أ. عرض المكتبات وإصداراتها

ب. حذف المكتبات

ج. تحديث النظام

د. تشغيل اختبار

**س4:** كيف تتحقق أنك داخل البيئة؟

A. من مسار python

B. من اسم المستخدم

C. من حجم المجلد

D. من سرعة الشبكة

**س5:** ما خطر التثبيت العام بلا بيئة؟

أ. تعارض إصدارات بين المشاريع

ب. بطء القرص

ج. فقدان الشبكة

د. لا خطر

## مفتاح الإجابات

**1** A

العزل يمنع تعارض الإصدارات.

**2** أ

التثبيت الدقيق يجعل النتيجة متوقعة.

**3** أ

freeze يسجل الحالة الفعلية.

**4** A

المسار يكشف المفسر المستخدم.

**5** أ

التثبيت العام يخلط متطلبات المشاريع.
