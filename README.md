# Umpire • [![CI](https://github.com/umpire-tools/umpire/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/umpire-tools/umpire/actions/workflows/ci.yml) [![Coverage](https://coveralls.io/repos/github/umpire-tools/umpire/badge.svg?branch=main)](https://coveralls.io/github/umpire-tools/umpire?branch=main) [![npm](https://img.shields.io/npm/v/@umpire/core?label=%40umpire%2Fcore)](https://www.npmjs.com/package/@umpire/core) [![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](./LICENSE)

> Get your app to play by the rules

Umpire is a declarative field-availability engine. Define fields, declare rules between them, and Umpire tells you which fields are in play — and which stale values just fell out. It answers a structural question, not a validation question: given the current values and conditions, what should be enabled right now?

Forms are the most common use case, but Umpire works anywhere state fits a plain object with interdependent options — game boards, config panels, pricing calculators, permission matrices. If it has fields and rules, Umpire can call the game.

[Docs](https://umpire.tools/) • [GitHub](https://github.com/umpire-tools/umpire)

## Quick Example

```ts
import { requires, umpire } from '@umpire/core'

const ump = umpire({
  fields: {
    password: {},
    confirmPassword: {},
  },
  rules: [requires('confirmPassword', 'password')],
})

ump.check({ password: '', confirmPassword: '' }).confirmPassword
// { enabled: false, satisfied: false, fair: true, required: false, reason: 'requires password', reasons: ['requires password'] }

ump.check({ password: 'hunter2', confirmPassword: '' }).confirmPassword
// { enabled: true, satisfied: false, fair: true, required: false, reason: null, reasons: [] }
```

For a larger example with conditions, plan-gated fields, and `play()` transitions, see the [Signup example](https://umpire.tools/examples/signup/) in the docs.

## Packages

| Package                                                         | Purpose                                                                       |
| --------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| [`@umpire/core`](./packages/core/README.md)                     | Pure logic engine with zero runtime dependencies                              |
| [`@umpire/dsl`](./packages/dsl/README.md)                       | Pure expression DSL (`expr.*`, `compileExpr`, `getExprFieldRefs`)             |
| [`@umpire/async`](./packages/async/README.md)                   | Async rules and validators with built-in cancellation                         |
| [`@umpire/react`](./packages/react/README.md)                   | `useUmpire()` hook for React                                                  |
| [`@umpire/solid`](./packages/solid/README.md)                   | `useUmpire()` hook for Solid                                                  |
| [`@umpire/signals`](./packages/signals/README.md)               | Signal adapter via `SignalProtocol` (Jotai, Preact, Alien Signals, TC39)      |
| [`@umpire/store`](./packages/store/README.md)                   | Generic store adapter — bring your own `getState()` + `subscribe(next, prev)` |
| [`@umpire/zustand`](./packages/zustand/README.md)               | Zustand adapter (satisfies the store contract natively)                       |
| [`@umpire/redux`](./packages/redux/README.md)                   | Redux / Redux Toolkit adapter                                                 |
| [`@umpire/tanstack-store`](./packages/tanstack-store/README.md) | TanStack Store adapter                                                        |
| [`@umpire/tanstack-form`](./packages/tanstack-form/README.md)   | TanStack Form adapter (React, Solid, Vue, renderer-neutral core)              |
| [`@umpire/pinia`](./packages/pinia/README.md)                   | Pinia adapter                                                                 |
| [`@umpire/vuex`](./packages/vuex/README.md)                     | Vuex 4 adapter                                                                |
| [`@umpire/jsx`](./packages/jsx/README.md)                       | JSX pragma syntax for declaring fields and rules                              |
| [`@umpire/zod`](./packages/zod/README.md)                       | Availability-aware Zod schemas — disabled fields produce no errors            |
| [`@umpire/effect`](./packages/effect/README.md)                 | Availability-aware Effect schemas and `SubscriptionRef` store bridge          |
| [`@umpire/json`](./packages/json/README.md)                     | Portable `.umpire.json` serialization, validation, and hydration              |
| [`@umpire/json-schema`](./packages/json-schema/README.md)       | JSON Schema composition profile — independent structural + availability       |
| [`@umpire/reads`](./packages/reads/README.md)                   | Derived read tables and read-backed rule bridges                              |
| [`@umpire/write`](./packages/write/README.md)                   | Create/patch write-policy checks against Umpire availability                  |
| [`@umpire/drizzle`](./packages/drizzle/README.md)               | Drizzle table hydration for Umpire fields plus write-policy re-exports        |
| [`@umpire/testing`](./packages/testing/README.md)               | Invariant probes and assertion helpers for rule configurations                |
| [`@umpire/devtools`](./packages/devtools/README.md)             | In-app inspector panel — scorecard, traces, foul log, graph view              |
| [`eslint-plugin-umpire`](./packages/eslint-plugin/README.md)    | Static lint checks for Umpire rule configurations                             |

## Why Umpire?

- Pure logic, zero dependencies.
- Declarative rules: `requires`, `disables`, `enabledWhen`, `fairWhen`, `oneOf`.
- Recommendations, not mutations: `play()` suggests resets, you decide when to apply them.
- Adapters for React, Solid, Zustand, Redux, TanStack Store, Pinia, Vuex, and signals.
- Debuggable: `challenge()` traces why any field was ruled out, `@umpire/devtools` surfaces it visually.

## Install

```bash
npm install @umpire/core
```

Published packages do not require Bun to consume.

## Contributing

Local repo work expects:

- Node 24+
- Yarn 4
- Bun 1.2+

`yarn test` and `yarn test:coverage` use Bun under the hood, so those commands will fail if Bun is not installed.

## Docs

Full docs, concepts, and examples live at https://umpire.tools/

## Agent Skills

Install the official Umpire [Agent Skills](https://github.com/umpire-tools/umpire-skills) so coding assistants understand Umpire's rule model, `.umpire.json` spec, and TypeScript adapter idioms:

```bash
npx skills add umpire-tools/umpire-skills@umpire
npx skills add umpire-tools/umpire-skills@umpire-ts
```

Skills for Go, Rust, Python, and Blood live in the same repository. In this repo, `AGENTS.md` is canonical for contributors, with `CLAUDE.md` and `.cursor/rules/` symlinked to it.

## Status

Stable — v1.0.0

## License

MIT
