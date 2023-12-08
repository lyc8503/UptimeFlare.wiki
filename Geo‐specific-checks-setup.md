Though it's not officially supported by Cloudflare to specify which region the worker will run at, there're some tricks (see [this](https://community.cloudflare.com/t/how-to-run-workers-on-specific-datacenter-colos/385851) and [this](https://community.cloudflare.com/t/how-to-force-region-in-cloudflare-workers/557016)) to achieve it.

### How it works

Usually, when we add a `proxied` record at Cloudflare, Cloudflare will not expose our origin's ip address to the public. Instead, the record resolves to an **Anycast IP Address**. Unlike normal IP addresses, **Anycast IP Address** is shared by multiple Cloudflare Edges datacenters. When a visitor connects to an **Anycast IP**, he will be routed to the nearest datacenter and thus get lower latency. But if our worker uses **Anycast IP**, we can't choose where to run our uptime tests.

Fortunately, there're still some geo-specific IPs in the Cloudflare network which are just normal IPs located at a datacenter. Though these IPs are not used for CDN and we can't visit them directly from the public Internet, we can manually set them as destination and workers (which are "inside" Cloudflare network) can access them without problems.

In our usecase, cron-triggered worker runs at a random Edge datacenter chosen by Cloudflare, but if we make subrequests to itself via a normal geo-specific IP, it can run the monitoring job at a datacenter of our choice.

### Setup

1. You need to have an active zone (that is, a domain at Cloudflare) for this approach to work. This domain IS NOT related to [your status page's domain](https://github.com/lyc8503/UptimeFlare/wiki/Use-your-own-domain-for-status-page-with-CNAME). If you don't have a domain at Cloudflare, you can register one free domain (e.g. [eu.org](https://nic.eu.org/)), this domain is only used internally and others won't see it.

   I am using `lyc8503.eu.org` for example.

2. Now we have to find a geo-specific IP address. These IPs are in `AS13335` and `8.0.0.0/8` range. I have already downloaded the `Free IP to Country + IP to ASN` database from [ipinfo.io](https://ipinfo.io/) and used `grep '^8\.[0-9]*\.[0-9]*\.0,.*AS13335' country_asn.csv` to filter out [this list](https://github.com/lyc8503/UptimeFlare/files/13610226/cloudflare_ip.txt) so you don't have to do it by yourself.

   Download the list and find the IP range you want. For example, I'd like to test my homelab from Japan as it's physically nearer to where I am (China Mainland), so I search for "Japan" in the list and get 6 available ip ranges.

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
   
   Now we found one working IP `8.34.71.1`. If you found no available IPs, try another IP range or make sure your ISP doesn't block certain ICMP requests.




