# orpc-msw

> [!IMPORTANT]
> **Using oRPC v2?** Use the official [`@orpc/msw`](https://orpc.dev/docs/integrations/msw) instead. `orpc-msw` only supports oRPC v1 and will not be updated for v2. See [Migrating to `@orpc/msw`](#migrating-to-orpcmsw).

A utility library for simplifying the mocking of [`@orpc/contract`](https://orpc.unnoq.com) procedures (specifically for OpenAPI-based `orpc` contracts) using [Mock Service Worker (MSW)](https://mswjs.io) for testing. This library is currently designed for OpenAPI `orpc` and does not support `orpc`'s `RPCHandler`.

## ✨ Features

- **Seamless Integration**: Works directly with `@orpc/contract` for type-safe API definitions.
- **MSW Powered**: Leverages Mock Service Worker for powerful request interception and mocking capabilities.
- **Simplified Mocking**: Streamlines the creation of mock handlers for `orpc` procedures.
- **Type-Safe Responses**: Ensures mock responses adhere to your defined `orpc` contract types.
- **Flexible Response Handling**: Supports dynamic responses and custom `HttpResponse` or `Response` objects.

## 🚀 Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (v22 or later recommended)
- [pnpm](https://pnpm.io/) (v10 or later recommended)

### Installation

Install `orpc-msw` and its peer dependencies:

```bash
pnpm add -D orpc-msw @orpc/contract @orpc/openapi-client msw
```

### Basic Usage

Here's a quick example of how to use `orpc-msw` to mock an `orpc` procedure:

First, define your `orpc` contract:

```typescript
// contract.ts
import { os } from "@orpc/server";
import { z } from "zod";

export const myContract = os.router({
  greeter: os
    .route({ method: "GET", path: "/hello" })
    .input(z.object({ name: z.string() }))
    .output(z.object({ message: z.string() })),
});
```

Then, create your MSW handlers using `createMSWUtilities`:

```typescript
// msw-handlers.ts
import { setupWorker } from "msw/browser";
import { createMSWUtilities } from "orpc-msw";
import { myContract } from "./contract";

const msw = createMSWUtilities({
  router: myContract,
  baseUrl: "http://localhost:3000", // Your API base URL
});

export const handlers = [
  msw.greeter.handler(({ input }) => ({
    message: `Hello, ${input.name}! This is a mock response.`,
  })),
];

// In your setup file (e.g., src/mocks/browser.ts for browser environments)
export const worker = setupWorker(...handlers);
```

Start the worker in your application:

```typescript
// main.ts or test-setup.ts
import { worker } from "./msw-handlers";

if (import.meta.env.DEV) {
  worker.start();
}
```

## Migrating to `@orpc/msw`

oRPC v2 ships its own MSW integration. It serves your mocks through a real oRPC handler, so it supports both `OpenAPIHandler` and `RPCHandler`, and adds `.error()`, `.loading()` and `.passthrough()`.

First upgrade your contract with the [oRPC v1 to v2 guide](https://orpc.dev/docs/migrations/from-v1), then swap the packages (MSW v2.12.3 or later is required):

```bash
pnpm remove orpc-msw
pnpm add -D @orpc/msw @orpc/openapi @orpc/server msw
```

If `@orpc/openapi-client` is still installed, remove it too. oRPC v2 merged it into `@orpc/openapi`.

If your app code imports any of these packages, keep them in `dependencies`.

**Before**

```typescript
import { createMSWUtilities } from "orpc-msw";

const msw = createMSWUtilities({
  router: myContract,
  baseUrl: "http://localhost:3000/api",
});
```

**After**

```typescript
import { createHTTPUtils } from "@orpc/msw";
import { OpenAPIHandler } from "@orpc/openapi/fetch";

const msw = createHTTPUtils(myContract, {
  origin: "http://localhost:3000",
  prefix: "/api",
  handler: (router) => new OpenAPIHandler(router),
});
```

Handlers that return data from a function stay the same:

```typescript
msw.greeter.handler(({ input }) => ({
  message: `Hello, ${input.name}!`,
}));
```

### What changes

| `orpc-msw`                                         | `@orpc/msw`                                                                                         |
| -------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| `createMSWUtilities({ router, baseUrl })`          | `createHTTPUtils(contract, { origin, prefix, handler })`                                            |
| `.handler({ message: "Hi" })`                      | `.handler(() => ({ message: "Hi" }))`, static values must be wrapped in a function                  |
| Return a `Response` or `HttpResponse` for an error | `.error("CODE")` for errors in your contract, or throw an `ORPCError`                               |
| Return any other custom `Response`                 | Use MSW's own `http.get()`, `http.post()`, etc.                                                     |
| `({ request }) => ...`                             | Set `context: ({ request }) => ({ request })` in the options, then read `context.request`           |
| Mock data is not validated                         | Input and output are validated. Opt out with `disableInputValidation` and `disableOutputValidation` |

## 📚 Documentation

For more detailed information, guides, and API reference, please visit the [documentation website](https://dansnow.github.io/orpc-msw/).

## 📄 License

This project is licensed under the [MIT License](LICENSE).
