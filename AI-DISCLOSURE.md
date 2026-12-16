# Use of AI in the Dasher project

The project is funded by NLnet (grant 2026-04-069). NLnet has a [policy on the use of generative AI](https://nlnet.nl/foundation/policies/generativeAI/), which asks each project for a public statement of how it uses AI tools. This page is that statement.

## Which version of the policy applies

**Version 1.1.** The grant comes from the NGI Zero Commons Fund. NLnet's [transitional arrangement](https://nlnet.nl/foundation/policies/generativeAI/faq/) says that ongoing projects of that fund, and proposals still being evaluated, "will be treated as per the previous (v1.1) version of the GenAI policy". They may follow the newer version instead if they choose. Clause 13 of the MoU records that this project follows version 1.1. Version 1.1 allows AI tools to help produce code, design and documentation. In return it asks for three things:

- a public statement of how the project uses AI tools, which is this page;
- a mark on each commit that adds AI-assisted code, naming the tool and how it was used;
- no milestone that was produced by an AI tool alone.

Version 1.1 is no longer NLnet's default. The main policy address now opens version 2.0, and the version 1.1 page is marked as an archive. The project stays on version 1.1 because of the transitional arrangement for its fund.

**Version 2.0 is newer and stricter.** It does not allow AI tools to produce code, design or documentation during a project. It allows read-only use, with one exception: a person may use AI as assistive technology for accessibility. The project does not have to follow version 2.0. It chooses to follow the same good practice where it can, because it is the direction NLnet has taken and because future applications are likely to be judged under it.

This section was checked against NLnet's policy pages on 16 December 2026.

## What the project builds on

The project builds on a code base that already contains code made with AI tools. NLnet asks projects to say so plainly. Where it sits, counted on 16 December 2026:

| Part of the project | Made with AI tools? |
| --- | --- |
| **Engine core**: prediction, language models, alphabets and settings (`DasherCore/src/DasherCore`). About 25,000 lines, first written at the University of Cambridge in 2002. | Largely no. 57% of its lines were last changed before 2022, when generative code assistants first became available. The largest change in 2026 reformatted the code and fixed compiler warnings. How the other lines were written has not been traced. |
| **C API**: the layer through which every app talks to the engine (`dasher.h` and `CAPI*.cpp`). About 4,000 lines, written in 2026. | Largely yes, at the project lead's direction. |
| **The five apps** and their build and release tooling, written in 2026 for Dasher v6. | Partly. |
| **Documents** in the governance repository: plans, RFCs, roadmaps and this page. | Partly. |

Other repositories, such as the website, have not been traced.

**Earlier work is not marked.** AI tools were used in the project before this page was written, including in the releases of November 2026. The first milestone of the project plan (task 0) covers those releases. Those changes are not marked individually, and the project does not claim to know which lines a tool wrote. From now on, every change a tool helped produce is marked.

## What the team does

| Who | AI tools on this project |
| --- | --- |
| Kirsty McNaught, Bala | Not used. Their work is written without AI tools. |
| Owen Kent, Owen McGirr | Used as assistive technology. Both versions of the policy allow this, and NLnet's FAQ says the exception covers project work, not only applications. Every change a tool helped produce is marked. |
| Will Wade | Read-only for code where practical. AI tools help write documents, the website and the governance repository, including this page. Every change a tool helped produce is marked. |

- **Read-only** means asking a tool to explain code, discuss an approach or find a fault, and writing the change oneself.
- **Marked** means the commit carries a line such as `AI-assisted: <tool and model> — <what the tool did>`. A pull request, issue or release note written with a tool says so in its text.

## How AI-assisted work is kept apart from the engine core

The funded plan keeps AI-assisted work away from the engine core:

- **The engine core is changed without AI tools.** Every funded task that changes the engine core belongs to Kirsty McNaught, who works without AI tools.
- **AI-assisted funded work stays outside the engine core.** It is in the GTK app (task 5) and the learning web app (task 7). Both use the engine. Neither changes its core.
- **Someone else reviews it before it is merged.** Kirsty writes the scope for the learning web app and reviews what is built against it. The project lead reviews the GTK work.
- **A person answers for every change.** Whoever merges an AI-assisted change has read it and can explain it.

No milestone is produced by an AI tool alone.

## How the project follows version 2.0's good practice

| Version 2.0 asks | What this project does |
| --- | --- |
| A public statement of how AI is used, in the README and on the website | This page. The project plan asks for a link to it in each repository's README. |
| Read-only use, except assistive technology for accessibility | Kirsty and Bala use no AI tools. Owen Kent and Owen McGirr use it as assistive technology. Will Wade uses it read-only for code where practical. |
| Say when the project builds on a code base that already contains AI-generated code | The table above. |
| People stay responsible, and can explain the code they merge | Changes are reviewed before merging, and the person who merges them can explain them. |
| No AI costs charged to the grant | The project plan has no budget line for AI tools. |
