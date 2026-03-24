# Monorepo — Cloudflare Workers

This is a **pnpm workspace monorepo** for Cloudflare Workers projects.

## Adding a new worker

1. Create a directory under `workers/` (or at the root alongside `hello-wci/`).
2. Add a `package.json` with scripts only — no `devDependencies` (they live at the root).
3. Extend the root `tsconfig.json` via `"extends": "../tsconfig.json"` (or `"../../tsconfig.json"` for workers under `workers/`).
4. Point `wrangler.jsonc` `$schema` to the root `node_modules`: `"../node_modules/wrangler/config-schema.json"`.
5. Run `pnpm install` from the repo root.

## Installing dependencies

Always run installs from the **repo root**:

```sh
pnpm install
```

## Running commands

Target a specific workspace:

```sh
pnpm --filter hello-wci dev
pnpm --filter hello-wci deploy
pnpm --filter hello-wci test
```

Or run across all workspaces:

```sh
pnpm -r test
pnpm -r deploy
```

- Do not add `devDependencies` to individual worker `package.json` files unless they are truly worker-specific and not shared.

- `wrangler types` output (`worker-configuration.d.ts`) is per-worker and should be committed.
