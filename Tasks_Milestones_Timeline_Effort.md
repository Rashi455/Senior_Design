## 1. Task List (Assignment \#5).
T1. Develop the Client App registration and login screens for the hosted Auth Service. Owner: Nailah Sall.

T2. Develop the Client App transaction entry and editing forms with field-level input validation. Owner: Nailah Sall.

T3. Develop the Client App budget and spending-summary views using Backend API responses. Owner: Nailah Sall.

T4. Test the Client App offline transaction queue, synchronization, and error messages. Owner: Nailah Sall.

T5. Develop the Backend API endpoints for creating, updating, listing, and deleting transactions. Owner: Rashi Loni.

T6. Develop the Backend API endpoints for budgets and transaction-derived spending summaries. Owner: Rashi Loni.

T7. Develop the Backend API request validation, error handling, and idempotency-key checks. Owner: Rashi Loni.

T8. Test the Backend API authorization, transaction isolation, and failure responses. Owner: Rashi Loni.

T9. Develop the Admin Content Tool article creation and editing interface. Owner: Bhavya Pant.

T10. Develop the Admin Content Tool article versioning, publishing, and conflict-handling workflow. Owner: Bhavya Pant.

T11. Develop the Client App educational article browsing and reading views. Owner: Bhavya Pant.

T12. Validate the Client App and Admin Content Tool for accessible navigation, form feedback, and image alternative text. Owner: Bhavya Pant.

T13. Develop the Database schema for User, Transaction, Budget, CoachingSession, CoachingMessage, and Article records. Owner: Wade Phillips.

T14. Develop the Database migrations, constraints, and indexes for transaction and article data. Owner: Wade Phillips.

T15. Test the Database referential integrity, user-data isolation, and monetary value handling. Owner: Wade Phillips.

T16. Document the Database backup, restoration, and seed-data procedures. Owner: Wade Phillips.

T17. Configure the hosted Auth Service registration, login, and token-management integration. Owner: Collin Barrett.

T18. Develop the Backend API JWT verification and role-based access checks for the Auth Service. Owner: Collin Barrett.

T19. Test the Auth Service integration for expired tokens, denied access, and session recovery. Owner: Collin Barrett.

T20. Validate the Backend API and Auth Service deployment configuration, secret handling, and sanitized logs. Owner: Collin Barrett.

T21. Develop the Backend API Coaching Orchestrator for AI Coaching Service requests and bounded conversation context. Owner: Preya Patel.

T22. Develop the Backend API AI Provider Adapter for the external AI Coaching Service with timeout and retry handling. Owner: Preya Patel.

T23. Test the AI Coaching Service integration for unavailable-provider behavior and budgeting, saving, and debt guidance boundaries. Owner: Preya Patel.

T24. Validate the Client App coaching interface and Backend API end-to-end coaching response flow. Owner: Preya Patel.

## 2. Milestones List (Assignment \#6)
**Fall 2026:**

**D1. Project Description and Scope**

Date: September 9, 2026

Status: Completed

Description: For this milestone our team decided on the goals for our financial literacy app and what features we wanted to include. We also identified who would use the app and what sorts of problems we wanted it to help solve. This gave us a pretty solid starting point for the rest of our design process.

Verification: We can check out Project-Description.md file on GitHub and the Canvas submission.

Verified By: Course Instructor and Advisor.

**D2. User Stories and Design Diagrams**

Date: September 28, 2026

Status: Completed

Description: Our team worked on the user stories and design diagrams to figure out all of the different parts of our app and how it would work. We outlined features like tracking expenses, managing budgets, using AI for financial coaching advice, etc. We completed out D0, D1, and D2 designs to show the system architecture, data models, and how the components individually would communicate with one another.

Verification: We can check out User_stories.md file and Design_Diagrams folder on GitHub and the Canvas submission.

Verified By: Course Instructor and Advisor.

**D3. Task List and Project Planning**

Date: October 28, 2026

Status: Confirm Submission

Description: We created a list of 24 tasks that need to be completed during the implementation process. We assigned 4 main tasks to each team member based off of different parts of the app. We also put together an effort matrix, timeline, and working breakdown on how long everything should take to do.

Verification: Tasklist.md on Github to make sure every task has an owner with dates. Also a Canvas submission.

Verified By: Course Instructor and Advisor.

**D4. Requirememnts and Technical Specifications**

Date: October 30, 2026

Status: Confirm Submission

