#### Prerequisite
- Your Cloudflare account (free plan is enough, no credit card required)
- Your GitHub account to run Actions to deploy

#### Setup steps

To setup your own Uptimeflare on Cloudflare:

1. Create an API Token at https://dash.cloudflare.com/profile/api-tokens, using `Edit Cloudflare Workers` template.

![Creating Cloudflare API Token](https://github.com/lyc8503/UptimeFlare/assets/36782264/a4e2ba57-6cae-49c0-a82a-e6dd0a141505)

2. Create a copy of this repo in your account via clicking `Use this template`. Optionally make it private if you don't want others to see your monitor definitions. (You may directly include token there).

![Create your own repo](https://github.com/lyc8503/UptimeFlare/assets/36782264/424d7be4-fec9-4c62-8efe-2ba486084111)

3. Set your Cloudflare API Token in `Settings - Secrets and variables - Actions`



5. To update or modify your config:
