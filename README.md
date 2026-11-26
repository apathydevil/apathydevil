# apathydevil

B.Sc. Artificial Intelligence and Cognitive Informatics, Germany.
Interested in machine learning and computer science in general.
Currently focused on backend development with Python.

## Featured projects

- **[bookmarks-api](https://github.com/apathydevil/bookmarks-api)** — REST API with FastAPI and SQLite (hand-written, parameterized SQL), full CRUD including partial updates, covered by a pytest suite
- **[task-manager-api](https://github.com/apathydevil/task-manager-api)** — CRUD API with FastAPI and SQLAlchemy 2.0 ORM, dependency-injected database sessions, tested with pytest
- **[speedtest-dashboard](https://github.com/apathydevil/speedtest-dashboard)** — FastAPI web app that reads a self-hosted Speedtest Tracker instance through its REST API and shows results, statistics, and history as server-rendered HTML; containerized with Docker, runs in my homelab
- **[speedtest-analysis](https://github.com/apathydevil/speedtest-analysis)** — analysis of 5,000 hourly speed tests from my homelab: API client with pagination, CSV export, pandas trend analysis (rolling averages) and a weekday-by-hour heatmap with seaborn

## Earlier projects

CLI tools written while learning Python: a [task manager](https://github.com/apathydevil/cli-task-manager) with JSON storage,
a [weather client](https://github.com/apathydevil/WeatherCLI) for a public API,
a [Markdown static site generator](https://github.com/apathydevil/markdown-static-site-generator), and others.

## Homelab

Ubuntu Server machine running self-hosted services with Docker Compose,
administered over SSH (key-based) and connected to my other devices through Tailscale.

- **Services:** Gitea (primary Git hosting for my projects), Vaultwarden, Filebrowser Quantum, Stirling PDF, Excalidraw, IT-Tools
- **Infrastructure and monitoring:** Pi-hole (network-wide DNS filtering), Uptime Kuma, Scrutiny (disk health), Glances, Dozzle (container logs), Speedtest Tracker
- **speedtest-dashboard:** own FastAPI application, containerized, reads Speedtest Tracker's API to show results without logging in
- Obsidian notes backed up via Git to Gitea over Tailscale

## Tech

- **Languages:** Python, Java, SQL
- **Backend:** FastAPI, Pydantic, SQLAlchemy, SQLite
- **Testing:** pytest
- **Tools:** Git, Docker / Docker Compose, uv
- **Operating systems:** Ubuntu Server (homelab), CachyOS (daily driver), Windows with WSL2

## Certifications

- [GitHub Foundations (GH-900)](https://learn.microsoft.com/en-us/users/apathydevil-6843/credentials/8627f08e7529b37a), November 2026

## Currently learning

- Data structures and algorithms
- CI with GitHub Actions
- Testing in depth (fixtures, mocking)

Open to remote working student (Werkstudent) positions in Python / backend development.