Description: We put together a functional and non functional list of requirements for the app and it documents how we plan to build it. This includes explaining the system components, the tech that we plan to use for it and how different features connect to the requirements. We also have a traceability matrix to keep track of which design components support each requirement.

Verification: Requirements_Document.md and Technical_Specification.md and traceability matrix has all required information on Github. Also Canvas.

Verified By: Course Instructor and Advisor.

**D5. Task List and Project Planning**

Date: Dec 10, 2026

Status: Planned

Description: For this milestone, we plan to put together a final design report using the work we completed throughout the semester. This report includes our system designs, requirements, and all possible project planning information. This helps us make sure everything is organized before we move on to implementation.

Verification: We can check our final report against the assignment requirements and past documents to make sure everything lines up and is submitted correctly.

Verified By: Course Instructor and Advisor.

**Spring 2027:**

**M1. Project Description and Scope**

Planned Date: February 1, 2027

Status: Planned

Related Tasks: T13, T14, T17, T18

Description: By this point, our team plans to have the basic database and authentication systems set up. This includes creating the database tables, setting up migrations, connecting the hosted authentication service, and making sure that the API can verify user tokens. These parts need to be working before we can build and connect other features of the app.

Verification: Check that database and migrations works, users can log in through the authentication portal, and the backend API properly verifies token and handles access permissions.

Verified By: Wade Phillips and Collin Barrett + a team review

**C1. Initial Features Ready for Integration**

Planned Date: February 10, 2027

Status: Proposed

Related Tasks: T1, T5, T9, T15, T21

Description: At this point, we want to have the first main features developed so we can start connecting them all together. This means having the login screens, transaction API endpoints, educational article editing, and then the initial AI coaching backend. We also plan to have the 1<sup>st</sup> database completed so we know if its being stored correctly.

Verification: We will review and test the individual features to make sure theyre working before moving on to the next phase of development.

Verified By: Rashi Loni and Nialah Sall + a team review

**M2. Core Features Integrated**

Planned Date: February 24, 2027

Status: Planned

Related Tasks: T1, T2, T5, T6, T9, T10, T15, T16, T19, T21, T22

Description: By this point our goal is to have most of the main features of our app developed and connected so users should be able to log in and enter transaction and the backend should support budgets and spending summaries. We also plan to have the educational article editing and publishing features working along with the AI coaching backend. The database and authentication should be finished.

Verification: We plan to test the main features together and check that the frontend, backend, authentication, and AI coaching are all communicating with one another correctly.

Verified By: Team Review and Project Advisor

**C2. Remaining Features Ready for Final Testing**

Planned Date: Marc 5, 2027

Status: Proposed

Related Tasks: T3, T7, T11, T23

Description: At this point, we plan to finish the remaining features off that may still need development before final testing like the budget and spending summary screens, article browsing, better backend API error handling, and tests for the AI coaching service. The goal is to have everything major ready so that we can spend the following weeks checking for bugs and making any necessary improvements.

Verification: We will review the completed features and test results to make sure the main functionality is ready for final stage testing.

Verified By: Bhavya Pant and Preya Patel + a team review.

**M3. Feature Complete and Validated**

Planned Date: March 23, 2027

Status: Planned

Related Tasks: T3, T4, T7, T8, T11, T12, T20, T23, T24

Description: This, being our last major milestone, we want all the planned features in our app to be completed and fully tested. We will focus on making features like offline transactions, educational articles, AI coaching, and user authentication work correctly. We will also check security, accessibility, and error handling to make sure the app is working as expected.

Verification: We will run our final tests, review the results, and demonstrate the main features of our app. Any remaining bugs will be documented.

Verified By: Whole Team + Project Advisor

We left March 24-31, 2027 open for any final fixes or unexpected problems, or work that may have gotten delayed.

## 3. Table 1, Timeline (Assignment \#6)
The timeline runs from Monday, January 11, 2027, to Wednesday, March 31, 2027, counted in workdays (Monday to Friday). Each task follows its owner's order and starts only after its dependencies finish. A task that depends on work from an earlier milestone starts after that mileston e date, so the protected block in front of it stays free.

**Buffer.** Every task gets its own buffer of 15 to 20 percent of its planned workdays, shown in the Buffer column. The Work ends date is when the planned work should finish, and the Completion date includes the buffer. Each milestone is also preceded by a protected block where no task is scheduled into 3 workdays before M1 and M2, and 5 workdays before M3. That block absorbs slips from the milestone tasks. After M3, Mar 24 to Mar 31 (6 workdays) are left unscheduled as a final reserve.

