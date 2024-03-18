#### Prerequisite
- Your Cloudflare account (free plan is enough, no credit card required)
- Your GitHub account to run Actions to deploy

#### Setup steps

To setup your own Uptimeflare on Cloudflare:

1. Create an API Token at https://dash.cloudflare.com/profile/api-tokens, using `Edit Cloudflare Workers` template.

   ![Creating Cloudflare API Token](https://github.com/lyc8503/UptimeFlare/assets/36782264/a4e2ba57-6cae-49c0-a82a-e6dd0a141505)

2. Create a copy of [this repo](https://github.com/lyc8503/UptimeFlare) in your account via clicking `Use this template`. Optionally make it private if you don't want others to see your monitor definitions. (You may directly include token there).

   ![Create your own repo](https://github.com/lyc8503/UptimeFlare/assets/36782264/424d7be4-fec9-4c62-8efe-2ba486084111)

3. Set your Cloudflare API Token in `Settings - Secrets and variables - Actions`, set a secret whose key is `CLOUDFLARE_API_TOKEN` and value is the token you obtained in Step 1. Your token will be stored securely by GitHub.

   ![Set token](https://github.com/lyc8503/UptimeFlare/assets/36782264/3e5e23a9-8163-49fb-9acf-530174cdd107)

4. Edit the `uptime.config.ts` file (located at the root of your own repo) to define your monitors and customize your status page, refer to [the docs](https://github.com/lyc8503/UptimeFlare/wiki/Configuration) and use the original file as an example.

   After editing, Navigate to `Actions` to see the progress of deployment. When the pipeline succeeds, you should see the status page deployed successfully in your Cloudflare account at `Workers & Pages`.

   ![Cloudflare Dashboard](https://github.com/lyc8503/UptimeFlare/assets/36782264/3ef1b03b-1238-4be7-9438-bd6f95f25162)

5. To update or modify your config later, just edit `uptime.config.ts` again. If your configuration is correct, the pipeline will pick up your changes and apply them to your Cloudflare Pages automatically.

#### Optionally: Setup Telegram Bot

To setup your own Telegram Bot:

1. Create a bot with BotFather at https://t.me/botfather, and obtain the bot token.
2. Create a group chat/Channel and add the bot to the group.
3. Obtain the chat ID, you can:
    - By adding https://t.me/raw_data_bot to your chanel or group; (*Recommended*)
    - Or by sending a message to the bot and then visiting https://api.telegram.org/bot<YourBOTToken>/getUpdates; [Read More](https://gist.github.com/nafiesl/4ad622f344cd1dc3bb1ecbe468ff9f8a)
4. Set you worker environment variables for:
   - SECRET_TELEGRAM_CHAT_ID: string;
   - SECRET_TELEGRAM_API_TOKEN: string;


#### Optionally: Setup [Bark](https://bark.day.app/)

To setup your own Bark:

1. Follow the instructions on https://bark.day.app/#/deploy (*onrender is recommended*)
2. Set you worker environment variables for:
  - BARK_SERVER: string;
  - BARK_DEVICE_KEY: string;

