# DSH 0.3 compatibility patch note

## Repro / impact

On DSH NEXT v2.0.27-next with upstream DSH 0.3.0-rc.1, the host skips `dsh-mimo@0.1.3` at profile load. The log lists all five `@deepseek-ai/dsh*` peer ranges capped at `<0.3.0-0`; no plugin code runs, so the MiMo provider, OAuth sign-in, quota tool, ASR/TTS and settings entry do not appear.

## Source review

Runtime code uses `ctx.llm.registerAdapter`, `ctx.tools.register`, `ctx.inject(['typert'|'tools'|'speechToText'])`, `TypertRemoteService` and attachments/LLM seams. Those areas are affected by 0.3 changes (Native/PTC tool registry and LLM/session interfaces). There is no direct use of `agent-loop`, `Session.create`, `deepseekAuth`, `list_agents`, worktree APIs or session-status inject in the plugin source. The patch does not claim those host seams are behaviorally unchanged.

## Local change

Appended `>=0.3.0-0 <0.4.0-0` to the five `dsh-*` peer ranges in `package.json` so the bundle is no longer rejected by the gate. No runtime code, remote schema, config shape, or external behavior changed.

## Verification state

- Gate: proposed ranges admit 0.3.0-rc.1 while retaining 0.2.x targets — passed.
- `npm test` (`tests/run-all.mjs`, 45 tests): PASSED on this checkout; `npm run check` additionally runs the manifest sanity check.
- Live host load + provider settings + model discovery/quota/ASR/TTS smoke: NOT RUN (requires a MiMo key and a live 0.3 host).

Status: 发现问题 (version gate confirmed); offline core-helper tests pass, but in-host core-function pass UNVERIFIED / uncertain.

## Upstream uncertainty for maintainer

Confirm that `ctx.llm.registerAdapter`, the tool registration shape (`defineTool`), Typert Remote descriptors and the speechToText registry still work on 0.3. If 0.3 supplies an equivalent MiMo/OpenAI-compatible provider natively, decide whether to keep this plugin; per user direction it is retained and the overlap is marked uncertain.
