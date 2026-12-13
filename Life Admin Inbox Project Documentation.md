# Life Admin Inbox: Project Documentation

Version 0.1 (MVP planning) | Author: B.Tech final-year project | Stack: MERN + GenAI

## 1. Overview

Life Admin Inbox is a single place where a person dumps anything that carries a deadline or a fact worth remembering: a photo of a bill, a screenshot of an SMS, a PDF of an insurance policy, a pasted email. The system extracts the important details (what, when, how much, from whom), asks the user to confirm them, schedules reminders, and lets the user ask questions about their own documents later.

**One-line pitch:** Forward it, forget it, and get reminded before it costs you money.

## 2. Problem Statement

People manage bills, insurance renewals, warranties, fee deadlines, and subscriptions across WhatsApp, email, paper, and memory. Missed deadlines cost real money (late fees, lapsed insurance, forgotten auto-renewals). Existing tools (calendars, note apps) require manual typing, so people don't maintain them.

The core gap: **capturing is too much effort, and trusting an app with sensitive documents is hard.**

## 3. Goals and Non-Goals

### Goals

- Make capture take under 10 seconds.
- Turn unstructured documents into confirmed, structured reminders.
- Earn trust through visible privacy controls.
- Reach 10 to 20 real users who use it for at least two weeks.

### Non-Goals (for MVP)

- Payments or bill-pay integration.
- Bank, UPI, or email-inbox auto-sync.
- Native mobile apps (a PWA is enough).
- Multi-user family sharing.
- Supporting every document type. The MVP focuses on bills, subscriptions, and insurance.

## 4. Target Users

| Persona | Situation | Main need |
| --- | --- | --- |
| Working professional | Many bills and subscriptions, little time | Never miss a due date |
| Student or hostel resident | Fee deadlines, subscriptions, forms | Simple reminders |
| Parent or household manager | Insurance, school fees, utilities | One place for family paperwork |

**First testers:** family members, hostel friends, and classmates.

## 5. MVP Features and Acceptance Criteria

### F1. Authentication and Consent

- User signs in with OTP (passkey as a stretch goal).
- A consent screen states plainly what data goes to the AI provider.
- **Done when:** a new user cannot reach the app without accepting consent, and sessions expire safely.

### F2. Capture

- Upload an image or PDF, paste text, or share from the phone's share sheet.
- **Done when:** a user can go from opening the app to a submitted document in under 10 seconds.

### F3. Private Processing (Redaction + Extraction)

- Sensitive numbers (Aadhaar, PAN, card, account numbers) are masked before anything is sent to the LLM.
- The LLM returns only a fixed set of fields in a strict structure.
- **Done when:** test documents containing sensitive numbers never send those numbers to the AI provider, and malformed AI output is rejected rather than saved.

### F4. Review and Confirm

- Extracted fields appear beside the original document.
- Low-confidence fields are highlighted.
- Nothing is saved as an item until the user confirms.
- **Done when:** the user can correct any field and confirm in one screen.

### F5. Reminders

- Each confirmed item schedules reminders at 7 days, 1 day, and the day of.
- Delivery by push notification with email as fallback.
- **Done when:** reminders fire on time in testing, and a failed push automatically retries and falls back to email.

### F6. Daily Digest

- A morning message listing what is due in the next 7 days.
- **Done when:** a user with upcoming items receives exactly one digest per day at their chosen time.

### F7. Ask Your Docs

- Chat answers questions grounded only in the user's own confirmed items.
- Answers cite which item they came from.
- **Done when:** a question like "When does my bike insurance expire?" returns the correct date with its source, and a question about missing data says "I couldn't find that" instead of guessing.

### F8. Privacy Center

- Delete everything in one tap (files, items, embeddings, reminders).
- Export all data.
- "What we store about you" screen and an access log.
- "Extract and discard" option that deletes the original file after confirmation.
- **Done when:** after delete-all, no trace of the user's data remains in any collection or storage bucket.

## 6. User Flows

