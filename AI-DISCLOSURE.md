# Use of AI in the Dasher project

The project is funded by NLnet (grant 2026-04-069). NLnet has a [policy on the use of generative AI](https://nlnet.nl/foundation/policies/generativeAI/1.1/), which asks each project for a public statement of how it uses AI tools. This document is that statement.

## Which version of the policy applies

**Version 1.1.** Clause 13 of the MoU sets version 1.1 under NLnet's transitional arrangement for concluding NGI Zero Commons Fund grants. Version 1.1 allows generative AI tools to assist with code, design and documentation, subject to three conditions:

- a public statement of how the project uses AI tools (this document);
- a provenance mark on commits that add AI-assisted code, naming the tool/model and how it was used;
- no milestone produced by an AI tool alone.

**Version 2.0 is newer and stricter**, restricting generative AI to read-only use (with an allowance for accessibility). The project does not have to follow version 2.0, but adopts read-only habits where practical as good practice aligned with NLnet's direction.

## How the team uses AI tools

| Who | Practice on this project |
| --- | --- |
| Kirsty McNaught, Bala | No generative AI used in their grant-funded work. |
| Will Wade | Read-only on code where practical; any AI-assisted text, docs or changes are marked. |
| Owen Kent, Owen McGirr | Use assistive technology as needed; any generative AI-assisted code commits are marked. |

- **Read-only** means using a tool to explain code, explore options or help diagnose issues, while authoring changes manually.
- **Marked** means AI-assisted code commits carry a trailer such as `AI-assisted: <tool and model> — <what the tool did>`, and PRs, issues or release notes drafted with AI say so.
- Other contributors or pull requests outside the core team follow the same disclosure expectation if generative AI helps produce code or text.

## Earlier work

Dasher v6 builds on a codebase that already contains some AI-assisted code and documentation from before this disclosure policy was adopted (16 December 2026):

| Part of the project | Use of generative AI tools |
| --- | --- |
| **Engine core** (`DasherCore/src/DasherCore`): prediction, language models, alphabets and settings (originating at the University of Cambridge in 2002). | **Minimal.** Mostly pre-2022 C++; 2026 changes were primarily reformatting and compiler-warning fixes. |
| **C API** (`dasher.h` and `CAPI*.cpp`): the interface between the engine and frontends, written in 2026. | **Substantial assistance**, designed, reviewed and tested by the project lead. |
| **The five apps** and their build/release tooling, updated in 2026 for Dasher v6. | **Partial assistance**, directed and verified by contributors. |
| **Governance repository**: plans, RFCs, roadmaps and this page. | **Partial assistance**, reviewed and edited by the project lead. |

Other repositories (such as the website) have not been audited retroactively.

**Marking cut-off:** AI-assisted changes made before this policy was put in place—including the November 2026 v6.0.x releases—are not marked individually in git history. From 16 December 2026 onward, commits and documents produced with generative AI assistance are marked.