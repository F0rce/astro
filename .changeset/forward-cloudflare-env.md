---
'@astrojs/cloudflare': patch
---

Add `cloudflareEnv` option to forward the wrangler environment to `@cloudflare/vite-plugin`

When using wrangler environment-specific config (`env.staging` in `wrangler.jsonc`), the generated `dist/server/wrangler.json` would always use top-level config values instead of the environment-specific ones. This adds a `cloudflareEnv` option that sets the `CLOUDFLARE_ENV` environment variable so the correct wrangler environment is resolved during build.
