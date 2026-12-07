# 11- Terraform | Week 02 | Day 02

# Remote state, workspaces and change review

**الساعات:** 4 ساعات

**Slides:** [Day 02 - Remote state, workspaces and change review.pptx](Day%2002%20-%20Remote%20state%2C%20workspaces%20and%20change%20review.pptx)

## الجزء النظري

### الحالة البعيدة

Remote state

تخزين ملف الحالة في مكان مشترك مع قفل، حتى لا يكتب شخصان في الوقت نفسه.

### Workspaces

Workspace

نسخة مستقلة من الحالة داخل نفس الكود، تستخدم لبيئات مختلفة.

### مراجعة التغيير

Plan review

قراءة الخطة قبل الموافقة، وهي البوابة الوحيدة التي تمنع حذفا غير مقصود.

## التدريب العملي

```bash
cd ~/lab/tf-mod && terraform workspace new staging 2>&1 | tail -1 && terraform workspace list
```

Example output:

```text
Created and switched to workspace "staging"!
  default
* staging
```

```bash
cd ~/lab/tf-mod && terraform workspace select default 2>&1 | tail -1 && terraform plan -no-color 2>&1 | grep -E 'No changes|Plan:'
```

Example output:

```text
Switched to workspace "default".
No changes. Your infrastructure matches the configuration.
```

### خلاصة اليوم

البيئات تفصل بالحالة لا بنسخ الكود، والمراجعة تمنع المفاجأة.

## اختبار اليوم الثاني

**س1:** لماذا نخزن الحالة بعيدا؟

A. لمنع تعارض كتابة شخصين عليها

B. لتقليل الحجم

C. لتسريع التنفيذ

D. لا سبب

**س2:** ما وظيفة workspace؟

A. حالة مستقلة لبيئة مختلفة

B. مورد شبكة

C. مزود جديد

D. وحدة جاهزة

**س3:** ماذا يعني No changes؟

A. البنية مطابقة للمطلوب

B. فشل التنفيذ

C. حذف الموارد

D. خطأ في المزود

**س4:** لماذا نراجع الخطة قبل الموافقة؟

A. لكشف الحذف أو التغيير غير المقصود

B. لتسريع التنفيذ

C. لتقليل عدد الملفات

D. لا سبب

**س5:** ما الذي يجعل بيئتين آمنتين؟

أ. نفس الحالة

ب. حالة منفصلة لكل بيئة ومراجعة قبل التطبيق

ج. بلا حالة

د. تنفيذ مباشر
