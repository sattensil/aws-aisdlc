# LaunchDarkly Integration for AWS AI-DLC Workshop

LaunchDarkly is now a **first-class ISV integration** in the [AWS AI-DLC platform](https://catalog.workshops.aws/ai-driven-development-lifecycle). When the participant enables LaunchDarkly in the workshop UI and supplies an API key, the platform automatically:

- **post_application_design** — creates the LD project (if missing), the `book-recommendations` AI Config with `safe-sonnet` and `adventurous-opus` variations, sets the default, and creates the `new-book-card-design` boolean flag.
- **post_code_generation** — tags the AI Config and flag with `code-generated` so they appear ready-for-test in the LaunchDarkly UI.

No manual scaffolding, no copy-paste of integration code.

The implementation follows the AWS [ISV Integration Contributor Guide](https://catalog.workshops.aws/) pattern documented at `code/docs/INTEGRATION_CONTRIBUTOR_GUIDE.md` in the AI-DLC repo, mirroring the Atlassian reference integration.

---

## What's in this Repo

| Path | Purpose |
|---|---|
| `integration/launchdarkly` branch on the AI-DLC repo (sent as zip) | The platform integration itself — agents, tool wrappers, MCP proxy Lambda, CDK wiring, tests |
| `workshop-docs/` | Participant-facing instructions and the recommendations spec |
| `integration-code/` | Drop-in code for the **manual** path (kept for users who can't run the platform integration) |
| `examples/` | Standalone Python + React reference snippets |
| `.kiro/steering/launchdarkly-ai-configs.md` | Kiro CLI steering — used for ad-hoc LD operations outside the platform |

See [`TESTING.md`](TESTING.md) for end-to-end test instructions.

---

## Branches

- `main` — original overlay (v1 / pre-Kiro workshop)
- `update-for-icode-v2` — overlay refreshed for the Kiro/AgentCore workshop (drop-in `integration-code/`, latest SDKs)
- `integration/icode-platform` — **current**. Platform-native integration in the AWS AI-DLC repo, delivered as a zip back to AWS.

---

## What the Platform Integration Does

```
Inception (Application Design)
        │
        ▼
hub_post_application_design
        │
        ▼
┌───────────────────────────────────────────────────┐
│ LaunchDarkly Application Design Integration Agent │
│                                                   │
│ 1. ensure_project(anycompanyread)                 │
│ 2. create_ai_config(book-recommendations)         │
│ 3. create_ai_config_variation(safe-sonnet)        │
│ 4. create_ai_config_variation(adventurous-opus)   │
│ 5. set_ai_config_default(safe-sonnet)             │
│ 6. create_flag(new-book-card-design)              │
│ 7. notify participant via human_input             │
└───────────────────────────────────────────────────┘
        │
        ▼
Construction (Code Generation)
        │
        ▼
hub_post_code_generation
        │
        ▼
┌───────────────────────────────────────────────────┐
│ LaunchDarkly Code Generation Integration Agent    │
│                                                   │
│ 1. tag_ai_config(book-recommendations, "code-…")  │
│ 2. tag_flag(new-book-card-design, "code-…")       │
│ 3. notify participant via human_input             │
└───────────────────────────────────────────────────┘
```

After deploy, the participant exercises:

1. **Live model switch** — change AI Config default from `safe-sonnet` → `adventurous-opus` in the LD UI. No redeploy. Recommendations change visibly.
2. **Feature flag rollout** — toggle `new-book-card-design` on with a 50/50 rollout. Frontend renders new vs. legacy card per user.

---

## Credentials

The participant enters these in the workshop UI when enabling LaunchDarkly:

| Field | What | Where to get |
|---|---|---|
| `api_key` | LaunchDarkly API token | LD Account Settings → Authorization (format `api-...`) |
| `project_key` | LaunchDarkly project key | LD project URL slug (e.g. `anycompanyread`) |
| `environment_key` | LaunchDarkly environment key | Typically `production` |

The integration config API stores these as a SecureString secret at `aidlc/projects/{projectId}/launchdarkly`. The MCP proxy Lambda reads it per-request based on the invocation's `project_id`.

---

## SDK Versions (referenced in `integration-code/`)

| Package | Version |
|---|---|
| `@launchdarkly/node-server-sdk` | ^9.10.14 |
| `@launchdarkly/server-sdk-ai` | ^0.20.0 |
| `launchdarkly-react-client-sdk` | ^3.9.1 |
| `launchdarkly-server-sdk` (Python) | ^9.15.1 |
| `launchdarkly-server-sdk-ai` (Python) | ^0.19.0 |

---

## Links

- [AWS AI-DLC Workshop](https://catalog.workshops.aws/ai-driven-development-lifecycle)
- [LaunchDarkly AI Configs Docs](https://docs.launchdarkly.com/home/ai-configs)
- [LaunchDarkly Agent Skills (Kiro)](https://skills.sh/launchdarkly/agent-skills)
- [LaunchDarkly MCP Server](https://github.com/launchdarkly/mcp-server)
- [LaunchDarkly Free Trial](https://launchdarkly.com/start-trial/)
