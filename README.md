# Awesome Python Automation 2026 [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of Python tools, scripts, and libraries for automating everything — from web scraping to DevOps to daily routines.

## Contents

- [Web Scraping](#web-scraping)
- [Browser Automation](#browser-automation)
- [API Clients (No Key Needed)](#api-clients-no-key-needed)
- [Task Scheduling](#task-scheduling)
- [File & Data Processing](#file--data-processing)
- [DevOps & CI/CD](#devops--cicd)
- [Email & Notifications](#email--notifications)
- [Daily Automation Scripts](#daily-automation-scripts)
- [Testing](#testing)
- [AI & LLM Automation](#ai--llm-automation)

## Web Scraping

- [Scrapy](https://github.com/scrapy/scrapy) — Fast, high-level web crawling framework
- [BeautifulSoup](https://pypi.org/project/beautifulsoup4/) — HTML/XML parser for pulling data out of web pages
- [httpx](https://github.com/encode/httpx) — Async-ready HTTP client with HTTP/2 support
- [Selectolax](https://github.com/rushter/selectolax) — Fast HTML parser (25x faster than lxml)
- [Parsel](https://github.com/scrapy/parsel) — Scrapy's CSS/XPath selectors as standalone lib
- [requests-html](https://github.com/psf/requests-html) — Pythonic HTML parsing with JS rendering
- [MechanicalSoup](https://github.com/MechanicalSoup/MechanicalSoup) — Automate website interaction
- [Crawlee](https://github.com/apify/crawlee-python) — Apify's Python web scraping framework

## Browser Automation

- [Playwright](https://github.com/microsoft/playwright-python) — Cross-browser automation (Chromium, Firefox, WebKit)
- [Selenium](https://github.com/SeleniumHQ/selenium) — Battle-tested browser automation
- [Pyppeteer](https://github.com/pyppeteer/pyppeteer) — Python port of Puppeteer
- [DrissionPage](https://github.com/g1879/DrissionPage) — Combines browser control and requests
- [undetected-chromedriver](https://github.com/ultrafunkamsterdam/undetected-chromedriver) — Stealth Chrome automation
- [nodriver](https://github.com/ultrafunkamsterdam/nodriver) — Async successor to undetected-chromedriver that talks to Chrome directly
- [selenium-to-nodriver](https://github.com/YasakaH/selenium-to-nodriver) — CLI that scans a Selenium Python script and prints a line-by-line nodriver migration report

## API Clients (No Key Needed)

- [python-morning-briefing](https://github.com/spinov001-art/python-morning-briefing) — Weather + news + stocks in one script
- [python-reddit-api](https://github.com/spinov001-art/python-reddit-api) — Reddit data without API key
- [python-hn-api](https://github.com/spinov001-art/python-hn-api) — Hacker News API client
- [python-wikipedia-api](https://github.com/spinov001-art/python-wikipedia-api) — Wikipedia data extractor
- [python-github-api](https://github.com/spinov001-art/python-github-api) — GitHub public API wrapper

## Task Scheduling

- [APScheduler](https://github.com/agronholm/apscheduler) — In-process task scheduling
- [Celery](https://github.com/celery/celery) — Distributed task queue
- [schedule](https://github.com/dbader/schedule) — Human-friendly job scheduling
- [Huey](https://github.com/coleifer/huey) — Lightweight task queue
- [RQ (Redis Queue)](https://github.com/rq/rq) — Simple job queues backed by Redis
- [Dramatiq](https://github.com/Bogdanp/dramatiq) — Background tasks with Rabbitmq/Redis

## File & Data Processing

- [Pandas](https://github.com/pandas-dev/pandas) — Data analysis and manipulation
- [Polars](https://github.com/pola-rs/polars) — Lightning-fast DataFrame library
- [openpyxl](https://github.com/theorchard/openpyxl) — Read/write Excel files
- [python-docx](https://github.com/python-openxml/python-docx) — Create/modify Word documents
- [PyPDF2](https://github.com/py-pdf/pypdf) — PDF manipulation
- [Watchdog](https://github.com/gorakhargosh/watchdog) — File system event monitoring
- [pathlib](https://docs.python.org/3/library/pathlib.html) — Object-oriented filesystem paths (stdlib)

## DevOps & CI/CD

- [Fabric](https://github.com/fabric/fabric) — Remote execution and deployment
- [Invoke](https://github.com/pyinvoke/invoke) — Task execution tool
- [Ansible](https://github.com/ansible/ansible) — IT automation platform
- [Nox](https://github.com/wntrblm/nox) — Flexible test automation
- [Typer](https://github.com/tiangolo/typer) — CLI app builder
- [Click](https://github.com/pallets/click) — Composable command-line interface toolkit

## Email & Notifications

- [yagmail](https://github.com/kootenpv/yagmail) — Simple Gmail sending
- [python-telegram-bot](https://github.com/python-telegram-bot/python-telegram-bot) — Telegram Bot API wrapper
- [slack-sdk](https://github.com/slackapi/python-slack-sdk) — Slack API client
- [notifiers](https://github.com/liiight/notifiers) — Multi-platform notification library
- [apprise](https://github.com/caronc/apprise) — Push notifications to 100+ services

## Daily Automation Scripts

- [python-morning-briefing](https://github.com/spinov001-art/python-morning-briefing) — Automated morning routine (weather, news, stocks, GitHub)
- [build-weather-bot](https://github.com/spinov001-art/build-weather-bot) — Telegram weather bot, zero API keys
- [build-job-alert-bot](https://github.com/spinov001-art/build-job-alert-bot) — Remote job alerts via Telegram, 47 lines
- [build-price-tracker](https://github.com/spinov001-art/build-price-tracker) — Crypto price alerts via Telegram

## Testing

- [pytest](https://github.com/pytest-dev/pytest) — The Python testing framework
- [Robot Framework](https://github.com/robotframework/robotframework) — Test automation framework
- [Locust](https://github.com/locustio/locust) — Load testing tool
- [hypothesis](https://github.com/HypothesisWorks/hypothesis) — Property-based testing

## AI & LLM Automation

- [LangChain](https://github.com/langchain-ai/langchain) — LLM application framework
- [CrewAI](https://github.com/joaomdmoura/crewai) — AI agent orchestration
- [AutoGen](https://github.com/microsoft/autogen) — Multi-agent conversation framework
- [Instructor](https://github.com/jxnl/instructor) — Structured outputs from LLMs
- [LiteLLM](https://github.com/BerriAI/litellm) — Unified API for 100+ LLM providers

---

## Developer Tools

- [python-web-monitor](https://github.com/spinov001-art/python-web-monitor) — Track website changes, Telegram alerts
- [python-log-analyzer](https://github.com/spinov001-art/python-log-analyzer) — Parse Apache/Nginx/JSON logs, zero deps
- [python-api-tester](https://github.com/spinov001-art/python-api-tester) — REST API testing from command line
- [python-csv-toolkit](https://github.com/spinov001-art/python-csv-toolkit) — Clean, dedupe, merge CSV files

## Contributing

PRs welcome! Please follow the [Awesome guidelines](https://github.com/sindresorhus/awesome/blob/main/contributing.md).

## Related Lists

- [awesome-web-scraping-2026](https://github.com/spinov001-art/awesome-web-scraping-2026) — Web scraping tools
- [awesome-no-auth-apis](https://github.com/spinov001-art/awesome-no-auth-apis) — 200+ free APIs
- [awesome-mcp-servers-2026](https://github.com/spinov001-art/awesome-mcp-servers-2026) — MCP server ecosystem

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)
