# Kyrin

A simple, fast web framework for [Bun](https://bun.sh).

[![npm version](https://img.shields.io/npm/v/kyrin.svg)](https://npmjs.com/package/kyrin)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)

> ## Kyrin 0.0.x is end-of-life
>
> This line is no longer developed. No new releases will be published.
>
> - Staying on the old API → `npm i kyrin@0.0.1-experimental.16` (or `kyrin@legacy`)
> - `0.0.1-experimental.15` and older ship a broken scaffold — **do not use**
> - **This `main` branch only contains this README and the license.**
>   The source code of the `0.0.x` line lives on the
>   [`legacy/v0`](https://github.com/kyrin-labs/legacy-kyrin/tree/legacy/v0)
>   branch and in the `v0.0.1-experimental.*` tags.

## Install

```bash
npm i kyrin@0.0.1-experimental.16
# or
npm i kyrin@legacy
```

Both npm dist-tags `latest` and `legacy` point to `0.0.1-experimental.16`.

## Quick Start

```bash
bunx kyrin spawn my-app --db=sqlite
```

```typescript
import { Kyrin, database } from "kyrin";

const app = new Kyrin({ development: true });
const db = database("sqlite:./data.db");

app.get("/", () => ({ message: "Hello Kyrin! 🐉" }));

app.listen(3000, () => {
  console.log("Server running at http://localhost:3000");
});
```

## Source code

```bash
git clone -b legacy/v0 https://github.com/kyrin-labs/legacy-kyrin.git
```

## Website Documentation

#### Kyrin Framework (legacy docs) : https://legacy.kyrin.dev

## License

[MIT](./LICENSE)
