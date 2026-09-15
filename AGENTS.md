# AGENTS.md

This repo is a documentation-plus-drop-in-code *overlay* for the AWS AI-DLC workshop, not an application. Participants work through the AWS workshop with Kiro, and at set points copy files from here into the app Kiro generates (`AnyCompanyRead`) to add LaunchDarkly AI Configs and feature flags. There is nothing to build or run at the repo root. Upstream is `launchdarkly-labs/aws-sdlc`.

## What lives where

- `workshop-docs/participant-instructions.md` is the participant-facing walkthrough; `README.md` is its summary and the "Workshop Flow" table is the source of truth for ordering. `workshop-docs/ai-recommendations-spec.md` is what participants feed Kiro (`/context add`) before code generation; `aws-integration-notes.md` is maintainer notes.
- `.kiro/steering/launchdarkly-ai-configs.md` is a Kiro steering file (auto-loaded from `.kiro/steering/` in the participant's workshop dir). It defines the LaunchDarkly policy Kiro follows via the `@launchdarkly/mcp-server`; the MCP server makes the API calls.
- `integration-code/packages/*` mirrors the generated monorepo layout (`backend`, `frontend`, `shared`, `cdk`) so each file drops into the same path. `integration-code/INTEGRATION.md` explains the wiring.
- `integration-code/test/` is the only runnable code: `npm install && npm test` calls the `book-recommendations` AI Config and Bedrock Converse directly. Needs `LAUNCHDARKLY_SDK_KEY`, AWS credentials with Bedrock access, and the AI Config created as its README describes.
- `examples/` are alternative-stack snippets (Python agent, React flags) for participants whose generated app differs.

## Names are the contract

These strings appear across the steering file, the docs, the handler, the CDK construct, and the test. Change all of them together:

- LaunchDarkly project `anycompanyread`, environment `production`
- AI Config `book-recommendations` with variations `safe-sonnet` and `adventurous-opus` (custom parameter `maxRecommendations`)
- AI Config `aidlc-agent` (controls the workshop's own agent, not the generated app)
- Flags `new-book-card-design`, `show-recommendation-reasons`, `checkout-flow-version`
- SSM parameter `/anycompanyread/launchdarkly/sdk-key`; the Lambda reads `LAUNCHDARKLY_SDK_KEY` first and falls back to SSM
- SDK versions in the README's "SDK Versions" table; bump `integration-code/test/package.json`, the steering file, and the examples together

## Editing rules

- Docs and code are written for a participant following along in a live workshop. Every command must be copy-pasteable, and every step names the workshop phase it belongs to (Setup, Inception, Construction, Operations Part 1/2).
- The steering file is read by Kiro, so keep it declarative: conventions, key names, and exact commands, in the style already there.
- Bedrock model IDs are inference-profile IDs with a region prefix (`us.anthropic....`).
- Verification for a change to `integration-code/`: `cd integration-code/test && npm test` against a real project. There is no CI.
