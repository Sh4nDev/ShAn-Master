---
name: security-and-hardening
description: Hardening code against vulnerabilities. Use it when auditing an input handler, handling user input, authentication, data storage, or external integrations, or checking a login flow against the OWASP Top Ten. Use it for any feature that accepts untrusted data, manages user sessions or session cookies, or talks to third-party services. Use it when auditing dependencies for known vulnerabilities, triaging package-manager audit findings, or judging supply-chain risk in a new package. Use it whenever personal data or privacy compliance (GDPR, CCPA) is in play.
---

# Building Securely, and Hardening What Exists

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

The stance throughout: every external input is hostile until proven otherwise, every secret is treated as sacred, and every authorization check is mandatory. Security is not a phase at the end; it constrains every line that touches user data, authentication, or an external system.

## When this applies

- Anything that accepts user input
- Authentication or authorization work
- Storing or transmitting sensitive data
- Integrating external APIs or services
- File uploads, webhooks, or callbacks
- Payment or PII data

## Start with a threat model, not with controls

Controls bolted on without one are guesses. Spend five minutes thinking like an attacker first:

1. **Map the trust boundaries.** Where does untrusted data cross into the system? HTTP requests, form fields, file uploads, webhooks, third-party APIs, message queues, and **LLM output** — plus the local values that look internal merely because the OS handed them over: another process's command line or environment, filenames on a shared volume, a path inside a job payload. Trust follows who *wrote* a value, not which channel delivered it. Every boundary is attack surface.
2. **Name the assets.** What is worth stealing or breaking: credentials, PII, payment data, admin actions, money movement.
3. **Run STRIDE over each boundary** — a quick lens, not a ceremony:

| Threat | The question | Typical mitigation |
|---|---|---|
| **S**poofing | Could someone impersonate a user or service? | Authentication, signature verification |
| **T**ampering | Could data be altered in transit or at rest? | Integrity checks, parameterized queries, HTTPS |
| **R**epudiation | Could an action be denied later? | Audit logging of security events |
| **I**nformation disclosure | Could data leak? | Encryption, field allowlists, generic errors |
| **D**enial of service | Could it be overwhelmed? | Rate limiting, input size caps, timeouts |
| **E**levation of privilege | Could a user gain rights they should not have? | Authorization checks, least privilege |

4. **Write abuse cases beside the use cases.** For each feature ask "how would I misuse this?" and make the answer your first test.

If you cannot name a feature's trust boundaries, you are not ready to secure it. This is OWASP **A06:2025 Insecure Design**: most breaches begin in design, not in code.

## Three tiers of boundary

### Always, without exception

- **Validate all external input** at the system boundary — API routes, form handlers.
- **Parameterize every database query**; never concatenate user input into SQL.
- **Encode output** against XSS, using the framework's auto-escaping rather than bypassing it.
- **Use HTTPS** for all external communication.
- **Hash passwords** with bcrypt, scrypt, or argon2; never store plaintext.
- **Set security headers** — CSP, HSTS, X-Frame-Options, X-Content-Type-Options.
- **Session cookies are httpOnly, secure, and sameSite.**
- **Run the detected package manager's native audit** against the committed lockfile before every release.

### Only after a human approves

- Adding new authentication flows or changing auth logic
- Storing new categories of sensitive data (PII, payment information)
- Adding new external service integrations
- Changing CORS configuration
- Adding file upload handlers
- Modifying rate limiting or throttling
- Granting elevated permissions or roles

### Never

- Commit secrets to version control — API keys, passwords, tokens
- Log sensitive data — passwords, tokens, full credit card numbers
- Treat client-side validation as a security boundary
- Disable security headers for convenience
- Use `eval()` or `innerHTML` with user-provided data
- Store sessions in client-accessible storage, such as auth tokens in localStorage
- Expose stack traces or internal error details to users

## The controls themselves

What follows is the workflow; a concrete implementation of each control lives in [references/hardening-patterns.md](references/hardening-patterns.md). Open the section you need when you reach that code, not before.

### Injection, XSS, and access control

- Parameterize every query. Never build SQL, NoSQL, or shell commands out of input strings.
- Encode output through the framework's auto-escaping. If raw HTML is unavoidable, run it through an allowlist sanitizer first.
- Check **authorization** on every request, not just authentication: the authenticated user must own, or be permitted on, the specific resource (A01:2025, IDOR).

