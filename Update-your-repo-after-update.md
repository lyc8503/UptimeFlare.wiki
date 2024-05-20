This project will be updated from time to time with new features, so if you wish to update your own deployment, here are two ways to do it.

1. Use Git on your computer to pull my repository (upstream) and merge it into your own. Refer to: https://stackoverflow.com/questions/56577184/github-pull-changes-from-a-template-repository
2. Backup your current `uptime.config.ts`, delete your current repository, recreate the repository from the template, set the environment variables (`CLOUDFLARE_API_TOKEN`), restore the config file and you're done!

Just choose the one you find more convenient :)

Note: UptimeFlare is still a new program that is growing and evolving rapidly, and after upgrading, you may need to **manually update your configuration files** in order for the monitor to continue to function properly. Historical monitoring data will be retained without manual intervention.