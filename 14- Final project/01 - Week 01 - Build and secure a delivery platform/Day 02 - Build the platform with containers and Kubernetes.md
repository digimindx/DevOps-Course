# 14- Final project | Week 01 | Day 02

# Build the platform with containers and Kubernetes

**الساعات:** 4 ساعات

**Slides:** [Day 02 - Build the platform with containers and Kubernetes.pptx](Day%2002%20-%20Build%20the%20platform%20with%20containers%20and%20Kubernetes.pptx)

## المصطلحات في هذا اليوم

### HTTP - HyperText Transfer Protocol

بروتوكول نقل النصوص، اللغة التي يتكلمها المتصفح مع الخادم. رموز الحالة فيه هي لغة التشخيص اليومية: 200 نجاح، و403 منع، و404 غير موجود، و500 خطأ خادم.


## الجزء النظري

### ما تنفذه اليوم

تطبيق وحاوية، ونشر داخل العنقود، وخدمة تصل إليه، ودليل استجابة.

### التسلسل

| Step | Output |
| --- | --- |
| Image | Dockerfile and build |
| Manifests | Deployment and Service |
| Verification | HTTP 200 from inside |

## التدريب العملي

```bash
cd ~/lab/final && mkdir -p app && cd app && printf '%s\n' 'from http.server import BaseHTTPRequestHandler, HTTPServer' 'class H(BaseHTTPRequestHandler):' '    def do_GET(self):' '        self.send_response(200); self.end_headers(); self.wfile.write(b"final-ok")' 'HTTPServer(("0.0.0.0",8000),H).serve_forever()' > main.py && printf '%s\n' 'FROM python:3.12-slim' 'WORKDIR /app' 'COPY main.py .' 'EXPOSE 8000' 'CMD ["python","main.py"]' > Dockerfile && docker build -q -t final-app:1.0 . && echo built
```

Example output:

```text
built
```

```bash
cd ~/lab/final && kubectl create deployment final --image=final-app:1.0 --replicas=2 >/dev/null 2>&1; kubectl rollout status deploy/final --timeout=60s
```

Example output:

```text
deployment "final" successfully rolled out
```

```bash
kubectl expose deploy final --port=80 --target-port=8000 --name=final-svc >/dev/null 2>&1; kubectl get endpoints final-svc --no-headers | awk '{print $2}'
```

Example output:

```text
10.244.0.21:8000,10.244.0.22:8000
```

### خلاصة اليوم

المنصة تعمل عندما تصل إليها من داخل الشبكة وتثبت ذلك بدليل.

## اختبار اليوم الثاني

**س1:** ما أول خطوة في بناء المنصة؟

A. بناء الصورة

B. كتابة العرض

C. حذف العنقود

D. النسخ الاحتياطي

**س2:** ما وظيفة rollout status؟

A. متابعة اكتمال النشر

B. حذف النشر

C. عرض الصور

D. بناء الصورة

**س3:** ما دليل وصول الخدمة؟

A. ظهور عناوين النسخ في endpoints

B. وجود الملف

C. عدد الصور

D. حجم العنقود

**س4:** لماذا نستخدم نسختين على الأقل؟

A. لاستمرار الخدمة عند سقوط نسخة

B. لتقليل الحجم

C. لتسريع البناء

D. لا سبب

**س5:** ما الذي يجعل البناء قابلا للتكرار؟

أ. أوامر محفوظة في ملفات

ب. خطوات يدوية

ج. بلا ملفات

د. بلا صورة