| **ID** | **Task statement**                                                                                                                                                               | **Owner**      | **Start** | **Work ends** | **Buffer (work days)**                    | **Completion** | **Dependencies**                                 |
|--------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------|-----------|---------------|-------------------------------------------|----------------|--------------------------------------------------|
| T1     | Develop the Client App registration and login screens for the hosted Auth Service.                                                                                               | Nailah Sall    | Feb 2     | Feb 9         | 1 of 7 (17% of 6)                         | Feb 10         | T17; gates M2                                    |
| T2     | Develop the Client App transaction entry and editing forms with field-level input validation.                                                                                    | Nailah Sall    | Feb 11    | Feb 18        | 1 of 7 (17% of 6)                         | Feb 19         | T1, T5; gates M2                                 |
| T3     | Develop the Client App budget and spending-summary views using Backend API responses.                                                                                            | Nailah Sall    | Feb 25    | Mar 4         | 1 of 7 (17% of 6)                         | Mar 5          | T2, T6; gates M3                                 |
| T4     | Test the Client App offline transaction queue, synchronization, and error messages.                                                                                              | Nailah Sall    | Mar 8     | Mar 15        | 1 of 7 (17% of 6)                         | Mar 16         | T2, T7; gates M3                                 |
| T5     | Develop the Backend API endpoints for creating, updating, listing, and deleting transactions.                                                                                    | Rashi Loni     | Feb 2     | Feb 9         | 1 of 7 (17% of 6)                         | Feb 10         | T14, T18; gates M2                               |
| T6     | Develop the Backend API endpoints for budgets and transaction-derived spending summaries.                                                                                        | Rashi Loni     | Feb 11    | Feb 18        | 1 of 7 (17% of 6)                         | Feb 19         | T5; gates M2                                     |
| T7     | Develop the Backend API request validation, error handling, and idempotency-key checks.                                                                                          | Rashi Loni     | Feb 25    | Mar 4         | 1 of 7 (17% of 6)                         | Mar 5          | T5; gates M3                                     |
| T8     | Test the Backend API authorization, transaction isolation, and failure responses.                                                                                                | Rashi Loni     | Mar 8     | Mar 15        | 1 of 7 (17% of 6)                         | Mar 16         | T6, T7, T18; gates M3                            |
| T9     | Develop the Admin Content Tool article creation and editing interface.                                                                                                           | Bhavya Pant    | Feb 2     | Feb 9         | 1 of 7 (17% of 6)                         | Feb 10         | T14, T18; gates M2                               |
| T10    | Develop the Admin Content Tool article versioning, publishing, and conflict-handling workflow.                                                                                   | Bhavya Pant    | Feb 11    | Feb 18        | 1 of 7 (17% of 6)                         | Feb 19         | T9; gates M2                                     |
| T11    | Develop the Client App educational article browsing and reading views.                                                                                                           | Bhavya Pant    | Feb 25    | Mar 4         | 1 of 7 (17% of 6)                         | Mar 5          | T9, T1; gates M3                                 |
| T12    | Validate the Client App and Admin Content Tool for accessible navigation, form feedback, and image alternative text.                                                             | Bhavya Pant    | Mar 8     | Mar 15        | 1 of 7 (17% of 6)                         | Mar 16         | T3, T10, T11; gates M3                           |
| T13    | Develop the Database schema for User, Transaction, Budget, CoachingSession, CoachingMessage, and Article records.                                                                | Wade Phillips  | Jan 11    | Jan 15        | 1 of 6 (20% of 5)                         | Jan 18         | None; gates M1                                   |
| T14    | Develop the Database migrations, constraints, and indexes for transaction and article data.                                                                                      | Wade Phillips  | Jan 19    | Jan 25        | 1 of 6 (20% of 5)                         | Jan 26         | T13; gates M1                                    |
| T15    | Test the Database referential integrity, user-data isolation, and monetary value handling.                                                                                       | Wade Phillips  | Feb 2     | Feb 9         | 1 of 7 (17% of 6)                         | Feb 10         | T14; gates M2                                    |
| T16    | Document the Database backup, restoration, and seed-data procedures.                                                                                                             | Wade Phillips  | Feb 11    | Feb 17        | 1 of 6 (20% of 5)                         | Feb 18         | T15; gates M2                                    |
| T17    | Configure the hosted Auth Service registration, login, and token-management integration.                                                                                         | Collin Barrett | Jan 11    | Jan 15        | 1 of 6 (20% of 5)                         | Jan 18         | None; gates M1                                   |
| T18    | Develop the Backend API JWT verification and role-based access checks for the Auth Service.                                                                                      | Collin Barrett | Jan 19    | Jan 26        | 1 of 7 (17% of 6)                         | Jan 27         | T17, T13; gates M1                               |
| T19    | Test the Auth Service integration for expired tokens, denied access, and session recovery.                                                                                       | Collin Barrett | Feb 11    | Feb 18        | 1 of 7 (17% of 6)                         | Feb 19         | T18, T1; gates M2                                |
| T20    | Validate the Backend API and Auth Service deployment configuration, secret handling, and sanitized logs.                                                                         | Collin Barrett | Mar 8     | Mar 15        | 1 of 7 (17% of 6)                         | Mar 16         | T18, T7, T22; gates M3                           |
| T21    | Develop the Backend API Coaching Orchestrator for AI Coaching Service requests and bounded conversation context.                                                                 | Preya Patel    | Feb 2     | Feb 9         | 1 of 7 (17% of 6)                         | Feb 10         | T14, T18; gates M2                               |
| T22    | Develop the Backend API AI Provider Adapter for the external AI Coaching Service with timeout and retry handling.                                                                | Preya Patel    | Feb 11    | Feb 18        | 1 of 7 (17% of 6)                         | Feb 19         | T21; gates M2                                    |
| T23    | Test the AI Coaching Service integration for unavailable-provider behavior and budgeting, saving, and debt guidance boundaries.                                                  | Preya Patel    | Feb 25    | Mar 4         | 1 of 7 (17% of 6)                         | Mar 5          | T22; gates M3                                    |
| T24    | Validate the Client App coaching interface and Backend API end-to-end coaching response flow.                                                                                    | Preya Patel    | Mar 8     | Mar 15        | 1 of 7 (17% of 6)                         | Mar 16         | T23, T1; gates M3                                |
| M1     | Foundation ready: database schema and migrations, hosted Auth Service, and JWT checks in place.                                                                                  | Whole team     | Jan 28    | —             | Protected block: 3 days, Jan 28 to Feb 1  | Feb 1          | T13, T14, T17, T18                               |
| M2     | Core features integrated: sign-in, transaction entry, transaction, budget and summary endpoints, article editing and versioning, coaching back end, and database and auth tests. | Whole team     | Feb 22    | —             | Protected block: 3 days, Feb 22 to Feb 24 | Feb 24         | T1, T2, T5, T6, T9, T10, T15, T16, T19, T21, T22 |
| M3     | Feature complete and validated: validation and idempotency, summary and article views, offline queue, end-to-end coaching, security, and accessibility checks.                   | Whole team     | Mar 17    | —             | Protected block: 5 days, Mar 17 to Mar 23 | Mar 23         | T3, T4, T7, T8, T11, T12, T20, T23, T24          |

