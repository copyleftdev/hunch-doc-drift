# doc-drift

Does a README command contradict the CLI's own help? For example, `sprig export --format xml notes.txt` conflicts with help that explicitly limits formats to `json` and `csv`. Help that only says `--format FORMAT` leaves the question open.

This Hunch 0.2 playbook takes two text inputs: `readme_command` (one invocation) and `cli_help` (matching command and version). The `compatibility` question checks syntax and allowed values, not runtime success. It treats both strings as data. No command is executed.

## Try Doc Drift

With Hunch CLI alpha 4 and an authenticated GitHub CLI (`gh auth login`), run `hunch try copyleftdev/hunch-doc-drift@1.1.0` to replay all four examples without cloning. From this checkout, `hunch try .` works offline. Find the package with `hunch search "README vs CLI help"`.

## Replay the synthetic examples with the released CLI

Install the [released CLI](https://github.com/copyleftdev/hunch-cli/releases/tag/v0.1.0-alpha.4) with uv and Python 3.11+:

```sh
uv tool install https://github.com/copyleftdev/hunch-cli/releases/download/v0.1.0-alpha.4/hunch_playbooks-0.1.0a4-py3-none-any.whl
```

With the uv tool bin directory on PATH, run from this checkout. Use a **new** output path each time. After installation these steps work offline.

```sh
set -e
hunch build . ../compiled.json
hunch validate ../compiled.json
for case in conflict compatible uncertain low-confidence; do
  hunch replay ../compiled.json "examples/$case/record.json" "examples/$case/evidence.json"
done
```

| Example | Recorded assessment | Expected `[decision, rule index]` |
| --- | --- | --- |
| conflict | XML explicitly excluded | `["review", 0]` |
| compatible | JSON allowed | `["pass", 3]` |
| uncertain | Allowed values unknown | `["review", 1]` |
| low-confidence | JSON allowed, confidence 0.91 | `["review", 2]` |

Policy checks conflict, then `__review__`, then confidence below 0.925. Only a compatible answer at or above that threshold passes. Review means inspect the example, not necessarily change it.

Replay applies policy to a **recorded answer**. It does not infer an answer from new text. `fixture-1` identifies hand-authored synthetic records, not a live model. Each `record.json` repeats the request including the question and evidence; changing `evidence.json` alone is not a new assessment. Keep real records, credentials and private evidence out of version control.

## Maintain the fixtures

If starting from a GitHub template, wait for `main` to contain the source files before cloning. GitHub can create the repository before copying its contents. If you cloned too early, fetch and check out `main` before making a first commit.

1. Copy a case under `examples/` to a new lowercase slug. Invent a README command and matching help text for `evidence.json`. Copy the same object to `record.request.evidence` in `record.json`. Match the recipe's model, inputs and ordered questions, then supply a synthetic `answers.compatibility` choice, confidence and distribution. Both copies of the evidence will be public.
2. Replay the new pair as above. In the optional root `hunch.examples.json` array, use the slug as `name`, embed the two JSON objects as `record` and `evidence`, and set `expected` to the checked `[decision, rule index]`. Rules start at 0; the default here is 3.
3. Set `examples` in the optional root `hunch.discovery.json` to the array length. Run `sha256sum hunch.examples.json` and copy only the 64 lowercase hex digits into `demo`. Refresh this hash after any byte change, even whitespace, then rerun `hunch try .`.

## Package and license

Local package 1.1.0 (unreleased), recipe `doc-drift@1`. The four package files are `hunch.toml`, `recipe.json`, `questions.json` and `policy.json`. Neither discovery metadata nor examples are part of the compiled recipe.

[Apache-2.0](LICENSE). Adapted from [Hunch Template](https://github.com/copyleftdev/hunch-template) and the [Hunch CLI synthetic Support Route examples](https://github.com/copyleftdev/hunch-cli/tree/v0.1.0-alpha.3/0.2/examples). The recipe, question, policy, examples and documentation have been rewritten for CLI documentation review.
