***NOTE**: This is a new feature that was recently added, so please make sure your UptimeFlare has been upgraded to a version released on **2025-04-14** or later.*

Check proxy is an alternative to the old `checkLocationWorkerRoute` configuration and is mainly used to configure the region in which the monitoring will run (a.k.a. geo specific monitoring), but can also be used to detect intranet deployments of services that are not publicly available.

It's aiming at simplifying the configuration process and providing a more stable monitoring method compared to the old `checkLocationWorkerRoute`.

Currently, you have two deployment options:

### Option 1 - Cloudflare (self-contained)

Thanks to Cloudflare's recent generosity in providing the [Durable Objects](https://developers.cloudflare.com/durable-objects/what-are-durable-objects/) feature [for free plan](https://developers.cloudflare.com/changelog/2025-04-07-durable-objects-free-tier/), we now have an official way to run monitoring in custom regions.

If nothing goes wrong, all setups are already being done automatically. You just need to start by selecting a Cloudflare location [here](https://developers.cloudflare.com/durable-objects/reference/data-location/#supported-locations-1) and recording its `Parameter`.

For example, if I want my monitoring to run in Western Europe, I should use `weur`, prefix it with `worker://` and put it in the config file as `checkProxy`, then it's done!

A complete configuration example is as simple as:

```javascript
{
  id: 'google',
  name: 'Google',
  method: 'GET',
  target: 'https://www.google.com/',
  checkProxy: 'worker://weur'
}
```

### Option 2 - [Experimental] Global ping

<mark>WARNING</mark>: This feature has just been implemented **(2025/10/29)** and still requires further testing. We welcome your feedback! It is known that when using this type of proxy check, `checkProxyFallback` option and HTTP POST monitoring will not function.

Globalping is a third-party monitoring tool that provides probes in over 620 cities worldwide, along with generous free quotas (~9 active monitoring with 1-minute interval). You can achieve more precise ASN/region/network selection through the Globalping platform.

To use it, you first need to register your account on the [Globalping platform](https://globalping.io/) and obtain a token. Assuming your token is `abcdef123456`, you can use `globalping://abcdef123456/` as your check proxy:

```javascript
{
  id: 'google',
  name: 'Google',
  method: 'GET',
  target: 'https://www.google.com/',
  checkProxy: 'globalping://abcdef123456/'
}
```

This will randomly select available probes for monitoring globally. In most cases, you'll likely want to specify a region using the [`magic` parameter](https://globalping.io/docs/api.globalping.io#post-/v1/measurements). e.g. Using a probe from mainland China (CN): `globalping://abcdef123456/?magic=CN`.

You can also specify multiple filters simultaneously, e.g. Eyeball network at Shanghai, China `CN+shanghai+eyeball-network`. If you use special characters (`+` here), don't forget to URL-encode them: `globalping://abcdef123456/?magic=CN%2Bshanghai%2Beyeball-network`.

Additionally, if your monitoring target is IPv6-only, you must manually specify `ipVersion` as 6 to select a node that supports IPv6: `globalping://abcdef123456/?magic=CN&ipVersion=6`, otherwise it may raise DNS lookup errors.

### Option 3 - Third-party serverless platforms / VPS

There is a Node.js HTTP implementation of check proxy in the project's `proxy` folder. You can run it in any environment that supports Node.js and have UptimeFlare monitor the target via proxy.

For example, you have a Linux server in mainland China and want to use it to monitor other services in mainland China (to get more accurate latency data, or to reduce false positives caused by connectivity issues).

You can deploy the check proxy like this:

```bash
git clone https://github.com/lyc8503/UptimeFlare
cd UptimeFlare/proxy
npm install
node api/index.js
```

It will expose a HTTP service on port 3000. Assuming the domain `vps.example.com` points to your server IP, you can use `http://vps.example.com:3000/` as your `checkProxy` configuration. You are free to use a reverse proxy to configure HTTPs or a different path for it, though note that due to Cloudflare's limitations, you can't use bare IPs as URLs or use self-signed TLS certificates.

---

If you don't want to use a server, you can also deploy the check proxy using other third-party platforms that support Node.js. Vercel (free plan) is used as a simple example below, but you can deploy it using any platform you trust (e.g. Amazon Lambda, GCP Cloud Run, Aliyun FC, Netlify, Fly.io, etc.). Different platforms may have different configurations, please refer to the documentation of the platform you are using.

1. Create [new project](https://vercel.com/new) and import the UptimeFlare project **under YOUR account**. Choose `proxy` folder as root folder.
   <img src="https://github.com/user-attachments/assets/50bc6c3b-e7fd-4a43-a922-5a9c4af1f700" width=480 />

2. Use the publicly accessible URL as `checkProxy` config, e.g. `https://your-custom-name.vercel.app/` on Vercel. For the Vercel platform, you can implement geo specific monitoring by selecting the region where your proxy runs in the project settings. Most platforms should have a similar configuration.
   <img src="https://github.com/user-attachments/assets/f28bbf02-b9b5-4374-9b56-d1c725d0df97" width=720 />