*Table 1. Timeline. Milestone rows (shaded) give each milestone planned completion date; their Dependencies column lists the tasks that must be complete.*

![Gantt chart](images/timeline-gantt-chart.png)

*Figure 1. Gantt chart of Table 1. Hatched segments are task buffers, and grey bands are the protected blocks before each milestone.*

## 4. Table 2: Effort Matrix

The following matrix shows the estimated number of hours each team member will contribute to every project task. The letter **P** marks the primary owner. The primary owner is responsible for leading, completing, and verifying the task and therefore has the largest number of hours in that row. Other members contribute through design reviews, integration, testing, troubleshooting, and documentation.

| **ID**  | **Task**                                                                                                                        | **Nailah** | **Rashi**  | **Bhavya** | **Wade**   | **Collin** | **Preya**  | **Total** |
|---------|---------------------------------------------------------------------------------------------------------------------------------|------------|------------|------------|------------|------------|------------|-----------|
| **T1**  | Develop the Client App registration and login screens for the hosted Auth Service.                                              | **18 P**   | 2          | 2          | 1          | 4          | 3          | **30**    |
| **T2**  | Develop the Client App transaction entry and editing forms with field-level input validation.                                   | **22 P**   | 2          | 4          | 2          | 2          | 5          | **37**    |
| **T3**  | Develop the Client App budget and spending-summary views using Backend API responses.                                           | **20 P**   | 2          | 4          | 3          | 2          | 5          | **36**    |
| **T4**  | Test the Client App offline transaction queue, synchronization, and error messages.                                             | **18 P**   | 2          | 6          | 3          | 3          | 2          | **34**    |
| **T5**  | Develop the Backend API endpoints for creating, updating, listing, and deleting transactions.                                   | 3          | **21 P**   | 3          | 5          | 3          | 3          | **38**    |
| **T6**  | Develop the Backend API endpoints for budgets and transaction-derived spending summaries.                                       | 4          | **19 P**   | 3          | 5          | 2          | 4          | **37**    |
| **T7**  | Develop the Backend API request validation, error handling, and idempotency-key checks.                                         | 3          | **20 P**   | 3          | 4          | 4          | 2          | **36**    |
| **T8**  | Test the Backend API authorization, transaction isolation, and failure responses.                                               | 3          | **18 P**   | 3          | 4          | 4          | 3          | **35**    |
| **T9**  | Develop the Admin Content Tool article creation and editing interface.                                                          | 4          | 3          | **20 P**   | 2          | 2          | 2          | **33**    |
| **T10** | Develop the Admin Content Tool article versioning, publishing, and conflict-handling workflow.                                  | 3          | 3          | **20 P**   | 4          | 3          | 3          | **36**    |
| **T11** | Develop the Client App educational article browsing and reading views.                                                          | 4          | 2          | **18 P**   | 2          | 2          | 3          | **31**    |
| **T12** | Validate the Client App and Admin Content Tool for accessible navigation, form feedback, and image alternative text.            | 4          | 3          | **18 P**   | 2          | 3          | 4          | **34**    |
| **T13** | Develop the Database schema for User, Transaction, Budget, CoachingSession, CoachingMessage, and Article records.               | 2          | 2          | 3          | **22 P**   | 3          | 4          | **36**    |
| **T14** | Develop the Database migrations, constraints, and indexes for transaction and article data.                                     | 2          | 3          | 2          | **20 P**   | 3          | 2          | **32**    |
| **T15** | Test the Database referential integrity, user-data isolation, and monetary value handling.                                      | 2          | 3          | 2          | **18 P**   | 4          | 3          | **32**    |
| **T16** | Document the Database backup, restoration, and seed-data procedures.                                                            | 1          | 2          | 1          | **17 P**   | 3          | 2          | **26**    |
| **T17** | Configure the hosted Auth Service registration, login, and token-management integration.                                        | 4          | 2          | 2          | 2          | **18 P**   | 1          | **29**    |
| **T18** | Develop the Backend API JWT verification and role-based access checks for the Auth Service.                                     | 2          | 4          | 3          | 3          | **20 P**   | 2          | **34**    |
| **T19** | Test the Auth Service integration for expired tokens, denied access, and session recovery.                                      | 3          | 3          | 2          | 2          | **18 P**   | 2          | **30**    |
| **T20** | Validate the Backend API and Auth Service deployment configuration, secret handling, and sanitized logs.                        | 2          | 4          | 3          | 4          | **19 P**   | 3          | **35**    |
| **T21** | Develop the Backend API Coaching Orchestrator for AI Coaching Service requests and bounded conversation context.                | 3          | 4          | 3          | 3          | 3          | **20 P**   | **36**    |
| **T22** | Develop the Backend API AI Provider Adapter for the external AI Coaching Service with timeout and retry handling.               | 2          | 4          | 3          | 3          | 4          | **20 P**   | **36**    |
| **T23** | Test the AI Coaching Service integration for unavailable-provider behavior and budgeting, saving, and debt guidance boundaries. | 3          | 4          | 3          | 2          | 3          | **19 P**   | **34**    |
| **T24** | Validate the Client App coaching interface and Backend API end-to-end coaching response flow.                                   | 4          | 4          | 5          | 3          | 4          | **19 P**   | **39**    |
|         | **Total hours**                                                                                                                 | **136**    | **136**    | **136**    | **136**    | **136**    | **136**    | **816**   |
|         | **Work percentage**                                                                                                             | **16.67%** | **16.67%** | **16.67%** | **16.67%** | **16.67%** | **16.67%** | **100%**  |

