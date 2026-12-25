---
name: shipping-across-surfaces
description: Landing a change everywhere the same fact is stated — enumerating the full surface inventory (landing copy, docs, machine-readable summaries, changelog badges repeated on every page, sitemap, README, descriptions embedded in code, untyped frontend consumers of typed responses), generating a surface instead of restating it, drift tests where generation is impossible, never hand-maintaining a copy of a surface another codebase owns, shipping a paired PR when a format another codebase decodes changes, and keeping overloaded product words apart. Use when adding or renaming a user-facing feature, editing product or marketing copy or docs, renaming a serialised response field, changing a serialisation or share-link format, wiring one repo's output into another's checks, or reviewing a PR that touched only one place a fact appears.
---

# Landing a change on every surface

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Most product facts get stated more than once. A feature exists in code,
is described on a landing page, summarised for agents, listed in a
changelog, repeated in a nav badge, restated in a README, and embedded
again in the description string of every tool or endpoint exposing it.
Each copy drifts independently, and tests cover none of them.

The failure is never loud. Nothing goes red; the product simply
describes itself inaccurately in the four places you did not edit, and
the one place a reader looked happens to be stale.

## Write the surface inventory down, in the repo

"I will remember the other places" does not survive the second feature.
Record the list — in `CONTRIBUTING.md`, a PR template, or whatever
skill/guide the project already keeps — and treat it as the definition
of done for user-facing changes. A realistic inventory for a product
with a public site:

- Landing page: hero, section ledes, feature cards, the free/paid list
- `<meta>` / OG / Twitter tags and structured data
  (`SoftwareApplication` description, `FAQPage` entries) — search
  engines read the copy you forgot
- Docs page, plus any machine-readable summary for agents (`llms.txt`)
- Changelog entry **and** the version badge repeated in every page's
  nav
- Sitemap, and the footer product column on every page
- README, comparison pages, onboarding/skill files
- **Descriptions embedded in code** — every tool, command or endpoint
  description, not just the primary one

That last item is the one that gets missed. A rename lands in the tool
it was named after and stays wrong in three sibling tools mentioning it
in passing. Grep the old string across the whole tree, not only the
docs directory, before calling the change done.

Everything ships in the **same PR**. A follow-up "update docs" commit
means the interval between them shipped a self-contradicting product.

## Generate surfaces instead of restating them

The surfaces above are drudgery precisely because they are copies.
Delete the copy where you can:

- An API reference rendered from the live schema self-syncs, needing no
  hand edit when the API changes. That page is *free* forever.
- A version badge repeated across forty pages belongs in a
  template/partial or a build-time injection, not forty files.
- A "supported features" list derived from the registry it describes
  beats one typed a second time.

Where generation is impractical, make drift fail a test rather than a
review:

```python
def test_readme_documents_every_registered_tool():
    registered = {t.name for t in get_registered_tools()}
    documented = parse_tool_names(README.read_text())
    assert documented == registered   # fails on add, remove, and rename
```

