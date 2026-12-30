# Clausario

![Clausario](./Clausario-banner.png)

**Which test scenarios should a team consider when a user asks to delete their account?** Clausario maps a user story to candidate GDPR and EU AI Act articles, lets a reviewer correct the selection and drafts scenarios for the team to examine.

![TypeScript](https://img.shields.io/badge/TypeScript-26282B?style=flat-square&logo=typescript)
![LangGraph](https://img.shields.io/badge/LangGraph-26282B?style=flat-square)
![Qdrant](https://img.shields.io/badge/Qdrant-16645D?style=flat-square)
![Educational prototype](https://img.shields.io/badge/Educational%20prototype-934A25?style=flat-square)

[Installation](./Installation.md) · [Illustrated manual](./docs/USER_MANUAL.md) · [PDF](./docs/USER_MANUAL.pdf) · [Example stories](#try-two-stories)

> [!WARNING]
> **Educational use only.** Clausario is a proof of concept for learning and training. It is not production-ready, does not provide legal advice and cannot certify compliance with any law. A qualified person must review every classification, article selection and scenario before relying on it.
>
> **Use synthetic stories for the walkthrough.** Never submit real personal data. Configured third-party services may receive story content, including OpenAI, Anthropic, Groq, Inception or TypeSafe/Jev. Check provider terms before use.

## Run locally

Use Git, Node.js 22 or newer, npm, a Qdrant Cloud cluster and an OpenAI API key for the default setup. Provider calls may incur charges.

```sh
git clone https://github.com/sudarshan210688/Clausario.git
cd Clausario
npm --prefix backend install
npm --prefix frontend install
```

1. Copy each folder's `.env.example` to `.env`. Follow the [configuration guide](./Installation.md#quick-start) to generate a JWT secret and set the provider keys, model, Qdrant connection and initial admin credentials. Keep secrets in the backend and out of version control.
2. From the repository root, run the commands below. Check for a successful Qdrant connection and review the menu preview before applying it.

```sh
npm --prefix backend run qdrant:ping
npm --prefix backend run seed:admin
npm --prefix backend run setup:menus -- --dry-run
npm --prefix backend run setup:menus
```

3. In two terminals at the repository root, start the backend with `npm --prefix backend run dev` and the frontend with `npm --prefix frontend run dev`. Open the frontend address and sign in as Admin.
4. Open **Knowledge base** and select **Sync now** on both the **GDPR** and **EU AI Act** tabs. Allow roughly 5–7 minutes per regulation. Confirm both jobs completed before running an analysis.

> [!IMPORTANT]
> The repository does not include regulation text. An empty knowledge base can produce **Not applicable** because no articles were available. Check the [sync status](./docs/USER_MANUAL.md#9-knowledge-base) before interpreting an empty result.

## Try two stories

Open **New analysis** and submit one synthetic story at a time. These examples illustrate what to investigate. The selected articles and generated scenarios can vary.

| Story | What to examine |
| --- | --- |
| “As a registered user I can request deletion of my account and all my personal data.” | Check the proposed GDPR articles. Does the scenario distinguish requesting deletion from completing it? |
| “The hiring portal uses an ML model to screen CVs and rank candidates automatically.” | Inspect the reasoning for both regulations. Is there enough information about the ranking and the human decision to support each match? |

For the first story, one useful scenario is a deletion request that succeeds in the UI while a downstream service still shows the account. Ask which evidence would establish what happened. Clausario proposes scenarios for review. Your team writes and runs the executable tests.

## Review the results

![Selected regulatory articles in a Clausario analysis](./docs/images/16-run-articles.jpg)

A review score below the configured threshold pauses the run. A reviewer with access to **Review queue** can approve the selection, override articles, add context and rescore, or reject the run. Checkpoints allow work to resume across restarts.

<details>
<summary>View the review panel, generated scenarios and evaluation</summary>

### Review panel

![Reviewer checks the proposed article selection](./docs/images/27-review-panel.jpg)

### Generated scenarios

![Generated compliance scenarios for the selected articles](./docs/images/18-run-scenarios.jpg)

### Evaluation

![Scenario scores and evaluation results](./docs/images/19-run-evaluation.jpg)

</details>

## How it works

```mermaid
flowchart TD
    A[Synthetic user story] --> B[Classify relevant regulations]
    K[Synced local articles] --> C[Select candidate articles]
    B --> C
    C --> D{Review score meets threshold?}
    D -->|Yes| E[Prepare article context]
    D -->|No| F[Human review]
    F -->|Approve| E
    F -->|Revise and rescore| C
    F -->|Reject| G[Stop]
    E --> H[Generate scenarios]
    H --> I[Optional evaluation]
    I --> J[Inspect and download results]
```

- **Selection** uses the synced local knowledge bundle and configured decision engines. Qdrant stores application state, including run checkpoints. Article selection does not use vector retrieval.
- **Generation** uses the selected provider to draft scenarios from the story and article context. Check the recorded provider and model when comparing runs.
- **Evaluation** can flag coverage gaps, duplicates and priority mismatches. Review the output even when the automated checks pass.

## Developer resources

Use the [feature map](./docs/FEATURE_MAP.md) to locate the implementation, the [Postman files](./postman/) to exercise the API and the [full technical reference at revision ed6c584](https://github.com/sudarshan210688/Clausario/blob/ed6c584943ed1e6d017878c1a09d47e49c32f8f6/README.md) for detailed scoring, configuration and workflow notes.

## Project status and rights

Educational proof of concept. See [GitHub Releases](https://github.com/sudarshan210688/Clausario/releases) for published versions.

Provided “as is”, without warranty of any kind. The author is not liable for any use of this project or its output.

© 2026 [Sudarshan Ramanujam](https://github.com/sudarshan210688). All rights reserved.
