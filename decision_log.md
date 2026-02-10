 Decision Log – Drone Operations Coordinator AI Agent

* Assumptions
1 Pilot skill matching is string-based for simplicity.
2 Location matching must be exact to avoid logistics ambiguity.
3 Reassignments are suggested, not auto-executed.

*Trade-offs
1 Used rule-based logic instead of ML for reliability and explainability.
2 Limited conversational NLP to avoid unnecessary complexity.
3 Chose Google Sheets as a single source of truth.

*Urgent Reassignments
1 Urgent reassignment is triggered when a High-priority mission cannot be staffed.
2 The agent identifies lower-priority assignments and proposes a swap,clearly stating risks and requiring human approval.

* Improvements with More Time
 Add confidence scoring for assignments
 Natural language intent classification
 Role-based access control
