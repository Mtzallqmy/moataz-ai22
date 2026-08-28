# AL Agent

منصة **AI Agent أصلية لنظام Android**، مبنية لتكون Local-first، آمنة، قابلة للتوسعة، ومتعددة مزودي النماذج. الهدف ليس إنشاء ChatGPT Wrapper ولا لصق مشاريع مفتوحة المصدر ببعضها، بل بناء منتج Android موحد يستطيع فهم الهدف، التخطيط، اختيار النموذج والأدوات، تنفيذ الأفعال، ملاحظة النتيجة، التحقق منها، والتعافي من الفشل.

> **حالة المشروع:** تحت البناء المرحلي. كل مرحلة تُنفذ وتُدفع إلى المستودع في commit مستقل بعد توثيق ما تم إنجازه وما تبقى من مخاطر أو بوابات تحقق.

## المبادئ الأساسية

- **Native Android:** Kotlin + Jetpack Compose + Material 3.
- **Local-first:** يبقى التطبيق مفيدًا دون API Key، مع دعم نماذج محلية بقدر الإمكان.
- **Agent Runtime مستقل:** منطق الوكيل لا يعتمد على Compose أو Activity أو AccessibilityService.
- **Plan → Act → Observe → Verify → Retry/Replan:** نجاح استدعاء الأداة لا يعني نجاح المهمة.
- **Secure by design:** Policy Engine، approvals، audit trail، تصنيف مخاطر، وحماية البيانات الحساسة.
- **Multi-provider:** طبقة مزودين عامة مع إمكانية تبديل المزود أو النموذج دون تغيير AgentRuntime.
- **Progressive tool loading:** لا تُرسل جميع الأدوات للنموذج في كل Turn.
- **Recoverable:** دعم استعادة الجلسات، retries، provider fallback، cancellation، وprocess recreation.
- **No God Classes:** كل طبقة لها مسؤولية محددة وعقود واضحة.

## دورة الوكيل المستهدفة

```text
User Goal
  → Goal Normalization
  → AgentSession
  → Task Creation
  → Context Retrieval
  → Planner
  → Tool Selection
  → Policy Evaluation
  → Model Call
  → Structured Action
  → Preconditions
  → Approval (when required)
  → Execute Tool
  → Capture Observation
  → Verify Outcome
  → Update Memory
  → Update Plan
  → Loop Detection
  → Retry / Replan / Finish
```

## التقنية الأساسية

- Kotlin 2.x
- Jetpack Compose + Material 3
- Coroutines + Flow / StateFlow
- Hilt
- Room
- DataStore
- Android Keystore
- WorkManager
- OkHttp / Ktor Client حسب الطبقة
- Kotlin Serialization
- Navigation Compose
- Gradle Kotlin DSL + Version Catalog

## خريطة التنفيذ

| المرحلة | المجال | الحالة |
|---|---|---|
| Phase 0 | تحليل المصادر، التراخيص، ADRs، Architecture، Skeleton، CI | ⏳ جاري |
| Phase 1 | Core، Database، Provider API، Basic Chat، UI foundation | ⬜ لم تبدأ |
| Phase 2 | Model Manager، Local inference، Streaming، Device capability | ⬜ لم تبدأ |
| Phase 3 | AgentSession، AgentRuntime، Planner، Turn Runner | ⬜ لم تبدأ |
| Phase 4 | Tool system، Accessibility، Native Android tools | ⬜ لم تبدأ |
| Phase 5 | Verification، Retry، Replan، Loop detection | ⬜ لم تبدأ |
| Phase 6 | Security، Policy، Approvals، Audit | ⬜ لم تبدأ |
| Phase 7 | Memory، Retrieval، Compaction | ⬜ لم تبدأ |
| Phase 8 | Skills، MCP، Automations | ⬜ لم تبدأ |
| Phase 9 | Termux، SSH، Shizuku، OpenClaw compatibility | ⬜ لم تبدأ |
| Phase 10 | Evaluation، Performance، Security hardening، Release | ⬜ لم تبدأ |

## بوابة إنهاء كل مرحلة

لا تُعتبر المرحلة مكتملة إلا بعد تحقق ما ينطبق عليها من:

- البناء يمر بنجاح.
- الاختبارات ذات الصلة تمر.
- التحذيرات الحرجة معالجة.
- الوثائق محدثة.
- لا يوجد دين معماري مخفي في قلب النظام.
- لا توجد TODOs حرجة غير مسجلة بوضوح.
- أي قيد في بيئة البناء أو CI يُوثق بدل ادعاء نجاح غير متحقق.

## الوحدات المعمارية المستهدفة

المشروع Multi-module ويقسم المسؤوليات إلى `core`, `ai`, `agent`, `tools`, `skills`, `features`, `service`, `compat`, و`benchmark`. التفاصيل الكاملة ستوجد في `docs/ARCHITECTURE.md` و`docs/MODULE_DEPENDENCY_GRAPH.md` ابتداءً من Phase 0.

## سياسة المصادر المفتوحة

أي مشروع مرجعي يخضع أولًا لمراجعة ترخيص. المشاريع ذات AGPL/GPL أو التراخيص غير المناسبة لتوزيع مغلق المصدر تُستخدم كمرجع أفكار فقط ويعاد تنفيذ التصميم Clean-room. يسجل القرار في `docs/THIRD_PARTY_REVIEW.md`.

## الهدف النهائي

يُعد AL Agent جاهزًا إنتاجيًا فقط عندما يكون من الممكن:

- تبديل Provider دون تعديل AgentRuntime.
- تبديل Local Model دون تعديل UI.
- إضافة Tool دون لمس Planner.
- اختبار Runtime دون Android UI.
- تفسير سبب فشل أي مهمة من السجل والأحداث.
- استعادة Agent session بعد process death.
- عرض واعتماد الأفعال عالية المخاطر بوضوح.
- تشغيل الوظائف الأساسية دون Cloud.
- منع النموذج من تجاوز Policy Engine.
- إجراء Verification حقيقي بعد الأفعال المهمة.

---

**المستودع هو مصدر الحقيقة لتقدم المشروع.** كل Phase ستظهر في تاريخ commits مع وثائقها واختباراتها والقرارات المصاحبة لها.