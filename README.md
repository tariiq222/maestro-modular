<div align="center">

# 🎼 Maestro v2.5

### Multi-Agent Orchestration System for AI Coding Tools
### نظام تنسيق الوكلاء المتعددين لأدوات البرمجة بالذكاء الاصطناعي

[![Version](https://img.shields.io/badge/version-2.5-blue.svg)](#)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Platform](https://img.shields.io/badge/platform-OpenCode-orange.svg)](#)

<br>

<img src="docs/maestro-flowchart.png" alt="Maestro Flowchart" width="600">

</div>

---

# 🇬🇧 English

## What is Maestro?

Maestro is an **orchestration layer** — not a coding agent. It sits on top of AI coding tools and coordinates specialized agents to deliver higher quality code with lower cost.

It does **not** write code itself. It **analyzes** tasks, **delegates** to the right agent, **monitors** quality through independent gates, and **delivers** results.

```
You → Maestro → Analyzes → Delegates → Monitors → Delivers
                    ↓           ↓          ↓
               10 Agents   3 Quality   4 Circuit
              (specialized)   Gates     Breakers
```

## Key Numbers

| Metric | Value |
|--------|-------|
| Specialized Agents | 10 |
| Pipeline Phases | 5 |
| Quality Gates | 3 (independent) |
| Circuit Breakers | 4 |
| Error Types Classified | 5 |
| Cost Savings | ~60-70% via cheap-first routing |

## How It Works

### The 5 Phases

| Phase | Name | What Happens |
|-------|------|-------------|
| **1** | Intake | Intent Gate → Router → Classify → Memory → Budget → Ambiguity Check |
| **2** | Analysis | Light Analysis → Deep Analysis (if complex) → Skill Discovery |
| **3** | Execution | Worktree Isolation → Agent Dispatch → Error Recovery → Circuit Breaker |
| **4** | Gates | Deviation Detection → Validation → Quality Gate → Review Gate |
| **5** | Delivery | Git Merge → Memory Save → Final Report |

### Cheap-First Model Routing

Maestro uses **3 model tiers** to minimize cost:

| Tier | Usage | Role |
|------|-------|------|
| **Expensive** | 1-5% | Deep architectural analysis only |
| **Mid** | 10-25% | Orchestration, quality judging, review |
| **Cheap** | 70-85% | All execution: backend, frontend, DB, test, docs |

### Agent Map

| Agent | Tier | Responsibility |
|-------|------|---------------|
| **Maestro** | Mid | Orchestration, routing, deviation detection |
| **Deep Analyst** | Expensive | Architectural analysis, dependency graphs |
| **Quality Judge** | Mid | 6-dimension quality scoring |
| **Reviewer** | Mid | Independent diff review (fresh eyes) |
| **Analyst-Lite** | Cheap | Quick pre-analysis |
| **Backend** | Cheap | APIs, services, controllers |
| **Frontend** | Cheap | Components, pages, state |
| **DB Migration** | Cheap | Schema, migrations, seeds |
| **Tester** | Cheap | Unit + integration tests |
| **Documenter** | Cheap | Docs, changelog, commits |

## Features

### 🛡️ Error Recovery (v2.5)

Errors are **classified by type** — each gets a different recovery strategy:

| Error Type | Strategy |
|-----------|----------|
| `invalid_args` | Explicit path → switch tool → escalate |
| `file_not_found` | Verify path → create file |
| `context_overflow` | Split into ≤5 batches (never same size) |
| `timeout` | Simplify → skip + flag |
| `permission_denied` | STOP → escalate immediately |

### ⚡ Circuit Breaker (v2.5)

4 independent mechanisms prevent infinite loops:

| Breaker | Trigger | Action |
|---------|---------|--------|
| **Time Limit** | S:10m, M:20m, L:35m, XL:60m per agent | STOP + report |
| **Same Error ×3** | Same error 3 times in a row | Force strategy change |
| **Token Burn** | 80% budget / <70% done | PAUSE + ask user |
| **Stall** | 3 retries with zero file changes | Force strategy change |

### 🔍 3-Gate Quality System

| Gate | Question | Method |
|------|----------|--------|
| **Validation** | "Does it work?" | Automated: tests + lint + types |
| **Quality** | "Is it good?" | AI Judge: 6 dimensions, score /10 |
| **Review** | "Right problem?" | Independent AI, fresh eyes, diff only |

**Scoring:** `≥7 → PASS` · `5-6 → PASS + Tech Debt` · `<5 → FAIL → re-analyze`

### 📦 Batch Limits (v2.5)

| Rule | Limit |
|------|-------|
| Files per batch | ≤ 5 |
| Lines per edit | ≤ 100 |
| Edits per file | ≤ 10 |
| Large task warning | 15+ files |

### 💰 Dynamic Budgets

| Size | Tokens | Retries | Time/Agent | Time/Task |
|------|--------|---------|------------|-----------|
| **S** | 20K | 3 | 10 min | 20 min |
| **M** | 40K | 5 | 20 min | 45 min |
| **L** | 80K | 7 | 35 min | 90 min |
| **XL** | 120K | 10 | 60 min | 150 min |

## Installation

```bash
# Global (all projects)
cp AGENTS.md ~/.config/opencode/AGENTS.md

# Per-project
cp AGENTS.md /path/to/your/project/AGENTS.md
```

## Compatibility

Designed for **OpenCode** — compatible with any AI coding tool that supports:

| Tier | Features | Requirements |
|------|----------|-------------|
| **Full ✅** | All features | Sub-agents + system tools + multi-model |
| **Partial ⚡** | Classification, gates, memory | Instruction files + basic tools |
| **Basic 📋** | Principles only | Any system prompt reader |

## Documentation

| Document | Language | Description |
|----------|----------|-------------|
| [Technical Guide (PDF)](docs/Maestro-v2.5-Technical-Guide.pdf) | English | Technical documentation for developers |
| [Full Guide (PDF)](docs/Maestro-v2.5-Guide-AR.pdf) | Arabic | Complete guide with diagrams |
| [Flowchart (PNG)](docs/maestro-flowchart.png) | Visual | Complete decision flowchart |

---

# 🇸🇦 العربي

## ما هو Maestro؟

Maestro هو **نظام تنسيق ذكي** — مو أداة كتابة كود. يجلس فوق أدوات البرمجة بالذكاء الاصطناعي وينسّق وكلاء متخصصين لتسليم كود أعلى جودة بتكلفة أقل.

**ما يكتب كود بنفسه.** يُحلل المهام، يُوزّع العمل على الوكيل المناسب، يُراقب الجودة عبر بوابات مستقلة، ويُسلّم النتائج.

```
أنت → Maestro → يحلل → يوزّع → يراقب → يسلّم
                  ↓        ↓        ↓
             10 وكلاء   3 بوابات   4 أنظمة
            (متخصصين)    جودة      حماية
```

## الأرقام الأساسية

| المقياس | القيمة |
|---------|--------|
| وكلاء متخصصين | 10 |
| مراحل التنفيذ | 5 |
| بوابات الجودة | 3 (مستقلة) |
| أنظمة الحماية | 4 |
| أنواع الأخطاء المصنّفة | 5 |
| توفير التكلفة | تقريباً 60-70% عبر توجيه العمل للنموذج الأرخص |

## كيف يعمل؟

### المراحل الخمس

| المرحلة | الاسم | ماذا يحصل |
|---------|-------|-----------|
| **1** | الاستقبال | بوابة النية → التوجيه → التصنيف → الذاكرة → الميزانية → فحص الغموض |
| **2** | التحليل | تحليل خفيف → تحليل عميق (إذا معقد) → اكتشاف المهارات |
| **3** | التنفيذ | عزل Worktree → إرسال الوكلاء → معالجة الأخطاء → قاطع الدائرة |
| **4** | البوابات | كشف الانحراف → التحقق → بوابة الجودة → بوابة المراجعة |
| **5** | التسليم | دمج Git → حفظ الذاكرة → التقرير النهائي |

### توجيه النماذج — الأرخص أولاً

| الطبقة | الاستخدام | الدور |
|--------|-----------|-------|
| **غالي** | 1-5% | التحليل المعماري العميق فقط |
| **متوسط** | 10-25% | التنسيق، تقييم الجودة، المراجعة |
| **رخيص** | 70-85% | كل التنفيذ: backend, frontend, DB, test, docs |

## الميزات الجديدة في v2.5

### 🛡️ معالج أخطاء الأدوات

بدل ما يعيد المحاولة بنفس الطريقة، يصنّف نوع الخطأ ويطبّق استراتيجية مختلفة:

| نوع الخطأ | الاستراتيجية |
|-----------|-------------|
| `invalid_args` | مسار صريح → تبديل الأداة → تصعيد |
| `file_not_found` | تحقق من المسار → أنشئ الملف |
| `context_overflow` | قسّم لدفعات ≤5 (لا تكرر نفس الحجم) |
| `timeout` | بسّط العملية → تخطى + علّم |
| `permission_denied` | توقف فوراً → صعّد للمستخدم |

### ⚡ قاطع الدائرة (Circuit Breaker)

4 آليات مستقلة تمنع الحلقات اللانهائية:

| الآلية | المحفّز | الإجراء |
|--------|---------|---------|
| **حد الوقت** | S:10د, M:20د, L:35د, XL:60د لكل وكيل | توقف + تقرير |
| **نفس الخطأ ×3** | نفس الخطأ 3 مرات متتالية | تغيير الاستراتيجية |
| **حرق الـ Tokens** | 80% من الميزانية / أقل من 70% مكتمل | إيقاف مؤقت + سؤال المستخدم |
| **جمود** | 3 محاولات بدون تغيير ملفات | تغيير الاستراتيجية |

### 🔍 نظام الجودة الثلاثي

| البوابة | السؤال | الطريقة |
|---------|--------|---------|
| **التحقق** | "هل يعمل؟" | آلي: اختبارات + lint + types |
| **الجودة** | "هل هو جيد؟" | AI يقيّم 6 أبعاد، score /10 |
| **المراجعة** | "هل يحل المشكلة الصح؟" | AI مستقل، عيون جديدة، يشوف الـ diff فقط |

**التقييم:** `≥7 → يمر` · `5-6 → يمر + ديون تقنية` · `<5 → يفشل → إعادة تحليل`

### 💰 الميزانيات الديناميكية

| الحجم | الـ Tokens | المحاولات | الوقت/وكيل | الوقت/مهمة |
|-------|-----------|-----------|------------|------------|
| **S** | 20K | 3 | 10 دقائق | 20 دقيقة |
| **M** | 40K | 5 | 20 دقيقة | 45 دقيقة |
| **L** | 80K | 7 | 35 دقيقة | 90 دقيقة |
| **XL** | 120K | 10 | 60 دقيقة | 150 دقيقة |

## التثبيت

```bash
# عام (كل المشاريع)
cp AGENTS.md ~/.config/opencode/AGENTS.md

# لمشروع محدد
cp AGENTS.md /path/to/your/project/AGENTS.md
```

## التوافق

مصمم لـ **OpenCode** — متوافق مع أي أداة AI Coding تدعم:

| المستوى | الميزات | المتطلبات |
|---------|---------|-----------|
| **كامل ✅** | كل الميزات | وكلاء فرعيين + أدوات نظام + تعدد نماذج |
| **جزئي ⚡** | التصنيف، البوابات، الذاكرة | ملفات تعليمات + أدوات أساسية |
| **أساسي 📋** | المبادئ فقط | أي أداة تقرأ system prompt |

## التوثيق

| المستند | اللغة | الوصف |
|---------|-------|-------|
| [الدليل التقني (PDF)](docs/Maestro-v2.5-Technical-Guide.pdf) | إنجليزي | توثيق تقني للمطورين |
| [الدليل الشامل (PDF)](docs/Maestro-v2.5-Guide-AR.pdf) | عربي | دليل كامل مع رسومات |
| [مخطط التدفق (PNG)](docs/maestro-flowchart.png) | مرئي | مخطط القرارات الكامل |

---

<div align="center">

**Maestro v2.5** · Designed for OpenCode · By **Tariq**

</div>
