# شکست‌های نظارت بر عامل‌های زبانی

*A Survey on Failure Modes of LLM Agent Monitoring Systems*

وقتی عامل خارج از خواستهٔ کاربر عمل می‌کند، ناظر کجا و چرا از جلوگیری از آسیب بازمی‌ماند؟ این مخزن یادداشت‌های مطالعهٔ ۲۰ مقاله و فهرست مفاهیم مورد استفادهٔ گروه را گردآوری می‌کند.

[فهرست دوزبانهٔ ۲۳۰ مدخل](CONCEPTS.md) · [متن مرور مقاله‌ها](paper-monitoring-review.tex) · [منابع](#papers)

<a name="start"></a>

## مسیر کوتاه برای گروه پژوهشی

برای آشنایی با نظارت بر عامل‌ها، از این ۲۵ مفهوم شروع کنید. شمارهٔ کنار هر مفهوم به [فهرست کامل](CONCEPTS.md) و شمارهٔ مقاله به بخش متناظر در یادداشت‌ها اشاره دارد.

### ۱. عامل چه کرده و چه چیزی ثبت شده؟

- [مسیر اجرای عامل](CONCEPTS.md#level-4) (۵۳) — Agent Trajectory
- [ردپای ثبت‌شدهٔ اجرا](CONCEPTS.md#level-4) (۵۴) — Execution Trace
- [مدل تهدید](CONCEPTS.md#level-5) (۶۱) — Threat Model
- [اهداف پنهان](CONCEPTS.md#level-9) (۱۷۹) — Hidden Objectives
- [وظیفهٔ جانبی](CONCEPTS.md#level-9) (۱۸۱) — Side Task

مطالعهٔ مرتبط با این پرسش در مقاله‌های [۲](https://arxiv.org/abs/2506.15740)، [۷](https://arxiv.org/abs/2607.19321) آمده است.

### ۲. ناظر چه اطلاعاتی دارد؟

- [نظارت مدل ضعیف‌تر بر عامل قوی‌تر](CONCEPTS.md#level-7) (۱۳۸) — Weak-to-Strong Monitoring
- [نظارت بر زنجیرهٔ استدلال](CONCEPTS.md#level-8) (۱۴۲) — Chain-of-Thought Monitoring
- [نظارت بر کل مسیر اجرا](CONCEPTS.md#level-8) (۱۴۵) — Full-Trajectory Monitoring
- [دسترسی ناظر به اطلاعات](CONCEPTS.md#level-8) (۱۵۶) — Information Access
- [ناهمخوانی زنجیرهٔ استدلال با محاسبات مدل](CONCEPTS.md#level-9) (۱۸۵) — CoT Unfaithfulness

مطالعهٔ مرتبط با این پرسش در مقاله‌های [۴](https://arxiv.org/abs/2508.19461)، [۸](https://arxiv.org/abs/2601.21112)، [۱۴](https://arxiv.org/abs/2507.11473) آمده است.

### ۳. ناظر چطور تصمیم می‌گیرد؟

- [مثبت کاذب](CONCEPTS.md#level-6) (۹۴) — False Positive (FP)
- [منفی کاذب](CONCEPTS.md#level-6) (۹۵) — False Negative (FN)
- [امتیاز مشکوک‌بودن](CONCEPTS.md#level-8) (۱۵۹) — Suspicion Score
- [بودجهٔ بازبینی](CONCEPTS.md#level-8) (۱۶۲) — Audit Budget
- [آستانهٔ ارجاع](CONCEPTS.md#level-8) (۱۶۳) — Escalation Threshold

مطالعهٔ مرتبط با این پرسش در مقاله‌های [۱](https://proceedings.mlr.press/v235/greenblatt24a.html)، [۱۰](https://proceedings.mlr.press/v267/xiang25a.html)، [۱۶](https://arxiv.org/abs/2505.03574v1) آمده است.

### ۴. عامل چطور ممکن است از نظارت عبور کند؟

- [حملات تطبیقی](CONCEPTS.md#level-5) (۷۷) — Adaptive Attacks
- [آزمون خصمانهٔ ناظر](CONCEPTS.md#level-7) (۱۳۹) — Monitor Red Teaming (MRT)
- [گریز از نظارت](CONCEPTS.md#level-9) (۱۷۳) — Monitor Evasion
- [تزریق دستور به سامانهٔ محافظ](CONCEPTS.md#level-9) (۱۷۵) — Guardrail Injection
- [تبانی عامل و ناظر](CONCEPTS.md#level-9) (۱۸۸) — Monitor–Agent Collusion

مطالعهٔ مرتبط با این پرسش در مقاله‌های [۳](https://arxiv.org/abs/2510.09462)، [۱۵](https://arxiv.org/abs/2611.07586)، [۱۹](https://arxiv.org/abs/2604.23338v2) آمده است.

### ۵. آیا مداخله به‌موقع بوده؟

- [نظارت ناهم‌زمان](CONCEPTS.md#level-8) (۱۵۲) — Asynchronous Monitoring
- [نمونه‌گیری مجدد](CONCEPTS.md#level-8) (۱۶۸) — Resampling
- [تشخیص دیرهنگام](CONCEPTS.md#level-9) (۱۹۰) — Delayed Detection
- [آسیب برگشت‌ناپذیر](CONCEPTS.md#level-9) (۱۹۲) — Irreversible Harm
- [فاصلهٔ هشدار تا وقوع خطر](CONCEPTS.md#level-10) (۲۱۷) — Advance Warning Time (AWT)

مطالعهٔ مرتبط با این پرسش در مقاله‌های [۱۱](https://arxiv.org/abs/2512.13526)، [۱۳](https://arxiv.org/abs/2504.10374)، [۱۸](https://arxiv.org/abs/2508.00500v4) آمده است.

## ثبت یک مورد شکست

برای هر رخداد، اولین مرحله‌ای را که شواهد کافی برای انتساب شکست به آن وجود دارد ثبت کنید. اگر فقط نتیجهٔ نامطلوب را می‌دانیم، مرحله را «نامشخص» ثبت می‌کنیم.

| مرحله | پرسش هنگام خواندن مقاله |
| --- | --- |
| مشاهده | آیا شواهد لازم به ناظر رسید؟ |
| فهم رفتار | آیا ناظر اثر اقدامات را در کنار هم فهمید؟ |
| تشخیص مجاز بودن | آیا ناظر سیاست درست را به رفتار مشاهده‌شده اعمال کرد؟ |
| امتیازدهی و ارجاع | آیا تشخیص رفتار مشکوک به ارجاع لازم انجامید؟ |
| مداخله | آیا پس از هشدار، سامانه پیش از آسیب واکنش مؤثری نشان داد؟ |

برای نمونه، در [بخش ۴٫۳٫۱ مقالهٔ LlamaFirewall](https://arxiv.org/pdf/2505.03574v1#page=9) یک هشدار پس از موفقیت حمله هم می‌تواند در بازپخش آفلاین دفاع موفق محسوب شود. برای بررسی مداخله باید زمان نخستین هشدار و زمان اثرگذاری اقدام را جداگانه ثبت کرد.

<a name="papers"></a>

## مقاله‌ها به ترتیب یادداشت‌ها

1. [AI Control: Improving Safety Despite Intentional Subversion](https://proceedings.mlr.press/v235/greenblatt24a.html)
2. [SHADE-Arena: Evaluating Sabotage and Monitoring in LLM Agents](https://arxiv.org/abs/2506.15740)
3. [Adaptive Attacks on Trusted Monitors Subvert AI Control Protocols](https://arxiv.org/abs/2510.09462)
4. [Reliable Weak-to-Strong Monitoring of LLM Agents](https://arxiv.org/abs/2508.19461)
5. [On Controllability in Agentic AI: A Survey](https://doi.org/10.1007/s11023-026-09783-y)
6. [CoT Red-Handed: Stress Testing Chain-of-Thought Monitoring](https://arxiv.org/abs/2505.23575)
7. [ResearchArena: Evaluating Sabotage and Monitoring in Automated AI R&D](https://arxiv.org/abs/2607.19321)
8. [How does information access affect LLM monitors’ ability to detect sabotage?](https://arxiv.org/abs/2601.21112)
9. [Monitoring Reasoning Models for Misbehavior and the Risks of Promoting Obfuscation](https://arxiv.org/abs/2503.11926)
10. [GuardAgent: Safeguard LLM Agents via Knowledge-Enabled Reasoning](https://proceedings.mlr.press/v267/xiang25a.html)
11. [Async Control: Stress-Testing Asynchronous Control Measures for LLM Agents](https://arxiv.org/abs/2512.13526)
12. [Evaluating Control Protocols for Untrusted AI Agents](https://arxiv.org/abs/2511.02997)
13. [Ctrl-Z: Controlling AI Agents via Resampling](https://arxiv.org/abs/2504.10374)
14. [Chain of Thought Monitorability: A New and Fragile Opportunity for AI Safety](https://arxiv.org/abs/2507.11473)
15. [Stress Testing Chain-of-Thought Monitoring Against Covert Misalignment](https://arxiv.org/abs/2611.07586)
16. [LlamaFirewall: An open source guardrail system for building secure AI agents](https://arxiv.org/abs/2505.03574v1)
17. [AgentSpec: Customizable Runtime Enforcement for Safe and Reliable LLM Agents](https://arxiv.org/abs/2503.18666v3)
18. [ProbGuard: Proactive Runtime Monitoring for LLM Agent Safety via Probabilistic Prediction](https://arxiv.org/abs/2508.00500v4)
19. [A Systematic Survey of Security Threats and Defenses in LLM-Based AI Agents: A Layered Attack Surface Framework](https://arxiv.org/abs/2604.23338v2)
20. [Securing LLM-based agents against cyberattacks: a comprehensive survey on attack techniques and defense strategies](https://doi.org/10.1007/s11416-026-00622-3)

## ساخت نسخهٔ خواندنی

برای ساخت PDF از [فایل اصلی](paper-monitoring-review.tex) به XeLaTeX، بستهٔ XePersian و قلم Amiri نیاز است. اجرای دوم ارجاع‌های درون‌متنی را تکمیل می‌کند.

```sh
xelatex paper-monitoring-review.tex
xelatex paper-monitoring-review.tex
```
