[Hrvatski](Po%C4%8Detna)

**WRM PRO (Web Remote Manager)** is a remote server manager that runs in any web browser: SSH terminals, SFTP/FTP files, RDP/VNC desktops, tunnels, keys and credentials, monitoring, logs, Git deployment, sharing, an AI assistant and much more, in one Go binary.

**Current version: v14.63.4** · [Download](https://github.com/vedranius/web-browser-RDM-public/releases/latest) · [Changelog](https://github.com/vedranius/web-browser-RDM-public/blob/main/CHANGELOG.md)

![The main screen with invented demo servers](images/en-main.jpg)

Search: use the **Search wiki** box at the top of this page (it searches every page), or open the [Keyword index](Keyword-index).

[Quick start](Quick-start) · [What's new](Whats-new) · [How WRM compares](How-WRM-compares)

## Topics

### Basics

| | |
|---|---|
| [Getting started](Getting-started) | What WRM PRO is, how the screen is laid out and the first five minutes. |
| [Connections and folders](Connections-and-folders) | Add, edit, organise, move and search your servers; protocols, tags and notes. |
| [Import and export](Import-and-export) | Bring connections in from mRemoteNG, PuTTY, OpenSSH, CSV/Excel, NetBox or another WRM. |
| [SSH terminal, snippets and broadcast](SSH-terminal-snippets-and-broadcast) | Work in terminals; search, reconnect, snippets, run on connect, bookmarks and typing into many servers. |
| [Files, editor and transfers](Files-editor-and-transfers) | The SFTP/FTP file manager, search in files, the text editor with AI, previews and server-to-server copy. |
| [Remote desktop, consoles and BMC](Remote-desktop-consoles-and-BMC) | RDP, VNC and Telnet in the browser, out-of-band management (iDRAC, iLO, IPMI) and serial consoles. |
| [Activity Center](Activity-Center) | One place for running, failed and recent background work: AI sessions, approvals, Git checks and file transfers. |
| [Windows, panels, sessions and the Workboard](Windows-panels-sessions-and-the-Workboard) | Arrange windows and panels, save workspaces as sessions, use the clipboard panel and Workboard addons. |
| [Home and the setup checklist](Home-and-the-setup-checklist) | Your daily overview: server health, pending approvals, running work, security posture, pinned connections, quick actions and a setup checklist. |
| [Simple and Advanced interface mode](Simple-and-Advanced-interface-mode) | Simple keeps daily work and hides advanced tabs, rare settings and raw audit filters; Advanced shows everything. Per user, with an optional administrator lock. |

### Access

| | |
|---|---|
| [SSH keys, credentials and Bitwarden](SSH-keys-credentials-and-Bitwarden) | Generate and deploy SSH keys, share logins without revealing them, rotate passwords, use certificates and Bitwarden. |
| [Just-in-time access (requests and approvals)](Just-in-time-access-requests-and-approvals) | Request time-limited access to protected connections, approve, shorten or deny requests, end the access of others, break-glass use. |
| [SSH certificate authority (WRM CA)](SSH-certificate-authority-WRM-CA) 🛡 | Sign short-lived SSH user certificates in memory, rotate the CA key, hand trusted keys and the KRL to servers and install the CA with the helper. |
| [Jump hosts and proxies](Jump-hosts-and-proxies) | Reach servers behind a bastion (like ssh -J) or through a SOCKS/HTTP proxy, also as folder defaults. |
| [SSH tunnels and web interfaces](SSH-tunnels-and-web-interfaces) | Local, remote and SOCKS port forwarding, the Tunnels panel and web interface connections behind servers. |
| [Sharing and collaboration](Sharing-and-collaboration) | Share connections or folders with roles and links, work together in a live room with chat, voice and shared terminals. |

### Operations

| | |
|---|---|
| [Monitoring and server status](Monitoring-and-server-status) | Live up/down status, the Monitoring window (services, functionality, metrics) and alerts when something breaks. |
| [Logs](Logs) | Find every log on a server, view and follow them, search many logs at once and ask the AI log assistant. |
| [Chains](Chains) | Watch a whole working system (servers, storages, endpoints and the links between them) on one live diagram. |
| [Git workspace](Git-workspace) | See which version of which service runs where, compare servers with GitLab/GitHub/Gitea, update, deploy and roll back safely. |
| [Deployment confidence](Deployment-confidence) | A one-screen summary of what runs where, which environments are up to date, need review or are locked, and a risk summary before every deploy. |
| [Medium deploys](Medium-deploys) | Deploy projects described in a deploy-config (servers, environments, projects) with WRM's native engine. |
| [Storages (S3)](Storages-S3) | Browse S3-compatible buckets next to your servers, with request-cost information per provider. |
| [Network tools](Network-tools) | Port check, ping, traceroute, DNS, HTTP/TLS checks and more, from WRM or from any of your servers. |

### AI

| | |
|---|---|
| [Set up AI (the short way)](Set-up-AI-the-short-way) | One page that turns AI on, adds an AI service (Claude, ChatGPT, Gemini, local models…) and connects AI apps. |
| [AI assistant on servers](AI-assistant-on-servers) | Ask about a server in plain language; the assistant reads through WRM's tools and asks before every change. |
| [AI and MCP on Windows servers (WinRM)](AI-and-MCP-on-Windows-servers-WinRM) | Let the AI assistant and your AI connections work on Windows servers through PowerShell remoting, using your existing RDP connections. |
| [AI apps over MCP](AI-apps-over-MCP) | Let Claude, ChatGPT, Claude Code, Codex, Cursor and other MCP apps work on your servers through WRM, with your approval. |
| [AI profiles and approvals](AI-profiles-and-approvals) | Give each user one AI profile (AI observer, AI rookie, AI operator, AI god) instead of typing scopes and modes, and see where each kind of approval is answered. |
| [Using Help and the help AI](Using-Help-and-the-help-AI) | Search the help, pick any part of the screen to ask about it, and let the help AI explain or do it for you. |

### Personalise

| | |
|---|---|
| [Addons](Addons) | Extend WRM with addons (panels, themes, server code), install from the community list or build your own with AI. |
| [Addon health, trust and permissions](Addon-health-trust-and-permissions) | See where each addon was installed from, what its capabilities mean in plain language, what it may do, and whether its background checks are healthy. |
| [Appearance, themes and language](Appearance-themes-and-language) | Themes, your own colours, fonts, interface size, spacing, colour-vision aids and the language. |
| [Passkeys (fingerprint, face, security key)](Passkeys-fingerprint-face-security-key) | Sign in, unlock the screen and confirm actions with Windows Hello, Touch ID, Face ID, a phone or a security key. |
| [Screen lock](Screen-lock) | Lock WRM now or automatically while terminals, transfers and AI keep running. |
| [Notifications](Notifications) | In-app messages and alerts by e-mail, chat, push or webhook, and how to keep them tidy. |
| [Your account and settings](Your-account-and-settings) | Password, two-factor sign-in, passkeys, signed-in devices, the Settings tabs and installing WRM as an app. |
| [Phones and tablets](Phones-and-tablets) | Use WRM on a phone or tablet; drawers, touch gestures and installing it on the home screen. |

### Administration

| | |
|---|---|
| [Users, roles and teams](Users-roles-and-teams) 🛡 | Create accounts, give roles, build teams, require re-authentication for dangerous actions and keep a break-glass admin. |
| [Security levels and posture](Security-levels-and-posture) 🛡 | Choose Home, Business or Enterprise security, see deviations and fix weak settings with one click. |
| [Key store and encryption key](Key-store-and-encryption-key) 🛡 | Keep the key for stored passwords in HashiCorp Vault, Azure Key Vault or AWS KMS instead of on the server, and replace that key with one command. |
| [Directory sign-in (Entra ID, AD, LDAP, SCIM)](Directory-sign-in-Entra-ID-AD-LDAP-SCIM) 🛡 | Let people sign in with Microsoft Entra ID, Okta, Google or any OpenID Connect provider, or LDAP/Active Directory, and provision with SCIM. |
| [Device trust (managed devices only)](Device-trust-managed-devices-only) 🛡 | Let only managed, compliant devices sign in to WRM through Microsoft Entra Conditional Access and an authentication context, or through a zero-trust proxy with device posture rules. |
| [Audit log, recordings, SIEM and lockdown](Audit-log-recordings-SIEM-and-lockdown) 🛡 | Who did what and when, session recordings, file edits, export to a SIEM, security alerts and the emergency lockdown. |
| [Reports for audits and incidents](Reports-for-audits-and-incidents) 🛡 | Who can open which server, what a user did, and what happened on chosen servers, to print or download as CSV. |
| [Updates, backups and installation](Updates-backups-and-installation) 🛡 | One-click signed updates, what to back up, running WRM as a service, in Docker and behind a reverse proxy. |
| [Protected backups and restore](Protected-backups-and-restore) 🛡 | Encrypted copies of the WRM database that a taken-over server can neither read nor delete, and how to restore them. |
| [After an incident](After-an-incident) 🛡 | What to do when an account or the whole WRM server may be compromised, the rotation list of every stored secret, and a standby server. |
| [File storage for recordings and addons](File-storage-for-recordings-and-addons) 🛡 | Keep session recordings and addon files encrypted in an S3 storage instead of on the WRM server, move them there and back, and what to do when something is wrong. |
| [WRM on a PostgreSQL database](WRM-on-a-PostgreSQL-database) 🛡 | Keep the data of WRM in a PostgreSQL database instead of a SQLite file, move an existing installation there and back, and what changes for backups. |
| [Several WRM servers](Several-WRM-servers) 🛡 | Run WRM on two or more servers (nodes) behind a load balancer, so that people can go on when one of them fails, and what the Nodes tab shows. |

### Help

| | |
|---|---|
| [Troubleshooting](Troubleshooting) | What to do when a connection, a desktop, the AI, an import or WRM itself does not work. |

### On a phone

![On a phone](images/en-phone.jpg "390 px")
