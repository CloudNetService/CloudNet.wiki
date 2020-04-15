# CloudNet v3 - Cloudflare Module

The Cloudflare module allows automatic creation of DNS Records in [Cloudflare](https://cloudflare.com/). These can be made for any type of services - from BungeeCord to vanilla servers. It can handle multiple domains. To enable it, you need a domain with NameServers by Cloudflare. The module needs your E-Mail, the Global API Key and the zoneId, everything can be found in the Cloudflare dashboard. 

The `sub` configuration defines the subdomain through which services can be reached. `@` means no subdomain.

If the cluster is being used, the configuration must be set up for each node individually, this avoids unintentional entries such as nodes that are within an internal LAN and can only be reached via specific ports or proxy servers.