# Testing the LaunchDarkly Platform Integration

This is the integration delivered to AWS as `iCode-main-launchdarkly.zip` (built from `/Users/ld_scarlett/Downloads/iCode-v3/iCode-main/` on branch `integration/launchdarkly`).

There are three layers to test:

1. **Static checks** — files parse, registry sees LaunchDarkly. Anyone can run.
2. **Unit tests** — agent factories and proxy dispatch work. Needs Python deps locally; no AWS calls.
3. **End-to-end smoke test** — full workflow with LD enabled. Needs an AWS deploy.

---

## 1. Static Checks (anyone, no AWS)

From the unzipped folder root:

```bash
cd /Users/ld_scarlett/Downloads/iCode-v3/iCode-main

# Verify all Python files parse cleanly
python3 -m py_compile \
  code/agentcore-runtime/icode-agent/agents/integrations/launchdarkly/application_design.py \
  code/agentcore-runtime/icode-agent/agents/integrations/launchdarkly/code_generation.py \
  code/agentcore-runtime/icode-agent/agents/integrations/registry.py \
  code/agentcore-runtime/icode-agent/tools/integrations.py \
  cdk/custom-resources/launchdarkly_mcp_proxy.py
echo "OK if no output above"

# Verify the manifest entry is enabled
python3 -c "
import json
ld = next(e for e in json.load(open('assetsSrc/isv-agents.json')) if e['id'] == 'launchdarkly')
assert ld['allowed'] is True, 'launchdarkly is gated'
assert set(ld['stages']) == {'post_application_design', 'post_code_generation'}
print('manifest OK:', ld)
"

# Confirm the registry will wire the LD factories at startup
grep -A 3 "_LAUNCHDARKLY_FACTORIES" \
  code/agentcore-runtime/icode-agent/agents/integrations/registry.py
```

Expected: clean exits, manifest line printed, factories block visible. **~30 seconds.**

---

## 2. Unit Tests (local, no AWS)

The proxy tests don't need the agent SDK. They patch each handler and exercise the MCP JSON-RPC dispatch and direct-invocation routing.

```bash
# One-time: set up a Python venv with the minimum deps
python3 -m venv /tmp/ld-test-venv
/tmp/ld-test-venv/bin/pip install pytest boto3

# Run the proxy tests
cd /Users/ld_scarlett/Downloads/iCode-v3/iCode-main
/tmp/ld-test-venv/bin/python -m pytest code/tests/python/agent/test_launchdarkly_proxy.py -v
```

Expected: `7 passed`. Tests cover tools/list, tools/call, project_id stripping, unknown method/tool, Gateway tool-name routing, and arg-shape inference.

The agent unit tests need Strands (the agent runtime). AWS will run these in their dev environment with the agent venv installed:

```bash
# AWS-side
cd code/agentcore-runtime/icode-agent
uv sync         # or: pip install -e .
python -m pytest ../../tests/python/agent/test_launchdarkly_agents.py -v
```

Expected: all factory + system-prompt + tools tests pass. Registry tests pass once `allowed: true` is in the manifest (already flipped in this branch).

---

## 3. End-to-End Smoke Test (AWS side, after deploy)

This is the full test the integration guide describes. The AWS team runs this after deploying the branch to a dev environment.

### A. Pre-deploy

- Verify the new branch builds: `cd cdk && npm install && npx cdk synth`
- (Optional) Set an env fallback for testing without per-project credentials:
  ```bash
  export LAUNCHDARKLY_SECRET_ARN=arn:aws:secretsmanager:us-west-2:ACCOUNT:secret:test-launchdarkly-XXXX
  ```

### B. Deploy

```bash
cd code/agentcore-runtime/icode-agent
# isv-agents.json is copied automatically by deploy.sh
cd ../../..
./deploy.sh
```

### C. Configure credentials

For a real test, create a LaunchDarkly project + API token, then either:

