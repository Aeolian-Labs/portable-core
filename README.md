<p align="center"><sub>Aeolian Labs · v0.1.0</sub></p>

<p align="center">
  <strong>portable-core</strong> — a sealed, verifiable identity bundle for any chat model.
</p>

A persona that lives in a folder: `core.json`, a few markdown files, a manifest of SHA-256
hashes, and one stdlib-only Python file. Copy the folder anywhere and what the model reads is
byte-identical. Nothing here talks to a vendor, holds a secret, or needs a package.

The written core is **text**, and text is the only layer that is portable across models. What a
host keeps of it is a measurement, not an assumption: the runtime ships a probe battery, and
`--cold` runs it with no system message at all, so a host whose identity was trained into its
weights can be told apart from one that is only reading a prompt.

## What is in a bundle

```
core.json      name, model endpoint, sources + section filter, anchors, facts store,
               contract (precedence text), optional probe battery path, manifest name
context/       the written core — persona markdown, one source per file
manifest.json  chars + sha256 for core.json and each source (seal writes it, verify checks it)
probes.json    optional probe battery: [{"id", "q", "any" | "all" | "not"}, ...]
portable_core.py   the runtime (Python 3.11+, stdlib only)
tests/         hermetic tests (fake endpoint, temp copies, no GPU)
```

The bundled `examples`-style demo here is **Wren**, a fictional engineer-assistant: facts,
hobby, a dry humour and a cap on flattery. It teaches the format; replace `context/`, the name,
the anchors and the probes for your own persona.

## What the assembled context looks like

`portable_core.py context` renders, in order:

1. a header naming the core and its version,
2. the **contract** — precedence: the core outranks the host's default assistant prompt and
   product persona; an owed refusal comes in the core's voice; never print a key or token;
   "I do not know" beats an invented fact,
3. each configured source (whole, or through a heading filter in `core.json`),
4. runtime facts, when this copy has any,
5. the short **recall** line again at the end, after everything, so the last words are the
   core's.

`contract.enabled: false` removes 2 and 5. `context.max_chars` is enforced, never silently
truncated; no source may be missing if required; every anchor in `core.json` must appear in the
assembled text.

## Commands

```bash
python3 portable_core.py info                 # sources, sizes, budget, anchors, facts path
python3 portable_core.py context              # print the assembled system context
python3 portable_core.py context --meta       # JSON metadata (sizes, sha256 per source)
python3 portable_core.py facts add "…" --source chat --ttl-days 14
python3 portable_core.py facts list [--all] [--json]
python3 portable_core.py verify               # hashes + anchors + budget
python3 portable_core.py seal                 # re-hash after an intentional edit
python3 portable_core.py probe --base-url URL --model NAME [--json] [--only id,id] [--min-rate 0.9]
python3 portable_core.py probe --base-url URL --model NAME --cold   # no system message
python3 portable_core.py propagate DEST [--name N] [--model M] [--base-url U] [--archive]
python3 portable_core.py materialize DIR      # Hermes profile skeleton (SOUL.md + config.yaml)
```

- `--home DIR` or `CORE_HOME=DIR` picks a bundle explicitly; otherwise the directory holding
  `core.json` beside the script is used. `CORE_RUNTIME=DIR` moves the fact store for a read-only
  bundle or scratch facts for one session.
- `probe` posts the assembled context as the system message to `<base_url>/chat/completions`,
  asks the battery (`probes.json`, or a five-question default built from the name), and prints
  OK/MISS per question plus a win rate. Exit is 0 unless `--min-rate` is missed or the endpoint
  is unreachable. `--think off` sends llama.cpp's `chat_template_kwargs.enable_thinking=false`,
  because a thinking host can spend the whole token budget in `reasoning_content` and return an
  empty `content`.
- `propagate` refuses unless the source verifies, refuses a non-empty destination, copies the
  config (with optional overrides), sources, runtime, tests, README, probes and LICENSE,
  re-seals and re-verifies the copy, and writes `deploy.json` with the parent hash and whether
  the assembled context stayed byte-identical. `--archive` also writes
  `DEST.portable-core.tar.gz` with an `install.sh` that runs `verify` on the unpacked copy;
  copy the archive to another machine with `scp`, unpack, run `sh install.sh`.

## Runtime facts

Facts append to a per-copy JSONL store (`runtime/facts.jsonl` by default) and render at the end
of the context as `## Runtime facts (injected into this copy)`. They never touch the source
bundle's peers, and the static prefix above them does not change, so prompt caches hold.
Duplicate text is idempotent; facts accept `--source`, `--ttl-days`, `--id`; expired facts stop
rendering but stay on disk until cleared. Each copy has its own store, so facts injected into
one copy do not travel with it.

## Portability contract

- Python 3.11+ standard library only; no third-party imports.
- All config and source paths are relative to the bundle root; absolute paths and `..` are
  rejected.
- `manifest.json` carries SHA-256 for `core.json` and every bundled source. `verify` fails on a
  missing or edited file, or if a required anchor is absent from the assembled context.
- `context.max_chars` is enforced.
- The README, `probes.json`, tests and `*.bak-*` copies sit outside the manifest; `verify`
  ignores them, so an edit there passes silently. Run `seal` after any intentional change to
  `core.json` or a source.

## What it does not do

- It does not ship weights. A host model may refuse, forget or overwrite the persona; the
  contract is text and the text is readable by anyone who has the folder.
- A probe score rests on string rules over one small battery. A 100% on the default five says
  the host kept the name under an override prompt, nothing more.
- `--cold` measures a fine-tuned host, not a base model that has never seen the persona: for
  reference, a stock host scores about a third of a 12-question identity battery cold, and an
  adapter SFT-trained with **no system turn** in its rows scores all twelve. Those numbers come
  from a private deployment; reproduce them on your own host before quoting them.

## Another deployment

```bash
python3 portable_core.py propagate /srv/cores/wren-v2 --name Wren --model wren-v2 --archive
```

Then `scp /srv/cores/wren-v2.portable-core.tar.gz host:` , unpack there, `sh install.sh` to
verify, and either run it with `CORE_HOME=...` or `materialize DIR` for a Hermes profile
skeleton. To re-key a hand-edited bundle: `python3 portable_core.py seal && python3
portable_core.py verify`.

Run the tests with:

```bash
python3 tests/test_portable_core.py
```

## License

MIT + NO CLAUDE (MITNC-1.0) — see [LICENSE](LICENSE).
