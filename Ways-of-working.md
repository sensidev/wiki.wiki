# Ways of working

We agree and follow agile [manifesto](https://agilemanifesto.org/) and [principles](https://agilemanifesto.org/principles.html).

# Workflow

1. PO - `grooms` work items together with DEVs.
1. PO - prioritize `Backlog` and ensures workload items in the `Dev Ready` column.
1. PO - is **not** assigning working items to DEVs.
1. DEVs -**pull** work from `Dev Ready` state.
1. DEVs - negotiate with the team and take in Progress top priority item first.
1. DEVs - are responsible with the process of delivering **quality** working software for every working item i.e.
    1. Requirement clarifications with PO,
    1. Professional Software Development,
    1. Code review,
    1. Helping teammates,
    1. Testing,
    1. Deploying on `staging environment`,
1. PO - pulls finished items from `Deployed` state for PO signed-off to move them to `Done`.
1. Once a day or two DEVs deploy on `production environment` - on demand.
1. Each week we release finished items.

# Item working states

| To Do                    | Dev Ready                                 | In Progress                 | Stuck                                                         | In Review                                 | Deployed                                                       | Done                                            |
|--------------------------|-------------------------------------------|-----------------------------|---------------------------------------------------------------|-------------------------------------------|----------------------------------------------------------------|-------------------------------------------------|
| Open items  from Backlog | Groomed items  ready to be pulled by DEVs | Actual development progress | For any reason the item waits on something. e.g. has blockers | Development ready waiting for code review | Code review passed Deployed on staging Ready for PO signed-off | PO signed-off Ready for deploying to production |

# Ceremonies
Not all DEVs are working full-time, so please let's set up those in such a way everybody can attend.

1. max 15 minutes short sync meeting every day with **DEVs that are working on the project in that particular day**.
    1. What did you do yesterday?
    1. What will you do today?
    1. Are there any impediments in your way?
1. At the end of each `Iteration` = one week, we will have a 45 minutes team improvement meeting i.e. `Team Retrospective`.
1. Once a month we meet in person to build the `Backlog` - max 4h brainstorming session.
    1. What does the business need to build next?
    1. Create granular requirements as `epics` and `user stories`.
    1. There is no stupid idea, only brainstorming.
1. Ad-hoc technical design meetings - optional, for each `user story` to discuss technical challenges.

# Glossary

* PO - Product Owner
* DEV - Software Developer
* Iteration - one working week
* Staging Environment - A sandbox place we can safely break things without affecting our users. (`develop` git branch)
* Production Environment - The place where our paying customers expects to see zero bugs :) (`master` git branch)
