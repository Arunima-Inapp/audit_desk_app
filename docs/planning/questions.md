# Questions asked during planning

| # | When (UTC) | Question | Answer | Answered by |
|---|---|---|---|---|
| 1 | 2026-12-22T05:35:23Z | BRD §5.3 says mobile numbers are visible on screen only to the facilities administrator and the receptionist, but BRD §6.2 rules out signing in for this phase. With no sign-in the app cannot tell who is using it, so role-based on-screen visibility cannot be enforced in the application. How should this phase treat on-screen visibility of mobile numbers? | Accept network-level control: rely on the reception PC being on the internal office network and locked when unattended. Mobile numbers are shown on screen to whoever uses the PC and are never written to logs (masked, per TDD-001 §7). No sign-in is added in this phase. | Product Owner |