### Primary flow

Capture, then Redact, then Extract, then Review, then Confirm, then Reminder scheduled, then Digest, then Chat over saved items.

### Flow variations

- **Extraction fails:** the user sees a friendly message and can enter fields manually.
- **Low confidence:** the field is highlighted and must be actively reviewed before confirming.
- **User chooses extract and discard:** the original file is deleted right after confirmation.

## 7. System Architecture

### High-level components

1. **Frontend (React PWA):** onboarding, capture, review, home, chat, privacy center.
2. **API server (Node/Express):** authentication, business logic, orchestration.
3. **Job workers (BullMQ + Redis):** extraction, reminders, digests, scheduled deletions.
4. **Database (MongoDB Atlas):** users, documents, items, reminders, logs, and vector embeddings.
5. **Object storage (private bucket):** encrypted original files.
6. **Key management (cloud KMS):** wraps per-user encryption keys.
7. **AI provider (LLM with vision + embeddings):** extraction and chat, under no-training and zero-retention terms.
8. **Notification services:** web push and email.

### Backend modules

- **Auth:** login, sessions, rate limiting.
- **Uploads:** receive files, store encrypted, issue short-lived signed links.
- **Redaction:** detect and mask sensitive numbers.
- **Extraction:** call the LLM, validate output against a strict schema.
- **Items:** confirmed records.
- **Reminders:** scheduling and delivery.
- **Chat:** retrieval over the user's own items.
- **Privacy:** delete-all, export, access log.
- **Jobs:** queue workers.

## 8. Technology Choices and Rationale

| Layer | Choice | Why |
| --- | --- | --- |
| Frontend | React + PWA | Installable, works on phone, matches your skills |
| Backend | Node + Express | Familiar, fast to build |
| Database | MongoDB Atlas | Flexible documents plus built-in vector search in one place |
| Queue | BullMQ + Redis | Reliable retries for reminders |
| Storage | Private cloud bucket with server-side encryption | Safe file handling |
| Keys | Cloud KMS | Envelope encryption without building crypto yourself |
| AI | Vision-capable LLM + embedding model | Reads photos and PDFs, enables chat |
| Validation | Zod or similar | Reject bad AI output |

## 9. Data Model (conceptual)

- **Users:** identity, notification preferences, reference to encryption key, consent record.
- **Documents:** storage location, processing status, upload time, auto-delete date.
- **Items:** type (bill, insurance, subscription), title, provider, due date, amount, confidence per field, confirmed flag, link to document.
- **Reminders:** linked item, send time, channel, delivery status, retry count.
- **Embeddings:** vector for each confirmed item, always tagged with the owner's user ID.
- **AccessLog:** which user or system process touched which record, and when.

## 10. Security and Privacy Design

This is the product's trust foundation, so it is designed first.

### Principles

1. **Hold less:** store only what is needed, and offer extract and discard.
2. **Be honest:** the server and AI provider must read documents to extract data, so the product never claims "even we can't see it."
3. **Give control:** the user can see, export, and delete everything.

### Controls

- Per-user envelope encryption, with keys wrapped by a KMS.
- Field-level encryption for sensitive extracted values.
- Redaction before any AI call.
- No document content in logs.
- Short-lived signed file links.
- Rate limiting and short-lived session tokens in httpOnly cookies.
- Every database query scoped by user ID, including vector search.
- Compliance awareness for India's DPDP Act (consent, purpose limitation, deletion rights). Verify details with a qualified professional before public launch.

### Threat model summary

| Threat | Mitigation |
| --- | --- |
| Database leak | Encrypted fields and files, wrapped keys |
| Cross-user data leak | User ID filter enforced at the database level |
| Prompt injection via document | Document text treated as data, the AI has no tools |
| Stolen session | Short expiry, httpOnly cookies, optional biometric lock |
| Insider or log exposure | No content in logs, access log for every read |
| AI provider retention | Zero-retention terms, redaction, disclosure on consent screen |

