---
name: verifying-external-behavior
description: Establish what a third-party library, remote API, build backend or scraped document really does before code depends on it — seconds-long throwaway probes, clients that silently forward wrong arguments, docs that do not generalise between endpoints, response shapes that make a fast path always false, fakes encoding your assumptions, dry-runs skipping the failing step. Use when integrating a dependency or endpoint, writing a tolerated-status or error branch, choosing an argument name, testing against a fake, or reviewing code that asserts an upstream contract.
---

# Ask the real system before you code against it

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Most integration failures are not coding mistakes. They are unchecked beliefs about somebody else's system — a status code, a parameter name, a response shape, a build backend's scoping rule — that turned out false. The code faithfully implements a contract that never existed.

Care does not fix this; a **probe** does. A probe is a throwaway command putting the exact question to the real system before the code exists. Seconds of probing prevent bugs that are silent, ship green, and surface months later.

## Probe the precise call you intend to write

Same endpoint form, same library version, same argument spelling — not a similar call, not the documented example.

```bash
# Real defaults / return shapes, no venv to create or clean up
uv run --no-project --with somelib python -c "import somelib; print(somelib.Thing())"

# Exact URLs, collection form versus item form
curl -s -o /dev/null -w '%{http_code}\n' https://api.example.com/v1/things
curl -s -o /dev/null -w '%{http_code}\n' https://api.example.com/v1/things/1

# What the build backend actually put in the artifact
uv build && unzip -l dist/*.whl

# The real service for a minute, instead of a fake
docker run --rm -p 6390:6379 redis:7-alpine
```

Two habits make probes pay:

- Probe **before** designing around the answer. Confirming that a parameter tweak should fix a discrepancy beats applying the tweak on faith.
- Paste the probe command and its output into the PR, comment or test. An unreproducible finding decays into folklore; the next person re-derives it, or trusts it long after it went stale.

## Permissive clients swallow wrong arguments

This is the most dangerous class, because what comes back looks plausible. Many HTTP wrappers forward keyword arguments into the query string verbatim, without validating them against their own documented parameters. The service drops the unknown name and applies its default — frequently "the authenticated user". So `owner=` where `owner_screen_name=` was meant (or `id_=` for `id=`) raises nothing; it quietly returns somebody else's records.

Never assume the library would have rejected a bad argument because its parameter list looks strict. Read the bytes leaving the process:

```python
# Intercept the transport, print the outbound request, stop.
import requests

sent = {}
def spy(self, method, url, **kw):
    sent["url"], sent["params"] = url, kw.get("params")
    raise RuntimeError("probe: request intercepted")

requests.Session.request = spy
try:
    client.favorites(id_=12345)          # the call you were about to ship
except RuntimeError:
    pass
print(sent)      # {'url': '.../favorites/list.json', 'params': {'id_': 12345}}
```

If your parameter is absent from `params`, or present under a name the service does not document, the call is wrong however healthy the response looks.

Corollaries:

- **Selectors always by keyword.** Positional binding follows a per-endpoint order; `get_thing(owner, slug)` can send `slug` as `owner_id` while a similar-looking neighbouring method happens to be correct.
- **Confirm the parameter exists at all.** Some endpoints offer no equivalent of the selector you want; renaming is no fix when the right name does not exist, and the feature needs a different design.

## Endpoint docs do not transfer to siblings

A status documented for the single-item form often does not apply to the collection form. Checked live against a large public REST API: `GET /repos/{repo}/issues` on a repo with issues disabled returns **200 with an empty array**, while `GET /repos/{repo}/issues/1` returns **410 Gone**. A "tolerate 410 when issues are disabled" branch therefore never fires, and the real empty-200 path falls into the generic handler.

Probe the exact URL before writing a tolerated-status branch. A defensive branch for a status you could not reproduce must be labelled defensive, with the path you did observe named, so nobody later mistakes it for verified behaviour:

```python
# Observed: issues-disabled repos return 200 with []. The 410 branch is
# defensive — the item endpoint documents it, the list endpoint never sent it.
if resp.status_code == 410:
    return []
```

## Shape is part of the contract

