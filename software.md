# Packages

For a raw list of packages periodically generated via cronjob see:

- [Pacman &amp; AUR packages](https://github.com/TuxLux40/TL40-Dots/blob/be01dc4c7e3d8c87944e6abc8325de7d095d6387/output/arch-packages.md)
- [Flatpaks](https://github.com/TuxLux40/TL40-Dots/blob/be01dc4c7e3d8c87944e6abc8325de7d095d6387/scripts/pkg-scripts/flatpak-restore.sh#L24)

# Hosted services

| Status | Service                                                     | Type | Description                                                                                                                                                                                                                            | Host  | Exposure |
| ------ | ----------------------------------------------------------- | ---- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----- | -------- |
| ❌     | **Vaultwarden**                                       | 🐳   | Password manager - currently unused.                                                                                                                                                                                                   | NAS   | 🌐       |
| ❌     | **OpenWebUI/Ollama**                                  | 🐳   | AI chat interface with local and remote LLMs. Not in use at the moment, since I can't find out why I can't get a connection to any of the configured LLM providers.<br />See [Issue #2](https://github.com/TuxLux40/TL40-Dots/issues/2). | NAS   | 🌐       |
| ✅     | **Gramps**                                            | 🐳   | Genealogy software. Didn't want to be too reliant on MyHeritage, but also wanted the ability to access the family tree from anywhere.<br />Since the desktop app has an extension for websync, I can use both.                         | NAS   | 🔒       |
| ✅     | **[CalibreWeb](https://lib.olips.cloud/login?next=%2F)** | 🐳   | E-book library. Uses the calibre library on the NAS as backend, so I can maintain it via the desktop app but also have a nice web interface to share with others.                                                                      | NAS   | 🌐       |
| ✅     | **Portainer**                                         | 🐳   | Docker management UI                                                                                                                                                                                                                   | NAS   | 🌐       |
| ✅     | **[Readeck](https://readeck.org/en/)**                   | 🐳   | Web content clipper                                                                                                                                                                                                                    | NAS   | 🌐       |
| ❌     | **[Glance](https://dash.olips.cloud)**                   | 🐳   | Personal dashboard.<br />Has currently a broken yaml config, so offline for now.                                                                                                                                                       | NAS   | 🌐       |
| ❌     | **[n8n](https://n8n.io/)**                               | 🐳   | Workflow automation platform. Didn't have the time yet to get into it and think of use cases for me.                                                                                                                                   | NAS   | 🔒       |
| ❌     | **OpenObserve**                                       | 🐳   |                                                                                                                                                                                                                                        | NAS   | 🔒       |
| ❌     | **[snowflake-proxy](https://snowflake.torproject.org/)** | 🐳   | Donates bandwidth and helps Tor users circumvent censorship. Highly recommend to install the browser extension wherever possible.                                                                                                      | Raspi | n.A.     |
| ❌     | **portainer-agent**                                   | 🐳   | Portainer agent for remote host management                                                                                                                                                                                             | Raspi | 🔒       |
| ✅     | **Synology Drive**                                    | 📦   | Cloud storage and synchronization service                                                                                                                                                                                              | NAS   | 🌐       |
| ✅     | **Synology Directory Server**                         | 📦   | LDAP/Active Directory service for centralized user management                                                                                                                                                                          | NAS   | 🌐       |
| ✅     | **MariaDB 10**                                        | 📦   | Open-source relational database server                                                                                                                                                                                                 | NAS   | 🔒       |
| ✅     | **Jellyfin**                                          | 📦   | Free media system for streaming music, movies, and TV shows                                                                                                                                                                            | NAS   | 🌐       |
| ❌     | **Home Assistant Core**                               | 📦   | Home automation and IoT control platform                                                                                                                                                                                               | NAS   | 🔒       |
| ✅     | **Gitea**                                             | 📦   | Lightweight Git service for self-hosted repositories                                                                                                                                                                                   | NAS   | 🌐       |
| ✅     | **Synology Photos**                                   | 📦   | Photo management and sharing application                                                                                                                                                                                               | NAS   | 🌐       |
| ✅     | **SSO Server**                                        | 📦   | Single Sign-On server for unified authentication                                                                                                                                                                                       | NAS   | 🌐       |
| ✅     | **WebDAV Calendar & Contacts**                        | 📦   | CalDAV/CardDAV service for calendar and contact synchronization                                                                                                                                                                        | NAS   | 🌐       |

### Legend

| Symbol | Meaning                      |
| ------ | ---------------------------- |
| ✅     | Currently in use and running |
| ❌     | Not in use                   |
| 🐳     | Docker container             |
| 📦     | Local package/service        |
| NAS    | Network Attached Storage     |
| Raspi  | Raspberry Pi                 |
| 🌐     | Publicly accessible          |
| 🔒     | Private/locally accessible   |