**Effort Distribution and Workload Balance**

The expected workload is divided equally among all six team members. Each member is the primary owner of four tasks and is expected to contribute 136 hours, representing approximately 16.67% of the total project effort. Although individual tasks require different amounts of work, the supporting hours have been distributed so that every member makes a meaningful contribution across development, integration, testing, and documentation.

For each task, the primary owner has the largest allocation of hours and is responsible for coordinating the work, confirming that the task meets its requirements, and reporting its progress to the team. Supporting team members will assist with activities such as code reviews, interface integration, accessibility checks, test execution, debugging, and documentation.

The team will compare estimated and actual effort during its weekly progress meetings. If a task requires more or less time than expected, supporting responsibilities will be adjusted so that the overall workload remains balanced. The original primary owner will continue to be responsible for the task even when additional support is assigned.

## 5. Work breakdown structure
Our Work Breakdown Structure organizes the project into six major development areas based on the system components we created in our design documents. Each area contains the corresponding tasks from the Task List created in Section 1.

**Client App Development**

T1. Develop the Client App registration and login screens for the hosted Auth Service. (Nailah Sall)

T2. Develop the Client App transaction entry and editing forms with field-level input validation. (Nailah Sall)

T3. Develop the Client App budget and spending-summary views using Backend API responses. (Nailah Sall)

