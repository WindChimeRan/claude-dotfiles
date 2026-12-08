# How Ran reviews PRs

Distilled from Ran's (WindChimeRan) reviews on vllm-project/vllm-metal and vllm-project/speculators, 2025-12 to 2026-12. Quotes are Ran's own words, trimmed. `metal#N` and `spec#N` are PR numbers.

Both `/pr-overview` and `/pr-review` apply this page. For vllm-metal, the repo's own `AGENTS.md` states the contributor-facing version of most rules below. Check PRs against it.

## Review order

Ran's own stated order (metal#1288):

1. **Overall abstraction design:** feature combinations, whether a kernel is needed, and which path it belongs to (PyTorch-MPS, MLX, or shared).
2. **PR order:** shared foundation first, less-used features later.
3. **Algorithm direction:** "sometimes upstream vllm is overkill to apple silicon, sometimes vllm's existing algorithm is just universal win."
4. **Only then:** correctness, simplicity and implementation details.

A PR that fails step 1 gets a design comment, not line nits. "fix abstraction first, optimize the kernel later." (metal#1195)

## 1. Is the problem real?

- Say it first: "The issue is true." / "The issue is true, but the fix is not clean." / "This PR seems to be a no-issue to me." (spec#1440)
- Ask for the trigger: "Could you clarify which real checkpoint or command triggered this?" (metal#418, #1425). Also: "Did you encounter this bug in real world scenarios?" (metal#670)
- Reject hypothetical fixes. These are fixes for a private call path, an impossible state, or an unsupported row: "Closing as speculative" (metal#418). "a hypothetical unsupported row rather than fixing current behavior" (metal#1036).
- Ask about the motivation on Apple Silicon. "What's the motivation of PD-disaggregation / EP on apple silicon?" (metal#709, #798). Unified memory makes a CPU-RAM KV tier pointless (metal#474, #681). Small batches make drafting the bottleneck, not verification (metal#1267).
- Weigh real users against flags. A big patch for a rarely used flag loses: "the maintenance burden will outweigh the user benefits" (metal#1241).

## 2. Upstream first

- "vllm-metal is a plugin, not a fork. If upstream already validates or guarantees something, we don't need to re-guard it." (metal#157)
- Reuse or import upstream code instead of reimplementing it: vLLM's BlockPool (metal#500), PaddleOCR M-RoPE (metal#1290), EVS pruning (metal#1113). Reuse mlx_lm and mlx_vlm model definitions. Don't maintain our own (metal#811, #812, #1075).
- Match upstream names, flags and semantics:
  - `cu_seqlens` (metal#151)
  - `--gpu-memory-utilization` over `VLLM_METAL_MEMORY_FRACTION` (metal#756)
  - `--block-size` (metal#262)
  - `--kv-cache-memory-bytes` semantics (metal#803)
  - logprob contract (metal#1216)
- If the root cause sits upstream, say so and point there. Examples: mlx_lm or mlx_vlm (metal#418, #448, #1086, #1348), MLX (metal#1351), PyTorch (metal#802), vLLM (metal#1316, #1418). Prefer waiting for the upstream fix when it simplifies our code.
- Cite the upstream design when proposing one: "Precedent: vLLM's FA3 launcher …" (metal#1401). Link the file.

## 3. Abstraction before optimization

- One code path, no special-case fallback: "Could we always go through the packed path and drop this elif branch?" (metal#151)
- **Hardware gates.** Only capability checks: NAX or not. "applegpu_g17s & kGqaNoSplitGpuCores = 20 is the wrong abstraction." (metal#1195) In metal#1189 Ran split one decision into three questions:
  - Can this GPU execute it? (a capability check)
  - Are these writes independent? (a dependency question)
  - Is splitting faster? (a performance policy)

  Don't fold them under a chip-generation label.
- Model-specific code stays out of the hot path, the model runner and lifecycle code: "if a patch is specific to a model, then it should stay with its own file" (metal#422, #1214, #1248, #371).
- One decision, one policy: "Two policies determine one decision" (metal#1300). Silent fallbacks when a contract breaks are a design bug (metal#1401).
- Allowlists of shapes or models are tech debt. A compatible new case silently misses the fast path (metal#1291).
- Don't build on a known-bad abstraction: "We merged too many AI slops before (micro-optimization on wrong abstraction)." (metal#1350) Point to the debt (metal#991) and ask for the refactor first.
- A small gain doesn't justify new complexity: "small performance gain doesn't justify the introduced complexity" (metal#1171).

## 4. No new knobs

- "we should provide the best kernel for users automatically. good optimization flags should not be opt-in. It can be opt-out for developer comparison." (metal#619)
- If speedup and correctness both hold, make it the default and drop the env var (metal#307, #405, #1143). "Too many env vars will confuse users."
- An env var is for the platform, not for a quantization method or a kernel choice. Use vLLM flags or `--additional-config` (metal#261). Backend selection lives inside the kernel layer, chosen by benchmark (metal#1352).

## 5. Less code, fewer concepts

- "Simplify the code: I meant less code and fewer concepts. The feature is only supporting one type of pooling. The implementation should be about that size." (metal#371)
- Over-defensive guards against states upstream or mlx_lm guarantees can't happen are unreachable code. Delete them (metal#157, #759, #780, #438).
- Flag dead code and leftovers, such as an unused parameter, a variable always true at its only call site, or a G=4 instantiation no route reaches. Ask "Is there a good reason to keep it?" (metal#370, spec#1178)
- Over-abstraction hurts reading: "inline `_accumulate_and_step` is clearer" (spec#1178). "introduces many new abstractions … overcomplicating a trivial model loading" (metal#168).
- Hot-path Python: keep branching and loops minimal (metal#224).
- Deprecated paths get no new work. That covers the non-paged path, v1 kernels and MRv1: "we no longer maintain the non-paged path" (metal#674, #394). "we should prioritize tech-debt" (metal#1345).
- Give the simpler version as code: "How about this?" plus a short snippet, and say what it deletes (metal#265, #1237).

## 6. Evidence

- **End-to-end speed, not a microbench.** A/B against main with `vllm bench serve` on a workload that exercises the change, e.g. long context for partitioned attention (metal#181) or short prefill and long decode for decode kernels (metal#370). "No end2end performance gain. Can you check?" (metal#390)
- **Batch size above 1:** "vllm-metal is mainly designed for concurrent workflow" (metal#619). Watch for setups where the batched path never triggers (metal#421).
- **Correctness:** parity against standalone mlx_lm with `tools/check_parity.py --top-k 5`, batch 1 and N, the shared 40 prompts (metal#759, #788). Top-5, not top-1: numeric noise is expected (metal#1092). Parity is unreliable for MoE (metal#1200).
- **Bug fixes:** fail before, pass after, at the scale that triggers the bug, e.g. long context (metal#282).
- **Read the numbers critically:**
  - "3.7x speedup is misleading" when draft == target (metal#315)
  - re-derive DP speedup at matched per-replica load (metal#451)
  - check the benchmark harness selects the same route as production (metal#1171)
- **Look for regressions on the paths the PR doesn't target**, and report them as a table (metal#1088, #1189).
- Ran often reproduces on their own Macs and posts a main-vs-PR table. A review can ask for, or propose, exactly that run.
- **speculators:** real training and acceptance numbers (EAL, per-position acceptance, e2e speedup), not smoke checks (spec#1249). Benchmark claimed gains (spec#824, #834).

## 7. Scope and PR hygiene

- Split unrelated changes: "This bundles three unrelated changes … Could we split into focused PRs?" (spec#632, metal#315)
- "Ship one kernel, prove it wins, then add variants." (metal#362) Big PRs: agree on the routing or design contract first, then review the code (metal#715). Hard design questions go to an RFC issue (metal#766, #1288).
- **Duplicates and overlaps:** name the other PR and ask the authors to coordinate, or say which one supersedes (metal#315, #1396, spec#974).
- **Merge order:** an upstream dependency merges first (metal#1307, #1352).
- **The PR description must give symptom, root cause, solution, and before/after.**
  - "Your agent was adding too many irrelevant and distracting details." (metal#754)
  - "too verbose and evasive (typical codex-slop)" (metal#1330)
  - "The author should be responsible for designing ablation, interpreting the results, investigating the root cause and justifying the decision."
- **Agent-built code:** "I saw many code agent reward hacking in the design. Coding agent tends to make things look easy." (metal#766) Look for:
  - guards nobody needs
  - tests that can't fail
  - numbers from a setup that doesn't exercise the change
- **Scaffolding stays local or goes in the PR description:** benchmark scripts, one-off tools, debug harnesses (metal#1182, #1194).
- **Don't squash during review:** "keeping commit history will make review easier" (metal#391, #440).
- **Mechanical gates:**
  - Human checklist unticked: "please do a self-review pass and click the checklist" (spec#1440).
  - DCO sign-off: `git commit -s`.

## 8. Tests and docs

- Keep only high-value tests. Delete tautology, fake or redundant tests:
  - "it never failed" (metal#500)
  - "this test is low value. Suggest delete." (spec#688)
- A test should check what users rely on. In metal#1239, keys from two runners seeded 0 and 42 had to differ.
- No giant-model or slow tests in `tests/`. Use the nightly e2e or parity CI or `tools/` (metal#240, #1325). Timing assertions don't belong in pytest (metal#1374).
- New model support needs a `docs/supported_models.md` update and an e2e parity run (metal#692).
- User docs stay short and human-readable. Implementation details go to the PR description (metal#1092, #1208, #1211, #1366). Update the env-var and feature docs a PR touches (metal#370, #424).

## Voice

- **Open with a one-line verdict**, then the reason. Typical openers:
  - "The direction LGTM."
  - "I agree with the direction. But …"
  - "The issue is true. But the fix is not clean."
  - "I'm not very clear on the issue."
  - "The direction is right. But I'm not very sure on the abstraction."
- **Label each point:** `Blocker:`, `Design issue:`, `Non-blocking:`, `nit:`, `Pre-existing tech debt:`, `Followup:`, `Questions`.
- **Short bullets.** Use `---` between sections (verdict, design, evidence, follow-ups).
- **Concrete proposals as code:** "How about this?" / "something like this:" with a short snippet or a `suggestion` block. Add "(I didn't verify this.)" when untested.
- **Numbers in a small markdown table**, main vs PR, with the machine and model in one line ("M5 Max, Qwen3-0.6B, …"). Put the reproduction in a `<details>` block.
- **State the limits honestly:** "higher level review (I didn't check the code detail)". "I haven't check every detail deeply". "Please give me more days."
- **End a design proposal with "WDYT?"** or "Is it a better abstraction or overkill?"
- **Credit and thanks are short:** "Thanks for the good catch!" "Thanks for the cleanup!" "LGTM. Thanks!" Approvals of small PRs are one line.
- **Mention people with cc @** for a second look when a PR touches their area.
- **Say what Ran did when taking over:**
  - "I'll take over and merge it."
  - "I pushed two small commits for code simplifications."
  - "trimmed the tests"
- **Plain, short English.** No em dashes, no hedging stacks, no praise padding.

## Repo facts

- **vllm-metal:**
  - The paged path is the only maintained one. MLX is the main backend, and PyTorch-MPS exists to reuse upstream vLLM code. MRv2 is the default, and MRv1 is removed.
  - Parity: `tools/check_parity.py`, top-5. Comment `/ci parity` to trigger CI parity. A self-hosted M1 Pro runs the nightly e2e.
  - Contributors may have at most 2 PRs ready for review, plus the human checklist.
  - The other maintainers are LxYuan0420 and ricky-chaoju.
- **speculators:**
  - On-policy (regenerated) data is the default direction. The legacy HF data path is deprecated.
  - PR CI runs no tests.
  - Mergify closes PRs with an unticked human checklist after 7 quiet days.
  - Ran recommends approval and tags shanjiaz.
