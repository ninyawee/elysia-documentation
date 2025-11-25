---
title: Integration with Cloudflare Worker - ElysiaJS
head:
  - - meta
    - property: 'og:title'
      content: Integration with Cloudflare Worker - ElysiaJS

  - - meta
    - name: 'description'
      content: Elysia can run on Cloudflare Worker with support for Ahead of Time Compilation using Cloudflare Worker adapter.

  - - meta
    - name: 'og:description'
      content: Elysia can run on Cloudflare Worker with support for Ahead of Time Compilation using Cloudflare Worker adapter.
---

# Cloudflare Worker <Badge type="warning">Experimental</Badge>

Elysia now supports Cloudflare Worker with an **experimental** Cloudflare Worker Adapter.

1. You will need [Wrangler](https://developers.cloudflare.com/workers/wrangler/install-and-update) to setup, and start a development server.

```bash
wrangler init elysia-on-cloudflare
```

When prompted, answer:
- **Would you like to use TypeScript?** → Yes (recommended)
- **Would you like to use git for version control?** → Yes (if you want git)
- **Would you like to deploy your Worker?** → No (deploy later after setup)

2. Create your Elysia app with the following pattern to access Cloudflare Worker bindings (environment variables, KV, R2, D1, etc.):

```ts
import { Elysia } from 'elysia'
import type { ExecutionContext } from '@cloudflare/workers-types' // [!code ++]

// Define your environment variables interface // [!code ++]
interface Env { // [!code ++]
	SUPABASE_URL: string // [!code ++]
	LINE_CHANNEL_SECRET: string // [!code ++]
	// Add your Workers bindings here (KV, R2, D1, etc.) // [!code ++]
} // [!code ++]

// Create your Elysia app and compile it // [!code ++]
const app = new Elysia() // [!code ++]
	.get('/', (ctx) => { // [!code ++]
		// Access environment variables via ctx.env // [!code ++]
		return `Hello from ${ctx.env.SUPABASE_URL}` // [!code ++]
	}) // [!code ++]
	.post('/webhook', (ctx) => { // [!code ++]
		// Access all Cloudflare bindings // [!code ++]
		console.log(ctx.env, ctx.ctx) // [!code ++]
		return { status: 'ok' } // [!code ++]
	}) // [!code ++]
	.compile() // [!code ++]

// Export using fetch handler with .decorate() // [!code ++]
export default { // [!code ++]
	fetch(request: Request, env: Env, ctx: ExecutionContext) { // [!code ++]
		return app.decorate({ env, ctx }).handle(request) // [!code ++]
	} // [!code ++]
} // [!code ++]
```

::: danger Critical: Using `.decorate()` with Cloudflare Workers
Elysia does **NOT** automatically inject Cloudflare's `env` and `ctx` bindings. You **must** use the `.decorate()` pattern shown above, otherwise `ctx.env` and `ctx.ctx` will be `undefined`.

**Requirements:**
- Call `.compile()` at the end of your Elysia chain (or use `aot: false` - both are interchangeable)
- Export a `fetch` function that calls `.decorate({ env, ctx })`
- Use TypeScript interfaces for type safety
- Define environment variables in `wrangler.toml`

**Note:** Using `.compile()` or setting `aot: false` both disable Ahead-of-Time compilation to prevent EvalError in Cloudflare Workers.
:::

3. Make sure to have `compatibility_date` set to at least `2025-06-01` in your wrangler config

::: code-group

```jsonc [wrangler.jsonc]
{
	"$schema": "node_modules/wrangler/config-schema.json",
 	"name": "elysia-on-cloudflare",
	"main": "src/index.ts",
	"compatibility_date": "2025-06-01" // [!code ++]
}
```

```toml [wrangler.toml]
main = "src/index.ts"
name = "elysia-on-cloudflare"
compatibility_date = "2025-06-01" # [!code ++]
```

:::

4. Now you can start the development server with:
```bash
wrangler dev
```

This should start a development server at `http://localhost:8787`

You don't need a `nodejs_compat` flag as Elysia doesn't use any Node.js built-in modules (or the ones we use don't support Cloudflare Worker yet).

## Troubleshooting

### `TypeError: Cannot read properties of undefined (reading 'VARIABLE_NAME')`

This error means `ctx.env` is undefined. Make sure you:

1. Used the `.decorate({ env, ctx })` export pattern as shown in the primary example
2. Called `.compile()` at the end of your Elysia chain (or set `aot: false` in config - both work)
3. Defined environment variables in `wrangler.toml` or `.dev.vars`
4. Named your bindings correctly in your TypeScript interface

**Example `.dev.vars` file for local development:**
```bash
SUPABASE_URL=https://your-project.supabase.co
LINE_CHANNEL_SECRET=your-secret-here
```

**Example `wrangler.toml` configuration:**
```toml
[vars]
SUPABASE_URL = "https://your-project.supabase.co"
```

### `EvalError: Code generation from strings disallowed`

This error occurs when using Ahead-of-Time compilation without proper configuration. You can fix this in two ways:

**Option 1: Use `.compile()` (recommended)**
```ts
const app = new Elysia()
	.get('/', () => 'Hello')
	.compile() // Add this at the end
```

**Option 2: Set `aot: false`**
```ts
const app = new Elysia({ aot: false })
	.get('/', () => 'Hello')
```

Both options are **interchangeable** and disable Ahead-of-Time compilation to work around Cloudflare Workers restrictions.

Alternatively, ensure your `compatibility_date` is set to at least `2025-06-01` in `wrangler.toml` to enable function compilation during startup (this allows AoT to work).

### `TypeError: Body has already been used`

If you need to read the request body multiple times (e.g., for signature verification), check if Elysia already parsed it:

```ts
.post('/webhook', async (ctx) => {
	let body: string

	// Check if body was already parsed by Elysia
	if (ctx.body !== undefined) {
		body = JSON.stringify(ctx.body)
	} else {
		body = await ctx.request.text()
	}

	// Now you can use the body string for verification
	const isValid = verifySignature(body, ctx.request.headers.get('signature'))

	return { status: 'ok' }
})
```

### `Cannot access 'ctx.env' or 'ctx.ctx'`

If you're using the `CloudflareAdapter` with `.compile()` but cannot access `ctx.env`, switch to the `.decorate()` pattern:

```ts
// ❌ This won't inject bindings into ctx
export default new Elysia({ adapter: CloudflareAdapter })
	.get('/', (ctx) => ctx.env.VARIABLE) // undefined!
	.compile()

// ✅ Use .decorate() to inject bindings
const app = new Elysia()
	.get('/', (ctx) => ctx.env.VARIABLE) // works!
	.compile()

export default {
	fetch(request: Request, env: Env, ctx: ExecutionContext) {
		return app.decorate({ env, ctx }).handle(request)
	}
}
```

**Note:** You can also use `new Elysia({ aot: false })` instead of `.compile()` - both are interchangeable.

## Limitations
Here are some known limitations of using Elysia on Cloudflare Worker:

1. `Elysia.file`, and [Static Plugin](/plugins/static) doesn't work [due to the lack of `fs` module](https://developers.cloudflare.com/workers/runtime-apis/nodejs/#supported-nodejs-apis)
2. [OpenAPI Type Gen](/blog/openapi-type-gen) doesn't work [due to the lack of `fs` module](https://developers.cloudflare.com/workers/runtime-apis/nodejs/#supported-nodejs-apis)
3. You can't define [**Response** before server start](https://x.com/saltyAom/status/1966602691754553832), or use plugin that does so
4. You can't inline a value

```typescript
import { Elysia } from 'elysia'

new Elysia()
	// This will throw error
    .get('/', 'Hello Elysia')
    .listen(3000)
```

## Static File
[Static Plugin](/plugins/static) doesn't work, but you can still serve static files with [Cloudflare's built-in static file serving](https://developers.cloudflare.com/workers/static-assets/).

Add the following to your wrangler config:

::: code-group

```jsonc [wrangler.jsonc]
{
	"$schema": "node_modules/wrangler/config-schema.json",
 	"name": "elysia-on-cloudflare",
	"main": "src/index.ts",
	"compatibility_date": "2025-06-01",
	"assets": { "directory": "public" } // [!code ++]
}
```

```toml [wrangler.toml]
name = "elysia-on-cloudflare"
main = "src/index.ts"
compatibility_date = "2025-06-01"
assets = { directory = "public" } # [!code ++]
```

:::

Create a `public` folder and place your static files in it.

For example, if you have a folder structure like this:
```
│
├─ public
│  ├─ kyuukurarin.mp4
│  └─ static
│     └─ mika.webp
├─ src
│  └── index.ts
└─ wrangler.toml
```

Then you should be able to access your static file from the following path:
- **http://localhost:8787/kyuukurarin.mp4**
- **http://localhost:8787/static/mika.webp**

## Binding

The primary way to access Cloudflare Worker bindings is using the `.decorate()` pattern shown above. However, there's an **alternative approach** using `cloudflare:workers` import with `CloudflareAdapter`:

```ts
import { Elysia } from 'elysia'
import { CloudflareAdapter } from 'elysia/adapter/cloudflare-worker'
import { env } from 'cloudflare:workers' // [!code ++]

export default new Elysia({
	adapter: CloudflareAdapter
})
	.get('/', async () => `Hello ${await env.KV.get('my-key')}`) // [!code ++]
	.compile()
```

::: warning Note
The `cloudflare:workers` import requires proper bundler support and may not work in all environments. If you encounter issues accessing `ctx.env` or `ctx.ctx`, use the `.decorate()` pattern instead.
:::

See [Cloudflare Workers: Binding](https://developers.cloudflare.com/workers/runtime-apis/bindings/#importing-env-as-a-global) for more information about binding.

## AoT compilation
Previously, to use Elysia on Cloudflare Worker, you have to pass `aot: false` to the Elysia constructor.

This is no longer necessary as [Cloudflare now supports Function compilation during startup](https://developers.cloudflare.com/workers/configuration/compatibility-flags/#enable-eval-during-startup).

As of Elysia 1.4.7, you can now use Ahead of Time Compilation with Cloudflare Worker, and drop the `aot: false` flag.

```ts
import { Elysia } from 'elysia'
import { CloudflareAdapter } from 'elysia/adapter/cloudflare-worker' // [!code ++]

export default new Elysia({
	aot: false, // [!code --]
	adapter: CloudflareAdapter // [!code ++]
})
```

Otherwise, you can still use `aot: false` if you don't want Ahead of Time Compilation but we recommend you to use it for better performance, and accurate plugin encapsulation.
