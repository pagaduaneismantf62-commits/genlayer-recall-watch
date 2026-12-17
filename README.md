# RecallWatch

![logo](logo.svg)

Check whether a safety-recall notice covers your exact model/batch — a
GenLayer Intelligent Contract that **extracts the recall scope and checks
membership in code**, rather than storing an agreed model label.

How it works:

1. The contract fetches the recall notice itself (`gl.nondet.web.get`,
   markup stripped). Fetched text is fenced as untrusted data in the prompt.
2. It **extracts the affected scope** with a closed JSON schema: per model —
   `all_batches`, explicit `batches`, `batch_ranges` (low/high), and
   `batch_prefixes` (serial prefixes).
3. **Contract code checks** the submitted model+batch against that extracted
   scope: exact batch match, all-batches, numeric/lexical range membership,
   and prefix match. The verdict — **RECALLED / CLEAR / UNRESOLVED** — is
   derived by that scope check, never asked of the model. CLEAR requires an
   extracted scope that explicitly excludes the submitted model/batch; no
   extracted scope is UNRESOLVED, never CLEAR.
4. Leader and validators each re-fetch and re-extract; consensus
   (`gl.vm.run_nondet_unsafe`) requires the same extracted scope and verdict.
   The stored record contains `extracted_scope`, `matched_model` and the
   check `reason`, so anyone can audit *why*.

## Contract

- Source: `contracts/recall_watch.py` (pinned runner header, no `latest`/`test`)
- Network: GenLayer Studio Next / Studio-dev, chain ID **61997**, RPC `https://studio-dev.genlayer.com/api`, test GEN only
- Contract address (v2): `0x371C6EE0B319B8bE6d5C5a7D7C8831b5df93Cec7`
  - deploy tx `0xe6da53ec17ad736e5bf1c077765c854d5ffac45ad7bafbe7cc785a00291bead7`
- Write: `check_recall(record_id, notice_url, product, model, batch) -> str`
  (verdict; `record_id` must be unique)
- Views: `get_record(record_id) -> str` (JSON incl. extracted scope),
  `get_count() -> u256`, `list_ids() -> str`

## Demo (live on Studio Next, 2026-12-17)

Real recall: Xentrawave adult portable bed rails, CPSC recall 27-099 —
model XT016 (all batches) and model XT026 (only batch 20251212).
Notice URL used: `https://recallweekly.com/recalls/CPSC/27099` (mirrors the
CPSC notice text; cpsc.gov itself returns 403 to non-browser fetchers, and
the contract honestly stored UNRESOLVED with empty scope for that URL —
records `recall-20261217-recalled/clear`).

1. `check_recall("recall-20261217c-recalled", <url>,
   "Xentrawave adult portable bed rails", "XT026", "20251212")`
   → **RECALLED**. Stored `extracted_scope`:
   `XT016 all_batches=true`; `XT026 batches=["20251212"]`.
   Write tx `0xbb4341fc92265bc2c3604cba2f86d982c59387a57fb1b480970cf0dea41cf20c`
2. Same notice, `XT026` batch `20260101` (outside the extracted scope)
   → **CLEAR**, reason "model in scope but submitted batch is outside the
   extracted batch scope" — proving batch scope is actually checked.
   Record `recall-20261217c-clear`,
   write tx `0x9793b5aa555343a46d002296b5d6085c5398ca943156b488064133aa2cc5f782`

Read back with `get_record("recall-20261217c-recalled")`.

## Use it

1. Deploy in GenLayer Studio or with genlayer-js `deployContract` on
   `studioDevnet`, funding the wallet with free test GEN (`sim_fundAccount`).
2. Call `check_recall` with a fresh `record_id`, a fetchable notice URL,
   product, exact model and batch/serial.
3. Wait for FINALIZED and check `txExecutionResult` success.
4. Read `get_record(record_id)` and inspect the extracted scope.

## Expected verification result

RECALLED only when the extracted scope covers that model and batch
(all/explicit/range/prefix); CLEAR only when the extracted scope explicitly
excludes the model or batch; otherwise UNRESOLVED (silence is never CLEAR).

## Trust model & limits

No oracle, no trusted relayer: validators fetch the same public source and
must converge on the same extracted scope and verdict. The verdict is only
as good as the source notice; a page that changes later does not rewrite the
stored record — it is a timestamped receipt of what the source showed.
