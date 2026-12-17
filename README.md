<p align="center">
  <img src="https://media0.giphy.com/media/v1.Y2lkPTc5MGI3NjExaHh3aXhpN2NnZHF3NGhiZzJpb3BrNjlkeW05aG9qbWw2ZzIyYjZvdSZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/xTiIzJSKB4l7xTouE8/giphy.gif" alt="Hello there" />
</p>

# Hi, I'm Pablo Villaplana 👋

Software developer from Costa Rica 🇨🇷. I build SaaS for small businesses and iOS apps, and I share the progress and real numbers of each one in public.

<p>
  <a href="https://pablovillaplana.me"><img src="https://img.shields.io/badge/pablovillaplana.me-E8501A?style=for-the-badge&logo=astro&logoColor=white" alt="Website" /></a>
  <a href="https://x.com/villaplanajp"><img src="https://img.shields.io/badge/@villaplanajp-000000?style=for-the-badge&logo=x&logoColor=white" alt="X" /></a>
  <a href="https://www.linkedin.com/in/juan-pablo-villaplana-corrales-4655a05a/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge" alt="LinkedIn" /></a>
  <a href="https://www.instagram.com/pablovillaplanabuilder/"><img src="https://img.shields.io/badge/@pablovillaplanabuilder-E4405F?style=for-the-badge&logo=instagram&logoColor=white" alt="Instagram" /></a>
</p>

## Shipped

| Product | What it does | Platform |
| :-- | :-- | :-- |
| **[StampyCards](https://stampycards.com)** | Digital loyalty cards for Apple Wallet and Google Wallet, plus a digital menu, online ordering and bookings | SaaS |
| **[Cuadrilly](https://cuadrilly.com)** | Field service software for small crews: scheduling, quotes, online payments and WhatsApp messaging | SaaS |
| **[Nuvela](https://apps.apple.com/app/nuvelaapp/id6830754530)** | A short, personalized wind-down routine to get to bed at a realistic time | iOS |

I also own [Mucamas Costa Rica](https://mucamas.cr/), a cleaning company.

## Currently building

- **Factutica**: Laravel package for electronic invoicing in Costa Rica. It builds, signs and submits invoices to the Ministry of Finance.
- **Pitmio**: SaaS for small car and motorcycle repair shops, with work orders, payments, appointments and maintenance reminders.
- **Twyno**: iOS fitness app that turns InBody scans and a nutrition plan into daily goals.

## 🤖 AI agents and harnesses

I don't just prompt models, I build the harness around them: the rules, memory, tools and guardrails that let agents do real work on my products.

<p>
  <a href="https://claude.com/claude-code"><img src="https://img.shields.io/badge/Claude_Code-D97757?style=for-the-badge&logo=claude&logoColor=white" alt="Claude Code" /></a>
  <a href="https://chatgpt.com"><img src="https://img.shields.io/badge/ChatGPT-10A37F?style=for-the-badge" alt="ChatGPT" /></a>
  <a href="https://github.com/openai/codex"><img src="https://img.shields.io/badge/Codex-000000?style=for-the-badge" alt="Codex" /></a>
  <a href="https://github.com/NousResearch/hermes-agent"><img src="https://img.shields.io/badge/Hermes_Agent-6E56CF?style=for-the-badge" alt="Hermes Agent" /></a>
  <a href="https://modelcontextprotocol.io"><img src="https://img.shields.io/badge/MCP-333333?style=for-the-badge&logo=modelcontextprotocol&logoColor=white" alt="MCP" /></a>
  <a href="https://composio.dev"><img src="https://img.shields.io/badge/Composio-1F8F4E?style=for-the-badge" alt="Composio" /></a>
</p>

```mermaid
flowchart LR
    me([Me]) --> profiles
    subgraph harness [My agent harness]
        rules[Shared rules and skills] --> profiles[Isolated agent profiles]
        memory[(Layered memory)] <--> profiles
        profiles --> guards{Guardrail hooks}
    end
    models[Claude and OpenAI models] <--> profiles
    guards --> tools[Apps through MCP]
    guards --> code[Code and products]
```

- **Isolated profiles:** each agent has its own rules, memory, sessions and app access, so contexts never mix.
- **Memory that lasts:** architecture, decisions and handoffs live in each repo, where Hermes, Claude Code and Codex can all read them.
- **Rules as code:** behavior, skills and config are versioned in git and built into every profile.
- **Guardrails:** hooks check sensitive actions before an agent can run them.

## Tech I build with

**Languages**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=php,ts,js,python,swift,bash,html,css&theme=dark" />
  <img src="https://skillicons.dev/icons?i=php,ts,js,python,swift,bash,html,css&theme=light" alt="PHP, TypeScript, JavaScript, Python, Swift, Bash, HTML, CSS" />
</picture>

**Backend**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=laravel,nodejs,django,fastapi&theme=dark" />
  <img src="https://skillicons.dev/icons?i=laravel,nodejs,django,fastapi&theme=light" alt="Laravel, Node.js, Django, FastAPI" />
</picture>

**Frontend**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=vue,react,nextjs,astro,tailwind,pinia,vite&theme=dark" />
  <img src="https://skillicons.dev/icons?i=vue,react,nextjs,astro,tailwind,pinia,vite&theme=light" alt="Vue, React, Next.js, Astro, Tailwind CSS, Pinia, Vite" />
</picture>

**Data and infrastructure**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=postgres,mysql,redis,docker,githubactions,vercel,git&theme=dark" />
  <img src="https://skillicons.dev/icons?i=postgres,mysql,redis,docker,githubactions,vercel,git&theme=light" alt="PostgreSQL, MySQL, Redis, Docker, GitHub Actions, Vercel, Git" />
</picture>

## GitHub activity

Most of my work lives in private repositories. You can follow the products and their metrics at [pablovillaplana.me](https://pablovillaplana.me).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com/?user=PabloVillaplana&theme=github-dark-blue&hide_border=true" />
  <img src="https://streak-stats.demolab.com/?user=PabloVillaplana&hide_border=true" alt="Pablo's GitHub contribution streak" />
</picture>
