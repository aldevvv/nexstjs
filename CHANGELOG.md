# Changelog

## 1.1.1 - 2026-12-19

### Fixed

- Configure pnpm build permissions for Prisma, Argon2, and Scarf in generated backends.
- Restore guided Next.js setup without resetting saved preferences.

## 1.1.0 - 2026-12-16

### Changed

- Updated all CLI dependencies to latest majors: @inquirer/prompts 10, boxen 9, chalk 6, commander 15, execa 10, figlet 1.13, fs-extra 11.4, ora 10.
- Node engine range is now ^22.22.3 || ^24.15.0 || >=26.0.0.
- Generated nexst.json now targets Node 22.
- Added the missing LICENSE file referenced by the README.
- Pinned scaffold Prisma packages to stable v7 (prisma@7, @prisma/client@7); prisma@latest currently resolves to an 8.0 RC with no matching client and no schema generation on init.

### Fixed

- Cleared all 4 advisories (1 critical, 3 high) via execa 10 (no cross-spawn) and figlet 1.13.
- Generated next.config.ts now sets turbopack.root so builds resolve loaders when a root lockfile exists.
- Scaffold subprocesses no longer inherit NODE_ENV, so npm installs devDependencies even when NODE_ENV=production.
- create-next-app now gets --disable-git to avoid a nested Git repo in frontend/.
- Non-interactive NestJS scaffolding now passes --no-interactive --skip-skills.
- Terminal links now detect Windows Terminal and Linux VTE.
- Failure cleanup now prints the folder path instead of an rm -rf command.

## 1.0.6

### Fixed

- Prevented silent hangs by using package-manager-aware remote CLI execution: npx --yes for npm and pnpm dlx for pnpm.
- Improved failure messages with command, working directory, and captured output.
- Removed stale shadcn/ui base-color initialization flow.
- Aligned dependency ranges with pnpm-lock.yaml.

### Changed

- Default mode shows upstream interactive prompts; --no-ux keeps deterministic preset mode.
- shadcn/ui runs through its remote CLI flow instead of being installed as a frontend dev dependency.
- NestJS scaffolding uses the same package-manager-aware remote CLI helper.
- Node.js requirement raised to >=20.12 (now updated in 1.1.0).

### Notes

- Generated apps use latest upstream scaffold tools; smoke-test before each npm release.
