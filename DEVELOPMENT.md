# Development and releases

[Back to user documentation](README.md)

Use `npm ci` to install the locked dependencies. `npm run release:verify` builds
the widgets and runs shared ioBroker ESLint, unit tests and package validation.
`npm test` additionally runs the disposable ioBroker/VIS 2 browser fixture in all
eleven languages and exports its actual object structure. It does not access an
existing ioBroker installation.

CI uses the stable ioBroker js-controller 7.2.5 for this disposable fixture.
The legacy test helper otherwise selects a development controller on Node.js 24;
controller 8 development builds no longer perform the install-time setup it expects.

The shared ESLint and Prettier configuration comes from `@iobroker/eslint-config`.
ESLint is installed through the shared configuration's peer dependencies.
Dependabot checks npm and GitHub Actions monthly at staggered cron times, with
up to 15 open requests per ecosystem. npm version updates have a seven-day
cooldown; Node type major updates require deliberate review. Updates are tested
and merged manually; automatic merging is intentionally disabled.

Prepare the next changelog under `WORK IN PROGRESS` and provide all eleven news
translations in `io-package.json` under the target version. Run
`npm run release -- patch --dry --yes` to review the release plan, then
`npm run release -- patch --yes` to create the local release commit and tag.
`@alcalzone/release-script` with its ioBroker, license and manual-review plugins
synchronizes package versions, changelog and news, checks license years and asks
for a final diff review. It executes `release:verify` before committing. The configured
`noPush` default keeps publication explicit: after review, push the commit and tag.
The existing official ioBroker deployment action publishes only after CI passes.
