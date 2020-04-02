We have acquired the domain `minitwit.tk` from Freenom.com. We use their DNS service for routing.

We have A records for blank and `www`-subdomains to the IP of the web service. This is for delivery of the web page and API.

We have another A record for the subdomain `traefic`, as we use this for our routing and load balancing service, Traefik. It also points to the same IP as the rest, at Traefic is hosted in the same VM.

Lastly, we have a CNAME record linking from `status` to `status.ssl.ohdear.app`. This is out uptime monitor.

| Name | Type | TTL | Target |
|------|------|-----|--------|
| &lt;blank&gt; | A | 3600 | 46.101.196.29 |
| grafana | A | 3600 | 46.101.196.29 |
| kibana | A | 3600 | 46.101.196.29 |
| traefik | A | 3600 | 46.101.196.29 |
| www | A | 3600 | 46.101.196.29 |
| status | CNAME | 3600 | status.ssl.ohdear.app |