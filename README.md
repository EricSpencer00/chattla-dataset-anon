# ChatTLA+ Dataset Release

This repository contains the dataset release accompanying the paper
**"ChatTLA+: Reinforcement Learning for TLA+ Specification Generation"**,
submitted to **ICSOFT 2026** and currently under **double-blind review**.

To preserve reviewer anonymity, author names and affiliations are withheld.
Links to the companion training-code and TLC validator repository are also
withheld until the review period concludes.

---

## File layout

```
.
├── corpus/
│   ├── diamond_sft.jsonl        # 209-row diamond-curated SFT corpus
│   └── eval.jsonl               # held-out evaluation prompts
├── benchmark/
│   ├── suite.json               # 30-problem held-out benchmark spec list
│   ├── module_map.json          # benchmark-id -> reference module mapping
│   └── by_domain/
│       ├── consensus_election.jsonl
│       ├── data_structures.jsonl
│       ├── puzzles_classical.jsonl
│       ├── scheduling_resources.jsonl
│       ├── transactions_databases.jsonl
│       └── workflows_state_machines.jsonl
└── README.md
```

### Row counts

| File | Rows |
| --- | --- |
| `corpus/diamond_sft.jsonl` | 209 |
| `corpus/eval.jsonl` | 4 |
| `benchmark/by_domain/consensus_election.jsonl` | 5 |
| `benchmark/by_domain/data_structures.jsonl` | 5 |
| `benchmark/by_domain/puzzles_classical.jsonl` | 5 |
| `benchmark/by_domain/scheduling_resources.jsonl` | 5 |
| `benchmark/by_domain/transactions_databases.jsonl` | 5 |
| `benchmark/by_domain/workflows_state_machines.jsonl` | 5 |

---

## Row schemas

### `corpus/diamond_sft.jsonl` and `benchmark/by_domain/*.jsonl`

Each line is a JSON object with the following keys:

- `_tier` *(string)*: curation tier label (always `"diamond"` in this release).
- `_prompt_id` *(string)*: stable identifier of the prompt, namespaced by source bucket.
- `_source` *(string)*: internal pipeline path that produced the row. The
  literal string `opus_subagent` denotes that the seed completion was drafted
  by an Opus-family LLM and subsequently validated by TLC. This is a
  methodology marker, not an author identifier.
- `_timestamp` *(string)*: ISO-8601 timestamp at which the row was committed
  to the diamond pool.
- `_semantic` *(object)*: TLC-derived semantic checks for the gold completion:
  - `distinct_states` *(int)*: number of distinct states explored.
  - `action_coverage` *(float)*: fraction of declared actions exercised.
  - `mutation_caught` *(bool)*: whether the spec rejects at least one
    mutation of its invariant.
  - `invariants_checked` *(int)*: number of invariants TLC verified.
- `messages` *(list)*: an OpenAI-style chat list with `role` and `content`
  fields. Roles include `developer` (system instruction), `user` (problem
  statement), and `assistant` (gold TLA+ completion, possibly with
  chain-of-thought).

### `corpus/eval.jsonl`

Each line is a JSON object with a single key:

- `messages` *(list)*: chat-format prompt used as a generation eval; the
  trailing `assistant` turn, when present, is reference-only.

### `benchmark/suite.json`

A JSON array of 30 benchmark problems. Each entry has:

- `id` *(string)*: stable benchmark id, e.g. `"BM001"`.
- `name` *(string)*: short human-readable name.
- `description` *(string)*: natural-language problem statement used as the
  generation prompt.
- `domain` *(string)*: coarse domain tag.
- `difficulty` *(int)*: 1-5 ordinal difficulty.
- `expected_invariants` *(list[string])*: invariants the spec must declare.
- `hints` *(string)*: optional generation hint (not used at eval time when
  evaluating zero-shot performance).

### `benchmark/module_map.json`

A JSON object with:

- `version` *(int)*: schema version.
- `description` *(string)*: notes on how the mapping is used.
- `mappings` *(list)*: each entry has `benchmark_id`, `module_name`, and a
  free-form `note`. `module_name` refers to the closest reference module in
  the public `tlaplus/examples` repository.

---

## Reproducibility note

Training code, TLC validator harness, reward-shaping configuration, and the
GRPO/SFT pipeline scripts live in a sibling repository. The link is
**withheld for blind review** and will be made public alongside the
camera-ready version of the paper.

---

## License & attribution

- **Data in this repository (`corpus/`, `benchmark/by_domain/`, derived
  prompts and benchmark descriptors)**: released under
  **CC-BY-4.0**.
- **Underlying TLA+ reference specifications** referenced by
  `benchmark/module_map.json` originate from the public
  [`tlaplus/examples`](https://github.com/tlaplus/examples) repository,
  which is distributed under the **MIT License**. No verbatim files from
  that repository are redistributed here; only module-name pointers are
  provided.
