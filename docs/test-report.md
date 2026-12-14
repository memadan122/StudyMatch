# Test report (v1.0)

Testing was part of our definition of done: every story needed tests before it could be merged. All automated tests run in GitHub Actions on every pull request.

## Types of testing

| Type | Tool | What it covered | When |
|---|---|---|---|
| Unit tests | Jest, Vitest | Matching scores, availability overlap, input checks, components | Every story |
| API integration tests | Jest with Supertest and a test database | Every API route, including permission checks | Every story |
| End-to-end tests | Playwright | Full journeys: sign up, profile, match, chat, book, check in | Sprints 3 and 4 |
| Usability testing | Think-aloud sessions and the System Usability Scale | Wireframes (Sprint 1) and the full app (Sprint 4) | Sprints 1 and 4 |
| User acceptance trial | Two-week trial with 12 students | Real use against the success measures | Weeks 11 and 12 |
| Accessibility | axe DevTools, Lighthouse, keyboard and NVDA screen reader checks | WCAG 2.2 AA | Sprint 4 |
| Security | OWASP Top 10 checklist, npm audit | Common web risks and package issues | Sprint 4 |
| Stress and load testing | k6 against the staging server | API response time from 50 to 300 users, 500 chat connections, matching run time | Sprint 4 |

## Results

| Test area | Result |
|---|---|
| Unit and API tests | 214 tests, all passing. Server code coverage 84%, client 71%. |
| End-to-end tests | 12 journeys, all passing on Chrome, Firefox and Safari (WebKit). |
| Lighthouse (mobile) | Performance 88, Accessibility 98, Best Practices 100. |
| Accessibility audit | 17 issues found, mostly contrast and missing labels. All fixed in v1.0. |
| Security review | No high-risk findings. Two medium findings fixed in v1.0 (see the [security review](security-review.md)). |
| Bugs found in the trial | 23 logged. 21 fixed; 2 low-priority display issues moved to the backlog. |
| System Usability Scale | 78.5 average from 12 testers (the average across published studies is 68). |
| Stress test | 410 ms (95th percentile) at 200 users after a fix, against a 500 ms target. 500 chat connections with no lost messages. |

## Student trial

Twelve students used StudyMatch for two weeks in weeks 11 and 12.

| Measure | Target | Result | Met? |
|---|---|---|---|
| Testers who complete a profile | 70% | 10 of 12 (83%) | Yes |
| Suggested matches that are accepted | 50% | 11 of 18 (61%) | Yes |
| Study sessions actually held (from check-ins) | 5 | 7 | Yes |
| "I feel more connected to others in my unit" (1 to 5) | Average 3.5 | Average 4.1 | Yes |
| System Usability Scale score | 68 | 78.5 | Yes |

![What happened during the two-week trial](images/fig_trial.png)

The biggest drop was between suggested and accepted matches. Most declines came when the shared free time was only just above the two-hour minimum, which supported the move to availability-first matching.

The sample is small, and some testers were friends and classmates who may have been kinder than real users. We read these results as a sign that the idea works, not as proof.

## Stress testing

Daniel ran k6 against the staging server, ramping from 50 to 300 virtual users who signed in, loaded matches and sent chat messages. The target was a 95th percentile response time under 500 ms at 200 users, more than the expected peak for a one-semester pilot.

![Response time as load increases](images/fig_stress.png)

The first run missed the target badly: 1.1 seconds at 200 users. The slow part was the availability search inside matching, which scanned every slot. Liam added a composite database index on availability, and the same test then gave 410 ms. Chat handled 500 live connections without losing a message, and a full matching run for 1,000 test profiles took 6.8 seconds. Above about 300 users the free hosting tier becomes the limit, so paid hosting is part of the pilot plan.

## Known issues in v1.0

- Two low-priority display issues from the trial are in the Jira backlog.
- iPhone users don't get native push notifications. Reminders are sent by email and shown in the app.
- On the free hosting tier, the first request after a quiet period can take up to 30 seconds.