- **Option 1 — per-project:** through the workshop UI, enable LaunchDarkly and enter the credentials. The Integration Config API stores them at `aidlc/projects/{projectId}/launchdarkly`.
- **Option 2 — global fallback:** create the secret pointed to by `LAUNCHDARKLY_SECRET_ARN` with body `{"api_key":"api-...","project_key":"...","environment_key":"production"}`.

### D. Run a workflow

In the workshop UI:
1. Start a new project named `AnyCompanyRead`.
2. Run through the Inception phase up to and through Application Design.
3. Approve the application design — the LaunchDarkly hub fires.

Expected behavior:

- The Application Design integration agent runs and calls the 7 LD tools.
- The participant sees a `human_input` notification: *"🚦 LaunchDarkly is scaffolded..."*
- In your LaunchDarkly UI, the project now contains:
  - AI Config `book-recommendations` (Completion mode)
  - Variations `safe-sonnet` and `adventurous-opus`
  - Default targeting set to `safe-sonnet`
  - Feature flag `new-book-card-design` (boolean, client-side available)
- Run Code Generation to completion — second human_input notification appears: *"✅ Code generation wired LaunchDarkly..."*
- AI Config and flag now show the `code-generated` tag in LaunchDarkly.

### E. Verify logs

```bash
# Hub firing
aws logs tail /aws/bedrock-agentcore/runtimes/strands_agent-DEFAULT --follow \
  --filter-pattern "INTEGRATION_HUB"

# Should see, on the application_design stage:
#   [INTEGRATION_HUB] Entering: post_application_design
#   [INTEGRATION_HUB] get_agents_for_stage returned 1 agents for post_application_design
#   [INTEGRATION_HUB] Starting: launchdarkly
#   [INTEGRATION_HUB] Completed: launchdarkly

# Proxy Lambda invocations
aws logs tail /aws/lambda/agentcore-strands-launchdarkly-mcp-proxy --follow \
  --filter-pattern "PROXY"
# Should see one [PROXY] LD <METHOD> <URL> line per tool call.
```

### F. State assertion

After the workflow:

```bash
aws s3 cp s3://<project-bucket>/<projectId>/state.md - | grep -A 1 launchdarkly
```

Should show:

```
launchdarkly_application_design: completed
launchdarkly_code_generation: completed
hub_post_application_design: completed
hub_post_code_generation: completed
```

---

## 4. Failure Modes to Probe

While reviewing, AWS should specifically validate:

- **Disabled flow:** participant doesn't enable LaunchDarkly → hub logs `0 agents for post_application_design`, no proxy invocations, workflow proceeds normally.
- **Missing credentials:** LaunchDarkly enabled but secret missing → proxy returns `{"error": "LaunchDarkly credentials not configured for project ..."}`, integration agent logs the error and continues (fail-soft, per `hub.py`).
- **Idempotent creates:** re-run the workflow → all create calls return "already exists — skipping" rather than 409 errors.
- **Default-variation lookup:** confirms `_find_variation_id` returns the right `_id` and the semantic patch hits 200.

---

## Quick Sanity Checklist

- [ ] `assetsSrc/isv-agents.json` has `"id": "launchdarkly", "allowed": true`
- [ ] `code/agentcore-runtime/icode-agent/agents/integrations/launchdarkly/` exists with 3 files
- [ ] `code/agentcore-runtime/icode-agent/tools/integrations.py` contains 7 `launchdarkly_*` `@tool` wrappers
- [ ] `code/agentcore-runtime/icode-agent/agents/integrations/registry.py` imports `_LAUNCHDARKLY_FACTORIES`
- [ ] `cdk/custom-resources/launchdarkly_mcp_proxy.py` exists
- [ ] `cdk/lib/aidlc-platform-agents.ts` has a `LaunchDarklyMcpProxyLambda` block + `addLambdaTarget("LaunchDarklyProxyTarget", ...)`
- [ ] `cdk/lib/config.ts` has `LaunchDarklyIntegrationConfig` + default `enabled: true`
- [ ] Proxy unit tests pass locally (`pytest code/tests/python/agent/test_launchdarkly_proxy.py`)
