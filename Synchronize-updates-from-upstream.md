This project will be updated from time to time with new features, so if you wish to update your own deployment, here are three ways to do it. (You just need to choose one of them!)

**NOTE**: UptimeFlare is still a new program that is growing and evolving rapidly, and after upgrading, you may need to **manually update your configuration files** in order for the monitor to continue to function properly. Historical monitoring data will be retained without manual intervention.

### <mark>BREAKING CHANGES</mark>

This list documents the dates of incompatible changes in UptimeFlare. If your older version predates a certain date, you may need to **update your configuration file** after upgrading (depends on whether you're using the corresponding feature).

- **[2026/01/03]** UptimeFlare has migrated from KV storage to D1. You need to **update your existing API Token** in the Dashboard to include <ins>**D1 Edit**</ins> permission, then proceed with the update as below. Your incidents data will automatically sync to D1, and old KV data will be purged. Please note that it may take up to 12 hours to see complete latency data after the update.

- **[2025/10/15]** We have revised the notification function to utilize a more universal webhook configuration. Users relying on the original Apprise implementation should update their configuration files. Please refer to docs: [Setup Notification](https://github.com/lyc8503/UptimeFlare/wiki/Setup-notification).

- **[2025/05/01]** The new maintenance feature requires a minor modification to the configuration file. See the configuration file template on master for details.

- **[2025/04/13]** Due to internal changes at Cloudflare, the old geo-specific check no longer functions in certain accounts. The `checkLocationWorkerRoute` configuration has been removed. Please refer to [the documentation](https://github.com/lyc8503/UptimeFlare/wiki/Check-proxy-setup) for the new and better Check Proxy feature.

### Upgrade Methods

1. **[Recommended]** Only for users who started after **2024/6/30** or have manually updated since then
   
   As shown below, go to `Actions` - `Upstream Sync` - `Run workflow` in your own repository.
   
   ![upgrade](https://github.com/lyc8503/UptimeFlare/assets/36782264/d2ce29e3-cd98-4bac-8086-288f70a71ace)

   This should trigger an automatic update. After waiting for a short while (less than 30s), refresh the page and you can see the newly triggered task with its execution result. If a green checkmark is displayed, it means that the code has been updated successfully.

   If there is a problem with the update (Actions run with a red cross), click on the corresponding entry to see the detailed error log:

   1. `nothing to commit, working tree clean`: This means you're already on the latest version and don't need to update!

   2. `refusing to allow a GitHub App to create or update workflow .github/workflows/xxx.yaml without workflows permission`: This means that the workflow file for this repository has been updated, which is normal and can sometimes happen. In this case, Actions can't update itself without a token, you need to manually create a token [here](https://github.com/settings/tokens?type=beta) with **Workflows** and **Contents** permissions, put it into the input box in the figure above when you try again. After a successful update, you can safely delete the token that is no longer needed.
   
   If an error occurs with the deployment after the update, you may need to check the latest documentation to see if the configuration file has changed.

---

2. **[Not Recommended]** Use Git on your computer to pull my repository (upstream) and merge it into your own. Refer to: https://stackoverflow.com/questions/56577184/github-pull-changes-from-a-template-repository

3. **[Not Recommended]** Backup your current `uptime.config.ts`, delete your current repository, recreate the repository from the template, set the environment variables (`CLOUDFLARE_API_TOKEN`), restore the config file and you're done!

