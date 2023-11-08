#### Prerequisite
1. Your Cloudflare account (free plan is enough, no credit card required)
2. A working PC with NodeJS installed (tested on NodeJS 16, should work on 18)

#### Setup steps

To setup your own Uptimeflare on Cloudflare:

1. `git clone` or [direct download](https://github.com/lyc8503/UptimeFlare/archive/refs/heads/main.zip) this repo to your own laptop.

2. Edit config files to define your monitors.

3. Open a terminal and execute the following commands.

```bash
# If not already in the root of the repo, cd into it
cd UptimeFlare

# Deploy pages
npm install
npx wrangler pages project create uptimeflare --production-branch main --compatibility-flags "nodejs_compat" --compatibility-date "2023-11-08"
npx @cloudflare/next-on-pages
npx wrangler pages deploy .vercel/output/static --project-name uptimeflare

# Navigate into worker
cd worker
npm install

```

4. As Cloudflare hasn't implemented KV bindings for Pages in wrangler, you have to manually set that via Dashboard. 

5. To update or modify your config:
```bash
# In root directory of the repo
npx @cloudflare/next-on-pages && npx wrangler pages deploy .vercel/output/static --project-name uptimeflare

cd worker
npx wrangler deploy


## TODO: KV BINDING
```