Compare against the *live* registry, never a second hand-written list —
a test comparing two hand-maintained lists only proves both copies of
the same mistake were updated. The same rule covers duplicated
dependency metadata and committed build outputs; see **build-artifacts**
(also in this repo's `.claude/skills/`).

## A response model is half a contract

A typed backend and an untyped frontend can disagree with neither side
failing. Renaming a Pydantic field updates serialisation and keeps
every Python test green, while a Jinja template's inline JavaScript
still reads the old name inside a template literal. The browser renders
`undefined`: valid JavaScript, no exception, no backend failure.

Treat every serialised-field rename as a producer-and-consumer change:

```bash
# Search the whole tree, not just Python call sites. Templates and
# committed JavaScript bundles are consumers too.
rg 'old_field|new_field' .
```

Then pin the boundary with a test using the real serialised response
and the real consumer. A browser test is ideal where available; a
cheaper contract test still makes the hidden dependency explicit:

```python
def test_dashboard_consumes_the_audit_response_contract():
    payload = AuditResponse.example().model_dump()
    template = Path("templates/dashboard.html").read_text()

    for field in ("summary", "recommendations"):
        assert field in payload
        assert f"result.{field}" in template
```

Deliberately narrow: it does not claim to execute JavaScript. It makes
a field rename fail in the same change that alters the response model,
instead of relying on someone noticing `undefined` in a rendered page.
Prefer a generated typed client or shared schema where the frontend
architecture allows; otherwise keep this boundary test beside the
producer's contract tests.

## Never hand-maintain a surface you do not own

Validating against another system — another service's tool names,
another team's enum, a partner API's status codes — tempts you to paste
current values into a constant and check against it:

```python
# Anti-pattern: a private snapshot of someone else's public surface.
KNOWN_TOOLS = {"search", "create", "archive"}   # correct until they ship
```

It goes stale the moment the owner ships, and the staleness surfaces as
*your* validator rejecting valid input. Worse, nothing in your repo can
detect it; there is no reference to compare against.

Truth flows **outward from whoever owns it**. The owning codebase
publishes a generated, versioned artifact — a committed `tools.json`
carrying source version and commit — and the consumer reads that file.
Ask "who owns this fact, and which direction is it moving?" before
writing the check. Reaching into their repo to scrape truth is the
wrong direction and breaks on access, auth or refactor; they publish,
you consume, and it stays stable.

Checks needing **no** external truth are fine standalone: a denylist of
known-bad legacy patterns, a structural schema check, a "this field is
required" assertion. Those describe your expectations, not their
surface.

## Format changes need the consumer's PR alongside

One codebase encodes, another decodes — a share-link payload, an export
file, a cache key, a webhook body — and the format is a contract between
two repos. Half a contract is an outage.

- Open the paired consumer PR at the same time, proactively. Never land
  the producer and file an issue for the other end.
- Version the payload so an old decoder can *detect* a new format
  instead of misparsing it into plausible garbage.
- Different release cadences (app-store review versus static-site
  deploy) mean shipping the decoder first, the encoder second.

If the counterpart repo is private and this one public, refer to it by
what it does — "the site that serves the share links" — never by slug,
path or URL. Naming the public product content is *about* is expected;
leaking a private repository's name is not. That distinction merits a
CI check in any public repo with a private counterpart.

## Keep overloaded words apart

Products accumulate words naming two different things. One system may
have a per-feed, unsigned POST configured on a resource *and* an
account-wide, signed, retried event stream with a delivery log — both
called a "webhook". Once copy uses the bare word, every sentence about
either turns ambiguous and support questions stop being answerable.

Write both definitions down with a canonical label each, put them where
new copy is written against, and never let the bare overloaded word
stand alone in user-facing text. Nav labels and tool descriptions count
as much as prose — the label is the surface most people read.

## Make factual claims traceable

Copy asserting behaviour ("processes N per second", "caps withdrawals
per settlement") drifts from code faster than any other surface,
because nothing recompiles when it turns false.

Keep a claim ledger with stable identifiers, cite the identifier inline
from the copy, and record provenance in the ledger rather than the
prose. Two rules make it survive:

- **Append, never renumber.** New claims continue the numbering;
  reusing or renumbering an identifier silently repoints every existing
  citation.
- **Two ledgers covering one fact: cite the more rigorously derived** —
  a measured benchmark row over a read-the-source row — so the weaker
  claim cannot outlive its replacement.

A repo-level check that every factual sentence carries a citation turns
habit into gate.

## Checklist

```
Before calling a user-facing change done:
- [ ] Surface inventory exists in the repo and was walked, not recalled
- [ ] Old strings grepped across the whole tree, code descriptions included
- [ ] Serialised field renames grepped through templates and frontend code
- [ ] Untyped response consumers covered by a boundary contract test
- [ ] Every sibling tool/endpoint description mentioning the feature updated
- [ ] Changelog entry added; repeated version badge bumped everywhere
- [ ] All surfaces in ONE PR, not a docs follow-up

Reducing the surface count:
- [ ] Anything renderable from a live schema/registry is generated, not typed
- [ ] Repeated fragments live in a template/partial, not N files
- [ ] Unavoidable duplication has a drift test against the live source

Across repo boundaries:
- [ ] No hand-maintained snapshot of a surface another codebase owns
- [ ] Truth flows outward from the owner as a versioned, generated artifact
- [ ] Format changes ship a paired consumer PR; payload is versioned
- [ ] Decoder deploys before encoder when cadences differ
- [ ] Public content names no private repo slug, path, or URL

Wording:
- [ ] Overloaded terms have written definitions and canonical labels
- [ ] Factual claims cite a stable ledger identifier; identifiers append-only
```

## Note for this repository (ffmpeg-skill)

The tool count (42 today) and the per-category tool tables in README.md
and SKILL.md are exactly this kind of restated surface — the count
drifted more than once when a tool was added and only code updated.
`tests/test_contract.py`'s `test_mcp_tools_match_contract` and
`test_mcp_schema_drift_follows_the_scripts` are the generated-surface /
drift-test answer for the MCP tool list (MCP's `tools/list` derives from
the contract, never hand-written), and
`test_docs_tool_count_matches_the_real_tool_list` is the drift test for
the count in prose: documents remain hand-edited, but a wrong number now
fails. `docs/contract.md`'s `capability_map`/`provides` sections are
the other real example, explicitly promising to say "nothing tools[]
doesn't already say" — declared a re-index, not a second source of
truth, which is the "truth flows outward from whoever owns it"
principle exactly.