List endpoints usually embed a **summary** object — a few identity fields — not the full entity. A "we already have the data" fast path written against the full entity is then always false:

```python
# Meant to skip a per-item fetch. Summary objects carry only
# {login, id, avatar_url}, so this is False for every item and the
# "fallback" enrichment fetch is the common path: an N+1 loop.
if all(k in user for k in ("name", "company", "location", "followers")):
    return user
return fetch_user(user["login"])       # runs every time
```

Before optimising around a response, print one real element and compare its keys with what your code reads. The same probe settles boundary assumptions that otherwise get defended forever: if a per-year query provably returns exactly that year's days, the dedup guarding against adjacent-year leakage is dead code — and saying so in the PR is worth more than the code.

## A fake only proves you called the fake

Fakes are written by the same person, from the same beliefs, as the code under test, so they agree by construction. Stand the real thing up **once** and rerun the same assertions against it; a container takes a minute and is the only validation of the semantics the fake asserts — TTL and expiry sentinels, whether a client factory is awaitable, eviction, ordering, which exception a failure raises.

For outages, simulate deterministically rather than mocking the error, so production's exact path executes:

```python
# A dead port: a real, instant, deterministic connection failure.
client = redis.asyncio.from_url("redis://localhost:1")
```

Parsed documents are the same story. A hand-written fixture encodes your reading of the markup; the live page may spread the same tokens across indented lines, so a single-space regex matches every fixture and never production. Capture one real sample, commit it, and test the parser against it. Where the source offers a machine-readable attribute (`data-date="2024-01-01"`) alongside human text, parse the attribute — it survives markup and locale changes that break a prose regex.

## Dry-runs skip exactly the step that fails

Resolve-only and plan-only modes verify nothing about what the real run does after resolution. A resolver's `--dry-run` succeeds on a requirement whose presence hard-fails the actual build, because it never builds; a build script's `--check` may never invoke the platform tool that breaks.

Run the real operation once, on the platform that matters:

```bash
uv pip install --dry-run .    # resolves; does NOT build → misses build-time errors
uv build                      # actually builds → catches them
```

Generally: when a mode exists to be cheap, ask which step it skipped to earn the discount, and whether your bug lives in that step.

## Sometimes upstream is simply wrong

A probe may prove the external system is wrong or surprising for your case. Do not reach for a configuration knob to make the number look right; if the model or endpoint produces that output across parameter settings, tuning buries the finding instead of recording it. Write down what was observed, at which version, with the command, and pick a different approach.

Findings survive only with three things attached: **the command**, **the observed output**, **the date**. External behaviour changes, and an undated claim cannot be re-checked.

## Checklist

```
Before shipping code that depends on an external system:
- [ ] The exact call/endpoint/version was probed, not a similar one
- [ ] Outbound request parameters inspected — names match what the service documents
- [ ] Selectors passed by keyword, never positionally
- [ ] Collection and item forms probed separately for status-code branches
- [ ] One real response element printed and compared against the fields the code reads
- [ ] Fakes validated against the real service at least once
- [ ] Failure paths exercised against a real failure (dead port, revoked token), not a mock
- [ ] Verified with the real build/install, not a dry-run
- [ ] Every tolerated-status or defensive branch is either reproduced or labelled defensive
- [ ] Findings recorded with command, output, and date
```

## In this repository (ffmpeg-skill)

`ffmpeg`/`ffprobe` are precisely such a third-party system; their real behaviour across versions and flags is why `doctor` exists, and probing ffmpeg directly repeatedly beat reasoning from documentation. Example: `cut.py`'s copy-mode `-ss` (before `-i`) seeks to the nearest preceding keyframe, and it was tempting to assume output duration would still equal the requested `-t` wherever the seek landed. Running the real command on a fixture (`--start 1.13 --end 5.71 --tolerance 2.0`) showed a genuine 1.24s divergence between `requested_duration` and `output_duration`. That finding — command, output, date — is how `test_cut_copy_keyframe_snap_reports_a_real_nonzero_delta` in `tests/test_editing.py` was derived, rather than calculated from first principles.
