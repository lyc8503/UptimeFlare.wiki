Though it's not officially supported by Cloudflare to specify which region the worker will run at, there're some tricks (see [this](https://community.cloudflare.com/t/how-to-run-workers-on-specific-datacenter-colos/385851) and [this](https://community.cloudflare.com/t/how-to-force-region-in-cloudflare-workers/557016)) to achieve it.

### How it works

Usually, when we add a `proxied` record at Cloudflare, Cloudflare will not expose our origin's ip address to the public. Instead, the record resolves to an **Anycast IP Address**. Unlike normal IP addresses, **Anycast IP Address** is shared by multiple Cloudflare Edges datacenters. When a visitor connects to an **Anycast IP**, he will be routed to the nearest datacenter to him and thus get lower latency. But if our worker uses **Anycast IP**, we can't choose where to run our uptime tests.

Fortunately, there're still some geo-specific IPs in the Cloudflare network which are just normal IPs located at a datacenter. Though these IPs are not used for CDN and we can't visit them directly from the public Internet, we can manually set them as destination and workers (which are "inside" Cloudflare network) can access them without problems.

In our usecase, cron-triggered worker runs at a random Edge datacenter chosen by Cloudflare, but if we make subrequests to itself via a normal geo-specific IP, it can run the monitoring job at a datacenter of our choice.

### Setup

1. You need to have an active zone (that is, a domain at Cloudflare) for this approach to work. This domain IS NOT related to [your status page's domain](https://github.com/lyc8503/UptimeFlare/wiki/Use-your-own-domain-for-status-page-with-CNAME). If you don't have a domain at Cloudflare, you can register one free domain (e.g. [eu.org](https://nic.eu.org/)), this domain is only used internally and others won't see it.



