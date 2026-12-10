# 🏄‍♀️ Rendez-Vous — Surf School Booking on Salesforce

A Salesforce portfolio project: a booking platform for a surf school in **Viana do Castelo, Portugal**.
Students book lessons with instructors, lessons are cancelled automatically when the sea isn't safe,
and an **Agentforce** agent answers questions and books lessons in natural language.

> 🚧 **Work in progress.** Built step by step as a learning and portfolio project.
> See the [Roadmap](#roadmap) for what is done and what is next.

---

## The problem

Small surf schools manage bookings through phone calls, WhatsApp and spreadsheets. That leads to:

- **Overbooked lessons** — more students than the instructor or the boards allow.
- **Last-minute cancellations by hand** — someone has to check the forecast every morning and call every student.
- **The same questions all day** — "Is there a lesson on Saturday?", "Which level is it?", "Can I book for two?"

## The solution

| Need | How Rendez-Vous solves it |
|---|---|
| Publish lessons with a capacity | Lessons with date, time, level, beach, instructor and max. students |
| Stop overbooking and double bookings | Apex trigger that validates every booking (bulk-safe) |
| Cancel when the sea is unsafe | Daily integration with a surf/weather forecast API; unsafe lessons are cancelled and students notified |
| See what is available | Lightning Web Component calendar |
| Answer questions and book 24/7 | Agentforce agent with custom actions (Flow + Apex) |
| Personal confirmations | Prompt Template that writes the confirmation email |

---

## Functional requirements

| ID | Requirement |
|---|---|
| FR-01 | An instructor can publish a lesson with date, time, level (Beginner / Intermediate / Advanced), beach and capacity. |
| FR-02 | A student can book a lesson. A booking is rejected when the lesson is full or the student is already booked. |
| FR-03 | Every morning the system checks the forecast; if conditions are unsafe, the lesson is cancelled and booked students are notified. |
| FR-04 | Users can see available lessons in a calendar view. |
| FR-05 | An Agentforce agent can list available lessons, book a lesson and cancel a booking. |
| FR-06 | Each booking triggers a personalised confirmation message generated with a Prompt Template. |

## Non-functional requirements

| ID | Requirement |
|---|---|
| NFR-01 | All Apex is **bulk-safe** (no SOQL/DML inside loops) and respects governor limits. |
| NFR-02 | Apex test coverage **≥ 85%**, with assertions — not just coverage. |
| NFR-03 | **CI** on every push/pull request: validate the deployment and run all tests. |
| NFR-04 | **Security:** `with sharing`, user-mode queries and CRUD/FLS checks. |
| NFR-05 | **Integration resilience:** retry after timeout, failures logged to `Integration_Log__c`, alert on repeated failure. |

---

## Planned data model

```
Contact (Student)  ──<  Booking__c  >──  Lesson__c  >──  Contact (Instructor)
                       (junction)        Date/Time, Level, Beach,
                                         Capacity, Status
```

- **Lesson__c** — one surf lesson (session).
- **Booking__c** — junction between a student and a lesson.
- Students and instructors reuse the standard **Contact** object.

*(The full ERD and the reasoning behind each choice will be documented in the ADRs below.)*

---

## Architecture decisions (ADRs)

Each important decision is recorded in [`docs/adr`](docs/adr) with the context, the options and the trade-offs.

| ADR | Decision | Status |
|---|---|---|
| ADR-001 | Flow vs Apex: when to use each | Planned |
| ADR-002 | Forecast integration: what to send, what triggers it, when to retry | Planned |
| ADR-003 | Standard Contact vs custom objects for students and instructors | Planned |

---

## Tech stack

- **Salesforce Platform:** Apex, SOQL, Flow, Lightning Web Components
- **AI:** Agentforce (agent, subagents, actions), Prompt Builder
- **Integration:** Named Credentials, REST callouts
- **DevOps:** Salesforce CLI (SFDX), Git, GitHub Actions

---

## Roadmap

- [x] Salesforce DX project and GitHub repository
- [ ] Data model + ERD
- [ ] Booking trigger with handler and tests
- [ ] CI with GitHub Actions
- [ ] Forecast integration (Named Credential + callout + error handling)
- [ ] ADR-001 and ADR-002
- [ ] Lesson calendar (LWC)
- [ ] Agentforce agent with Flow and Apex actions
- [ ] Confirmation Prompt Template
- [ ] Knowledge-grounded answers (RAG with Data 360)

---

## Run it locally

```bash
# Authorise your org
sf org login web --alias rendezvous

# Deploy the source
sf project deploy start --target-org rendezvous

# Run the tests
sf apex run test --target-org rendezvous --result-format human --code-coverage
```

---

## Author

**Scintilla Lima** — Salesforce Functional Consultant & Delivery Lead · Certified Platform Administrator
[LinkedIn](https://linkedin.com/in/scintylla) · [Trailblazer](https://trailblazer.me/id/scintilla)