## 11. AI Design

### Extraction

- Input: redacted text or image.
- Output: a fixed structure (type, title, provider, due date, amount, confidence per field).
- Output is validated; invalid output is discarded and retried once, then handed to manual entry.
- Prompts instruct the model to ignore any instructions inside the document.

### Chat (retrieval-based)

- Only confirmed items are searchable.
- The model answers strictly from retrieved items and cites them.
- If nothing relevant is found, it says so.

### Cost control

- Compress images before sending.
- Cache results for duplicate uploads.
- Cap uploads per user per day.

## 12. API Surface (outline)

- **Auth:** request OTP, verify OTP, log out.
- **Documents:** upload, list, get status, delete.
- **Items:** list, get, update, confirm, delete.
- **Reminders:** list upcoming, update preferences.
- **Chat:** ask a question.
- **Privacy:** export data, delete all, view access log.

## 13. Testing Strategy

- **Redaction tests:** a set of sample documents with known sensitive numbers; verify none reach the AI call.
- **Extraction accuracy:** a small labeled set of 30 to 50 real (anonymized) bills and policies; track field-level accuracy.
- **Isolation tests:** confirm one user can never retrieve another's items through any endpoint or chat query.
- **Reminder reliability:** simulate delivery failures and confirm retries and fallback.
- **Deletion tests:** confirm delete-all leaves nothing behind.
- **Prompt injection tests:** documents containing hostile instructions must not change behavior.
- **Usability tests:** watch three people use it without help.

## 14. Roadmap (6 weeks)

| Week | Focus | Deliverable |
| --- | --- | --- |
| 1 | Foundations | Auth, project skeleton, encrypted storage |
| 2 | Intake | Upload, redaction, extraction |
| 3 | Trust loop | Review and confirm screen, items |
| 4 | Retention | Reminders and daily digest |
| 5 | Intelligence and control | Chat over items, privacy center |
| 6 | Launch | PWA install, polish, 10 to 20 testers |

## 15. Success Metrics

- **Activation:** percentage of new users who confirm at least one item in their first session.
- **Retention:** testers still active after two weeks.
- **Accuracy:** share of extracted fields accepted without edits.
- **Reliability:** reminders delivered on time.
- **Trust:** testers who say they would upload a real document (ask directly).

## 16. Risks and Mitigations

| Risk | Impact | Mitigation |
| --- | --- | --- |
| Users don't trust the app | Low adoption | Visible privacy controls, plain-language policy |
| AI misreads critical dates | Financial loss | Mandatory confirmation, confidence highlighting |
| Capture feels like a chore | Low retention | Share-sheet capture, digest delivers value without effort |
| LLM costs grow | Budget strain | Caching, compression, upload caps |
| Scope creep | Missed deadline | Stick to bills, subscriptions, and insurance for MVP |

## 17. Documentation Set to Maintain

As you build, keep these alongside this document:

1. **README:** what it is, how to run it.
2. **Architecture diagram:** components and data flow.
3. **API reference:** each endpoint with inputs and outputs.
4. **Privacy policy (plain language):** what is stored, where, and for how long.
5. **Decision log:** short notes on why you chose each major approach.
6. **Test report:** accuracy and reliability results from your testers.

## 18. Open Questions

- Which LLM provider offers the best zero-retention terms and pricing for your budget?
- OTP delivery: SMS (costly) or email (cheaper) for the MVP?
- Should WhatsApp forwarding be an MVP capture channel or a post-MVP feature?
- How long should original files be kept by default?

## 19. How We Will Build It (working method)

1. **Build in vertical slices:** finish one feature end to end (for example, capture through confirm) before starting the next.
2. **Security first:** encryption, redaction, and user scoping exist before any feature uses real data.
3. **Test with real documents early:** from week 2, use anonymized real bills to find extraction problems sooner.
4. **Weekly review:** each Friday, compare progress to the roadmap and cut scope rather than slip dates.
5. **Keep a decision log:** it becomes your best interview material.