Patterns: [Injection](references/hardening-patterns.md#injection), [XSS](references/hardening-patterns.md#cross-site-scripting-xss), [Access control](references/hardening-patterns.md#broken-access-control).

### Authentication and sessions

- Hash passwords with bcrypt (at least 12 rounds), scrypt, or argon2. The session secret comes from the environment, never from code.
- Session cookies are `httpOnly`, `secure`, and `sameSite: 'lax'` or `'strict'` — that is the CSRF defence, since `'none'` sends the cookie on cross-site requests — with a bounded `maxAge`.

Pattern: [Authentication](references/hardening-patterns.md#broken-authentication).

### Headers, CORS, and responses

- Security headers on every response, via helmet or the framework equivalent; CSP starts at `default-src 'self'` and gets tightened, never loosened.
- CORS restricted to an explicit origin list from configuration. Never `*` together with credentials.
- Strip sensitive fields (`passwordHash`, reset tokens) before any response leaves. Error bodies stay generic; internals go to server logs only.

Patterns: [Misconfiguration](references/hardening-patterns.md#security-misconfiguration), [Sensitive data exposure](references/hardening-patterns.md#sensitive-data-exposure).

### Input validation and uploads

- Validate at the boundary against a schema: allowlisted shape, lengths, enums, formats. Reject with 422 and structured details, and let downstream code use only the parsed, typed value.
- Uploads: allowlist MIME types, cap the size, and verify content by magic bytes when it matters. The extension proves nothing.

Patterns: [Schema validation](references/hardening-patterns.md#schema-validation-at-boundaries), [File upload](references/hardening-patterns.md#file-upload-safety).

### Server-side fetches (SSRF)

Any URL the user can influence — webhooks, import-from-URL, image proxies, link previews — can be aimed at internal services. Allowlist the scheme and host, resolve **all** DNS records and reject any private or reserved address (loopback, the link-local `169.254.169.254`, private and unique-local ranges, for IPv4 and IPv6 alike), and forbid redirects. Even that leaves a DNS-rebinding TOCTOU gap; on high-risk surfaces, pin the resolved IP or put a filtering agent in front.

Pattern: [SSRF](references/hardening-patterns.md#server-side-request-forgery-ssrf).

### Destructive operations on derived paths

A delete, move, or overwrite is only as safe as the value naming its target, and trust follows who *wrote* that value: another process's command line is as attacker-controlled as a form field. A shape check proves well-formedness, not authorization. Before the call, require all three: the resolved target, symlinks resolved, sits under an **allowlisted root**; it is at least one level **below** that root; and it carries **ownership evidence read before the operation**. On refusal, log the rejected target and stop — never fall back to a broader default path.

Why the check is weaker than it reads (marker self-attestation, check/use races): [Destructive paths](references/hardening-patterns.md#destructive-operations-on-derived-paths). Worked code: `references/shared/security-checklist.md`.

### Rate limiting

Limit the API generally and auth endpoints strictly — about 10 attempts per 15 minutes. Once more than one process serves traffic, in-memory counters silently become `max × instances`, or never fire at all on serverless, so back the limiter with a shared store.

Pattern: [Rate limiting](references/hardening-patterns.md#rate-limiting).

### Secrets

Secrets come from the environment. `.env.example` is committed with placeholders; real `.env*` files and key material are gitignored; grep the staged diff before committing. **A secret that reaches a remote is compromised the moment it lands: rotate it first, then purge history.**

Pattern: [Secrets management](references/hardening-patterns.md#secrets-management).

### Dependencies and supply chain

1. **Find the installation boundary and its manager.** Use the workspace root that owns the lockfile, or an independent nested project only when it sits outside that workspace. Corroborate `packageManager` (when present), the lockfile, and CI against each other; stop on disagreement or competing lockfiles. Pin the manager version.
2. **Block dependency scripts before first execution.** Bootstrap with scripts disabled or under a documented fail-closed policy, inspect the pending script source, approve only the minimum, commit the policy, then verify with a clean frozen/immutable install. Never blanket-approve.
3. **Run the native audit against the committed lockfile before every release.** Triage critical and high findings by **reachability** — runtime, build, test, and deploy paths — and by whether a fix exists. Never apply forced remediation (`npm audit fix --force` or its equivalent) automatically, since forced fixes may cross declared dependency ranges; preview, read changelogs, and test each upgrade. Document every deferral with a reason and a review date.
4. **Audits only match known advisories.** They cannot catch a newly malicious or typosquatted package (`cross-env` versus `crossenv`). Review new dependencies, lockfile diffs, and script-policy changes together: ownership, maintenance, release age, provenance, transitive graph. Verify registry signatures where supported (`npm audit signatures`, `pnpm audit signatures`) and treat their absence as a signal to investigate, not automatic proof of compromise (A03:2025, LLM03).

Triage decision tree: [Dependency audit triage](references/hardening-patterns.md#dependency-audit-triage). Manager matrix and install-script gate: `references/shared/security-checklist.md`.

### Personal data and privacy

Hardening asks "can an attacker read it?" Privacy asks "should *we* hold it at all, and for how long?" The cheapest data to protect, breach, and comply over is data never collected, so treat personal data as a liability to minimise.

- **Classify fields as you add them** — non-personal, PII, sensitive — and handle each class accordingly. Data you cannot find is data you can neither protect nor delete on request.
- **Collect only against a stated purpose.** "Might be useful later" is latent breach scope, not a purpose. Keep PII out of telemetry; the `observability-and-instrumentation` skill makes the same point from the operations side.
- **Set retention up front, then actually delete.** Every personal-data store needs a TTL and a working deletion path covering backups, caches, search indexes, and analytics copies.
- **Support the data-subject rights your jurisdiction requires** (GDPR, CCPA, and kin): export, correct, delete. Design the schema so a user's data is findable and erasable rather than smeared irreversibly across systems.
- **Consent gates collection and third-party sharing, and is auditable.** Sending PII to an analytics, ad, or LLM vendor is sharing, and the vendor needs a data-processing agreement. Make region a configurable policy, not a hardcoded assumption.

Classification table: [Data classification](references/hardening-patterns.md#data-classification). A privacy incident starts the breach-notification clock; run the postmortem with the `debugging-and-error-recovery` skill.

### AI and LLM features

Calling an LLM — chatbots, summarizers, agents, RAG — adds a new attack surface; map it to the [OWASP Top 10 for LLM Applications (2025)](https://genai.owasp.org/llm-top-10/):

- **Model output is untrusted input** (LLM05). It never goes into `eval`, SQL, a shell, `innerHTML`, or a file path; parse it defensively, validate it against a schema, then encode it.
- **Prompts can be hijacked** (LLM01). Untrusted text in the context — a user message, a fetched page, a PDF — can carry instructions. The system prompt is not a security boundary; enforce permissions in code.
- **Keep secrets, other tenants' data, and the full system prompt out of the context window** (LLM02, LLM07). Scope tool permissions, validate every tool argument, and confirm destructive actions (LLM06). Cap tokens, request rate, and recursion depth (LLM10). Partition RAG embeddings per tenant and validate documents before indexing (LLM08).

Pattern: [LLM output handling](references/hardening-patterns.md#llm-output-handling).

## Reviewing before sign-off

Walk `references/shared/security-checklist.md`: it covers authentication, authorization, input, data protection and privacy, headers and CORS, dependencies and supply chain, AI/LLM, and error handling, plus the OWASP quick-reference tables.

## Rationalisations that do not survive contact

| Rationalisation | Reality |
|---|---|
| "This is an internal tool, security doesn't matter" | Internal tools get compromised; attackers target the weakest link. |
| "We'll add security later" | Retrofitting security is ten times harder than building it in. Add it now. |
| "No one would try to exploit this" | Automated scanners will find it. Security by obscurity is not security. |
| "The framework handles security" | Frameworks provide tools, not guarantees; you still have to use them correctly. |
| "It's just a prototype" | Prototypes become production. Security habits start on day one. |
| "Threat modeling is overkill here" | Five minutes of "how would I attack this?" prevents the design flaws no control can patch later. |
| "It's just LLM output, it's only text" | That "text" can be a SQL statement, a script tag, or a shell command. Treat it like any untrusted input. |
| "The audit passed, so the dependency is safe" | Audits match known advisories. They do not detect a newly malicious package or make unreviewed install scripts safe to execute. |
| "Collect it now, we might need it later" | Data you do not hold cannot be breached, subpoenaed, or mis-deleted. "Might need it" is breach scope, not a purpose. |
| "We'll handle deletion requests manually" | Manual erasure misses backups, caches, and analytics copies. If the schema cannot find a user's data, you cannot honour the request — design for it. |
| "Compliance is legal's problem, not ours" | Export, deletion, retention, and consent are schema and code. Legal cannot bolt them on after PII is smeared across ten systems. |

## Red flags

- User input reaching database queries, shell commands, or HTML rendering directly
- A delete, move, or overwrite whose target comes from a payload, a config value, or another process's command line, guarded only by a shape check on the path
- Secrets in source code or commit history
- API endpoints with no authentication or authorization check
- Missing CORS configuration, or wildcard (`*`) origins
- No rate limiting on authentication endpoints, or an in-memory limiter in front of more than one instance
- Stack traces or internal errors exposed to users
- Dependencies with known critical vulnerabilities, competing lockfiles at one installation boundary, non-reproducible installs, or blanket-approved scripts
- A server fetching user-supplied URLs without an allowlist (SSRF)
- LLM or model output passed into a query, the DOM, a shell, or `eval`
- Secrets, PII, or the full system prompt placed inside an LLM context window
- Personal data collected with no stated purpose, retention limit, or deletion path
- PII sent to analytics, ad, or LLM vendors with no consent or data-processing agreement
- "Delete my account" flipping a flag while the personal data lingers in stores and backups

## Verification

After implementing security-relevant code, confirm:

- [ ] The native audit has no unmitigated reachable critical/high findings; CI preserves the authoritative lockfile and blocks unreviewed dependency scripts
- [ ] No secrets in source code or git history
- [ ] All user input validated at system boundaries
- [ ] Destructive filesystem operations resolve symlinks, then verify allowlisted root, minimum depth, and ownership before running
- [ ] Authentication and authorization checked on every protected endpoint
- [ ] Security headers present in responses (check with browser DevTools)
- [ ] Error responses do not expose internal details
- [ ] Rate limiting active on auth endpoints, backed by a shared store when more than one instance serves traffic
- [ ] Server-side URL fetches validated against an allowlist (no SSRF)
- [ ] LLM/model output validated and encoded before use, if AI features are present
- [ ] Personal data classified, minimised to a stated purpose, and given a retention limit
- [ ] Deletion and export requests work end to end, including backups, caches, and analytics copies
