# AI Legal Compliance Analyser — Architecture Showcase

> **Live product:** [opentgp.ru/kairos/app](https://opentgp.ru/kairos/app)  
> Production code is private. This repo shows architecture, design decisions, and sanitised code patterns.

---

## What it does

Russian businesses receive official government documents — tax authority demands, bailiff enforcement notices, Rospotrebnadzor warnings — and often don't know what the document means legally or what to do next. Legal counsel is expensive and slow.

This module, embedded in a CRM product, lets a user upload the document (PDF or photo), and within ~15 seconds receives:

- A plain-language legal advisory — what the document means, when the measure can be challenged, concrete next steps with deadlines
- Clarifying questions that change the legal conclusion (e.g. "what is the debt amount?" — determines whether a bailiff measure is even applicable)
- After the user answers: a definitive `verdict` and a list of documents to draft
- The drafted documents themselves, ready to download as `.txt`, Word `.doc`, or copy to clipboard

---

## Two-Branch Pipeline

```mermaid
flowchart TD
    Upload([User uploads PDF / photo])
    Classify{Claude Haiku\nclassifies document}
    Upload --> Classify

    Classify -->|requirement| RBranch[Checklist branch\nrequested docs pipeline]
    Classify -->|advisory| ABranch[Advisory branch]

    ABranch --> Advise[Claude Sonnet\nextended thinking\nadvise on document]
    Advise --> View[AdvisoryView\nQ&A form · file attachments]
    View -->|user answers questions| Refine[Claude Sonnet\nrefined answer + verdict]
    Refine --> Produce[Claude Sonnet\ndraft selected documents]
    Produce --> Download[.txt / .doc / clipboard]
```

---

## Architecture

```
Frontend (React + TypeScript)
  ComplianceV2.tsx          ← state machine orchestrator
  ComplianceUploadLanding   ← upload screen with printable docs
  AdvisoryView              ← advisory display, Q&A, document selection

Backend (Cloudflare Workers — synchronous, no background tasks)
  POST /compliance/classify         → documentClass + authority + extractedText
  POST /compliance/advise           → creates Firestore case, runs pipeline
  POST /compliance/advise/extract-text  → file attachment → text (for Q&A)
  POST /compliance/produce          → drafts selected documents

Data layer
  Firebase Firestore        ← case storage, poll target
  @crm/core LEGAL_BASIS     ← registry of norms per authority type
```

---

## State Machine

```
idle
 └─ upload
     └─ classifying
         ├─ [requirement] → extracting → extracted → clarifying → result
         └─ [advisory]    → advising → advised
                                         └─ advisory_producing → advisory_produced
```

State is a plain object. Every "restart" point (new file, new case) explicitly resets all derived fields — `advisoryIsRefined`, `producedDocs`, `advisoryVersion`. No implicit carry-over.

---

## Key Design Decisions

### 1. LEGAL_BASIS registry as the single source of truth

Claude is given a structured registry of norms, conditions, exceptions, and deadlines for each authority type (tax, bailiffs, sanitary, labour inspection, etc). The system prompt explicitly forbids using any norm not present in the registry:

```
ЗАПРЕЩЕНО: Использовать нормы, которых нет в переданном legalBasis.
```

This eliminates hallucination of statute numbers — the most dangerous failure mode in legal AI.

### 2. Extended thinking for legal analysis

The advisory call uses Claude's extended thinking mode (`budget_tokens: 4000`). Legal qualification is an analytical task where visible reasoning matters: conditions → exceptions → applicable norms → recommended actions. Thinking produces materially better `notApplicable[]` arrays (grounds for challenge) than standard generation.

```typescript
// Pattern (sanitised)
const msg = await client.messages.create({
  model: "claude-sonnet-4-6",
  max_tokens: 16384,
  thinking: { type: "enabled", budget_tokens: 4000 },
  system: [{ type: "text", text: SYSTEM_PROMPT, cache_control: { type: "ephemeral" } }],
  messages: [{ role: "user", content: JSON.stringify(input) }],
});

// thinking block comes before text block — find() rather than [0]
const textBlock = msg.content.find(b => b.type === "text");
```

### 3. `advisoryVersion` key pattern for React child state reset

`AdvisoryView` holds meaningful local state: answer inputs per question, file attachments, checkbox selections. When a new advisory arrives (initial or after Q&A refinement), all local state must reset — but React re-renders the existing component, keeping local state.

Solution: a counter on the parent, incremented each time `advisory` is set. Passed as part of the child's `key`:

```tsx
// Parent
const [advisoryVersion, setAdvisoryVersion] = useState(0);

// When new advisory arrives:
setAdvisoryVersion(v => v + 1);

// Render:
<AdvisoryView
  key={`${caseId}-${advisoryVersion}`}
  advisory={advisory}
  ...
/>
```

React destroys and recreates the component on key change. Clean, explicit, no prop-drilling of a "reset" signal.

### 4. Synchronous Workers — pipeline in one request

Cloudflare Workers have no `ctx.waitUntil` for CPU-bound work in this architecture. The entire pipeline (classify → extract → advise) runs in one synchronous HTTP request. The frontend polls Firestore for `status: "advisory_done"` every 2 seconds — the worker writes the result before responding.

Budget: classify (~2 s) + advise with thinking (~10–15 s) = well within the 30 s wall clock limit.

### 5. PDF-less printable documents

User-facing legal documents (instruction, privacy policy) open as standalone HTML pages with `@media print` CSS and company letterhead. No PDF library dependency. User prints to PDF via browser Ctrl+P.

```typescript
function openDocPage(html: string) {
  const blob = new Blob([html], { type: "text/html;charset=utf-8" });
  const url = URL.createObjectURL(blob);
  window.open(url, "_blank");
  setTimeout(() => URL.revokeObjectURL(url), 10_000);
}
```

---

## Bugs Found and Fixed During Development

| # | Bug | Root cause | Fix |
|---|-----|-----------|-----|
| 1 | System treated advisory as "refined" even with empty answers | `clientAnswers.length > 0` was truthy for array of empty strings | `.some(qa => qa.answer.trim().length > 0)` |
| 2 | `advisoryIsRefined` not reset across cases | State carried over from previous case | Explicit reset in every "restart" handler |
| 3 | Stale checkbox selections in AdvisoryView | Local component state survives re-render | `advisoryVersion` counter as React `key` |
| 4 | `produceDocuments` not found by TypeScript | Added function to package but forgot `index.ts` export | Add to both value and type export lines |
| 5 | `vite build` crashes with ENFILE on macOS | Kernel-level `kern.maxfiles` hit (not per-process ulimit) | Close resource-heavy apps before building |
| 6 | Wrangler 4.x hangs on Apple Silicon | Known instability | Deploy worker from Linux VPS, not Mac |

---

## Stack

| Layer | Technology |
|---|---|
| Frontend | React 18, TypeScript, Vite |
| Backend | Cloudflare Workers (TypeScript) |
| Database | Firebase Firestore |
| AI | Claude API — Haiku (classify), Sonnet with extended thinking (advise, produce) |
| Hosting | FTP → shared hosting (reg.ru) |

---

## Live Product

→ **[opentgp.ru/kairos/app](https://opentgp.ru/kairos/app)**

Part of **Kairos** — a CRM platform for small business management developed by OpenTradeGroup.
