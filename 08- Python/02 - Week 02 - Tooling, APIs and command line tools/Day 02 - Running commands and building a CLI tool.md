# 08- Python | Week 02 | Day 02

# تشغيل الأوامر وبناء أداة سطر أوامر

**الساعات:** 4 ساعات

**Slides:** [Day 02 - Running commands and building a CLI tool.pptx](Day%2002%20-%20Running%20commands%20and%20building%20a%20CLI%20tool.pptx)

## المصطلحات في هذا اليوم

### CLI - Command Line Interface

واجهة سطر الأوامر، الطريقة التي تنفذ بها الأدوات وتؤتمت بها الخطوات. كل ما تبنيه في هذا المقرر يعيش في ملفات وأوامر لا في نقرات.

### JSON - JavaScript Object Notation

صيغة بيانات نصية خفيفة للمفاتيح والقيم، أشهر صيغة لتبادل البيانات بين الخدمات.


## الجزء النظري

### تشغيل أمر بأمان

```bash
python3 - <<'EOF'
import subprocess
out = subprocess.run(["df","-h","/"], capture_output=True, text=True, check=True)
print(out.stdout.splitlines()[-1])
EOF
```

Example output:

```text
/dev/sda2        98G   12G   81G  13% /
```

### بناء أداة

```bash
cat > /tmp/tool.py <<'EOF'
import argparse
def main():
    p = argparse.ArgumentParser(description="port checker")
    p.add_argument("--host", required=True)
    p.add_argument("--port", type=int, default=22)
    a = p.parse_args()
    print(f"checking {a.host}:{a.port}")
if __name__ == "__main__":
    main()
EOF
python3 /tmp/tool.py --host 192.168.56.20 --port 8080
```

Example output:

```text
checking 192.168.56.20:8080
```

### الفرق بين shell=True وlist

| Way | Risk |
| --- | --- |
| list of args | آمن من تفسير الشل |
| shell=True | يعرضك لتنفيذ مدخلات |

### اختبار بسيط

```bash
source ~/lab/venv/bin/activate && pip install -q pytest && printf '%s\n' "def add(a,b): return a+b" > /tmp/m.py && printf '%s\n' "from m import add" "def test_add(): assert add(2,3)==5" > /tmp/test_m.py && cd /tmp && python3 -m pytest -q test_m.py
```

Example output:

```text
1 passed in 0.02s
```

### خلاصة اليوم

الأداة الجيدة لها مدخلات واضحة ومخرجات متوقعة واختبار.

## الجزء النظري

### السيناريو

تبني أداة تفحص منفذا، وتطبع حالة واضحة، وتعيد رمز خروج مناسبا، وتعمل بلا مكتبات خارجية.

## التدريب العملي

### الخطوة الأولى: الأداة

```bash
cat > ~/lab/devops/scripts/portcheck.py <<'EOF'
import argparse, socket, sys

def check(host, port, timeout=2.0):
    with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as s:
        s.settimeout(timeout)
        return s.connect_ex((host, port)) == 0

def main():
    p = argparse.ArgumentParser()
    p.add_argument("--host", required=True)
    p.add_argument("--port", type=int, required=True)
    a = p.parse_args()
    ok = check(a.host, a.port)
    print(f"{a.host}:{a.port} {'open' if ok else 'closed'}")
    return 0 if ok else 1

if __name__ == "__main__":
    sys.exit(main())
EOF
python3 ~/lab/devops/scripts/portcheck.py --host 127.0.0.1 --port 22; echo "exit=$?"
```

Example output:

```text
127.0.0.1:22 open
exit=0
```

### الخطوة الثانية: منفذ مغلق

```bash
python3 ~/lab/devops/scripts/portcheck.py --host 127.0.0.1 --port 65000; echo "exit=$?"
```

Example output:

```text
127.0.0.1:65000 closed
exit=1
```

### الخطوة الثالثة: وسيط ناقص

```bash
python3 ~/lab/devops/scripts/portcheck.py --host 127.0.0.1 2>&1 | tail -2; echo "exit=$?"
```

Example output:

```text
portcheck.py: error: the following arguments are required: --port
exit=2
```

### الخطوة الرابعة: استخدامها في سكربت

```bash
for p in 22 65000; do python3 ~/lab/devops/scripts/portcheck.py --host 127.0.0.1 --port $p || echo "alert on $p"; done
```

Example output:

```text
127.0.0.1:22 open
127.0.0.1:65000 closed
alert on 65000
```

الناتج المطلوب: الأداة، ولقطات الحالات الثلاث، وفقرة: كيف تربطها بمراقبة دورية.



## اختبار اليوم الثالث

**س1:** لماذا نفضل قائمة الوسائط على shell=True؟

أ. لمنع تفسير المدخلات كأوامر

ب. لأنه أسرع

ج. لأنه أقصر

د. لأنه يشفر النص

**س2:** ما وظيفة argparse؟

A. قراءة وسائط سطر الأوامر

B. تشغيل خدمة

C. قراءة JSON

D. إدارة الحاويات

**س3:** ماذا يفعل check=True؟

أ. يرفع خطأ عند فشل الأمر

ب. يتجاهل الفشل

ج. يكرر الأمر

د. يطبع الناتج فقط

**س4:** ما وظيفة pytest؟

أ. تشغيل اختبارات

ب. تثبيت مكتبات

ج. إدارة الشبكة

د. بناء الصور

**س5:** ما صفة الأداة الجيدة؟

أ. بلا وسائط

ب. مدخلات واضحة ومخرجات متوقعة واختبار

ج. طويلة

د. بلا أخطاء أبدا

## مفتاح الإجابات

**1** أ

الفصل بين الأمر والوسائط يغلق باب الحقن.

**2** A

argparse يبني واجهة سطر أوامر منظمة.

**3** أ

الفشل يجب أن يظهر لا أن يمر.

**4** أ

pytest يشغل الاختبارات ويعرض النتيجة.

**5** ب

الوضوح والاختبار هما ما يجعل الأداة قابلة للاعتماد.
