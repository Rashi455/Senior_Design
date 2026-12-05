# 1. Requirements Document 

**Project:** Financial Literacy App for Young Adults

**Goal:** Help young adults budget, save and manage debt with simple tracking and AI coaching.

**Team:** Bhavya Pant, Collin Barrett, Preya Patel, Wade Phillips, Nailah Sall, Rashi Loni

# Version and change log

| **Version** | **Date**   | **Change**                                                                                                                                                                                                                                         | **Author**     |
|-------------|------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------|
| 0.1         | 2026-11-04 | First draft compiled from D0, the Week 3 constraints essay, D1, and D2.                                                                                                                                                                            | Collin Barrett |
| 0.2         | 2026-11-04 | Section 3 replaced with the Week 4 stakeholder map and user stories; AC-01.1 and UC-01 step 8 added as sources; REQ-17 (budgets) added from the Assignment 5 task list and removed from Won't; owners proposed from the task list; OQ-01 resolved. | Collin Barrett |
| 0.3         | 2026-11-04 | Owners and due dates for assumptions and open questions set from the Assignment 8 task owners and milestones (D5, M1, M2, M3); release window added to scope.                                                                                      | Collin Barrett |

# Purpose and scope

This document states what the Financial Literacy App for Young Adults must do for this release, in testable terms, so the design (D0 to D2) and the Week 10 tests can be checked against it. The app helps young adults understand and manage their money through simple transaction tracking, spending and habit insights, educational content, and AI-assisted coaching focused on budgeting, saving, debt, and credit.

**In scope:** a Client App (web, on phones and computers) for sign in, transaction tracking, spending summaries and habit trends, coaching, and articles; an Admin Content Tool for authorized administrators; a Backend API that enforces validation, permissions, and business rules; a PostgreSQL Database; and integrations with an external hosted Auth Service and an external AI Coaching Service. All amounts are in U.S. dollars.

**Release:** implementation runs from January 11 to March 31, 2027. This release is the M3 milestone, Feature Complete and Validated, planned for March 23, 2027 (Assignment 8).

**Out of scope:** investment and securities advice, and the other items in the Won't list in Section 7.

# Stakeholders and user goals

| **Stakeholder**                   | **Type**  | **Need**                                                                                                                                             | **User story**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
|-----------------------------------|-----------|------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Young adults                      | Primary   | Improve their financial literacy, understand their financial situations, develop healthy habits, and make informed spending and budgeting decisions. | **US-01:** As a young adult, I want to track my income and expenses, so that I can understand where my money is going and make more informed spending decisions.<br>**US-02:** As a young adult, I want to receive guidance about financial situations I encounter, so that I can understand my options before making financial decisions.<br>**US-03:** As a young adult, I want to track my financial habits over time, so that I can identify spending behaviors that I should maintain or change. |
| Financial content administrators  | Secondary | Maintain and update financial education information so users receive accurate and relevant guidance.                                                 | **US-04:** As a financial content administrator, I want to update financial education information, so that users receive accurate and relevant financial guidance.                                                                                                                                                                                                                                                                                                                                    |
| Users with accessibility needs    | Hidden    | Access financial education, budgeting information, and coaching through assistive technologies so they can use the app independently.                | **US-05:** As a user with accessibility needs, I want financial information and coaching responses to be accessible using assistive technologies, so that I can independently access the same financial resources as other users.                                                                                                                                                                                                                                                                     |
| Privacy and security stakeholders | Hidden    | Need users' financial information and AI coaching conversations handled according to applicable privacy and security requirements.                   | No user story; served by NFR-04 to NFR-08 and CON-04.                                                                                                                                                                                                                                                                                                                                                                                                                                                 |

**UC-01 Receive Financial Guidance** (US-02) has a main success flow ending with the system recording the coaching interaction for later reference (step 8), alternate flow A1 (additional information is needed), and exception flow E1 (the AI financial coach is unavailable). **AC-01.1:** given the coach is available, when the young adult submits a question with the information required, the system shall provide relevant financial guidance. **AC-01.2:** given the coach is unavailable, when the young adult submits a question, the system shall not display AI-generated guidance and shall display a message that coaching is unavailable.

# Glossary

