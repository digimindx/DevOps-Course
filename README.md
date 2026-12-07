# DevOps Course - Training Center Format

هذه نسخة معاد ترتيبها بالشكل الذي يطلبه المركز: فولدر لكل بند من بنود الأجندة، وأسابيع باسم الهدف، ولكل أسبوع Topics وLabs، ولكل يوم ملف md وعرض pptx بنفس الاسم والرقم في نفس المجلد.

## كيف تقرأ الملفات في Obsidian

في أعلى كل ملف يوم سطر اسمه Slides فيه رابط للعرض نفسه. اضغط عليه يفتح العرض من نفس المجلد. العرض موجود بجانب الملف بنفس الرقم والاسم.

## جدول الساعات

| البند | الساعات |
| --- | --- |
| 01- Linux Operating System | 30 |
| 02- Docker | 30 |
| 03- Kubernetes | 30 |
| 04- AWS | 8 |
| 05- Infra & Security | 16 |
| 06- Jenkins | 8 |
| 07- GIT | 8 |
| 08- Python | 20 |
| 09- ArgoCD | 8 |
| 10- Ansible | 20 |
| 11- Terraform | 20 |
| 12- Prometheus | 8 |
| 13- Grafana | 8 |
| 14- Final project | 18 |
| المجموع | 232 |

ملاحظة مهمة: مجموع ساعات بنود أجندتك كما أرسلتها يساوي 232 ساعة، وليس 240. الفرق 8 ساعات. بنيت الملفات على أرقامك كما هي بلا تعديل، وأنتظر قرارك: هل هناك بند ناقص من الأجندة، أم أن 8 ساعات تُضاف إلى بند موجود؟

## الأعداد النهائية

| المقياس | القيمة |
| --- | --- |
| البنود | 14 |
| الأسابيع | 23 |
| الأيام | 64 |
| العروض | 64 |
| إجمالي الساعات | 232 |

## خريطة الأسابيع

| البند | الأسبوع | الهدف | الأيام | الساعات |
| --- | --- | --- | --- | --- |
| 01- Linux Operating System | 01 | Week 01 - Linux fundamentals and the DevOps lab | 4 | 12 |
| 01- Linux Operating System | 02 | Week 02 - Processes, services and scheduled tasks | 3 | 9 |
| 01- Linux Operating System | 03 | Week 03 - Shell scripting for operations | 3 | 9 |
| 02- Docker | 01 | Week 01 - Containers, images and Dockerfiles | 4 | 16 |
| 02- Docker | 02 | Week 02 - Compose, multi-stage builds and image security | 4 | 14 |
| 03- Kubernetes | 01 | Week 01 - Architecture, pods and deployments | 4 | 16 |
| 03- Kubernetes | 02 | Week 02 - Configuration, storage and troubleshooting | 4 | 14 |
| 04- AWS | 01 | Week 01 - AWS essentials without spending money | 2 | 8 |
| 05- Infra & Security | 01 | Week 01 - Hardening, TLS and secrets management | 4 | 12 |
| 05- Infra & Security | 02 | Week 02 - Networking fundamentals for DevOps | 2 | 4 |
| 06- Jenkins | 01 | Week 01 - Continuous integration with Jenkins and GitHub Actions | 2 | 8 |
| 07- GIT | 01 | Week 01 - Version control and team workflow | 2 | 8 |
| 08- Python | 01 | Week 01 - Python fundamentals for automation | 3 | 12 |
| 08- Python | 02 | Week 02 - Tooling, APIs and command line tools | 2 | 8 |
| 09- ArgoCD | 01 | Week 01 - GitOps delivery and safe rollout | 2 | 8 |
| 10- Ansible | 01 | Week 01 - Configuration management with Ansible | 3 | 12 |
| 10- Ansible | 02 | Week 02 - Reusable automation | 2 | 8 |
| 11- Terraform | 01 | Week 01 - Infrastructure as code with Terraform | 3 | 12 |
| 11- Terraform | 02 | Week 02 - Modules, state and environments | 2 | 8 |
| 12- Prometheus | 01 | Week 01 - Metrics collection and alerting | 2 | 8 |
| 13- Grafana | 01 | Week 01 - Dashboards and centralised logs | 2 | 8 |
| 14- Final project | 01 | Week 01 - Build and secure a delivery platform | 3 | 12 |
| 14- Final project | 02 | Week 02 - Delivery, documentation and defence | 2 | 6 |

## ما أضفته إلى أجندتك ولماذا

| الإضافة | لماذا |
| --- | --- |
| Shell scripting | أغلب مهام اليوم سكربتات صغيرة، وكانت غائبة عن الأجندة |
| Networking fundamentals | أعطال الحاويات والعنقود تعود غالبا إلى شبكة، وبلا أساس يكون التشخيص تخمينا |
| GitHub Actions | Jenkins وحده لا يغطي أشهر منصات التكامل اليوم |
| Secrets management with Vault | الأسرار المنتشرة في الملفات والصور أخطر ثغرة عملية |
| Logging with Loki | المراقبة بلا سجلات مركزية لا تكفي لتشخيص حادث |
| Blue-Green and Canary | النشر الآمن قرار استراتيجية لا أداة |
| Prometheus and Grafana depth | 8 ساعات لكل منهما لا تكفي لأكثر من مقدمة |

كل هذه الإضافات موضوعة داخل البنود التي تنتمي إليها، ولم تتغير ساعات أي بند.

## قاعدة المصطلحات

كل اختصار يظهر في أي ملف يُشرح أولا في قسم «المصطلحات في هذا اليوم» أعلى الملف: الاسم الكامل، ثم ما يرمز إليه، ثم فقرة شرح قبل استخدامه في الشرح.

## بيئة المعمل

| المكوّن | الدور |
| --- | --- |
| VMware Workstation Pro | أجهزة افتراضية |
| Ubuntu Server 24.04 LTS | الجهاز الرئيسي |
| Docker Engine | الحاويات |
| k3s أو minikube | عنقود Kubernetes محلي |
| LocalStack | محاكاة AWS بلا تكلفة |
| Jenkins وArgoCD | التكامل والنشر |
| Prometheus وGrafana وLoki | المراقبة والسجلات |

## إصدارات تحققت منها

| الأداة | الإصدار |
| --- | --- |
| Kubernetes | 1.37.3 |
| Terraform | 1.17.3 |
| Jenkins LTS | 2.580.3 |
| Argo CD | 3.6.4 |
| Prometheus | 3.13.6 |
| Loki | 3.7.11 |
| LocalStack | 2026.11.0 |
| Docker Engine | 29.x |

## نقاط تحتاج قرارك

1. مجموع الساعات 232 مقابل 240 المذكورة في أجندتك.
2. أي بند تريد حذفه من الإضافات، احذف أيامه من فولدره ولن تتأثر بقية البنود.
3. المشروع النهائي يحتاج اختيار التطبيق منك.
