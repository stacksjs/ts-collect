# Changelog

[Compare changes](https://github.com/stacksjs/ts-collect/compare/v0.4.3...v0.4.4)

## ✨ Features

- **types**: propagate narrow collection results ([77df8cd](https://github.com/stacksjs/ts-collect/commit/77df8cd)) _(by Chris)_

## 🐛 Bug Fixes

- implement documented collection operations ([529be74](https://github.com/stacksjs/ts-collect/commit/529be74)) _(by Chris)_
- stop lazy take when the result is complete ([c9ae03e](https://github.com/stacksjs/ts-collect/commit/c9ae03e)) _(by Chris Breuer)_
- keep Git hooks out of consumer installs ([787d14a](https://github.com/stacksjs/ts-collect/commit/787d14a)) _(by Chris Breuer)_
- **docs**: use the config keys bunpress actually has ([c52d3dc](https://github.com/stacksjs/ts-collect/commit/c52d3dc)) _(by Chris)_
- **lazy**: preserve flat-map and chunk results ([8a23d14](https://github.com/stacksjs/ts-collect/commit/8a23d14)) _(by Chris)_
- **collection**: copy readonly inputs ([f276b1f](https://github.com/stacksjs/ts-collect/commit/f276b1f)) _(by Chris)_

## 📝 Documentation

- link the community as stacksjs.com/discord ([5eff4aa](https://github.com/stacksjs/ts-collect/commit/5eff4aa)) _(by Chris)_

## ✅ Tests

- cover type-driven runtime edge cases ([3ed380d](https://github.com/stacksjs/ts-collect/commit/3ed380d)) _(by Chris)_
- **types**: cover inference edge cases ([73fe27e](https://github.com/stacksjs/ts-collect/commit/73fe27e)) _(by Chris)_
- **types**: lock narrow collection inference ([a68cb40](https://github.com/stacksjs/ts-collect/commit/a68cb40)) _(by Chris)_

## 💚 Continuous Integration

- name the Pantry publish token PANTRY_TOKEN ([dc31cae](https://github.com/stacksjs/ts-collect/commit/dc31cae)) _(by Chris)_
- smoke-test the built dist before publishing ([750c4cd](https://github.com/stacksjs/ts-collect/commit/750c4cd)) _(by glennmichael123)_

## 🔧 Chores

- run bun-git-hooks and @stacksjs/logsmith, not the unrelated npm 'git-hooks' and 'logsmith' ([8ce9786](https://github.com/stacksjs/ts-collect/commit/8ce9786)) _(by Chris)_
- release through @stacksjs/bumpx, not the unrelated npm 'bumpx' ([0728653](https://github.com/stacksjs/ts-collect/commit/0728653)) _(by Chris)_
- **deps**: update shivammathur/setup-php action to v2.37.1 [security] (#1050) ([7d28f10](https://github.com/stacksjs/ts-collect/commit/7d28f10)) _(by [renovate[bot]](https://github.com/renovate[bot]))_ ([#1050](https://github.com/stacksjs/ts-collect/issues/1050))

## Contributors

- _Chris_
- _Chris Breuer_
- _[renovate[bot]](https://github.com/renovate[bot])_
- _glennmichael123_

[Compare changes](https://github.com/stacksjs/ts-collect/compare/v0.4.2...v0.4.3)

## 🐛 Bug Fixes

- **pkg**: drop sideEffects:false, it broke the bundle ([a1e4f94](https://github.com/stacksjs/ts-collect/commit/a1e4f94)) _(by Chris <chrisbreuer93@gmail.com>)_

## 🧹 Chores

- release v0.4.3 ([7cd4134](https://github.com/stacksjs/ts-collect/commit/7cd4134)) _(by Chris <chrisbreuer93@gmail.com>)_
- **deps**: declare bun ^1.3.14 in deps.yaml ([b27b751](https://github.com/stacksjs/ts-collect/commit/b27b751)) _(by Chris <chrisbreuer93@gmail.com>)_

## Contributors

- _Chris <chrisbreuer93@gmail.com>_

[Compare changes](https://github.com/stacksjs/ts-collect/compare/v0.4.1...v0.4.2)

## 🧹 Chores

- release v0.4.2 ([9aba74c](https://github.com/stacksjs/ts-collect/commit/9aba74c)) _(by Chris <chrisbreuer93@gmail.com>)_
- add release:patch script ([517cde4](https://github.com/stacksjs/ts-collect/commit/517cde4)) _(by Chris <chrisbreuer93@gmail.com>)_

## Contributors

- _Chris <chrisbreuer93@gmail.com>_

[Compare changes](https://github.com/stacksjs/ts-collect/compare/v0.4.0...v0.4.1)

## 🚀 Features

- **ci**: add `publish-commit` workflow ([ce68420](https://github.com/stacksjs/ts-collect/commit/ce68420)) _(by Chris <chrisbreuer93@gmail.com>)_

## 🐛 Bug Fixes

- **scripts**: stop double-generating CHANGELOG on release ([3719771](https://github.com/stacksjs/ts-collect/commit/3719771)) _(by Glenn Michael Torregosa <gtorregosa@gmail.com>)_
- add setup-bun to publish-commit job ([edc16cd](https://github.com/stacksjs/ts-collect/commit/edc16cd)) _(by glennmichael123 <gtorregosa@gmail.com>)_
- avoid pickier false positive reversed-link detection in code blocks ([f5d96b1](https://github.com/stacksjs/ts-collect/commit/f5d96b1)) _(by glennmichael123 <gtorregosa@gmail.com>)_
- add type assertion for elastic.body in tests ([4107185](https://github.com/stacksjs/ts-collect/commit/4107185)) _(by glennmichael123 <gtorregosa@gmail.com>)_

## 📚 Documentation

- improve sponsors ([df9ea93](https://github.com/stacksjs/ts-collect/commit/df9ea93)) _(by cab-mikee <mike.cabz32@gmail.com>)_
- add initial API Reference page ([b302ece](https://github.com/stacksjs/ts-collect/commit/b302ece)) _(by Chris <chrisbreuer93@gmail.com>)_
- add new sections to sidebar ([00759c5](https://github.com/stacksjs/ts-collect/commit/00759c5)) _(by Chris <chrisbreuer93@gmail.com>)_
- adjust stacks link ([564561c](https://github.com/stacksjs/ts-collect/commit/564561c)) _(by Chris <chrisbreuer93@gmail.com>)_
- add year 2025 ([ae3e78f](https://github.com/stacksjs/ts-collect/commit/ae3e78f)) _(by Chris <chrisbreuer93@gmail.com>)_
- add last updated info ([19ca967](https://github.com/stacksjs/ts-collect/commit/19ca967)) _(by Chris <chrisbreuer93@gmail.com>)_
- add search ([6591d5a](https://github.com/stacksjs/ts-collect/commit/6591d5a)) _(by Chris <chrisbreuer93@gmail.com>)_
- add sidebar groups ([02d2699](https://github.com/stacksjs/ts-collect/commit/02d2699)) _(by Chris <chrisbreuer93@gmail.com>)_
- add additional APIs ([1b5b59d](https://github.com/stacksjs/ts-collect/commit/1b5b59d)) _(by Chris <chrisbreuer93@gmail.com>)_
- update showcase page ([1aed6fc](https://github.com/stacksjs/ts-collect/commit/1aed6fc)) _(by Chris <chrisbreuer93@gmail.com>)_
- adjust methods ([1c5c827](https://github.com/stacksjs/ts-collect/commit/1c5c827)) _(by Chris <chrisbreuer93@gmail.com>)_
- more APIs ([57d5925](https://github.com/stacksjs/ts-collect/commit/57d5925)) _(by cab-mikee <mike.cabz32@gmail.com>)_
- fix build issue ([5e285e1](https://github.com/stacksjs/ts-collect/commit/5e285e1)) _(by cab-mikee <mike.cabz32@gmail.com>)_
- add additional APIs ([f466767](https://github.com/stacksjs/ts-collect/commit/f466767)) _(by cab-mikee <mike.cabz32@gmail.com>)_
- add additional APIs ([3f98cfc](https://github.com/stacksjs/ts-collect/commit/3f98cfc)) _(by Chris <chrisbreuer93@gmail.com>)_
- italicize api methods ([017cd38](https://github.com/stacksjs/ts-collect/commit/017cd38)) _(by Chris <chrisbreuer93@gmail.com>)_
- more api docs ([e7b16fc](https://github.com/stacksjs/ts-collect/commit/e7b16fc)) _(by cab-mikee <mike.cabz32@gmail.com>)_
- cover more APIs ([e2fc736](https://github.com/stacksjs/ts-collect/commit/e2fc736)) _(by cab-mikee <mike.cabz32@gmail.com>)_
- adjust meta tags ([f3854a6](https://github.com/stacksjs/ts-collect/commit/f3854a6)) _(by Chris <chrisbreuer93@gmail.com>)_
- add features to index.md ([87f1a2b](https://github.com/stacksjs/ts-collect/commit/87f1a2b)) _(by Chris <chrisbreuer93@gmail.com>)_
- adjust link ([d35f0ab](https://github.com/stacksjs/ts-collect/commit/d35f0ab)) _(by Chris <chrisbreuer93@gmail.com>)_
- italicize ([e0716ff](https://github.com/stacksjs/ts-collect/commit/e0716ff)) _(by Chris <chrisbreuer93@gmail.com>)_
- adjust title ([5584e3c](https://github.com/stacksjs/ts-collect/commit/5584e3c)) _(by Chris <chrisbreuer93@gmail.com>)_
- add new APIs ([278783a](https://github.com/stacksjs/ts-collect/commit/278783a)) _(by Chris <chrisbreuer93@gmail.com>)_
- cover several APIs ([edbe275](https://github.com/stacksjs/ts-collect/commit/edbe275)) _(by Chris <chrisbreuer93@gmail.com>)_
- add additional apis ([95f84df](https://github.com/stacksjs/ts-collect/commit/95f84df)) _(by Chris <chrisbreuer93@gmail.com>)_
- adjust intro ([7d181bc](https://github.com/stacksjs/ts-collect/commit/7d181bc)) _(by Chris <chrisbreuer93@gmail.com>)_
- cover more apis ([b10b95c](https://github.com/stacksjs/ts-collect/commit/b10b95c)) _(by Chris <chrisbreuer93@gmail.com>)_
- adjust code theme ([47c4145](https://github.com/stacksjs/ts-collect/commit/47c4145)) _(by Chris <chrisbreuer93@gmail.com>)_
- add several pages ([9de963c](https://github.com/stacksjs/ts-collect/commit/9de963c)) _(by Chris <chrisbreuer93@gmail.com>)_
- adjust keywords ([139ca4f](https://github.com/stacksjs/ts-collect/commit/139ca4f)) _(by Chris <chrisbreuer93@gmail.com>)_
- adjust install section ([f5b1fd7](https://github.com/stacksjs/ts-collect/commit/f5b1fd7)) _(by Chris <chrisbreuer93@gmail.com>)_
- add period to tagline ([0bc7661](https://github.com/stacksjs/ts-collect/commit/0bc7661)) _(by Chris <chrisbreuer93@gmail.com>)_
- adjust intro slightly ([cab9c87](https://github.com/stacksjs/ts-collect/commit/cab9c87)) _(by Chris <chrisbreuer93@gmail.com>)_
- config changes ([ae54326](https://github.com/stacksjs/ts-collect/commit/ae54326)) _(by cab-mikee <mike.cabz32@gmail.com>)_
- added more docs context ([e76bc99](https://github.com/stacksjs/ts-collect/commit/e76bc99)) _(by cab-mikee <mike.cabz32@gmail.com>)_
- enhance content docs ([9aa7802](https://github.com/stacksjs/ts-collect/commit/9aa7802)) _(by cab-mikee <mike.cabz32@gmail.com>)_
- enhance docs content ([f28ad47](https://github.com/stacksjs/ts-collect/commit/f28ad47)) _(by cab-mikee <mike.cabz32@gmail.com>)_
- enhance install and usage docs ([b97238a](https://github.com/stacksjs/ts-collect/commit/b97238a)) _(by cab-mikee <mike.cabz32@gmail.com>)_
- add analytics ([084061c](https://github.com/stacksjs/ts-collect/commit/084061c)) _(by Chris <chrisbreuer93@gmail.com>)_

## 🤖 Continuous Integration

- drop redundant setup-bun (pantry installs bun via deps.yaml) ([84070c2](https://github.com/stacksjs/ts-collect/commit/84070c2)) _(by glennmichael123 <gtorregosa@gmail.com>)_

## 🧹 Chores

- release v0.4.1 ([12c8093](https://github.com/stacksjs/ts-collect/commit/12c8093)) _(by Chris <chrisbreuer93@gmail.com>)_
- **pkg**: add sideEffects:false for bundler tree-shaking (publint) ([3d06f9e](https://github.com/stacksjs/ts-collect/commit/3d06f9e)) _(by Chris <chrisbreuer93@gmail.com>)_
- upgrade to TypeScript 7 ([488feb2](https://github.com/stacksjs/ts-collect/commit/488feb2)) _(by Chris <chrisbreuer93@gmail.com>)_
- **deps**: refresh bun.lock to pick up pickier 0.1.37 ([784db61](https://github.com/stacksjs/ts-collect/commit/784db61)) _(by glennmichael123 <gtorregosa@gmail.com>)_
- **deps**: refresh bun.lock to pick up pickier 0.1.35 ([6090c41](https://github.com/stacksjs/ts-collect/commit/6090c41)) _(by glennmichael123 <gtorregosa@gmail.com>)_
- **deps**: refresh bun.lock to pick up pickier 0.1.33 ([b86281e](https://github.com/stacksjs/ts-collect/commit/b86281e)) _(by glennmichael123 <gtorregosa@gmail.com>)_
- **deps**: refresh bun.lock to pick up @stacksjs/logsmith 0.2.3 ([87562fe](https://github.com/stacksjs/ts-collect/commit/87562fe)) _(by glennmichael123 <gtorregosa@gmail.com>)_
- **deps**: refresh bun.lock to pick up buddy-bot 0.9.20 ([3402c81](https://github.com/stacksjs/ts-collect/commit/3402c81)) _(by glennmichael123 <gtorregosa@gmail.com>)_
- **deps**: bump better-dx to ^0.2.15 ([77abac1](https://github.com/stacksjs/ts-collect/commit/77abac1)) _(by glennmichael123 <gtorregosa@gmail.com>)_
- **ci**: bump actions/checkout to v6, actions/cache to v5 ([4e195be](https://github.com/stacksjs/ts-collect/commit/4e195be)) _(by glennmichael123 <gtorregosa@gmail.com>)_
- refresh bun.lock to pick up bun-plugin-dtsx@0.9.18 ([137ba33](https://github.com/stacksjs/ts-collect/commit/137ba33)) _(by glennmichael123 <gtorregosa@gmail.com>)_
- refresh bun.lock and apply pickier --fix ([0f4f1ec](https://github.com/stacksjs/ts-collect/commit/0f4f1ec)) _(by glennmichael123 <gtorregosa@gmail.com>)_
- refresh bun.lock ([ac0ec29](https://github.com/stacksjs/ts-collect/commit/ac0ec29)) _(by glennmichael123 <gtorregosa@gmail.com>)_
- refresh bun.lock to pick up latest pickier ([33ef423](https://github.com/stacksjs/ts-collect/commit/33ef423)) _(by glennmichael123 <gtorregosa@gmail.com>)_
- fresh install to pick up dtsx 0.9.14 and bunfig 0.15.9 ([f406638](https://github.com/stacksjs/ts-collect/commit/f406638)) _(by glennmichael123 <gtorregosa@gmail.com>)_
- fix lint errors ([71564b5](https://github.com/stacksjs/ts-collect/commit/71564b5)) _(by glennmichael123 <gtorregosa@gmail.com>)_
- fix lint errors ([d3f9e9f](https://github.com/stacksjs/ts-collect/commit/d3f9e9f)) _(by glennmichael123 <gtorregosa@gmail.com>)_
- fresh install to pick up pickier 0.1.21 ([d7c2fa5](https://github.com/stacksjs/ts-collect/commit/d7c2fa5)) _(by glennmichael123 <gtorregosa@gmail.com>)_
- auto-fix lint errors ([fd5b2db](https://github.com/stacksjs/ts-collect/commit/fd5b2db)) _(by glennmichael123 <gtorregosa@gmail.com>)_
- include md in pickier lint extensions ([43a3c03](https://github.com/stacksjs/ts-collect/commit/43a3c03)) _(by glennmichael123 <gtorregosa@gmail.com>)_
- repo cleanup and modernization ([b5a025d](https://github.com/stacksjs/ts-collect/commit/b5a025d)) _(by glennmichael123 <gtorregosa@gmail.com>)_
- use Pantry action for publish-commit and add job dependencies ([47ea07d](https://github.com/stacksjs/ts-collect/commit/47ea07d)) _(by Chris <chrisbreuer93@gmail.com>)_
- remove file ignores from pickier config ([74c5710](https://github.com/stacksjs/ts-collect/commit/74c5710)) _(by glennmichael123 <gtorregosa@gmail.com>)_
- add CLAUDE.md and CHANGELOG.md to pickier ignores ([20f2d20](https://github.com/stacksjs/ts-collect/commit/20f2d20)) _(by glennmichael123 <gtorregosa@gmail.com>)_
- remove .pickierignore ([6df8f6b](https://github.com/stacksjs/ts-collect/commit/6df8f6b)) _(by glennmichael123 <gtorregosa@gmail.com>)_
- update better-dx to ^0.2.7 ([673881a](https://github.com/stacksjs/ts-collect/commit/673881a)) _(by glennmichael123 <gtorregosa@gmail.com>)_
- enrich CLAUDE.md with detailed project context from README ([34274b4](https://github.com/stacksjs/ts-collect/commit/34274b4)) _(by glennmichael123 <gtorregosa@gmail.com>)_
- update CLAUDE.md with project context and crosswind details ([42f7e78](https://github.com/stacksjs/ts-collect/commit/42f7e78)) _(by glennmichael123 <gtorregosa@gmail.com>)_
- add proper claude code guidelines ([86af365](https://github.com/stacksjs/ts-collect/commit/86af365)) _(by glennmichael123 <gtorregosa@gmail.com>)_
- use pantry monorepo action instead of pantry-setup ([b50d9cb](https://github.com/stacksjs/ts-collect/commit/b50d9cb)) _(by glennmichael123 <gtorregosa@gmail.com>)_
- ignore claude config in linter ([be4fb04](https://github.com/stacksjs/ts-collect/commit/be4fb04)) _(by glennmichael123 <gtorregosa@gmail.com>)_
- add claude code guidelines ([0ec916b](https://github.com/stacksjs/ts-collect/commit/0ec916b)) _(by glennmichael123 <gtorregosa@gmail.com>)_
- fix lint errors ([a6a4cef](https://github.com/stacksjs/ts-collect/commit/a6a4cef)) _(by glennmichael123 <gtorregosa@gmail.com>)_
- update CI action versions ([f3a3001](https://github.com/stacksjs/ts-collect/commit/f3a3001)) _(by glennmichael123 <gtorregosa@gmail.com>)_
- wip ([35c1026](https://github.com/stacksjs/ts-collect/commit/35c1026)) _(by Chris <chrisbreuer93@gmail.com>)_
- wip ([bd15238](https://github.com/stacksjs/ts-collect/commit/bd15238)) _(by Chris <chrisbreuer93@gmail.com>)_
- wip ([e6b4fd3](https://github.com/stacksjs/ts-collect/commit/e6b4fd3)) _(by Chris <chrisbreuer93@gmail.com>)_
- wip ([22d8141](https://github.com/stacksjs/ts-collect/commit/22d8141)) _(by Chris <chrisbreuer93@gmail.com>)_
- wip ([b5ffe80](https://github.com/stacksjs/ts-collect/commit/b5ffe80)) _(by glennmichael123 <gtorregosa@gmail.com>)_
- wip ([6b2add8](https://github.com/stacksjs/ts-collect/commit/6b2add8)) _(by glennmichael123 <gtorregosa@gmail.com>)_
- wip ([75f0cb1](https://github.com/stacksjs/ts-collect/commit/75f0cb1)) _(by glennmichael123 <gtorregosa@gmail.com>)_
- wip ([9f47b60](https://github.com/stacksjs/ts-collect/commit/9f47b60)) _(by glennmichael123 <gtorregosa@gmail.com>)_
- wip ([c7ee5e3](https://github.com/stacksjs/ts-collect/commit/c7ee5e3)) _(by glennmichael123 <gtorregosa@gmail.com>)_
- wip ([8bca5ed](https://github.com/stacksjs/ts-collect/commit/8bca5ed)) _(by glennmichael123 <gtorregosa@gmail.com>)_
- wip ([01cc6bc](https://github.com/stacksjs/ts-collect/commit/01cc6bc)) _(by glennmichael123 <gtorregosa@gmail.com>)_
- wip ([e6672f5](https://github.com/stacksjs/ts-collect/commit/e6672f5)) _(by glennmichael123 <gtorregosa@gmail.com>)_
- wip ([6fef501](https://github.com/stacksjs/ts-collect/commit/6fef501)) _(by glennmichael123 <gtorregosa@gmail.com>)_
- wip ([6e912a9](https://github.com/stacksjs/ts-collect/commit/6e912a9)) _(by glennmichael123 <gtorregosa@gmail.com>)_
- wip (#10) ([2e86211](https://github.com/stacksjs/ts-collect/commit/2e86211)) _(by Chris <chrisbreuer93@gmail.com>)_ ([#10](https://github.com/stacksjs/ts-collect/issues/10), [#10](https://github.com/stacksjs/ts-collect/issues/10))
- wip ([bddd6a5](https://github.com/stacksjs/ts-collect/commit/bddd6a5)) _(by glennmichael123 <gtorregosa@gmail.com>)_
- wip ([a3be833](https://github.com/stacksjs/ts-collect/commit/a3be833)) _(by glennmichael123 <gtorregosa@gmail.com>)_
- wip ([aa8412e](https://github.com/stacksjs/ts-collect/commit/aa8412e)) _(by glennmichael123 <gtorregosa@gmail.com>)_
- wip ([cf165a2](https://github.com/stacksjs/ts-collect/commit/cf165a2)) _(by glennmichael123 <gtorregosa@gmail.com>)_
- wip ([e7da172](https://github.com/stacksjs/ts-collect/commit/e7da172)) _(by glennmichael123 <gtorregosa@gmail.com>)_
- wip ([092923b](https://github.com/stacksjs/ts-collect/commit/092923b)) _(by glennmichael123 <gtorregosa@gmail.com>)_
- wip ([6236de4](https://github.com/stacksjs/ts-collect/commit/6236de4)) _(by glennmichael123 <gtorregosa@gmail.com>)_
- wip ([c7b7d9b](https://github.com/stacksjs/ts-collect/commit/c7b7d9b)) _(by glennmichael123 <gtorregosa@gmail.com>)_
- wip ([36269c9](https://github.com/stacksjs/ts-collect/commit/36269c9)) _(by glennmichael123 <gtorregosa@gmail.com>)_
- wip ([5541929](https://github.com/stacksjs/ts-collect/commit/5541929)) _(by glennmichael123 <gtorregosa@gmail.com>)_
- wip ([a396214](https://github.com/stacksjs/ts-collect/commit/a396214)) _(by glennmichael123 <gtorregosa@gmail.com>)_
- **deps**: update actions/checkout action to v5 (#24) ([05fe31f](https://github.com/stacksjs/ts-collect/commit/05fe31f)) _(by [renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>](https://github.com/renovate[bot]))_ ([#24](https://github.com/stacksjs/ts-collect/issues/24), [#24](https://github.com/stacksjs/ts-collect/issues/24))
- **deps**: update dependency @stacksjs/docs to 0.70.23 (#25) ([2441211](https://github.com/stacksjs/ts-collect/commit/2441211)) _(by Chris <chrisbreuer93@gmail.com>)_ ([#25](https://github.com/stacksjs/ts-collect/issues/25), [#25](https://github.com/stacksjs/ts-collect/issues/25))
- **deps**: update dependency @stacksjs/eslint-config to 4.14.0-beta.3 (#26) ([6b158e5](https://github.com/stacksjs/ts-collect/commit/6b158e5)) _(by Chris <chrisbreuer93@gmail.com>)_ ([#26](https://github.com/stacksjs/ts-collect/issues/26), [#26](https://github.com/stacksjs/ts-collect/issues/26))
- **deps**: update dependency actions/checkout to v5.0.0 (#27) ([8a26021](https://github.com/stacksjs/ts-collect/commit/8a26021)) _(by Chris <chrisbreuer93@gmail.com>)_ ([#27](https://github.com/stacksjs/ts-collect/issues/27), [#27](https://github.com/stacksjs/ts-collect/issues/27))
- **deps**: update all non-major dependencies (#35) ([665cdfe](https://github.com/stacksjs/ts-collect/commit/665cdfe)) _(by Chris <chrisbreuer93@gmail.com>)_ ([#35](https://github.com/stacksjs/ts-collect/issues/35), [#35](https://github.com/stacksjs/ts-collect/issues/35))
- **deps**: update dependency buddy-bot to 0.9.7 (#32) ([038173f](https://github.com/stacksjs/ts-collect/commit/038173f)) _(by Chris <chrisbreuer93@gmail.com>)_ ([#32](https://github.com/stacksjs/ts-collect/issues/32), [#32](https://github.com/stacksjs/ts-collect/issues/32))
- add clarity ([5acb07a](https://github.com/stacksjs/ts-collect/commit/5acb07a)) _(by cab-mikee <mike.cabz32@gmail.com>)_
- update tooling ([2d05fb6](https://github.com/stacksjs/ts-collect/commit/2d05fb6)) _(by Adelino Ngomacha <adelinob335@gmail.com>)_
- add stargazers and sponsor ([a05bcdf](https://github.com/stacksjs/ts-collect/commit/a05bcdf)) _(by cab-mikee <mike.cabz32@gmail.com>)_
- **deps**: update dependency unocss to v66 (#22) ([84cdef2](https://github.com/stacksjs/ts-collect/commit/84cdef2)) _(by [renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>](https://github.com/renovate[bot]))_ ([#22](https://github.com/stacksjs/ts-collect/issues/22), [#22](https://github.com/stacksjs/ts-collect/issues/22))
- enhance postcard ([1dceddb](https://github.com/stacksjs/ts-collect/commit/1dceddb)) _(by cab-mikee <mike.cabz32@gmail.com>)_
- add stackjs/docs ([169b99d](https://github.com/stacksjs/ts-collect/commit/169b99d)) _(by cab-mikee <mike.cabz32@gmail.com>)_
- add cursor rules ([c0fca1f](https://github.com/stacksjs/ts-collect/commit/c0fca1f)) _(by cab-mikee <mike.cabz32@gmail.com>)_
- **deps**: update all non-major dependencies (#19) ([ce32b47](https://github.com/stacksjs/ts-collect/commit/ce32b47)) _(by [renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>](https://github.com/renovate[bot]))_ ([#19](https://github.com/stacksjs/ts-collect/issues/19), [#19](https://github.com/stacksjs/ts-collect/issues/19))
- enhance funding ([c327734](https://github.com/stacksjs/ts-collect/commit/c327734)) _(by cab-mikee <mike.cabz32@gmail.com>)_
- enhance sponsor ([87f9360](https://github.com/stacksjs/ts-collect/commit/87f9360)) _(by cab-mikee <mike.cabz32@gmail.com>)_
- add github funding info ([dd7166d](https://github.com/stacksjs/ts-collect/commit/dd7166d)) _(by Chris <chrisbreuer93@gmail.com>)_
- update deps ([f98aded](https://github.com/stacksjs/ts-collect/commit/f98aded)) _(by Chris <chrisbreuer93@gmail.com>)_
- update meta info ([3915078](https://github.com/stacksjs/ts-collect/commit/3915078)) _(by Chris <chrisbreuer93@gmail.com>)_
- **deps**: update all non-major dependencies (#16) ([c5f8a20](https://github.com/stacksjs/ts-collect/commit/c5f8a20)) _(by [renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>](https://github.com/renovate[bot]))_ ([#16](https://github.com/stacksjs/ts-collect/issues/16), [#16](https://github.com/stacksjs/ts-collect/issues/16))
- **deps**: update dependency @shikijs/vitepress-twoslash to v2 (#17) ([7b51448](https://github.com/stacksjs/ts-collect/commit/7b51448)) _(by [renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>](https://github.com/renovate[bot]))_ ([#17](https://github.com/stacksjs/ts-collect/issues/17), [#17](https://github.com/stacksjs/ts-collect/issues/17))
- **deps**: update dependency bumpp to v10 (#18) ([c9321d1](https://github.com/stacksjs/ts-collect/commit/c9321d1)) _(by [renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>](https://github.com/renovate[bot]))_ ([#18](https://github.com/stacksjs/ts-collect/issues/18), [#18](https://github.com/stacksjs/ts-collect/issues/18))
- **deps**: update all non-major dependencies (#15) ([5f5f32b](https://github.com/stacksjs/ts-collect/commit/5f5f32b)) _(by [renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>](https://github.com/renovate[bot]))_ ([#15](https://github.com/stacksjs/ts-collect/issues/15), [#15](https://github.com/stacksjs/ts-collect/issues/15))
- improve sponsor.md ([c99c2e0](https://github.com/stacksjs/ts-collect/commit/c99c2e0)) _(by cab-mikee <mike.cabz32@gmail.com>)_
- **deps**: update all non-major dependencies (#11) ([3d83f8b](https://github.com/stacksjs/ts-collect/commit/3d83f8b)) _(by [renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>](https://github.com/renovate[bot]))_ ([#11](https://github.com/stacksjs/ts-collect/issues/11), [#11](https://github.com/stacksjs/ts-collect/issues/11))
- **deps**: update dependency unplugin-icons to v22 (#12) ([612e4f3](https://github.com/stacksjs/ts-collect/commit/612e4f3)) _(by [renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>](https://github.com/renovate[bot]))_ ([#12](https://github.com/stacksjs/ts-collect/issues/12), [#12](https://github.com/stacksjs/ts-collect/issues/12))
- **deps**: update dependency unplugin-vue-components to v28 (#13) ([4771910](https://github.com/stacksjs/ts-collect/commit/4771910)) _(by [renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>](https://github.com/renovate[bot]))_ ([#13](https://github.com/stacksjs/ts-collect/issues/13), [#13](https://github.com/stacksjs/ts-collect/issues/13))
- **deps**: update dependency unocss to v65 (#14) ([f7cf7cf](https://github.com/stacksjs/ts-collect/commit/f7cf7cf)) _(by [renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>](https://github.com/renovate[bot]))_ ([#14](https://github.com/stacksjs/ts-collect/issues/14), [#14](https://github.com/stacksjs/ts-collect/issues/14))
- **deps**: update all non-major dependencies (#9) ([641e817](https://github.com/stacksjs/ts-collect/commit/641e817)) _(by [renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>](https://github.com/renovate[bot]))_ ([#9](https://github.com/stacksjs/ts-collect/issues/9), [#9](https://github.com/stacksjs/ts-collect/issues/9))
- update renovate config ([a5a5786](https://github.com/stacksjs/ts-collect/commit/a5a5786)) _(by Chris <chrisbreuer93@gmail.com>)_
- adjust wording ([9dc2cfd](https://github.com/stacksjs/ts-collect/commit/9dc2cfd)) _(by Chris <chrisbreuer93@gmail.com>)_
- adjust links ([6a07273](https://github.com/stacksjs/ts-collect/commit/6a07273)) _(by Chris <chrisbreuer93@gmail.com>)_
- remove note in docs ([48b992e](https://github.com/stacksjs/ts-collect/commit/48b992e)) _(by Chris <chrisbreuer93@gmail.com>)_
- adjust wording ([57c2262](https://github.com/stacksjs/ts-collect/commit/57c2262)) _(by Chris <chrisbreuer93@gmail.com>)_
- adjust section heading ([0aa5b78](https://github.com/stacksjs/ts-collect/commit/0aa5b78)) _(by Chris <chrisbreuer93@gmail.com>)_
- remove section heading ([9e742b3](https://github.com/stacksjs/ts-collect/commit/9e742b3)) _(by Chris <chrisbreuer93@gmail.com>)_
- add Collections API sections ([3657cbd](https://github.com/stacksjs/ts-collect/commit/3657cbd)) _(by Chris <chrisbreuer93@gmail.com>)_
- ignore linter in `docs/api/**/*.md` ([ee920db](https://github.com/stacksjs/ts-collect/commit/ee920db)) _(by Chris <chrisbreuer93@gmail.com>)_
- adjust meta tags ([256a0a9](https://github.com/stacksjs/ts-collect/commit/256a0a9)) _(by Chris <chrisbreuer93@gmail.com>)_
- add links to intro ([ae6a06f](https://github.com/stacksjs/ts-collect/commit/ae6a06f)) _(by Chris <chrisbreuer93@gmail.com>)_
- several minor additions ([f286eaf](https://github.com/stacksjs/ts-collect/commit/f286eaf)) _(by Chris <chrisbreuer93@gmail.com>)_
- revert unconfig ([a0977fa](https://github.com/stacksjs/ts-collect/commit/a0977fa)) _(by cab-mikee <mike.cabz32@gmail.com>)_
- **deps**: update all non-major dependencies ([605ec66](https://github.com/stacksjs/ts-collect/commit/605ec66)) _(by [renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>](https://github.com/renovate[bot]))_
- several minor adjustments ([5af1144](https://github.com/stacksjs/ts-collect/commit/5af1144)) _(by Chris <chrisbreuer93@gmail.com>)_
- **deps**: update all non-major dependencies (#7) ([87dbe63](https://github.com/stacksjs/ts-collect/commit/87dbe63)) _(by [renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>](https://github.com/renovate[bot]))_ ([#7](https://github.com/stacksjs/ts-collect/issues/7), [#7](https://github.com/stacksjs/ts-collect/issues/7))
- enhance team description ([0af2e9a](https://github.com/stacksjs/ts-collect/commit/0af2e9a)) _(by cab-mikee <mike.cabz32@gmail.com>)_
- enhance css ([7cafd19](https://github.com/stacksjs/ts-collect/commit/7cafd19)) _(by cab-mikee <mike.cabz32@gmail.com>)_
- enhance team css ([92d1251](https://github.com/stacksjs/ts-collect/commit/92d1251)) _(by cab-mikee <mike.cabz32@gmail.com>)_
- enhance docs ([bd0c9e2](https://github.com/stacksjs/ts-collect/commit/bd0c9e2)) _(by cab-mikee <mike.cabz32@gmail.com>)_
- **deps**: update dependency bumpp to ^9.9.1 (#6) ([ed290e0](https://github.com/stacksjs/ts-collect/commit/ed290e0)) _(by [renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>](https://github.com/renovate[bot]))_ ([#6](https://github.com/stacksjs/ts-collect/issues/6), [#6](https://github.com/stacksjs/ts-collect/issues/6))
- **deps**: update dependency lint-staged to ^15.2.11 (#5) ([971c12c](https://github.com/stacksjs/ts-collect/commit/971c12c)) _(by [renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>](https://github.com/renovate[bot]))_ ([#5](https://github.com/stacksjs/ts-collect/issues/5), [#5](https://github.com/stacksjs/ts-collect/issues/5))
- improve calculateFuzzyScore ([9835df1](https://github.com/stacksjs/ts-collect/commit/9835df1)) _(by Chris <chrisbreuer93@gmail.com>)_
- test calculateFuzzyScore logic ([4644e75](https://github.com/stacksjs/ts-collect/commit/4644e75)) _(by Chris <chrisbreuer93@gmail.com>)_
- adjust cover ([bc42951](https://github.com/stacksjs/ts-collect/commit/bc42951)) _(by Chris <chrisbreuer93@gmail.com>)_
- add docs theme ([79b557a](https://github.com/stacksjs/ts-collect/commit/79b557a)) _(by Chris <chrisbreuer93@gmail.com>)_
- **deps**: update dependency bumpp to ^9.9.0 (#4) ([aba6435](https://github.com/stacksjs/ts-collect/commit/aba6435)) _(by [renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>](https://github.com/renovate[bot]))_ ([#4](https://github.com/stacksjs/ts-collect/issues/4), [#4](https://github.com/stacksjs/ts-collect/issues/4))
- adjust scripts and docs ([1fb0760](https://github.com/stacksjs/ts-collect/commit/1fb0760)) _(by Chris <chrisbreuer93@gmail.com>)_
- initial docs ([586d29e](https://github.com/stacksjs/ts-collect/commit/586d29e)) _(by Chris <chrisbreuer93@gmail.com>)_
- add standard deviation tests ([4a6c8cb](https://github.com/stacksjs/ts-collect/commit/4a6c8cb)) _(by Chris <chrisbreuer93@gmail.com>)_

## ⏪ Reverts

- keep staged-lint kebab + bunx gitlint shorthand ([1afc9e5](https://github.com/stacksjs/ts-collect/commit/1afc9e5)) _(by glennmichael123 <gtorregosa@gmail.com>)_

## 📄 Miscellaneous

- Merge pull request #34 from stacksjs/buddy-bot/update-non-major-updates-1757311753402 ([4254177](https://github.com/stacksjs/ts-collect/commit/4254177)) _(by Chris <chrisbreuer93@gmail.com>)_ ([#34](https://github.com/stacksjs/ts-collect/issues/34), [#34](https://github.com/stacksjs/ts-collect/issues/34))
- Merge pull request #8 from stacksjs/renovate/all-minor-patch ([f5b9319](https://github.com/stacksjs/ts-collect/commit/f5b9319)) _(by Michael Vincent Caballero <mike.cabz32@gmail.com>)_ ([#8](https://github.com/stacksjs/ts-collect/issues/8), [#8](https://github.com/stacksjs/ts-collect/issues/8))

## Contributors

- _Adelino Ngomacha <adelinob335@gmail.com>_
- _Chris <chrisbreuer93@gmail.com>_
- _Glenn Michael Torregosa <gtorregosa@gmail.com>_
- _Michael Vincent Caballero <mike.cabz32@gmail.com>_
- _[renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>](https://github.com/renovate[bot])_
- _cab-mikee <mike.cabz32@gmail.com>_
- _glennmichael123 <gtorregosa@gmail.com>_

## v0.3.0...main

[compare changes](https://github.com/stacksjs/ts-starter/compare/v0.3.0...main)

### 🏡 Chore

- Stream type improvements ([a718c80](https://github.com/stacksjs/ts-starter/commit/a718c80))
- Resolve knn type issues ([3a7a6ac](https://github.com/stacksjs/ts-starter/commit/3a7a6ac))
- Test ci failure ([1345319](https://github.com/stacksjs/ts-starter/commit/1345319))
- Improve knn ([cfa3958](https://github.com/stacksjs/ts-starter/commit/cfa3958))
- Test ci failure ([ce05ca4](https://github.com/stacksjs/ts-starter/commit/ce05ca4))
- Test ci again ([cb0379d](https://github.com/stacksjs/ts-starter/commit/cb0379d))
- Update deps ([ab36fc9](https://github.com/stacksjs/ts-starter/commit/ab36fc9))

### ❤️ Contributors

- Chris ([@chrisbbreuer](http://github.com/chrisbbreuer))

## v0.2.0...main

[compare changes](https://github.com/stacksjs/ts-starter/compare/v0.2.0...main)

### 🏡 Chore

- Comment out one integrate test ([00b859d](https://github.com/stacksjs/ts-starter/commit/00b859d))
- Improve sentiment logic slightly ([cfeac1c](https://github.com/stacksjs/ts-starter/commit/cfeac1c))
- Resolve lint and type issue ([ea74cd7](https://github.com/stacksjs/ts-starter/commit/ea74cd7))
- Improve symmetricDiff typing ([bbc3f86](https://github.com/stacksjs/ts-starter/commit/bbc3f86))
- Improve differentiate typing ([09758e9](https://github.com/stacksjs/ts-starter/commit/09758e9))
- Resolve type issues ([6d04384](https://github.com/stacksjs/ts-starter/commit/6d04384))
- Improve when and unless typing ([e040b21](https://github.com/stacksjs/ts-starter/commit/e040b21))
- Resolve type issues ([e963ffd](https://github.com/stacksjs/ts-starter/commit/e963ffd))

### ❤️ Contributors

- Chris ([@chrisbbreuer](http://github.com/chrisbbreuer))

## v0.1.2...main

[compare changes](https://github.com/stacksjs/ts-starter/compare/v0.1.2...main)

### 🏡 Chore

- Update bun ([e69f97a](https://github.com/stacksjs/ts-starter/commit/e69f97a))
- Add String Operations tests ([15ebc3e](https://github.com/stacksjs/ts-starter/commit/15ebc3e))
- Add Set Operations test ([c8a91a8](https://github.com/stacksjs/ts-starter/commit/c8a91a8))
- Add Advanced Math Operations tests ([34bacc9](https://github.com/stacksjs/ts-starter/commit/34bacc9))
- Add Text Analysis tests ([be0d513](https://github.com/stacksjs/ts-starter/commit/be0d513))
- Add Data Quality Operations tests ([604fbeb](https://github.com/stacksjs/ts-starter/commit/604fbeb))
- Add Type Operations tests ([65aa2b3](https://github.com/stacksjs/ts-starter/commit/65aa2b3))
- Add Specialized Data Types tests ([6ca46b1](https://github.com/stacksjs/ts-starter/commit/6ca46b1))
- Add Database-like Operations tests ([5861e1f](https://github.com/stacksjs/ts-starter/commit/5861e1f))
- Add Export Operations tests ([e6e357d](https://github.com/stacksjs/ts-starter/commit/e6e357d))
- Add Streaming Operations tests ([1315cb0](https://github.com/stacksjs/ts-starter/commit/1315cb0))
- Lint ([f2aafb0](https://github.com/stacksjs/ts-starter/commit/f2aafb0))
- Add Performance Monitoring tests ([e17414e](https://github.com/stacksjs/ts-starter/commit/e17414e))
- Add Development Tools tests ([045c46b](https://github.com/stacksjs/ts-starter/commit/045c46b))
- Temp disable version control logic ([447236b](https://github.com/stacksjs/ts-starter/commit/447236b))
- Add Parallel Processing tests ([d2fee98](https://github.com/stacksjs/ts-starter/commit/d2fee98))
- Add Cache and Memoization tests ([03e5b17](https://github.com/stacksjs/ts-starter/commit/03e5b17))
- Add Conditional Operations tests ([5078341](https://github.com/stacksjs/ts-starter/commit/5078341))
- Add Navigation and Paging tests ([dbeb8ec](https://github.com/stacksjs/ts-starter/commit/dbeb8ec))
- Add Fuzzy Matching tests ([596c479](https://github.com/stacksjs/ts-starter/commit/596c479))
- Add Machine Learning Utilities tests ([4c2af72](https://github.com/stacksjs/ts-starter/commit/4c2af72))
- Add Type Handling tests ([4205984](https://github.com/stacksjs/ts-starter/commit/4205984))
- Add Geographic Calculations tests ([efaa021](https://github.com/stacksjs/ts-starter/commit/efaa021))
- Add Collection Core tests ([6ad7d3b](https://github.com/stacksjs/ts-starter/commit/6ad7d3b))
- Lint ([18110b5](https://github.com/stacksjs/ts-starter/commit/18110b5))

### ❤️ Contributors

- Chris ([@chrisbbreuer](http://github.com/chrisbbreuer))

## v0.1.1...main

[compare changes](https://github.com/stacksjs/ts-starter/compare/v0.1.1...main)

### 🏡 Chore

- Adjust package name ([4dd9252](https://github.com/stacksjs/ts-starter/commit/4dd9252))

### ❤️ Contributors

- Chris ([@chrisbbreuer](http://github.com/chrisbbreuer))

## v0.1.0...main

[compare changes](https://github.com/stacksjs/ts-starter/compare/v0.1.0...main)

### 🏡 Chore

- Add changelog ([e56fb41](https://github.com/stacksjs/ts-starter/commit/e56fb41))
- Add more basic tests ([5a46d8a](https://github.com/stacksjs/ts-starter/commit/5a46d8a))
- Improve typing ([c6d5d8c](https://github.com/stacksjs/ts-starter/commit/c6d5d8c))
- Improve mergeRecursive ([7d24ca2](https://github.com/stacksjs/ts-starter/commit/7d24ca2))
- Improve `only` typing ([def59b8](https://github.com/stacksjs/ts-starter/commit/def59b8))
- Improve several types ([f709158](https://github.com/stacksjs/ts-starter/commit/f709158))
- Add `containsAll` ([934843b](https://github.com/stacksjs/ts-starter/commit/934843b))
- Improve types ([b190416](https://github.com/stacksjs/ts-starter/commit/b190416))
- Adjust types to handle empty collections ([4b290b1](https://github.com/stacksjs/ts-starter/commit/4b290b1))
- Improve replaceRecursive typing ([72414d5](https://github.com/stacksjs/ts-starter/commit/72414d5))
- Suppress two errors ([bc27001](https://github.com/stacksjs/ts-starter/commit/bc27001))
- Minify build ([9ddcb2d](https://github.com/stacksjs/ts-starter/commit/9ddcb2d))

### ❤️ Contributors

- Chris ([@chrisbbreuer](http://github.com/chrisbbreuer))

## ...main

### 🩹 Fixes

- First method ([2770b06](https://github.com/stacksjs/ts-starter/commit/2770b06))
- Last typing ([eabd992](https://github.com/stacksjs/ts-starter/commit/eabd992))

### 🏡 Chore

- Initial commit ([2d25c90](https://github.com/stacksjs/ts-starter/commit/2d25c90))
- Wip ([67ad423](https://github.com/stacksjs/ts-starter/commit/67ad423))
- Wip ([038645a](https://github.com/stacksjs/ts-starter/commit/038645a))
- Wip ([26c183a](https://github.com/stacksjs/ts-starter/commit/26c183a))
- Wip ([c0e727e](https://github.com/stacksjs/ts-starter/commit/c0e727e))
- Wip ([2fa93ad](https://github.com/stacksjs/ts-starter/commit/2fa93ad))
- Wip ([ffdeac2](https://github.com/stacksjs/ts-starter/commit/ffdeac2))
- Wip ([68c64c5](https://github.com/stacksjs/ts-starter/commit/68c64c5))
- Wip ([64df0ef](https://github.com/stacksjs/ts-starter/commit/64df0ef))
- Wip ([e2c8494](https://github.com/stacksjs/ts-starter/commit/e2c8494))
- Wip ([0797cff](https://github.com/stacksjs/ts-starter/commit/0797cff))
- Wip ([4d43f50](https://github.com/stacksjs/ts-starter/commit/4d43f50))
- Wip ([f5d8f21](https://github.com/stacksjs/ts-starter/commit/f5d8f21))
- Wip ([fdbf566](https://github.com/stacksjs/ts-starter/commit/fdbf566))
- Lint ([837ab5f](https://github.com/stacksjs/ts-starter/commit/837ab5f))
- Add tests ([397c8e6](https://github.com/stacksjs/ts-starter/commit/397c8e6))
- Comment wip tests ([7365670](https://github.com/stacksjs/ts-starter/commit/7365670))
- Use unsorted ([a8d057c](https://github.com/stacksjs/ts-starter/commit/a8d057c))
- Add sorted tests ([d9cd72e](https://github.com/stacksjs/ts-starter/commit/d9cd72e))
- Add set operation tests ([f5bd773](https://github.com/stacksjs/ts-starter/commit/f5bd773))
- Add utility method tests ([e9bb053](https://github.com/stacksjs/ts-starter/commit/e9bb053))
- Remove unused file ([ef6ed2a](https://github.com/stacksjs/ts-starter/commit/ef6ed2a))
- Add async ops tests ([f186bcc](https://github.com/stacksjs/ts-starter/commit/f186bcc))
- Add advanced features tests ([a41a042](https://github.com/stacksjs/ts-starter/commit/a41a042))
- Add machine learning tests ([e9ae10d](https://github.com/stacksjs/ts-starter/commit/e9ae10d))
- Add serialization tests ([97da829](https://github.com/stacksjs/ts-starter/commit/97da829))
- Add performance feature tests ([130850a](https://github.com/stacksjs/ts-starter/commit/130850a))
- Adjust failing batch test ([6cae738](https://github.com/stacksjs/ts-starter/commit/6cae738))
- Add advanced transformation tests ([c2f7f26](https://github.com/stacksjs/ts-starter/commit/c2f7f26))
- Update readme ([9fb6712](https://github.com/stacksjs/ts-starter/commit/9fb6712))
- Add more laravel collection apis ([18aea6e](https://github.com/stacksjs/ts-starter/commit/18aea6e))
- Adjust readme ([870ff44](https://github.com/stacksjs/ts-starter/commit/870ff44))
- Update readme ([1dcb1e5](https://github.com/stacksjs/ts-starter/commit/1dcb1e5))

### ❤️ Contributors

- Chris ([@chrisbbreuer](http://github.com/chrisbbreuer))
