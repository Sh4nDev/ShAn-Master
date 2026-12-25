---
name: turborepo
description: Set up and debug Turborepo monorepos — turbo.json, task pipelines, caching and Remote Cache, the turbo CLI, filtering, environment variables, package boundaries, repo structure, and CI.
metadata:
  opencode/autoinvoke: true
---

# Working with Turborepo

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

The authoritative Turborepo documentation travels with the installed `turbo` package, so treat this skill as a pointer rather than a source of framework guidance. The bundled docs match the installed version exactly; read those.

Begin here:

```text
node_modules/turbo/docs/README.md
```

That index lets you pick the smallest page that covers the question. Read it before touching Turborepo configuration, package scripts, or CI workflows.

When the package manager's layout is not flat, or `turbo` is a workspace link, locate the package first:

```sh
node -p "require.resolve('turbo/package.json')"
```

Then open `docs/README.md` relative to the directory that command resolves to.

If `turbo` is not installed at all, check the repo's package manager and existing version constraints before adding it. Once installed, follow its bundled docs instead of guidance written for some other release.
