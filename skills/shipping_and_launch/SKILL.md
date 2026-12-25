---
name: shipping-and-launch
description: Prepare a production release safely — pre-launch checks, monitoring setup, staged rollout, and a rollback plan. Use before deploying, when asked what must be ready before shipping, or when planning how a release reaches users gradually.
---

# Releasing to Production

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

## What a good launch looks like

Deploying is the easy part. A sound launch also means you can watch what happens next, undo it quickly if it misbehaves, and say in advance what "working" means. Treat every release as something that should be incremental, observable, and reversible.

## Reach for this when

- A feature is meeting production for the first time
- Users are about to receive a substantial change
- Data or infrastructure is being migrated
- A beta or early-access programme is opening
- The deployment carries any risk at all — which is to say, always

## Before you ship: the checklist

### Code quality

- [ ] Unit, integration, and end-to-end tests all pass
- [ ] The build completes without warnings
- [ ] Linting and type checking are clean
- [ ] The change has been reviewed and approved
- [ ] No TODO that was meant to be resolved before launch remains
- [ ] No stray `console.log` debugging left in production code
- [ ] Expected failure modes have error handling

### Security

- [ ] No secrets sitting in code or version control
- [ ] The ecosystem audit (`npm audit`, `pip-audit`, `cargo audit`, …) reports nothing critical or high
- [ ] Every user-facing endpoint validates its input
- [ ] Authentication and authorization checks are in place
- [ ] Security headers (CSP, HSTS, etc.) are configured
- [ ] Authentication endpoints are rate limited
- [ ] CORS names specific origins rather than a wildcard

### Performance

- [ ] Core Web Vitals sit inside the "Good" band
- [ ] No N+1 queries on critical paths
- [ ] Images are compressed, responsively sized, and lazy-loaded where suitable
- [ ] Bundle size stays within budget
- [ ] Database queries have the indexes they need
- [ ] Static assets and repeated queries are cached

### Accessibility

- [ ] Every interactive element works from the keyboard
- [ ] A screen reader can convey the page's content and structure
- [ ] Colour contrast meets WCAG 2.1 AA (4.5:1 for text)
- [ ] Focus is managed correctly in modals and dynamic content
- [ ] Error messages describe the problem and are tied to their form fields
- [ ] axe-core / Lighthouse report no accessibility warnings

### Infrastructure

- [ ] Production environment variables are set
- [ ] Database migrations are applied, or ready to apply
- [ ] DNS and SSL are configured
- [ ] A CDN serves static assets
- [ ] Logging and error reporting are wired up
- [ ] A health-check endpoint exists and answers

### Documentation

- [ ] README reflects any new setup requirements
- [ ] API documentation is current
- [ ] Architectural decisions have ADRs
- [ ] The changelog is updated
- [ ] User-facing docs are updated where they exist

## Separate deploying from releasing, with flags

Feature flags let code land in production before users see it:

```typescript
// Feature flag check
const flags = await getFeatureFlags(userId);

if (flags.taskSharing) {
  // New feature: task sharing
  return <TaskSharingPanel task={task} />;
}

// Default: existing behavior
return null;
```

**A flag's life:**

```
1. DEPLOY with flag OFF     → code is live but inactive
2. ENABLE for team/beta     → exercise it in the real environment
3. GRADUAL ROLLOUT          → 5% → 25% → 50% → 100% of users
4. MONITOR at each stage    → errors, performance, user feedback
5. CLEAN UP                 → delete the flag and the dead path
```

**House rules for flags:**

- Each flag has a named owner and an expiry date
- Remove flags within two weeks of reaching 100%
- Never nest flags — combinations multiply exponentially
- CI tests both states, on and off

## Rolling out in stages

### The sequence

```
1. DEPLOY to staging
   └── full test suite in staging
   └── manual smoke test of the critical flows

2. DEPLOY to production (flag OFF)
   └── confirm the deploy landed (health check)
   └── confirm error monitoring shows nothing new

3. ENABLE for the team (flag ON internally)
   └── team uses it against production
   └── watch for 24 hours

4. CANARY (flag ON for 5% of users)
   └── watch error rates, latency, behaviour
   └── compare canary metrics against baseline
   └── watch for 24–48 hours
   └── advance only if every threshold below passes

5. WIDEN gradually (25% -> 50% -> 100%)
   └── same monitoring at each step
   └── can step back to the previous percentage at any time

6. FULL rollout (flag ON for everyone)
   └── monitor for a week
   └── then remove the flag
```

### Deciding whether to advance

| Metric | Advance (green) | Hold and investigate (yellow) | Roll back (red) |
|--------|-----------------|-------------------------------|-----------------|
| Error rate | Within 10% of baseline | 10–100% above baseline | >2x baseline |
| P95 latency | Within 20% of baseline | 20–50% above baseline | >50% above baseline |
| Client JS errors | No new error types | New errors in <0.1% of sessions | New errors in >0.1% of sessions |
| Business metrics | Neutral or positive | Decline <5% (may be noise) | Decline >5% |

### Roll back at once when

- The error rate more than doubles against baseline
- P95 latency climbs more than 50%
- User reports spike
- Data integrity looks compromised
- A security vulnerability surfaces

## Watching the system

