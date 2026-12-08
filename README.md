# carmen-backstage-plugin-tenant-ops

Tenant Operations plugin for [Carmen Blue Backstage](https://github.com/CarmenSoftware-organization/carmen-backstage).

Works like a WordPress plugin: production Backstage installs it from a signed `.zip` uploaded on
**/backstage/plugins** (no host rebuild); for development the host mounts this repo as a git submodule.

## Install (production)

From the host checkout: bump `version` in `plugin.ts`, push this repo, then

```bash
bun run plugin:pack tenantOps     # → dist/plugins/carmen-backstage-plugin-tenant-ops-<version>.zip (signed)
```

Upload the zip on **/backstage/plugins** as a super admin, turn it on, and reload.

## Develop in the host (submodule)

```bash
git submodule add https://github.com/CarmenSoftware-organization/carmen-backstage-plugin-tenant-ops.git src/plugins/tenantOps
```

The plugin imports the host only through `@carmen/backstage-plugin-sdk` (`/ui`, `/hooks`, `/api`,
`/utils`, `/types`, …), which the host maps to its `src/sdk/` — see the host's `docs/plugin-sdk.md`.
Keep the mount path `src/plugins/tenantOps` (the host's `.gitmodules` and `bundled.ts` use it).

Then register it in the host's `src/plugins/bundled.ts` (and its `i18n` in `bundledCatalogs.ts`, if it has one).

## Routes

- `/tenant-migrations`
- `/tenant-seeds`
- `/tenant-imports`

## Feature flags

`tenant_migrations`, `tenant_seeds`, `tenant_imports` — switch at `/backstage/features` (`active` / `inactive` / `hide`).

## Build, test

This repo does not build or test on its own. Work inside the host's submodule folder and run
`bun run typecheck`, `bun run lint` and `bun run test` from the host root. Commit and push here
first, then commit the new submodule pointer in the host.

Rules for plugins: see `src/plugins/README.md` in the host.
