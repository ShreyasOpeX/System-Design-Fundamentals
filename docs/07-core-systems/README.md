# Applied system-design case studies

[Handbook home](../../README.md)

Study complete designs, then trace correctness, scale and failure recovery. Existing architecture diagrams and project details are retained; supplemental diagrams focus on specific behavior.

## Learning sequence

- **First pass:** read each case's problem, API/event contracts, logical data model and sizing example before tracing its original architecture.
- **Second pass:** read the detailed design and original notes; save the advanced production engineering appendix for after the core flow is clear.
- **Revision:** use comparison and overview chapters as references; they intentionally retain earlier material, without requiring a second reading on the first pass.

## Suggested study order

1. [URL shortener](url-shortener.md)
2. [Notification system](notification-system.md)
3. [File storage and upload](file-storage-upload.md)
4. [Search and autocomplete](search-autocomplete.md)
5. [WhatsApp-like chat](whatsapp-chat.md)
6. [E-commerce system](ecommerce.md)
7. [TradeSentry — Distributed AML platform](tradesentry.md)
8. [MediSureAI — V1 and V2 architecture](medisure-ai.md)

For each design, estimate demand, trace read/write flow, name the authoritative store, state invariants and run the stated failure drills. Architecture figures from earlier study remain in place.

## How to study this module

For each chapter, explain the problem, draw the working path without notes, compare alternatives, work through the numerical/pseudocode example where relevant, and explain the listed failure modes from detection to recovery. Use the interview Q&A to test understanding rather than memorizing definitions.
