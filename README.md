# Hi, I'm Marijan 👋

**Senior Laravel & Full-Stack Engineer · Production Engineering & DevOps · Osijek, Croatia**

Senior Laravel & Full-Stack Engineer with 15+ years in IT and 10+ in software development, building production SaaS platforms from architecture and code to servers, CI/CD, observability and day-2 operations. Currently maintaining 20+ production applications across 15+ self-managed Hetzner Linux servers.

Lately I spend most of my time on **AI agents and MCP integrations inside Laravel apps**, an open-source Laravel package for **AI/bot protection** ([mkopcic/laravel-bot-protection on Packagist](https://packagist.org/packages/mkopcic/laravel-bot-protection)), and Go tooling for VPS / home-lab automation.

**Open to senior roles and freelance projects.** Looking for a senior Laravel / full-stack engineer for your team or your next project? Reach me at mkopcic@gmail.com.

---

### Production work

**[WDR Cloud Platform](https://willdienstrad.app/)** &nbsp;·&nbsp; *SaaS platform*
Bike leasing platform covering the full leasing lifecycle: fleet management, document archive, and digital contract signing. Built with Laravel, Livewire, and multi-tenant architecture.

**[FitApp SAAS](https://fitapp.cloud/)** &nbsp;·&nbsp; *Multi-tenant SaaS*
Multi-tenant fitness tracking platform with subdomain architecture. Features workout planning, nutrition tracking, and client management for fitness professionals. Complex RBAC with real-time updates.

**[Housespilot](https://housespilot.com/)** &nbsp;·&nbsp; *Smart home platform*
Multi-tenant smart home automation platform powered by headless Home Assistant. Controls lighting, HVAC, blinds, security, and irrigation, all from a single app. Designed for both new builds and existing homes with mobile support.

---

### Pinned projects

**[laravel-bot-protection](https://github.com/mkopcic/laravel-bot-protection)** &nbsp;·&nbsp; *Composer package on [Packagist](https://packagist.org/packages/mkopcic/laravel-bot-protection)*
Drop-in middleware that blocks 33+ AI training crawlers, LLM agents and SEO bots (GPTBot, ClaudeBot, PerplexityBot, Bytespider, AhrefsBot, SemrushBot, Scrapy, curl, …) with a single `composer require`. Adds `X-Robots-Tag` header, `@botProtectionMeta` Blade directive, dynamic `/robots.txt`, `BotBlocked` event, allow-list IPs, dedicated artisan test command and ready-made Nginx / Apache server stubs. 34 Pest tests, CI matrix across **Laravel 10 / 11 / 12 / 13 × PHP 8.1 – 8.4**.

**[ai-agent-demo](https://github.com/mkopcic/ai-agent-demo)** &nbsp;·&nbsp; *Hrčak — personal knowledge agent*
Live app on Laravel Cloud built on the new **Laravel AI SDK**. Users save links, documents and images; the AI analyses, categorises and turns them into a per-user vector store. Chat agent answers questions using the user's private knowledge base + web search, streaming responses through an Inertia / React UI.
Stack: Laravel 13 · Laravel AI SDK · Inertia.js v2 · React 19 · TypeScript · Tailwind 4 · Fortify · Laravel Reverb / Echo · Wayfinder · PostgreSQL · Pest 4 · Vite.

**[vpsctl](https://github.com/mkopcic/vpsctl)** &nbsp;·&nbsp; *Go CLI for managing fleets of VPS servers*
Cobra-based CLI with parallel SSH exec, TCP ping with latency, system updates (apt/yum/apk), systemd service restarts, SQLite-backed job history, and a **REST API + embedded Web UI** (Servers / Execute / History / API tabs — all served from a single Go binary). SSH auth via key, password or interactive prompt. Friendly error translation for the common sudo / unit-not-found cases.

**[marijankopcic.from.hr](https://github.com/mkopcic/marijankopcic.from.hr)** &nbsp;·&nbsp; *Codebase running [marijankopcic.from.hr](https://marijankopcic.from.hr)*
Laravel 13 + React 19 + Inertia.js v3 + TypeScript SPA. Fortify 2FA, Wayfinder type-safe routes, shadcn/ui, Tailwind v4. Production SEO/observability stack — schema.org JSON-LD, sitemap, GA4, opcodesio Log Viewer at `/log-viewer`, custom dark-themed error pages.

**[mcp-cwp-server](https://github.com/mkopcic/mcp-cwp-server)** &nbsp;·&nbsp; *MCP server for CentOS Web Panel*
Production-ready MCP Server for CentOS Web Panel (CWP) integration with TypeScript, Zod validation, and enterprise features.

**[laravel-demo-mcp](https://github.com/mkopcic/laravel-demo-mcp)** &nbsp;·&nbsp; *MCP server built in Laravel*
Exposes application data and actions to LLM agents via the Model Context Protocol standard.

**[rp-mellon-dev.com](https://github.com/mkopcic/rp-mellon-dev.com)** &nbsp;·&nbsp; *Raspberry Pi 4 (2 GB) homelab*
Docker Compose orchestrating nginx (Alpine), Laravel + PHP 8.4, MariaDB 10.11, Redis 7, phpMyAdmin and Portainer. **Cloudflare Tunnel** for HTTPS without port forwarding — zero-trust alternative to VPN/DDNS. Custom systemd `vscode-cleanup` service that reclaims ~960 MB RAM on boot — resource-conscious engineering on 2 GB hardware.

**[laravel-postgresql-demo](https://github.com/mkopcic/laravel-postgresql-demo)** &nbsp;·&nbsp; *SaaS / admin-panel starter*
Laravel 12 + PostgreSQL + Tabler 1.4 dashboard framework, hand-integrated (no starter-kit lock-in). Spatie suite (permissions, activity log, media library, backup), Laravel Boost MCP server, AI SDK docs, custom Blade component library.

---

### Tech stack

```
Backend     Laravel 12/13 · Laravel Rust · Laravel Go · PHP 8.4 · Livewire · Volt · Flux UI · Alpine.js · Inertia.js
Frontend    React 19 · Vue.js · TypeScript · Tailwind 4 · shadcn/ui · Tabler · Blade
Mobile      Laravel Native (iOS & Android)
Languages   PHP · Go · Rust · TypeScript · Bash
DevOps      Linux · Hetzner · Docker · LXC · Proxmox · Nginx · Traefik · Cloudflare Tunnel
Monitoring  Grafana · Prometheus · log aggregation
Databases   MySQL · MariaDB · PostgreSQL · SQLite · Redis
AI          Laravel AI SDK · MCP servers · Laravel Boost · LLM agents · vector stores
Realtime    Laravel Reverb · Echo · WebSockets
Network     MikroTik · WireGuard · iptables · VLAN · Raspberry Pi
Auth/Sec    Laravel Fortify · 2FA · OWASP · bot/AI-crawler protection
Testing     Pest 3 / 4 · PHPUnit · GitHub Actions CI matrices
```

### Latest from the blog

- [Laravel Reverb in Production: A Process That Never Stops](https://blog.marijankopcic.from.hr/laravel-reverb-in-production-a-process-that-never-stops)
- [Memory and OPcache: Settings That Belong on Every Laravel Server](https://blog.marijankopcic.from.hr/memory-and-opcache-settings-for-every-laravel-server)
- [Apache2 or Nginx for Laravel](https://blog.marijankopcic.from.hr/apache2-or-nginx-for-laravel)

More posts on [blog.marijankopcic.from.hr](https://blog.marijankopcic.from.hr)

### Where to find me

- 🌐 [marijankopcic.from.hr](https://marijankopcic.from.hr) — personal site
- ✍️ [blog.marijankopcic.from.hr](https://blog.marijankopcic.from.hr) — blog
- 🗂️ [mkopcic.github.io](https://mkopcic.github.io) — portfolio page
- 💼 [linkedin.com/in/marijan-kopcic](https://www.linkedin.com/in/marijan-kopcic)
- 📦 [packagist.org/packages/mkopcic](https://packagist.org/packages/mkopcic/laravel-bot-protection) — published Composer packages
- 📧 mkopcic@gmail.com
- 🏢 [mellon.hr](https://mellon.hr) — consultancy

---

<sub>Building production systems since 2009. Currently exploring how MCP, the Laravel AI SDK and LLM agents reshape Laravel app architecture.</sub>