T4. Test the Client App offline transaction queue, synchronization, and error messages. (Nailah Sall)

**Backend API Development**

T5. Develop the Backend API endpoints for creating, updating, listing, and deleting transactions. (Rashi Loni)

T6. Develop the Backend API endpoints for budgets and transaction-derived spending summaries. (Rashi Loni)

T7. Develop the Backend API request validation, error handling, and idempotency-key checks. (Rashi Loni)

T8. Test the Backend API authorization, transaction isolation, and failure responses. (Rashi Loni)

**Admin Content Tool Development**

T9: Develop the Admin Content Tool article creation and editing interface. (Bhavya Pant)

T10: Develop the Admin Content Tool article versioning, publishing, and conflict-handling workflow. (Bhavya Pant)

T12: Validate the Client App and Admin Content Tool for accessible navigation, form feedback, and image alternative text. (Bhavya Pant)

**Database Development**

T13: Develop the Database schema for User, Transaction, Budget, CoachingSession, CoachingMessage, and Article records. (Wade Phillips)

T14: Develop the Database migrations, constraints, and indexes for transaction and article data. (Wade Phillips)

T15: Test the Database referential integrity, user-data isolation, and monetary value handling. (Wade Phillips)

T16: Document the Database backup, restoration, and seed-data procedures. (Wade Phillips)

**Auth Service Integration and Security**

T17: Configure the hosted Auth Service registration, login, and token-management integration. (Collin Barrett)

T18: Develop the Backend API JWT verification and role-based access checks for the Auth Service. (Collin Barrett)

T19: Test the Auth Service integration for expired tokens, denied access, and session recovery. (Collin Barrett)

T20: Validate the Backend API and Auth Service deployment configuration, secret handling, and sanitized logs. (Collin Barrett)

**AI Coaching Service Integration**

T21: Develop the Backend API Coaching Orchestrator for AI Coaching Service requests and bounded conversation context. (Preya Patel)

T22: Develop the Backend API AI Provider Adapter for the external AI Coaching Service with timeout and retry handling. (Preya Patel)

T23: Test the AI Coaching Service integration for unavailable-provider behavior and budgeting, saving, and debt guidance boundaries. (Preya Patel)

T24: Validate the Client App coaching interface and Backend API end-to-end coaching response flow. (Preya Patel)

## 6. Risk register
**Table 3. Risk ratings and ownership**

| **ID** | **Category** | **Risk**                                                                                 | **Likelihood** | **Impact** | **Strategy** | **Owner**      |
|--------|--------------|------------------------------------------------------------------------------------------|----------------|------------|--------------|----------------|
| **R1** | Technical    | Client App and Backend API request or response mismatches delay feature integration.     | Medium         | High       | Reduce       | Rashi Loni     |
| **R2** | Technical    | Database migration, integrity, or monetary-value errors block API features.              | Medium         | High       | Reduce       | Wade Phillips  |
| **R3** | Technical    | Authentication or role checks permit unauthorized access to financial records.           | Medium         | High       | Reduce       | Collin Barrett |
| **R4** | Technical    | AI coaching produces inappropriate or out-of-scope financial guidance.                   | Medium         | High       | Avoid        | Preya Patel    |
| **R5** | External     | External AI Coaching Service suffers an outage, timeout, or quota/rate limit.            | Medium         | High       | Reduce       | Preya Patel    |
| **R6** | External     | Hosted Auth Service outage or configuration change prevents user sign-in.                | Medium         | High       | Reduce       | Collin Barrett |
| **R7** | Team         | Exam workload, co-op rotations, illness, or schedule conflicts reduce team availability. | High           | High       | Reduce       | Nailah Sall    |
| **R8** | Team         | Late cross-module handoffs push dependent tasks past their planned start dates.          | Medium         | High       | Reduce       | Rashi Loni     |
| **R9** | Technical    | Article editing or publishing conflicts overwrite newer educational content.             | Medium         | Medium     | Reduce       | Bhavya Pant    |