### Signals worth tracking

```
Application metrics:
├── Error rate (overall and per endpoint)
├── Response time (p50, p95, p99)
├── Request volume
├── Active users
└── Key business metrics (conversion, engagement)

Infrastructure metrics:
├── CPU and memory utilisation
├── Database connection pool usage
├── Disk space
├── Network latency
└── Queue depth (if applicable)

Client metrics:
├── Core Web Vitals (LCP, INP, CLS)
├── JavaScript errors
├── API error rates as the client sees them
└── Page load time
```

### Reporting errors

```typescript
// Set up error boundary with reporting
class ErrorBoundary extends React.Component<React.PropsWithChildren> {
  state = { hasError: false };

  static getDerivedStateFromError() {
    return { hasError: true };
  }

  componentDidCatch(error: Error, info: React.ErrorInfo) {
    // Report to error tracking service
    reportError(error, {
      componentStack: info.componentStack,
      userId: getCurrentUser()?.id,
      page: window.location.pathname,
    });
  }

  render() {
    if (this.state.hasError) {
      return <ErrorFallback onRetry={() => this.setState({ hasError: false })} />;
    }
    return this.props.children;
  }
}

// Server-side error reporting
app.use((err: Error & { status?: number }, req: Request, res: Response, next: NextFunction) => {
  if (err.status && err.status >= 400 && err.status < 500) return res.status(err.status).json({ error: { code: 'CLIENT_ERROR', message: err.message } });

  reportError(err, {
    method: req.method,
    url: req.url,
    userId: req.user?.id,
  });

  // Don't expose internals to users
  res.status(500).json({
    error: { code: 'INTERNAL_ERROR', message: 'Something went wrong' },
  });
});
```

### The first hour after launch

```
1. Health endpoint returns 200
2. Error dashboard shows no new error types
3. Latency dashboard shows no regression
4. Critical user flow works when tried by hand
5. Logs are flowing and readable
6. Rollback mechanism confirmed working (dry run if possible)
```

## Let the error budget gate the release

The error budget is the share of requests or time your SLO permits to fail. Treat what remains of it as an objective gate, not a bargaining chip:

```
Budget remaining > 20%  →  ship as normal; watch closely
Budget remaining 0–20%  →  slow rollouts only; nothing high-risk
Budget exhausted        →  freeze feature work; reliability only
Budget resets           →  resume normal pace, with the recovering fix baked in
```

If a canary burns budget faster than the baseline pace, that is a **hold** signal in the thresholds table — weigh it like an elevated error rate.

## Planning the way back

Write the rollback plan before deploying, not during the incident:

```markdown
## Rollback Plan for [Feature/Release]

### Trigger Conditions
- Error rate > 2x baseline
- P95 latency > [X]ms
- User reports of [specific issue]

### Rollback Steps
1. Disable feature flag (if applicable)
   OR
1. Deploy previous version: `git revert <commit> && git push`
2. Verify rollback: health check, error monitoring
3. Communicate: notify team of rollback

### Database Considerations
- Migration [X] has a rollback: <verified command or runbook link>
- Data inserted by new feature: [preserved / cleaned up]

### Time to Rollback
- Feature flag: < 1 minute
- Redeploy previous version: < 5 minutes
- Database rollback: < 15 minutes
```

## Related material

- The project-wide Definition of Done every change must clear first: `references/shared/definition-of-done.md`
- Security checks before launch: `references/shared/security-checklist.md`
- Performance checks before launch: `references/shared/performance-checklist.md`
- Accessibility verification: `references/shared/accessibility-checklist.md`
- Alerting rules and SLO-tied thresholds: `observability-and-instrumentation`

## Excuses that do not hold up

| Excuse | Why it fails |
|---|---|
| "Staging worked, so production will" | Production data, traffic, and edge cases differ. Watch it after deploying. |
| "This change is too small for a flag" | A kill switch helps every feature; even simple changes break. |
| "Monitoring is overhead" | Without it, users become your alerting system. |
| "Monitoring can come later" | It has to exist before launch — you cannot debug what you cannot see. |
| "Rolling back admits failure" | Rolling back is responsible engineering. Leaving a broken feature up is the failure. |
| "Error rate looks fine, keep shipping" | Check the burn rate too. Spending budget faster than baseline means hold, even when single thresholds look green. |

## Warning signs

- Deploying with no rollback plan
- Production has no monitoring or error reporting
- Big-bang releases with no staging step
- Flags with no owner and no expiry
- Nobody watching the first hour after deploy
- Production configuration held in someone's memory instead of code
- "It's Friday afternoon, let's ship it"
- Error budget exhausted, yet feature work continues as usual

## Final verification

Before deploying:

- [ ] Pre-launch checklist complete, every section green
- [ ] Feature flag configured where applicable
- [ ] Rollback plan written down
- [ ] Monitoring dashboards ready
- [ ] Team told about the deployment

After deploying:

- [ ] Health check returns 200
- [ ] Error rate normal
- [ ] Latency normal
- [ ] Critical user flow works
- [ ] Logs flowing
- [ ] Rollback tested, or verified ready

For every service you ship:

- [ ] An error-budget policy exists: you know what happens below 20% remaining and at exhaustion
