Though it's not officially supported by Cloudflare to specify which region the worker will run at, there're some tricks (see [this](https://community.cloudflare.com/t/how-to-run-workers-on-specific-datacenter-colos/385851) and [this](https://community.cloudflare.com/t/how-to-force-region-in-cloudflare-workers/557016)) to achieve it.

### How it works

Usually, when we add a `proxied` record at Cloudflare, Cloudflare will not expose our origin's ip address to the public. Instead, the record resolves to an **Anycast IP Address**. Unlike normal IP addresses, **Anycast IP Address** is shared by multiple Cloudflare Edges datacenters. When a visitor connects to an **Anycast IP**, he will be routed to the nearest datacenter and thus get lower latency. But if our worker uses **Anycast IP**, we can't choose where to run our uptime tests.

Fortunately, there're still some geo-specific IPs in the Cloudflare network which are just normal IPs located at a datacenter. Though these IPs are not used for CDN and we can't visit them directly from the public Internet, we can manually set them as destination and workers (which are "inside" Cloudflare network) can access them without problems.

In our usecase, cron-triggered worker runs at a random Edge datacenter chosen by Cloudflare, but if we make subrequests to itself via a normal geo-specific IP, it can run the monitoring job at a datacenter of our choice.

### Setup

1. You need to have an active zone (that is, a domain at Cloudflare) for this approach to work. This domain IS NOT related to [your status page's domain](https://github.com/lyc8503/UptimeFlare/wiki/Use-your-own-domain-for-status-page-with-CNAME). If you don't have a domain at Cloudflare, you can register one free domain (e.g. [eu.org](https://nic.eu.org/)), this domain is only used internally and others won't see it.

   I am using `lyc8503.eu.org` for example.

2. Now we have to find a geo-specific IP address. These IPs are in `AS13335` and `8.0.0.0/8` range. I have already downloaded the `Free IP to Country + IP to ASN` database from [ipinfo.io](https://ipinfo.io/) and used `grep '^8\.[0-9]*\.[0-9]*\.0,.*AS13335' country_asn.csv` to filter out [this list](https://github.com/lyc8503/UptimeFlare/files/13610226/cloudflare_ip.txt) so you don't have to do it by yourself.

   Download the list and find the IP range you want. For example, I'd like to test my homelab from Japan as it's physically nearer to where I am (China Mainland), so I search for "Japan" in the list and get 6 available IP ranges.

   ```
   8.34.71.0,8.34.71.255,JP,Japan,AS,Asia,AS13335,"Cloudflare, Inc.",cloudflare.com
   8.25.97.0,8.25.97.255,JP,Japan,AS,Asia,AS13335,"Cloudflare, Inc.",cloudflare.com
   8.34.201.0,8.34.201.255,JP,Japan,AS,Asia,AS13335,"Cloudflare, Inc.",cloudflare.com
   8.27.68.0,8.27.68.255,JP,Japan,AS,Asia,AS13335,"Cloudflare, Inc.",cloudflare.com
   8.37.43.0,8.37.43.255,JP,Japan,AS,Asia,AS13335,"Cloudflare, Inc.",cloudflare.com
   8.38.172.0,8.38.172.255,JP,Japan,AS,Asia,AS13335,"Cloudflare, Inc.",cloudflare.com
   ```

   Not all IPs in the range are available, so let's use `nmap` to find actual available IPs. Run `sudo nmap -sP 8.34.71.0/24` to scan the first `/24` IP range via ICMP ping (these servers don't respond to TCP ping).

   ```
   root@server:~# nmap -sP 8.34.71.0/24
   Starting Nmap 7.80 ( https://nmap.org ) at 2023-12-08 14:28 CST
   Nmap scan report for 8.34.71.1
   Host is up (0.091s latency).
   Nmap done: 256 IP addresses (1 host up) scanned in 9.65 seconds
   ```
   
   We found only one working IP `8.34.71.1` in `8.34.71.0/24`. However, the first IP (`8.x.x.1`) in a range usually don't handle worker requests, and we can't use this range for workers as there's no IP left. So we continue to try `8.25.97.0/24`, `8.34.201.0/24` sequentially... On the third attempt, there're 10 hosts up in `8.34.201.0/24` so we have found 9 available IPs excluding `8.34.201.1`. We just arbitrarily choose `8.34.201.12` in it.

   ```
   root@server:~# nmap -sP 8.34.201.0/24
   Starting Nmap 7.80 ( https://nmap.org ) at 2023-12-08 14:57 CST
   Nmap scan report for 8.34.201.1
   Host is up (0.12s latency).
   Nmap scan report for 8.34.201.3
   Host is up (0.10s latency).
   Nmap scan report for 8.34.201.5
   Host is up (0.12s latency).
   Nmap scan report for 8.34.201.6
   Host is up (0.11s latency).
   Nmap scan report for 8.34.201.7
   Host is up (0.10s latency).
   Nmap scan report for 8.34.201.8
   Host is up (0.10s latency).
   Nmap scan report for 8.34.201.9
   Host is up (0.10s latency).
   Nmap scan report for 8.34.201.10
   Host is up (0.10s latency).
   Nmap scan report for 8.34.201.11
   Host is up (0.12s latency).
   Nmap scan report for 8.34.201.12
   Host is up (0.11s latency).
   Nmap done: 256 IP addresses (10 hosts up) scanned in 6.22 seconds
   ```

3. The final step is to setup route for your worker. Navigate to your zone (aka. your domain at Step 1) in Cloudflare Dashboard, click `Add route` under `Workers Route`.
    
   <img src="https://github.com/lyc8503/UptimeFlare/assets/36782264/a654e4f7-01f0-432c-bbfa-104f8e32370e" width=80% height=80%>

   Use a route prefix that are easy to remember, I am using `jp` (for Japan) here. Enter `jp.lyc8503.eu.org/*` for route and choose `uptimeflare_worker` for worker, click `Save`.
   
   <img src="https://github.com/lyc8503/UptimeFlare/assets/36782264/d2b8f91c-ad3a-4540-8d77-eadeb69baa38" width=80% height=80%>
   
   Under the same zone, add a proxied DNS A record with `jp` as name and the geo-specific IP you get from Step 2 (`8.34.201.12`) as content.

   <img src="https://github.com/lyc8503/UptimeFlare/assets/36782264/5d74a6de-34df-445a-875a-c4490f3256a1" width=80% height=80%>

   Now it's done! Visit the domain you just setup in your browser, you should see a `Remote worker is working...` response. **The URL `https://jp.lyc8503.eu.org/` is what you need in the config file as `checkLocationWorkerRoute` field.** Protocol `http` or `https` may depend on your zone settings, you can easily check that by visiting the URL in your browser and see which one your browser is using.

   