| **Term**                      | **Definition**                                                                                                                                                                                |
|-------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Young adult (user)            | A person with role user who records transactions, views summaries, reads articles, and talks to the coach.                                                                                    |
| Content administrator (admin) | A person with role admin who manages articles through the Admin Content Tool.                                                                                                                 |
| Role                          | user or admin, stored on the USER record and read by the Backend API on each request (not taken from the token).                                                                              |
| Client App                    | The internal React web app used by users on phones and computers.                                                                                                                             |
| Admin Content Tool            | The internal React tool admins use to create, edit, version, and publish articles.                                                                                                            |
| Backend API                   | The internal FastAPI service that authenticates requests, validates input, enforces rules, and talks to the Database and external services.                                                   |
| Database                      | The internal PostgreSQL store for users, transactions, categories, coaching sessions and messages, and articles.                                                                              |
| Auth Service                  | The external hosted identity provider (Auth0 is the example named in D1) that handles sign up, sign in, tokens, expiry, and rate limiting.                                                    |
| AI Coaching Service           | The external language-model provider that generates coaching replies (the "AI financial coach" in UC-01); only the Backend API calls it.                                                      |
| Interface (I1 to I6)          | A numbered connection between two D0 components, defined in the D0 Interface Specification Table.                                                                                             |
| JWT access token              | A signed token from the Auth Service that identifies the user on each API request (Authorization: Bearer).                                                                                    |
| Refresh token                 | A token the Client App uses once to get a new access token when the old one expires.                                                                                                          |
| JWKS                          | The Auth Service's published public keys, which the Backend API caches and uses to check token signatures.                                                                                    |
| Transaction                   | One income or expense entry: amount, type, category, date, and optional note.                                                                                                                 |
| Income / Expense              | The two transaction types. Amounts are always positive; the type says which direction.                                                                                                        |
| Category                      | The single label each transaction belongs to, used for grouping totals.                                                                                                                       |
| Spending summary              | Total income, total expense, and expense totals by category for a chosen date range, computed from transactions and never stored.                                                             |
| Habit trend                   | The monthly net (income minus expenses) within a date range.                                                                                                                                  |
| Net income                    | Total income minus total expenses for the chosen range. It is not the user's bank balance.                                                                                                    |
| Coaching session / message    | A session is one conversation; it holds one or more messages, each with a role (user or assistant).                                                                                           |
| Budget                        | A spending limit a user sets, with progress shown as spending against that limit (D1 build table, Tasklist T3, T6, T13).                                                                      |
| Coaching status               | answered (a reply was given), needs_info (follow-up questions are returned), out_of_scope (the question asks for investment or securities advice), or unavailable (the AI could not respond). |
| Disclaimer                    | The notice on every coaching reply that it is general education, not professional financial or investment advice.                                                                             |
| Article                       | A Markdown lesson with a title, topic, status, version, and images.                                                                                                                           |
| Topic                         | One of five fixed article subjects: budgeting, saving, debt, credit, general.                                                                                                                 |
| Article status / version      | draft or published; version is a number that increases on every save and is used to detect conflicting edits.                                                                                 |
| Alt text                      | Required alternative text describing an article image for screen-reader users.                                                                                                                |
| Offline queue                 | The on-device list of transactions waiting to be sent after a failed save.                                                                                                                    |
| Idempotency key               | The client request ID sent with each transaction so the server saves it at most once.                                                                                                         |
| Notice                        | An in-app message (info, warning, or error), such as "transaction queued offline".                                                                                                            |
| US / UC / AC                  | User story (US-##), use case (UC-##, with alternate flows A# and exception flows E#), and acceptance criterion (AC-##.#).                                                                     |
| EC / DR                       | Edge case (EC-##) and design rationale entry (DR-##) in D2.                                                                                                                                   |
| REQ / NFR / CON               | Functional requirement, non-functional requirement, and inherited constraint IDs in this document.                                                                                            |
| MoSCoW                        | Priority scale: Must (release fails without it), Should (important, not critical), Could (desirable if time allows), Won't (excluded from this release).                                      |
| Verification method           | Test (run and check a result), Inspection (review code, configuration, or schema), Demonstration (show the behaviour), Analysis (reason from data or models).                                 |

# Assumptions and open questions

Owners are the Assignment 8 task owners for the component each item concerns. Design questions are due by D5, the final design report (Dec 10, 2026), so they are settled before implementation. Assumptions are due at the milestone where the owner's related task finishes, and the assumption can be checked. Peer-review owners and the Oct 20, 2026, dates come from D2.

## Assumptions

| **ID** | **Assumption**                                                                     | **Source**        | **Owner**             | **Date**         |
|--------|------------------------------------------------------------------------------------|-------------------|-----------------------|------------------|
| AS-01  | Users reach the app on their own phones or computers; no other hardware is needed. | D0, D1            | Nailah Sall (T1, T2)  | M2, Feb 24, 2027 |
| AS-02  | One summary request covers about 1,000 transactions for planning purposes.         | D1 core algorithm | Rashi Loni (T6)       | M2, Feb 24, 2027 |
| AS-03  | Entry-level Vercel and Render plans are enough for development and demonstrations. | D1 technology     | Collin Barrett (T20)  | M3, Mar 23, 2027 |
| AS-04  | The Auth Service's development plan is enough for the prototype.                   | D1 technology     | Collin Barrett (T17)  | M1, Feb 1, 2027  |
| AS-05  | Expected workload does not need a message broker.                                  | D1 technology     | Rashi Loni (T5 to T8) | M3, Mar 23, 2027 |

## Open questions

| **ID** | **Question**                                                                                                                                                                                                          | **Source**             | **Owner**                                      | **Date**                   |
|--------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------|------------------------------------------------|----------------------------|
| OQ-01  | Resolved in v0.2: the Week 4 stakeholder map, user stories, UC-01, and acceptance criteria are now in Section 3.                                                                                                      | Week 4 User Stories    | Collin Barrett                                 | 2026-11-04                 |
| OQ-02  | What latency target should a 1,000-transaction summary meet (NFR-03)? D1 says response times will be measured first.                                                                                                  | D1 core algorithm      | Rashi Loni (T6)                                | D5, Dec 10, 2026           |
| OQ-03  | What task time and success rate should a first-time transaction entry meet (NFR-11)?                                                                                                                                  | No source              | Nailah Sall (T2)                               | D5, Dec 10, 2026           |
| OQ-04  | What is the project budget in dollars (CON-01)? The essay says only that it is "not large".                                                                                                                           | Week 3 essay           | Whole team; lead TBD | D5, Dec 10, 2026           |
| OQ-05  | Budgets are planned in Tasklist T3, T6, and T13 (a Budget record in T13) but D1 and D2 define no endpoint, table, or budget period. What are they? (Could priority confirmed by the team on 2026-11-04.)              | D1 build-versus-reuse  | Rashi Loni (T6)                                | D5, Dec 10, 2026           |
| OQ-06  | Are categories a fixed list (D1) or can users create their own (D2 additions)? D0 I2 sends category as a string while D1 sends categoryId as a UUID.                                                                  | D0 I2, D1 5.1, D2      | Wade Phillips (T13)                            | D5, Dec 10, 2026           |
| OQ-07  | Does an "archived" article status exist? D1 and the D2 state diagram use draft and published only; the D2 traceability table names archive endpoints and /api/v1/admin/articles, while D0 I6 uses PUT /admin/content. | D2 peer review item 2  | Wade Phillips                                  | Oct 20, 2026 (D2 due date) |
| OQ-08  | How does the backend show that a user cannot open another user's records, and what does denial return? D1 returns 404 (used in REQ-03).                                                                               | D2 peer review item 5  | Collin Barrett                                 | Oct 20, 2026 (D2 due date) |
| OQ-09  | Which keyboard, form-label, and screen-reader checks verify US-05 (NFR-09)?                                                                                                                                           | D2 peer review item 6  | Preya Patel                                    | Oct 20, 2026 (D2 due date) |
| OQ-10  | Is the AI error path (which part handles it, what the user sees, whether they can retry) complete? REQ-08 uses the D2 coach chat states.                                                                              | D2 peer review item 1  | Rashi Loni                                     | Oct 20, 2026 (D2 due date) |
| OQ-11  | Should out_of_scope redirect to credit as well? D0 I2 lists budgeting, saving, or debt; the D0 decision log adds credit (used in REQ-07).                                                                             | D0 I2, D0 decision log | Preya Patel (T23)                              | D5, Dec 10, 2026           |

# 2. Functional and non-functional requirements

The following functional requirements describe what the Financial Literacy App for Young Adults must do. Each requirement is linked to a user story and includes a verification method.

| **ID** | **Requirement Statement**                                                                                                                                                                         | **MoSCoW Priority** | **Source Story** | **Verification Method** |
|--------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------|------------------|-------------------------|
| REQ-01 | The system shall allow users to register and sign in through the hosted authentication service and receive an access token after successful authentication.                                       | Must                | US-01            | Test                    |
| REQ-02 | The system shall allow authenticated users to create transactions containing a positive amount, income or expense type, category, and date, with an optional note of no more than 200 characters. | Must                | US-01            | Test                    |
| REQ-03 | The system shall restrict access to financial records belonging to the authenticated user and return HTTP 404 when another user's transaction is requested.                                       | Must                | US-01            | Test                    |
| REQ-04 | The system shall calculate total income, total expenses, and expenses by category for a selected date range of no more than 366 days.                                                             | Must                | US-01            | Test                    |
| REQ-05 | The system shall calculate monthly net income as income minus expenses for every month within the selected date range.                                                                            | Should              | US-03            | Test                    |
| REQ-06 | The system shall allow authenticated users to submit financial coaching questions containing 1 to 2,000 characters and receive an educational response when the AI service is available.          | Must                | US-02            | Test                    |
| REQ-07 | The system shall reject requests for personalized investment or securities recommendations and return an out_of_scope coaching status.                                                            | Must                | US-02            | Test                    |
| REQ-08 | The system shall display an unavailable message without generating a coaching response when the external AI service fails.                                                                        | Should              | US-02, AC-01.2   | Test                    |
| REQ-09 | The system shall allow users to retrieve published educational articles from the five supported topics: budgeting, saving, debt, credit, and general.                                             | Should              | US-02, US-04     | Test                    |
| REQ-10 | The system shall allow authorized administrators to create, edit, and publish educational articles and reject unauthorized administrative requests with HTTP 403.                                 | Should              | US-04            | Test                    |
| REQ-11 | The system shall prevent duplicate transactions by using a unique client request ID for each user's transaction submissions.                                                                      | Should              | US-01            | Test                    |
| REQ-12 | The system shall queue failed transaction submissions locally and synchronize them when connectivity is restored.                                                                                 | Could               | US-01            | Demonstration           |
| REQ-13 | The system shall require alternative text for every image added to an educational article.                                                                                                        | Should              | US-05            | Inspection              |
| REQ-17 | The system shall allow users to create monthly spending limits for individual categories and display spending progress against those limits.                                                      | Could               | US-01            | Test                    |

| **ID** | **Requirement Statement**                                                                                                                                                      | **MoSCoW Priority** | **Source Story** | **Verification Method** |
|--------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------|------------------|-------------------------|
| NFR-01 | The system shall transmit all authentication and financial API requests over HTTPS using TLS 1.2 or higher.                                                                    | Must                | US-01, CON-04    | Inspection              |
| NFR-02 | The system shall reject 100% of requests containing missing, expired, or invalid authentication tokens in the authentication test suite.                                       | Must                | US-01, CON-04    | Test                    |
| NFR-03 | The system shall return spending summaries for 1,000 transactions within 2 seconds for at least 95% of requests under the agreed test workload.                                | Should              | US-01, US-03     | Performance Test        |
| NFR-04 | The system shall prevent unauthorized access to another user's financial records in 100% of cross-user authorization test cases.                                               | Must                | US-01, CON-04    | Security Test           |
| NFR-05 | The system shall exclude authentication tokens, financial amounts, and coaching message contents from 100% of application log records inspected during testing.                | Must                | US-02, CON-04    | Inspection              |
| NFR-06 | The system shall store coaching message contents using application-level encryption before writing them to PostgreSQL.                                                         | Must                | US-02, CON-04    | Inspection              |
| NFR-07 | The system shall validate 100% of transaction creation requests against the required amount, type, category, and date rules before committing records.                         | Must                | US-01, CON-04    | Test                    |
| NFR-08 | The system shall return an appropriate error response for every simulated database outage without displaying fabricated financial summaries.                                   | Should              | US-01, CON-04    | Reliability Test        |
| NFR-09 | The system shall support keyboard-only completion of transaction entry, article reading, and coaching tasks with no keyboard traps in the tested workflows.                    | Should              | US-05, CON-05    | Accessibility Test      |
| NFR-10 | The system shall return an unavailable coaching status after the configured 20-second provider timeout and a maximum of one retry, without generating an unsupported response. | Should              | US-02, AC-01.2   | Reliability Test        |
| NFR-11 | The system shall allow at least 80% of first-time test users to successfully enter a transaction within 2 minutes without assistance.                                          | Should              | US-01, CON-05    | Usability Test          |

The 2-second performance target, 95% response threshold, 80% usability rate, and 2-minute task limit are proposed targets pending team approval. Existing NFR IDs, especially NFR-04 through NFR-08, must be verified against your team’s source work before final submission.

# 3. MoSCoW summary and constraints

Must Have

- User registration and login through the hosted Auth Service to allow users to securely access their accounts.

- Transaction management that allows users to create, view, edit, and delete their financial transactions.

- Budget management and spending summaries that allow users to track their expenses and manage their finances

- Secure storage of financial information in the Database, with authentication and authorization to prevent unauthorized access to user data.

- An AI coaching feature that provides general guidance on budgeting, saving, and managing debt.

- Input validation, clear error messages, and accessible navigation so users can interact with the application effectively.

Should Have

- An educational article feature that allows users to browse and read financial educational content.

- An Admin Content Tool that allows authorized administrators to create, edit, and publish educational articles.

- Error handling for unavailable AI services, expired authentication tokens, and failed API requests.

- Reliable communication between the Client App, Backend API, Database, and external services.

Could Have

- Offline transaction queuing and synchronization so users can enter transactions without an internet connection and synchronize them later.

- Article versioning and conflict handling to help administrators manage changes to educational content.

Won't Have (For This Release)

- Personalized investment advice or recommendations for specific stocks, securities, or investment portfolios.

- Stock trading or other investment transaction capabilities.

- Direct integration with users' bank accounts for automatically importing transactions.

- Advanced financial management features, such as investment portfolio management and automated trading.

- These excluded features are outside the current project scope. Our team is prioritizing budgeting, saving, debt management, and general financial education rather than advanced investment services.

3.2 Inherited Constraints

The following constraints were identified in our Week 3 Constraints Essay.

CON-01: Economic — Limited Project Budget

Our application must be developed and maintained within the team's limited project budget. Infrastructure, hosting, and external services should be selected with cost in mind. This constraint requires the team to prioritize affordable technology choices and avoid unnecessary expenses.

CON-02: Economic — Responsible Financial Guidance

The application must provide financial guidance that considers users with different financial backgrounds and makes users aware of relevant trade-offs or disadvantages. This constraint requires the application to focus on practical financial education rather than presenting financial decisions as universally beneficial.

CON-03: Legal — Restrictions on Investment Advice

The application must avoid providing personalized investment recommendations or advice about specific stocks and securities. Providing certain types of investment advice may introduce additional regulatory obligations. To avoid these complications, the application will focus on budgeting, saving, debt management, and general financial education. This limits the application's ability to provide personalized investment strategies.

CON-04: Security — Protection of User Financial Data

The application must protect users' private financial information and prevent unauthorized access. Authentication and access controls must be implemented to ensure that users can only access their own financial records. This constraint requires security considerations to be included throughout the design of the Client App, Backend API, Database, and Auth Service.

CON-05: Social — Accessibility and Ease of Use

The application is intended primarily for college students and young adults who may have limited experience managing money. The interface should use clear language, beginner-friendly explanations, and accessible navigation. Financial guidance should support users without making them feel judged for their spending habits. This constraint prioritizes simplicity and usability over advanced financial features.

# 4. Technical Specification Document

**Document Posted on GitHub Repository**

**Architecture Summary**

The Financial Literacy Application is designed to help users manage their finances through transaction tracking, budgeting, educational articles, and AI financial coaching. The system consists of six main components: Client App, Backend API, Database, hosted Auth Service, Admin Content Tool, and AI Coaching Service.

The Client App allows users to manage transactions, track budgets, view spending summaries, read educational articles, and interact with the AI coaching feature. The Admin Content Tool allows authorized administrators to create, edit, and publish educational content.

The Backend API handles requests from the Client App and communicates with the Database and external services. The Database stores user information, transactions, budgets, coaching sessions, and articles. The hosted Auth Service manages user authentication, while the Backend API verifies tokens and controls access to protected resources.

The AI Coaching Service provides general financial guidance related to budgeting, saving, and debt management. Requests are handled through the Backend API, which communicates with the external AI provider and returns responses to the Client App.

The system uses a client-server architecture with hosted authentication and an external AI service. The overall architecture and communication between components are shown in the D0 diagram in the Design_Diagrams folder.

**Interfaces and Data Formats**

The system components communicate through defined interfaces using API requests and responses. The Backend API handles transactions, budgets, articles, authentication checks, and coaching requests.

Endpoints, inputs, outputs, data formats, protocols, and error responses are detailed in section 5.

**Technology Stack**

The application uses client-side, backend, database, authentication, and AI technologies to support its features.

Specific technologies are in the technology stack table in section 5.

**Known Constraints**

The application must follow the constraints established in our Requirements Document:

CON-01: Limited project budget.

CON-02: Responsible financial guidance.

CON-03: Restrictions on personalized investment advice.

CON-04: Protection of user financial data.

CON-05: Accessibility and ease of use.

These constraints affect the systems' implementation and technology choices. Technical implications described in section 5

**Requirements Traceability**

Traceability matrix in section 6 connects functional and non-functional requirements, and constraints to corresponding design components and planned test cases

**Advisor Review**

Review Date:

Advisor: David Salem

Topics Discussed:

Changes Made:

# 5. Component interfaces, stack, and constraints

This section explains how the six system components exchange data and how failures are handled at each boundary. It also records the implementation stack and connects every major choice to the approved functional requirements, non-functional requirements, and inherited constraints.

# 5.1 Component Boundaries

All application traffic uses HTTPS and JSON. Protected calls include a Bearer JWT, and the Backend API derives the user identity from the verified token rather than accepting a user ID from the client. Financial records are always scoped to that authenticated user.

| **ID** | **Boundary**                                      | **Inputs**                                                                                                                                  | **Outputs**                                                                                           | **Protocol and format**                     | **Error behavior**                                                                                                             |
|--------|---------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|---------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------|
| **I2** | Client App to Backend API                         | Transaction, budget, summary, article, and coaching requests; Bearer JWT                                                                    | JSON resources, validation messages, notices, and coaching states                                     | HTTPS REST with JSON                        | 400 invalid input; 401 invalid token; 404 user-scoped resource not found; 503 service unavailable                              |
| **I3** | Client App and Backend API to hosted Auth Service | Registration, login, refresh, and logout requests from the client; JWT plus issuer, audience, expiry, and signature checks from the backend | Client session and access token; verified subject identifier and published JWKS keys                  | HTTPS with OAuth/OIDC; JWT verification     | 401 for failed login or missing, expired, malformed, or invalid token; 503 when keys are unavailable and no valid cache exists |
| **I4** | Backend API to PostgreSQL                         | Parameterized SQL and database transactions for users, transactions, budgets, coaching, and articles                                        | Rows or computed aggregates using UUID, decimal, enum, date, and timestamp types                      | PostgreSQL driver over encrypted connection | Rollback incomplete writes; retry a failed connection once; return 503 if unavailable                                          |
| **I5** | Backend API to AI Coaching Service                | Question, bounded conversation context, and only necessary non-identifying financial summaries                                              | answered, needs_info, out_of_scope, or unavailable status; reply, follow-up questions, and disclaimer | HTTPS REST with provider JSON               | 20-second timeout and one retry; provider failure becomes unavailable; investment advice becomes out_of_scope                  |
| **I6** | Admin Content Tool to Backend API                 | Article fields, image metadata, version number, publish or archive action, and admin JWT                                                    | Saved article, updated version, publication state, or validation error                                | HTTPS REST with JSON                        | 401 unauthenticated; 403 non-admin; 409 stale article version; 503 backend or database unavailable                             |

The external AI provider URL and provider-specific authentication header are deployment configuration values. The AI Provider Adapter preserves the I5 request, response, timeout, retry, privacy, and error contract even if the team changes providers.

**5.2 Common API Rules and 5.3 Backend API Endpoint Table**

| **Rule**         | **Technical specification**                                                                                                                         |
|------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------|
| **Base URL**     | /api/v1                                                                                                                                             |
| **Transport**    | HTTPS with TLS 1.2 or higher for authentication and every protected financial request.                                                              |
| Authentication   | Authorization: Bearer \<JWT\> on every protected endpoint. The API maps the token subject to USER.auth_subject.                                     |
| **Content type** | application/json; charset=utf-8                                                                                                                     |
| Dates and time   | Dates use YYYY-MM-DD. Timestamps use ISO 8601 UTC.                                                                                                  |
| **Money**        | USD values use decimal(10,2). Floating-point values are not used for stored money.                                                                  |
| **Ownership**    | Queries are scoped by the authenticated user. A resource owned by another user is returned as 404 rather than revealing that it exists.             |
| **Idempotency**  | Transaction creation includes clientRequestId. The first request returns 201; a replay returns the original resource without inserting a duplicate. |
| **Error body**   | {"error": {"code": string, "message": string, "field": string\|null, "requestId": string}}                                                          |

| **Method** | **Endpoint**                        | **Purpose**                                          | **Input**                                                   | **Success**                                                 | **Errors**                   |
|------------|-------------------------------------|------------------------------------------------------|-------------------------------------------------------------|-------------------------------------------------------------|------------------------------|
| **POST**   | /transactions                       | Create an income or expense transaction              | clientRequestId, amount, type, categoryId, date, note       | 201 transaction; replay returns existing transaction        | 400, 401, 404, 503           |
| **GET**    | /transactions                       | List the authenticated user's transactions           | Optional from and to dates                                  | 200 transaction list                                        | 400, 401, 503                |
| **PUT**    | /transactions/{transactionId}       | Update a user-owned transaction                      | amount, type, categoryId, date, note                        | 200 updated transaction                                     | 400, 401, 404, 503           |
| **DELETE** | /transactions/{transactionId}       | Delete a user-owned transaction                      | Path transactionId                                          | 204 no content                                              | 401, 404, 503                |
| **POST**   | /budgets                            | Create a category budget                             | categoryId, limitAmount, startDate, endDate                 | 201 budget                                                  | 400, 401, 404, 409, 503      |
| **GET**    | /budgets                            | List budgets and progress                            | Optional activeOn date                                      | 200 budgets with spentAmount and percentUsed                | 400, 401, 503                |
| **PUT**    | /budgets/{budgetId}                 | Update a budget window or limit                      | limitAmount, startDate, endDate                             | 200 updated budget                                          | 400, 401, 404, 409, 503      |
| **DELETE** | /budgets/{budgetId}                 | Remove a user-owned budget                           | Path budgetId                                               | 204 no content                                              | 401, 404, 503                |
| **GET**    | /habits                             | Compute spending summary and monthly trends          | Required from and to dates; range no longer than 366 days   | 200 income, expense, category totals, and monthly trend     | 400, 401, 503                |
| **POST**   | /coach/messages                     | Submit a financial education question                | sessionId or null; message of 1 to 2,000 characters         | 200 coaching status, reply, follow-up questions, disclaimer | 400, 401, 404, 503           |
| **GET**    | /content                            | Browse published educational articles                | Optional topic: budgeting, saving, debt, credit, or general | 200 published article list                                  | 400, 401, 503                |
| **POST**   | /admin/articles                     | Create an article draft                              | title, body, topic, images                                  | 201 draft article with version                              | 400, 401, 403, 503           |
| **PUT**    | /admin/articles/{articleId}         | Edit an existing article                             | title, body, topic, images, expectedVersion                 | 200 updated article and incremented version                 | 400, 401, 403, 404, 409, 503 |
| **POST**   | /admin/articles/{articleId}/publish | Publish a complete article                           | expectedVersion                                             | 200 article with published status                           | 400, 401, 403, 404, 409, 503 |
| **POST**   | /admin/articles/{articleId}/archive | Archive an article and remove it from public results | expectedVersion                                             | 200 article with archived status                            | 401, 403, 404, 409, 503      |

# 5.4 Data Formats

| **Payload or record** | **Required format**                                                                                                                                            | **Requirement link**                           |
|-----------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------|
| **Transaction**       | transactionId UUID; clientRequestId UUID; amount decimal(10,2); type income\|expense; categoryId UUID; date ISO date; note string up to 200 characters         | REQ-02, REQ-03, REQ-11, NFR-07                 |
| **Budget**            | budgetId UUID; categoryId UUID; limitAmount decimal(10,2); startDate and endDate ISO dates; spentAmount decimal(10,2); percentUsed decimal                     | REQ-14, CON-02                                 |
| Spending summary      | currency USD; totalIncome; totalExpense; netIncome; byCategory map; monthlyTrend list of month, income, expense, and net                                       | REQ-04, REQ-05, NFR-03                         |
| Coaching request      | sessionId UUID\|null; message string of 1 to 2,000 characters                                                                                                  | REQ-06, NFR-07                                 |
| Coaching response     | sessionId UUID; status answered\|needs_info\|out_of_scope\|unavailable; reply; followUpQuestions\[\]; disclaimer                                               | REQ-06, REQ-07, REQ-08, NFR-10, CON-02, CON-03 |
| **Article**           | articleId UUID; title; body Markdown; topic enum; status draft\|published\|archived; version integer; updatedAt ISO timestamp; images\[\] with src and altText | REQ-09, REQ-10, REQ-13, NFR-09                 |
| **JWT**               | Signed token containing sub, iss, aud, and exp. Application roles are read from USER.role rather than trusted from client input.                               | REQ-01, REQ-03, REQ-10, NFR-01, NFR-02, NFR-04 |
| **Error**             | code, user-safe message, optional field, and requestId. Financial values, tokens, notes, and coaching text are excluded.                                       | NFR-05, NFR-08, CON-04                         |

# 5.5 Database Schema at Component Boundaries

| **Table**        | **Key fields**                                                                                                | **Boundary rule**                                                                                     |
|------------------|---------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|
| **USER**         | id UUID PK; auth_subject unique; role user\|admin; created_at                                                 | Links the hosted identity to application ownership and authorization.                                 |
| **CATEGORY**     | id UUID PK; user_id FK; name; unique case-insensitive name per user                                           | Supports custom categories without allowing duplicates for one user.                                  |
| **TRANSACTION**  | id UUID PK; user_id FK; category_id FK; client_request_id UUID; amount decimal(10,2); type; occurred_on; note | Unique (user_id, client_request_id) prevents duplicate offline synchronization.                       |
| **BUDGET**       | id UUID PK; user_id FK; category_id FK; limit_amount decimal(10,2); start_date; end_date                      | A budget is a progress target; it does not block a valid transaction when spending exceeds the limit. |
| COACHING_SESSION | id UUID PK; user_id FK; created_at; updated_at                                                                | Groups the authenticated user's coaching conversation.                                                |
| COACHING_MESSAGE | id UUID PK; session_id FK; role; encrypted_content; created_at                                                | Message content is encrypted by the Backend API before storage.                                       |
| **ARTICLE**      | id UUID PK; title; body Markdown; topic; status; version; updated_at                                          | Version supports conflict detection; archived articles are excluded from public content queries.      |
| ARTICLE_IMAGE    | id UUID PK; article_id FK; src; alt_text                                                                      | Alternative text is required before publication.                                                      |

**5.6 Error Behavior**

| **Status**              | **When used**                                                                                                          | **Required behavior**                                                                       |
|-------------------------|------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------|
| 400 Bad Request         | Missing field, invalid amount, message over 2,000 characters, unsupported topic, invalid dates, or range over 366 days | Return field-level details without internal stack traces.                                   |
| 401 Unauthorized        | Missing, expired, malformed, or invalid JWT                                                                            | Do not query protected financial records.                                                   |
| 403 Forbidden           | Authenticated user attempts an administrator action                                                                    | Log a sanitized authorization event; do not disclose protected content.                     |
| 404 Not Found           | User-scoped transaction, budget, category, session, or article cannot be found                                         | Use the same result when a record belongs to another user, preventing ownership disclosure. |
| **409 Conflict**        | Stale article version or conflicting active budget window                                                              | Require the client to reload the latest state before retrying.                              |
| 200 out_of_scope        | Question requests personalized investment or securities advice                                                         | Return no recommendation; include the educational disclaimer.                               |
| 200 unavailable         | AI provider times out, rate-limits, or fails after one retry                                                           | Return no generated guidance and allow the user to retry later.                             |
| 503 Service Unavailable | Database, required authentication keys, or backend dependency remains unavailable                                      | Never display missing financial data as a valid zero summary.                               |

# 5.7 Technology Stack

| **Layer**                    | **Choice**                                     | **Justification**                                                                                                            | **Linked IDs**                                                         |
|------------------------------|------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------|
| **Client App**               | React                                          | Reusable forms, summaries, article views, coaching states, and accessible components                                         | REQ-01, REQ-02, REQ-04, REQ-09, REQ-13, NFR-09, NFR-11, CON-05         |
| Offline queue                | Browser IndexedDB                              | Keeps unsaved transactions on the device and synchronizes them when connectivity returns                                     | REQ-11, REQ-12, CON-01                                                 |
| Admin Content Tool           | React                                          | Uses the same component model while separating administrator workflows and permissions                                       | REQ-10, REQ-13, NFR-09, CON-05                                         |
| **Backend API**              | Python with FastAPI                            | Provides typed REST endpoints, asynchronous external calls, and generated API documentation with low infrastructure overhead | REQ-02 through REQ-14, NFR-03, NFR-08, NFR-10, CON-01                  |
| **Validation**               | Pydantic                                       | Rejects invalid request types and required fields before database work begins                                                | REQ-02, REQ-06, NFR-07                                                 |
| **Database**                 | PostgreSQL                                     | Relational constraints, UUIDs, decimal money, indexes, and transactions fit connected financial records                      | REQ-03, REQ-04, REQ-05, REQ-11, REQ-14, NFR-03, NFR-04, NFR-06, CON-04 |
| Authentication               | Hosted Auth Service such as Auth0              | Avoids custom password storage while providing signed tokens, recovery, and provider-managed security                        | REQ-01, REQ-03, REQ-10, NFR-01, NFR-02, NFR-04, CON-01, CON-04         |
| **AI coaching**              | External language-model API                    | Provides natural educational responses without the cost of training or hosting a model                                       | REQ-06, REQ-07, REQ-08, NFR-10, CON-01, CON-02, CON-03                 |
| **Encryption**               | Vetted Python authenticated-encryption library | Encrypts coaching message content before PostgreSQL storage; keys remain in backend environment variables                    | NFR-06, CON-04                                                         |
| Frontend hosting             | Vercel                                         | Connects to the repository, supplies HTTPS, and supports low-cost React deployment                                           | NFR-01, CON-01                                                         |
| Backend and database hosting | Render                                         | Supports FastAPI, managed PostgreSQL, deployment logs, secrets, and HTTPS with limited administration                        | NFR-01, NFR-03, NFR-08, CON-01, CON-04                                 |
| Communication                | HTTPS, REST, and JSON                          | Uses widely supported formats while keeping all protected traffic encrypted                                                  | NFR-01, CON-04                                                         |
| **Logging**                  | Structured JSON to standard output             | Supports request tracing while explicitly excluding financial values, tokens, notes, and coaching text                       | NFR-05, CON-04                                                         |

# 5.8 Constraint Consequences

| **ID**     | **Constraint**                               | **What it forces**                                                                                                                                       | **What it rules out**                                                                                                              |
|------------|----------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------|
| **CON-01** | Economic - Limited Project Budget            | Forces open-source frameworks, managed entry-level hosting, reuse of hosted authentication, and an external AI API.                                      | Rules out custom hardware, a self-hosted language model, an unnecessary message broker, and high-maintenance cloud infrastructure. |
| **CON-02** | Economic - Responsible Financial Guidance    | Forces educational wording, clear trade-offs, a disclaimer, and coaching limited to budgeting, saving, debt, and general financial education.            | Rules out presenting one financial choice as universally correct or guaranteeing a financial outcome.                              |
| **CON-03** | Legal - Restrictions on Investment Advice    | Forces the coach to detect investment or securities questions and return out_of_scope without personalized guidance.                                     | Rules out stock picks, securities recommendations, portfolio management, trading, and personalized investment strategies.          |
| **CON-04** | Security - Protection of User Financial Data | Forces HTTPS, verified JWTs, user-scoped queries, database constraints, encrypted coaching messages, secret management, and sanitized logs.              | Rules out plaintext secrets, client-supplied user ownership, cross-user access, and logging tokens or financial content.           |
| **CON-05** | Social - Accessibility and Ease of Use       | Forces responsive web pages, plain-language feedback, keyboard navigation, screen-reader announcements, labels, alternative text, and simple task flows. | Rules out mouse-only controls, unlabeled images, inaccessible status messages, and unnecessarily complex financial terminology.    |

# 5.9 Resolved Interface Decisions

| **Decision**                  | **Final rule**                                                                                                                              |
|-------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------|
| Duplicate transaction request | Return the previously created transaction without inserting a second row. The response identifies the request as a replay.                  |
| Record owned by another user  | Return 404 so the API does not reveal whether another user's record exists.                                                                 |
| Budget behavior               | A budget is a progress target, not a hard spending block. Percent used may exceed 100%.                                                     |
| Article lifecycle             | Use draft, published, and archived. Only published articles appear in the Client App; archived articles remain available to administrators. |
| AI provider failure           | After the 20-second timeout and one retry, return unavailable without fabricated guidance.                                                  |
| Investment question           | Return out_of_scope with the standard disclaimer and no personalized investment recommendation.                                             |

# 6. Traceability matrix

Functional Requirements:

| Req-ID | Description                                                                                     | Design Component                                                                  | Status   | Test Case |
|--------|-------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------|----------|-----------|
| Req-3  | Users should only be able to access their own financial records                                 | D1: Backend API, Database; D2: User access checks                                 | Designed | TC-007 to TC-009 |
| Req-07 | The AI coach should only give general financial guidance and not personalized investment advice | D0: AI Coaching Service; D2: Coaching states                                      | Designed | TC-016 to TC-018 |
| Req-08 | If the AI coach is unavailable, the app should show a message letting the user know             | D2: Coaching error handling                                                       | Designed | TC-040 to TC-042 |

Non-Functional Requirements:

| Req-ID | Description                                                                                                | Design Component                                             | Status   | Test Case |
|--------|------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------|----------|-----------|
| NFR-03 | Spending summaries need to meet a response time target for around 1,000 transactions                       | D1: Spending summary algorithm                               | Planned  | TC-037 to TC-039 |
| NFR-09 | The app should work for people using assistive technologies                                                | D0: Client App, Admin Content Tool; D2: Accessibility review | Designed | TC-043 to TC-045 |
| Req-11 | New users should be able to enter transactions within a certain amount of time and with a set success rate | D0: Client App; D2: Form validation                          | Planned  | TC-046 to TC-048 |

Inherited Constraints:

| Req-ID | Description                                                                                     | Design Component                                            | Status   | Test Case |
|--------|-------------------------------------------------------------------------------------------------|-------------------------------------------------------------|----------|-----------|
| CON-03 | The app should not give personalized investment advice or recommendations about specific stocks | D0: AI Coaching Service; D2: Out-of-scope coaching handling | Designed | TC-016 to TC-018 |
| CON-04 | We need to protect users' financial information and make sure other people can't access it      | D0: Auth Service, Backend API, Database; D1: Authorization  | Designed | TC-007 to TC-009, TC-025 to TC-027 |
| CON-05 | The app should be easy for young adults to understand and accessible for different users        | D0: Client App, Admin Content Tool; D2: Accessibility       | Designed | TC-043 to TC-045 |