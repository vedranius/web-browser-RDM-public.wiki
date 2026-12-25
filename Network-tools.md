*Operations* · [Hrvatski](Mre%C5%BEni-alati)

> Port check, ping, traceroute, DNS, HTTP/TLS checks and more, from WRM or from any of your servers.

![Screenshot: Network tools](images/en-network-tools.jpg)

**🧰 Tools** in the top bar (or right-click a connection → *Network tools from this server…*).

## Tools
- **Port check:** up to 100 ports (`22,80,443`, `8000-8010`): open, closed or no answer.
- **Ping** and **Traceroute.**
- **DNS:** A, AAAA, MX, TXT, CNAME and more.
- **HTTP / TLS:** status, headers, redirects and the certificate with its expiry.

## From where
Run a tool **from the WRM server** or **from one of your SSH servers** (*can app-01 reach the database on 5432?*). From a server, WRM runs read-only commands over SSH; jump hosts apply.

Administrators decide who may use the tools (policy `network_tools`). **📣 Broadcast** is in the same menu (see *SSH terminal*).

---

**Search terms:** tools, network, port, ping, traceroute, dns, http, tls, certificate, check, reach, firewall, scan, nslookup, dig, curl

The same article is in WRM: **?** in the top bar (or **F1**) opens Help, where you can search it and ask the help AI.

← Previous: [Storages (S3)](Storages-S3) · [Home](Home) · Next: [Set up AI (the short way)](Set-up-AI-the-short-way) →
