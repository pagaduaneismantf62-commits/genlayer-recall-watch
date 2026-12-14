# RecallWatch

![logo](logo.svg)

Check whether a safety-recall notice covers your exact model/batch — a GenLayer Intelligent Contract. The contract fetches the
live public page(s) itself (`gl.nondet.web.get`), asks validators to judge
with an LLM (`gl.nondet.exec_prompt`), and only stores a **closed-label**
verdict: **RECALLED / CLEAR / UNRESOLVED**. Leader and validators each re-fetch and
re-judge; consensus requires the exact same label
(`gl.vm.run_nondet_unsafe` custom validator). Fetched page text is fenced
as untrusted data in the prompt (prompt-injection defence); storage writes
happen only after consensus.

## Contract

- Source: `contracts/recall_watch.py` (pinned runner header, no `latest`/`test`)
- Network: GenLayer Studio Next / Studio-dev, chain ID **61997**, RPC `https://studio-dev.genlayer.com/api` (alias `https://studio-next.genlayer.com/api`), test GEN only
- Contract address: `0x1c8b706e41E44D158C37A77643Bb8a2965881790` (fill after deployment; see deployment log in the BP summary)
- Write: `check_recall(record_id, notice_url, product, model_or_batch) -> str` (the verdict label; `record_id` must be unique)
- Views: `get_record(record_id) -> str` (JSON), `get_count() -> u256`, `list_ids() -> str` (JSON array)

## Use it

1. Deploy in GenLayer Studio (paste the contract, Deploy) or with genlayer-js `deployContract` on `studioDevnet`, funding the wallet with free test GEN from the Studio faucet (`sim_fundAccount`).
2. Call the write method, e.g. `check_recall("demo-1", "https://www.cpsc.gov/Recalls", "Example Heater", "Model X100, batch 2026-01")`.
3. Wait for the transaction to be ACCEPTED/FINALIZED and check `txExecutionResult` is success — finalization alone does not prove execution succeeded.
4. Read back with `get_record("demo-1")`.

## Expected verification result

RECALLED only if the notice covers that model/batch; CLEAR only if the notice explicitly scopes the recall to other models/batches; otherwise UNRESOLVED (silence is never CLEAR).

## Trust model & limits

No oracle and no trusted relayer: validators fetch the same public source
and must converge on one label. The verdict is only as good as the source
page; a page that changes later does not rewrite the stored record, which
is the point — it is a timestamped receipt of what the source showed.
