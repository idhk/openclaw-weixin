# AGENTS

This repository is a direct import of the npm package `@tencent-weixin/openclaw-weixin` version `2.1.1`.

## Purpose

- This is the WeChat channel plugin for OpenClaw.
- This repository is not the full OpenClaw monorepo.
- Prefer preserving imported package structure unless there is a clear reason to change it.

## Key Files

- `package.json`: package metadata, OpenClaw plugin metadata, dependency and version constraints
- `openclaw.plugin.json`: plugin manifest
- `index.ts`: main plugin entrypoint
- `src/channel.ts`: channel registration, channel behavior, delivery hooks
- `src/runtime.ts`: runtime startup wiring
- `src/weixin-cli.ts`: CLI subcommands for this plugin
- `src/api/`: backend HTTP JSON API client and type definitions
- `src/auth/`: login, account storage, pairing, account config
- `src/messaging/`: inbound/outbound message processing
- `README.md` and `README.zh_CN.md`: operator-facing usage and protocol notes

## Working Rules

- Treat this repo as a standalone extracted package, not a fully bootstrapped development workspace.
- Do not assume missing OpenClaw monorepo files exist locally.
- Keep changes focused on this package only.
- Preserve public package behavior and documented commands unless the task explicitly requires a behavior change.
- When editing docs, align with actual code paths and command names in this repo.
- When analyzing protocol behavior, prefer `src/api/types.ts`, `src/api/api.ts`, and README protocol sections over guesswork.

## Change Strategy

- Default to small, reviewable patches.
- Avoid broad refactors unless they are required for correctness.
- If a task touches host compatibility, check `package.json`, `src/compat.ts`, and README compatibility notes together.
- If a task touches account persistence or state, inspect `src/auth/` and `src/storage/` before changing anything.
- If a task touches message flow, trace both inbound and outbound paths before editing.

## Validation

- Prefer lightweight verification first: read paths, inspect imports, check command/docs consistency.
- Do not claim full runtime verification unless you actually ran it in a compatible OpenClaw environment.
- If tests or type checks are requested, note that this extracted package may still depend on an external OpenClaw host setup.

## Notes For Future Agents

- Local git history starts from the imported npm package, not the original upstream repository history.
- There is currently no confirmed public upstream source repository linked from the package metadata.
