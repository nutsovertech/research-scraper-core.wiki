
This is a reusable shared repo called: research-scraper-core

Goal:
A local-first, headless scraping engine reusable across projects, with 3 scrape levels and fallback providers.

--------------------------------------------------

CORE REQUIREMENTS

- Headless by default
- Playwright for rendered/tabbed scraping
- Structured JSON output
- Save raw HTML + screenshots + logs
- No hardcoding of specific websites in core engine
- Template-based extraction
- Modular provider system
- Local-first → fallback escalation

--------------------------------------------------

SCRAPE LEVELS

Level 1: simple public pages (requests + parser)
Level 2: rendered/tabbed pages (Playwright)
Level 3: bot-aware scraping (Playwright hardened mode)

--------------------------------------------------

FALLBACK PROVIDERS

Implement adapters for:
- Firecrawl
- ZenRows
- Supadata

Policy:
1. Try Level 1 → Level 2 → Level 3
2. Only if extraction fails, use providers
3. Use free-tier providers first
4. If one fails (quota / parsing / block), try next
5. Provider usage must be modular and configurable

Credentials:
- Read from env (.env)
- Do NOT hardcode keys

--------------------------------------------------

REPO STRUCTURE

engines/
  simple/
  tabbed/
  bot_aware/

providers/
  firecrawl/
  zenrows/
  supadata/

templates/
  generic_page/
  tabbed_page/
  social_media/

schemas/
  job.py
  result.py

storage/
  screenshots/
  raw/
  json/
  logs/

server/
  api.py

tests/
  templates/
  providers/

--------------------------------------------------

JOB MODEL

Each job must support:
- job_id
- url / list of urls
- template
- scrape_level
- fallback_allowed
- provider_policy
- status
- result_path
- screenshot_path
- raw_html_path
- error
- timing

--------------------------------------------------

API ENDPOINTS

Expose local API:

POST /job/create
POST /job/run
GET /job/{id}
GET /job/{id}/result
GET /jobs

--------------------------------------------------

TEMPLATES

Create sample templates (for testing only):
- INDmoney (tabbed finance page)
- Morningstar (tabbed finance page)

Do NOT hardcode these into core engine.
Keep them inside templates only.

--------------------------------------------------

OUTPUT PER RUN

- structured JSON
- raw HTML snapshot
- screenshot(s)
- logs
- status

--------------------------------------------------

RULES

- No monolithic script
- Keep engine generic, templates site-specific
- Always store raw + screenshot for Level 2/3
- Prefer local scraping before external providers
- Escalate only when needed
- Do not call providers by default

--------------------------------------------------

DELIVER IN 2 PHASES

Phase 1:
- repo scaffold
- architecture
- interfaces
- README
- AGENTS.md
- .env.example

Phase 2:
- engine implementations
- provider adapters (Firecrawl, ZenRows, Supadata)
- templates (INDmoney, Morningstar)
- tests

--------------------------------------------------

AGENTS.md RULES

- always try local scrape first
- use lowest scrape level possible
- escalate only on failure
- never hardcode credentials
- keep providers modular
- store screenshots and raw html
- keep templates separate from engine

--------------------------------------------------

Do not overbuild UI.
Focus on engine + API + templates first.