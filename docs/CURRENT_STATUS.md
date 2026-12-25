# AgentForge: Current Status and To-Do List

- **Review date:** 2026-12-25
- **Reviewed commit:** `6ddc549`
- **Stage:** Early prototype

The architecture is broad, and some parts work. Much of the AI pipeline is simulated.

## Test results

The review used a Linux container without DaVinci Resolve, a Gemini key or a GPU.

- With all packages installed, 58 tests pass and 8 tests skip.
- Seven skipped tests need Resolve, timeline clips or the daemon (the background server).
- One skipped test needs SurrealDB.
- `docs/audit_and_roadmap.md` says that the full Resolve render test passes. This review did not confirm it.

## Parts that work

| Part | Evidence |
| --- | --- |
| Motion analysis | It found motion in three sample clips. |
| Daemon | It starts in a test client, and the workspace endpoint works. |
| Resolve connection | Code review only. The code builds, trims, checks and renders a timeline. |
| Gemini planner | Code review only. It uses the deprecated `google-generativeai` library. |

## Parts that are simulated

| Part | File | Behavior |
| --- | --- | --- |
| Vision analysis | `packages/orchestrator/agentforge_orchestrator/orchestrator.py` | `HierarchicalAnalyzer` writes fake frame files, saves fixed results and calls no model. |
| Transcription | `packages/providers/agentforge_providers/whisper/provider.py` | Whisper is not a declared dependency. Without it, the provider returns a fixed transcript and reports success. |
| Task execution | `packages/core/agentforge_core/scheduler.py`, `orchestrator.py` | `Scheduler` and `ExecutionOrchestrator` sleep, then mark each task as complete. |
| Knowledge package | `packages/knowledge/` | It contains one comment and no code. |

## To-do list

### Step 1: Correct the setup

- [ ] Change the documented setup command to `uv sync --all-packages`. Plain `uv sync` does not install the workspace packages, and `uv run pytest` gives 22 import errors.
- [ ] Add a start command for the daemon on port 8888. The Studio panel uses this port. `apps/runtime/agentforge_runtime/main.py` has no start code, so the documented command starts no server.
- [ ] Remove the fixed `/home/shadow/...` paths:
  - [ ] `packages/orchestrator/agentforge_orchestrator/orchestrator.py`
  - [ ] `packages/agents/agentforge_agents/audio_agent.py`
  - [ ] `packages/hosts/agentforge_hosts/installer.py` (default value only)
  - [ ] `examples/run_shorts_vlog_generator.py`
  - [ ] `tests/test_vlm_optimization.py`
  - [ ] `tests/integration/test_audio_agent.py`
  - [ ] `tests/e2e/test_real_youtube_short.py`
- [ ] Add a README, a license and CI.
- [ ] Remove one of the two identical `agentforge_panel.py` files in `apps/studio/`.
- [ ] Decide where to store the 24 MB of video in `videoclips/`.

### Step 2: Correct the Apply function

- [ ] Correct the empty timeline problem. This problem comes from code review, not from a Resolve test.
  - The daemon asks Gemini only for `select_segment`, `add_marker` and `propose_trim`.
  - `build_timeline_from_edit_plan` in `packages/hosts/agentforge_hosts/resolve.py` inserts only `insert_clip` and `trim_clip`.
  - The builder first deletes the old `AgentForge_Vlog_Short_Test` timeline.
  - The check can then pass with 0 clips expected and 0 clips found.
- [ ] Make the check fail when a plan inserts no clips.
- [ ] Connect `DirectorAgent` and `EditPlanValidator` to the daemon. Only tests use the agents now.
- [ ] Make the validator reject ranges beyond the clip end. It accepted frame 9999 for a clip of 100 frames.

### Step 3: Show failures

- [ ] Return a clear error in place of simulated results outside tests.
- [ ] Replace the `except Exception` blocks that hide errors.

### Step 4: Add real analysis

- [ ] Add Whisper as a dependency and return real transcripts.
- [ ] Add real frame extraction and a real vision model call.
- [ ] Move from `google-generativeai` to `google-genai`.

### Step 5: Complete one workflow

- [ ] Operate one full workflow from the Studio panel before you add new packages.
- [ ] Complete steps 1 to 3 before you start the 15 Sprint 3 components.

## Tests that need a full computer

These tests need a computer with DaVinci Resolve. The current paths are for Linux.

- [ ] Run the Resolve integration tests in `tests/integration/`.
- [ ] Run `tests/e2e/test_real_youtube_short.py`.
- [ ] Click Apply in the Studio panel and examine the new timeline.
- [ ] Generate a plan with a real `GEMINI_API_KEY`.
