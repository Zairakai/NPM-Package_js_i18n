<p align="center">
  <img src="https://gitlab.com/zairakai/npm-packages/js-i18n/-/raw/main/assets/banner.png" alt="JS i18n: internationalization with Laravel-style translations, replacements and pluralization" width="720">
</p>

# JS i18n

[![Main][pipeline-main-badge]][pipeline-main-link]
[![Develop][pipeline-develop-badge]][pipeline-develop-link]
[![Coverage][coverage-badge]][coverage-link]

[![npm][npm-badge]][npm-link]
[![Docs][docs-badge]][docs]
[![GitLab Release][gitlab-release-badge]][gitlab-release]
[![License][license-badge]][license]

[![Node.js][node-badge]][node]
[![ESLint][eslint-badge]][eslint]
[![Prettier][prettier-badge]][prettier]
[![Vitest][vitest-badge]][vitest]
[![Knip][knip-badge]][knip]

Internationalization library for the web with Laravel-style translation, pluralization, dot-notation keys and multi-locale support. Translations are validated at runtime with `zod`.

## Features

- **Laravel-style `__()`** - familiar `:attribute` replacement and `{0} | {1} | [2,*] :count` pluralization
- **Dot notation keys** - navigate nested translation objects with `auth.login.title`
- **Multi-locale** - manage any number of locales, switch at runtime
- **Runtime validation** - translation data validated at runtime, invalid structures throw with a descriptive error message
- **Type-safe** - full TypeScript types for IDE support and static analysis

## Documentation

The [documentation site][docs] has the [usage guide](https://js-i18n-8f9736.gitlab.io/guides/usage/) (in a bundler or in the browser, with examples for the translation, the pluralization, the locales at runtime and the errors) and the reference of every function and type, generated from the source with TypeDoc, for every released version (selector at the top right, `next` is `main`). Build it with `cd docs && npm ci && npm run dev`: see [CONTRIBUTING.md](CONTRIBUTING.md#documentation-site).

## Install

```bash
npm install @zairakai/js-i18n
```

The library is made for the web (ESM and CommonJS builds, `"sideEffects": false`): the usage guide says how to import it, and what the browsers need.

## Development

```bash
npm install          # install dependencies
make quality         # full quality gate (lint, format, typecheck, tests)
make test            # run vitest
make test-coverage   # run vitest with coverage
make ci              # run CI validation locally
```

See [CONTRIBUTING.md](./CONTRIBUTING.md) for the full development workflow.

## Getting help

[![License][license-badge]][license]
[![Security Policy][security-badge]][security]
[![Issues][issues-badge]][issues]

Made by [Zairakai][ecosystem].

## Statistics

![Statistics of js-i18n][stats-card]

[pipeline-main-badge]: https://gitlab.com/zairakai/npm-packages/js-i18n/badges/main/pipeline.svg?ignore_skipped=true&key_text=Main
[pipeline-main-link]: https://gitlab.com/zairakai/npm-packages/js-i18n/-/commits/main
[pipeline-develop-badge]: https://gitlab.com/zairakai/npm-packages/js-i18n/badges/develop/pipeline.svg?ignore_skipped=true&key_text=Develop
[pipeline-develop-link]: https://gitlab.com/zairakai/npm-packages/js-i18n/-/commits/develop
[npm-badge]: https://img.shields.io/npm/v/@zairakai/js-i18n
[npm-link]: https://www.npmjs.com/package/@zairakai/js-i18n
[gitlab-release-badge]: https://img.shields.io/gitlab/v/release/zairakai/npm-packages/js-i18n?logo=gitlab
[gitlab-release]: https://gitlab.com/zairakai/npm-packages/js-i18n/-/releases
[coverage-badge]: https://gitlab.com/zairakai/npm-packages/js-i18n/badges/main/coverage.svg
[coverage-link]: https://gitlab.com/zairakai/npm-packages/js-i18n/-/pipelines?ref=main
[license-badge]: https://img.shields.io/badge/license-MIT-blue.svg
[license]: ./LICENSE
[security-badge]: https://img.shields.io/badge/security-scanned-green.svg
[security]: ./SECURITY.md
[issues-badge]: https://img.shields.io/gitlab/issues/open-raw/zairakai%2Fnpm-packages%2Fjs-i18n?logo=gitlab&label=Issues
[issues]: https://gitlab.com/zairakai/npm-packages/js-i18n/-/issues
[node-badge]: https://img.shields.io/badge/node.js-%3E%3D24-green.svg?logo=node.js
[node]: https://nodejs.org
[eslint-badge]: https://img.shields.io/badge/code%20style-eslint-4B32C3.svg?logo=eslint
[eslint]: https://eslint.org
[prettier-badge]: https://img.shields.io/badge/formatter-prettier-F7B93E.svg?logo=prettier
[prettier]: https://prettier.io
[vitest-badge]: https://img.shields.io/badge/test-vitest-6E9F18.svg?logo=vitest
[vitest]: https://vitest.dev
[knip-badge]: https://img.shields.io/badge/dead%20code-knip-EC4899.svg
[knip]: https://knip.dev
[ecosystem]: https://gitlab.com/zairakai
[docs]: https://js-i18n-8f9736.gitlab.io
[docs-badge]: https://img.shields.io/badge/docs-online-blue
[stats-card]: https://gitlab.com/zairakai/gitlab-profile/-/raw/main/assets/projects/js-i18n.svg
