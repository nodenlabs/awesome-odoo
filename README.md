[![GitHub Repo stars](https://img.shields.io/github/stars/sentilis/awesome-odoo?style=social)](https://github.com/sentilis/awesome-odoo)
![GitHub](https://img.shields.io/github/license/sentilis/awesome-odoo)
![GitHub last commit (branch)](https://img.shields.io/github/last-commit/sentilis/awesome-odoo/master)


A curated list of awesome Odoo frameworks, libraries and software. Inspired by [awesome-go](https://github.com/avelino/awesome-go)



**If you see a package or project here that is no longer maintained or is not a good fit, please submit a pull request to improve this file. Thank you!**


## Table of Contents

* [Core & Frameworks](#core--frameworks)
* [AI](#ai)
* [Website](#website)
* [Sales](#sales)
<!-- * [Finance](#finances) -->
<!-- * [Operation](#operation) -->
<!-- * [Manufacturing](#manufacturing) -->
<!-- * [Human resources](#human-resources) -->
<!-- * [Communication](#communication) -->
* [Timesheet](#timesheet)
* [Mobile](#mobile)
<!-- * [Marketing](#marketing) -->
<!-- * [Customization](#customization) -->
* [Cloud Platform](#cloud-platform)
* [DevOps](#devops)
* [Developers](#developers)
* [Resources](#resources)
  * [Official](#official)
  * [Community](#community)
  * [X](#X)
  * [Facebook](#facebook)  
  * [Reddit](#reddit)
  
### Core & Frameworks

* [Odoo](https://github.com/odoo/odoo) - Official Odoo source code.
* [Owl](https://github.com/odoo/owl) - Modern TypeScript UI framework used by Odoo.
* [OCB](https://github.com/OCA/OCB) - Odoo Community Backports.

### AI
- [System Prompt for Version Migration](https://github.com/nodenlabs/odoo-devx/tree/main/odoo-module-migration) - Stop Rewriting Odoo Modules by Hand: A System Prompt for Version Migration.
- [Odoo + AI agents: real finance cases](https://agentsfinance.io/erps/odoo/) - Claude, MCP servers and n8n on Odoo accounting (collections, withholdings, quarter close), with sources and copyable configs
- [godoo-mcp-server](https://github.com/godoo-dev/godoo-mcp-server) - Per-user MCP server for Odoo 18 & 19 (no shared admin key) with built-in agent skills, full-text-searchable (FTS) operational knowledge, and CI-verified Odoo behavior claims.

### Website

* [Blokbay Crypto Payments](https://github.com/blokbay/odoo-crypto-payments) - Payment provider for Odoo 17 and 18 eCommerce that accepts USDT, USDC, ETH, BTC and SOL, paid directly to the merchant's own wallet.
* [MercadoPago](https://github.com/ctmil/payment_mercadopago) - MercadoPago payment module for Odoo e-commerce, it works in all countries.
- [payment_oxpay](https://github.com/Oxchanger/oxpay-odoo) - Open-source MIT crypto payment provider for Odoo 17/18 eCommerce (USDT, USDC, TON, SOL, BTC) with HMAC-SHA256 webhooks.

### Sales

* [MercadoLibre](https://github.com/ctmil/meli_oerp) - Module synchronize MercadoLibre with Odoo
* [Tarvyx](https://tarvyx.com/odoo-order-automation) - Reads B2B orders from email, PDF and chat messages and creates them in Odoo as draft quotations for a person to review.

<!-- ## Finance -->

<!-- ## Operation -->

<!-- ## Manufacturing -->

<!-- ## Human resources -->

<!-- ## Communication -->

### Timesheet

* [Gnome-Pomodoro-Tracking](https://github.com/gnome-pomodoro/gnome-pomodoro-tracking) - Connector that helps record time entries using the pomodoro technique. Only available for Linux.

<!-- ## Marketing -->

<!-- ## Customization -->

### Mobile

* [Odoo mobile apps](https://www.odoo.com/documentation/19.0/applications/general/mobile.html) - Official Odoo apps for iOS and Android, from Odoo S.A.
* [Go for Odoo](https://odoo.neos-technologies.co.uk) - Native iOS and Android client for Odoo 17–20, Community and Enterprise (commercial, free trial).
* [odoo-go-modules](https://github.com/newone996/odoo-go-modules) - LGPL-3 modules adding push notifications, browser single sign-on and AI questions to the Go for Odoo app.

### Cloud Platform

* [odoo-saas-tools](https://github.com/it-projects-llc/odoo-saas-tools)  & [saas-addons](https://github.com/it-projects-llc/saas-addons) - Create your own SaaS business. Sale & Manage odoo database
* [Alplink](https://alplink.eu/managed-odoo/) - Managed Odoo Community hosting on a virtual machine of its own in Germany or Finland, at a flat monthly price for any number of users.
* [Forgia](https://forgiash.com/en/) - Open source (AGPL-3.0), self-hosted platform that builds production, staging and development Odoo instances from a GitHub repository.

### DevOps

* [Odoo Module Packaging](https://github.com/sentilis/awesome-odoo/blob/master/tools/packaging.py) - A simple python script that compress odoo module with its dependency modules in a file ZIP.
* [odoo Module Community](https://github.com/sentilis/awesome-odoo/blob/master/tools/publish.sh) - This script is ideal for a private repository that publishes modules to a public repository for read only.
* [OpenUpgrade](https://github.com/OCA/OpenUpgrade) - Aims to provide an Open Source upgrade path for Odoo. This is  initiative under the OCA umbrella.
* [openupgradelib](https://github.com/OCA/openupgradelib) - Library of helpers for Odoo migration scripts.
* [odoo-conf-check](https://github.com/ulonia/odoo-conf-check) - Zero-dependency MIT CLI (PyPI and npm) to size `odoo.conf` workers and memory bytes, test `dbfilter` regexes against `odoo/http.py` rules, and audit production configs for Odoo 19 and 20.
* [godoo-attest](https://github.com/godoo-dev/godoo-attest) - Pure-TypeScript behavioral business-agreement runner that verifies workflows and access rules against neutralized Odoo 18 & 19 replicas.
* [godoo-rclone](https://github.com/godoo-dev/godoo-rclone) - Out-of-tree Go rclone backend for mounting, serving, and syncing Odoo 18 & 19 record attachments and chatter under each caller's own access rights.
* [godoo-stateman](https://github.com/godoo-dev/godoo-stateman) - Stateless Terraform-style declarative plan, apply, and drift reconciliation for Odoo 18 & 19 over JSON-RPC (no state files, no custom addons).

### Developers

* [OCA Queue](https://github.com/OCA/queue) - Asynchronous job queue, batch jobs and scheduled queue jobs.
* [Odoo celery](https://github.com/novacode-nl/odoo-celery) - Connect Odoo (API) with Celery (Distributed Task Queue)
* [backup.sh](https://medium.com/@josehbez/simple-cli-odoo-backup-60d91bc3b9ec) - Bash script that uses the default URL /web/database/backup to generate backups.
* [Kodoo](https://github.com/chermed/kodoo) - Terminal UI for Odoo
* [go-odoo](https://github.com/skilld-labs/go-odoo) - Golang wrapper for Odoo API
* [Zenoo RPC](https://github.com/tuanle96/zenoo-rpc) - A modern async Python library for Odoo with type safety, intelligent caching, AI integration, and 600x+ performance improvements.
* [odoo-central-bank-rates](https://github.com/AllRates-Today/odoo-central-bank-rates) - Official central bank and tax authority exchange rates as a provider for Odoo 17 automatic currency rates and the OCA `currency_rate_update` module.
* [Kit External ID Check](https://kit.chcbz.net/tools/odoo-external-id-model-scope-review/) - Compares import references with a pasted target registry to flag ambiguous external IDs and model mismatches.
* [godoo-py](https://github.com/godoo-dev/godoo-py) - Async Python 3.14+ SDKs for Odoo 18 & 19 with typed model introspection and disposable Odoo Testcontainers.
* [godoo-sudo](https://github.com/godoo-dev/godoo-sudo) - Managed Odoo 18 & 19 RPC impersonation, short-lived credential lifecycle, and key rotation for TypeScript and Python (no custom addons).
* [godoo-ts](https://github.com/godoo-dev/godoo-ts) - TypeScript SDKs for Odoo 18 & 19 with typed model introspection and disposable Odoo Testcontainers.

## Resources

### Official

* https://www.reddit.com/r/Odoo/ - Reddit
* https://www.odoo.com/event - Training Events
* https://www.odoo.fm - Podcast
* https://twitter.com/Odoo - X
* https://www.linkedin.com/company/odoo -Linkedin
* https://www.instagram.com/odoo.official - Instagram
* https://www.facebook.com/odoo - Facebook
* https://www.tiktok.com/@odoo - Tiktok 
* https://github.com/odoo/odoo - Github
* https://www.odoo.com/page/docs - Documentation 
* https://www.odoo.com/elearning - Tutorials

### Community

* [Odoo Community Association (OCA)](https://github.com/OCA) - The main open-source community for Odoo, maintaining hundreds of repositories covering accounting, logistics, manufacturing, integrations, localization, web, and developer tools.

### X

* [@OdooStatus](https://twitter.com/OdooStatus)
* [@Odoo_Events](https://twitter.com/Odoo_Events)
* [@OdooCommunity](https://twitter.com/OdooCommunity)
* [@odootechnical](https://twitter.com/odootechnical)
* [@OdooJobss](https://twitter.com/OdooJobss)

### Facebook
* [Odoo Developers](https://www.facebook.com/groups/440544916386445)