**Table 4. Mitigations, triggers, and Table 1 schedule exposure**

| **ID** | **Mitigation**                                                                                                                                                               | **Trigger**                                                                                                       | **Schedule exposure (Table 1)**                         |
|--------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------|
| **R1** | Agree on API request/response formats before handoff; test mock responses and integrated transaction, budget, and coaching flows as each endpoint is delivered.              | Client App integration calls fail because of contract differences for more than 2 working days.                   | T2 Feb 19; T3 Mar 5; T24 Mar 16. M2 Feb 24 / M3 Mar 23. |
| **R2** | Test schema migrations, constraints, rollback, user isolation, and monetary calculations against representative records before API integration.                              | A schema migration fails or a transaction amount/integrity check produces an incorrect result.                    | T14 Jan 26; T15 Feb 10. M1 Feb 1 / M2 Feb 24.           |
| **R3** | Verify JWT signatures/expiry and role permissions; run denied-access and cross-user isolation tests; block release of access-control failures.                               | An unauthorized request is accepted, a user can access another user's data, or expired-token tests fail.          | T18 Jan 27; T19 Feb 19; T20 Mar 16. M1, M2, M3.         |
| **R4** | Limit coaching prompts and test scenarios to budgeting, saving, and debt education; reject investment-specific advice and review boundary test failures.                     | Any documented test produces stock-specific investment recommendations or guidance outside the intended scope.    | T23 Mar 5; T24 Mar 16. M3 Mar 23.                       |
| **R5** | Use bounded timeouts/retries, controlled test usage, and clear unavailable-provider responses so the Client App remains usable during provider failures.                     | Three consecutive integration calls fail or return a provider rate-limit/quota response.                          | T22 Feb 19; T23 Mar 5; T24 Mar 16. M2/M3.               |
| **R6** | Test login and token handling early, preserve known-good configuration, and exercise graceful error messages/session recovery during outages.                                | Registration or login repeatedly fails for two test accounts, or provider settings invalidate token verification. | T17 Jan 18; T1 Feb 10; T19 Feb 19. M1/M2.               |
| **R7** | Review availability weekly, arrange task-level backup help, raise handoff problems early, and use the 15–20% task buffers and protected milestone blocks already in Table 1. | A primary owner becomes unavailable for 3 workdays or a task exceeds its buffered completion date.                | All tasks; M1 Feb 1, M2 Feb 24, M3 Mar 23.              |
| **R8** | Check prerequisite work at weekly integration reviews, share interface drafts early, and prioritize T14/T18→T5 and T5→T2 handoffs before downstream work begins.             | A predecessor is incomplete when a dependent task must start, or a handoff is blocked for more than 2 workdays.   | T14 Jan 26; T18 Jan 27; T5 Feb 2; T2 Feb 11. M1/M2/M3.  |
| **R9** | Retain article versions, reject conflicting updates, and test concurrent edit/publish behavior before integrating article browsing.                                          | Two edits overwrite each other, an outdated version publishes, or a conflict is not surfaced to the admin.        | T10 Feb 19; T11 Mar 5; T12 Mar 16. M2/M3.               |

**Schedule monitoring and response**

Table 1 shows one-day task buffers (15–20% of planned workdays). The protected blocks before M1 (January 28–February 1), M2 (February 22–24), and M3 (March 17–23) are for absorbing slippage; they are not planned development time. March 24–31 remains the six-workday final reserve.

During weekly progress meetings, each risk owner checks whether a trigger has occurred, identifies affected successors, and coordinates support before a buffered completion date is missed. High-impact schedule risks are flagged in the Dependencies cells of the related Table 1 tasks and milestone rows, without changing task dependencies or completion dates. If a risk threatens a milestone, the team will prioritize critical integration and testing work and alert the advisor.
