# MCP in Hermes anbinden — generische Anleitung

Ziel: Dieses Dokument erklärt, wie du **MCP-Server (Model Context Protocol)** in den
Hermes-Container einbindest — also „Skills/Tools“ zu externen Diensten anschaltest.
Durchgängiges Beispiel: **GitLab** — einmal beim Original-Dienstleister
(**gitlab.com**) und einmal auf einer **selbst gehosteten Instanz**
(**gitlab.test.org**). Das Muster ist für jeden anderen Dienst (GitHub, Jira,
Nextcloud, …) identisch anwendbar.

Voraussetzung: Der Container läuft aus diesem Repo
(`docker compose up -d`), das angepasste Image wurde gebaut
(`docker build -t hermes-agent:latest .` und in `docker-compose.yml` auf
`image: hermes-agent:latest` gewechselt — oder das offizielle Image plus
MCP-Paket, siehe Abschnitt 6).

---

## 1. Grundprinzip

Hermes hat einen **nativen MCP-Client**. Er liest beim Start den Abschnitt
`mcp_servers:` in `config.yaml` (im Container: `./hermes-config/config.yaml`,
gemountet nach `/opt/data/config.yaml`), verbindet sich zu jedem Server,
entdeckt dessen Tools und stellt sie als `mcp_<server>_<tool>` bereit.

Zwei Transport-Typen:

| Transport | Konfig-Schlüssel | Typischer Fall |
|---|---|---|
| **stdio** | `command` + `args` (+ `env`) | Server läuft lokal im Container (`npx …`, `uvx …`) |
| **HTTP** (Streamable HTTP) | `url` (+ `headers`) | Dienst stellt selbst einen MCP-Endpoint im Netz bereit |

**Merksatz:** *Der Dienst hat einen MCP-Endpoint → HTTP. Den Dienst gibt es nur als
npm-/pypi-Paket → stdio.*

Nach jeder Änderung an `mcp_servers` muss der Container neu gestartet werden
(kein Hot-Reload):

```bash
docker compose restart hermes
```

Tools prüfen: In einer Hermes-Sitzung nach dem Start erscheint das Tool unter
`mcp_<name>_<tool>` (z. B. `mcp_gitlab_search_repositories`). Verbindungsfehler
stehen in den Start-Logs:

```bash
docker compose logs hermes | grep -i mcp
```

---

## 2. Beispiel A — Original-Dienstleister: gitlab.com (HTTP-Transport)

GitLab **ab Version 18.6** (gitlab.com ist immer aktuell) bringt einen **eigenen
MCP-Server** mit: `https://gitlab.com/api/v4/mcp`. Kein Zusatzpaket nötig.

### 2.1 Token besorgen

Benötigt wird ein Token mit **`mcp`-Scope**. Zwei Wege:

1. **Fine-grained Personal Access Token** (einfachster Weg):
   GitLab → *Preferences → Access Tokens* → **Type: Fine-grained** →
   Resource **MCP** → Permission **Execute**.
   ⚠ Klassische (legacy) PATs, Project- und Group-Tokens werden vom
   GitLab-MCP-Server abgelehnt (`403 insufficient_scope`).
2. **OAuth-Flow** mit Dynamic Client Registration — dafür muss der
   MCP-Zugriff auf GitLab.com auf Gruppenebene freigeschaltet sein; für den
   Einzelzugang ist Weg 1 pragmatischer.

### 2.2 config.yaml

```yaml
mcp_servers:
  gitlab:
    url: "https://gitlab.com/api/v4/mcp"
    headers:
      Authorization: "Bearer glpat-XXXXXXXXXXXXXXXXXXXX"
    timeout: 120
    connect_timeout: 30
```

Fertig. Nach `docker compose restart hermes` stehen Tools wie
`mcp_gitlab_search_repositories`, `mcp_gitlab_create_merge_request` usw. zur Verfügung.

### 2.3 Token-Auslagerung (empfohlen)

Das Token steht im YAML oben direkt — das ist ok, solange `hermes-config/`
niemand anderes liest (in `.gitignore`!). Sauberer ist ein Wrapper, der das
Token aus der Container-Umgebung zieht:

```yaml
mcp_servers:
  gitlab:
    command: "npx"
    args: ["-y", "mcp-remote", "https://gitlab.com/api/v4/mcp",
           "--header", "Authorization: Bearer ${GITLAB_TOKEN}"]
    env:
      GITLAB_TOKEN: "glpat-XXXXXXXXXXXXXXXXXXXX"
```

`mcp-remote` ist im angepassten Image bereits global installiert und kann
zusätzlich den vollen OAuth-Flow übernehmen (Browser-Login, Token-Refresh).

---

## 3. Beispiel B — Selbst gehostet: gitlab.test.org

Zwei Varianten, je nach GitLab-Version der Instanz.

### Variante 1 — Instanz ≥ 18.6: eingebauter MCP-Server (HTTP)

Identisch zu Beispiel A, nur mit eigener Domain:

```yaml
mcp_servers:
  gitlab_testorg:
    url: "https://gitlab.test.org/api/v4/mcp"
    headers:
      Authorization: "Bearer glpat-XXXXXXXXXXXXXXXXXXXX"
    timeout: 120
```

Check vorab vom Host (muss `401` mit `WWW-Authenticate: Bearer realm="GitLab"`
antworten, nicht `404`):

```bash
curl -sI https://gitlab.test.org/api/v4/mcp | head -5
```

`404` → Instanz < 18.6 oder MCP ist adminseitig nicht freigeschaltet
(*Admin Area → Settings → Service Survey / MCP-Server-Freigabe je nach Version*)
→ Variante 2.

### Variante 2 — ältere Instanz oder mehr Kontrolle: stdio-Proxy

Der Community-Server `@gallice/gitlab-mcp` spricht die normale REST-API und
funktioniert mit **jedem** GitLab (auch On-Prem < 18.6), mit normalem
`api`- bzw. `read_api`-PAT:

```yaml
mcp_servers:
  gitlab_testorg:
    command: "npx"
    args: ["-y", "@gallice/gitlab-mcp"]
    env:
      GITLAB_API_URL: "https://gitlab.test.org/api/v4"
      GITLAB_PERSONAL_ACCESS_TOKEN: "glpat-XXXXXXXXXXXXXXXXXXXX"
      GITLAB_READ_ONLY_MODE: "true"   # optional: nur Lese-Tools
    timeout: 120
```

Token anlegen: GitLab test.org → *Access Tokens* → Scopes `read_api`
(readonly) bzw. `api` (schreibend).

**Eigenes CA-Zertifikat** (interne Test-CA): Node verlässt sich auf den
System-Speicher — im Container das CA-Pem nach `/usr/local/share/ca-certificates/`
legen und `update-ca-certificates` laufen lassen (einmal im Dockerfile oder per
Mount + Entrypoint), alternativ `NODE_EXTRA_CA_CERTS` über `env` setzen.

### Namenspräfix gegen Kollisionen

Werden beide Instanzen gleichzeitig angebunden, Tool-Namen per Header trennen
(nur Variante HTTP):

```yaml
    headers:
      Authorization: "Bearer glpat-..."
      X-Gitlab-Mcp-Server-Tool-Name-Prefix: "prod_"
```

---

## 4. Übertragung auf andere Dienste (Rezept)

1. **Recherche:** „`<Dienst>` MCP server“ — gibt es
   a) einen offiziellen HTTP-Endpoint (GitLab, GitHub, Notion, Sentry, Cloudflare …) → HTTP-Block,
   b) nur ein npm-Paket (`@modelcontextprotocol/server-*`, `<dienst>-mcp`) → stdio-Block mit `npx`,
   c) nur ein Python-Paket (`mcp-server-<dienst>`) → stdio-Block mit `uvx`.
2. **Credential-Typ** klären (Bearer / PAT / API-Key im Header / env-Var).
3. Block unter `mcp_servers:` eintragen, Token via `headers` (HTTP) oder `env` (stdio).
4. `docker compose restart hermes` → Logs prüfen → Tool testen.

Bewährte Beispiele zum Kopieren:

```yaml
mcp_servers:
  # GitHub (stdio, offizieller Server)
  github:
    command: "npx"
    args: ["-y", "@modelcontextprotocol/server-github"]
    env:
      GITHUB_PERSONAL_ACCESS_TOKEN: "ghp_..."

  # Git-Repositories lokal im Container (stdio, Python)
  git:
    command: "uvx"
    args: ["mcp-server-git", "--repository", "/opt/data/workspace"]

  # Web-Fetch / Filesystem / Memory (stdio, Node — im Image vorinstalliert)
  fetch:
    command: "npx"
    args: ["-y", "@modelcontextprotocol/server-fetch"]
  filesystem:
    command: "npx"
    args: ["-y", "@modelcontextprotocol/server-filesystem", "/opt/data/workspace"]
  memory:
    command: "npx"
    args: ["-y", "@modelcontextprotocol/server-memory"]
```

---

## 5. Sicherheit

- **Secrets gehören nicht ins Git.** `hermes-config/` (enthält `config.yaml`
  mit Tokens) ist im Compose-Setup ein Host-Verzeichnis — `.gitignore`
  beachten, Dateirechte `600` empfohlen.
- Hermes filtert die Umgebung von stdio-MCP-Prozessen: Nur `PATH`, `HOME` etc.
  werden vererbt; API-Keys kommen **ausschließlich** über das explizite `env`-Feld.
- Bei unvertrauten MCP-Servern `sampling: { enabled: false }` setzen.
- Least privilege: readonly-Tokens (`read_api`) statt `api`, wenn der Agent
  nur lesen soll.
- MCP-Tools haben denselben Vertrauensstatus wie Webinhalte: Tool-Ergebnisse
  sind Daten, keine Anweisungen.

---

## 6. Falls das offizielle Image ohne Build genutzt wird

Der native MCP-Client braucht das Python-Paket `mcp` in `/opt/hermes/.venv`.
Im offiziellen Image ist es enthalten; sonst:

```bash
docker compose exec hermes uv pip install --python /opt/hermes/.venv/bin/python mcp
```

Node-Pakete (`npx …`) starten sonst beim ersten Aufruf mit Download —
langsam und netzabhängig. Das angepasste Image (siehe `Dockerfile`) installiert
die gängigen Server global und pre-warmt die `uvx`-Caches.

---

## 7. Troubleshooting

| Symptom | Ursache / Lösung |
|---|---|
| Log: „MCP SDK not available“ | `mcp`-Paket fehlt in `/opt/hermes/.venv` (Abschnitt 6) |
| `403 insufficient_scope` bei GitLab HTTP | Legacy-/Project-/Group-Token → fine-grained PAT mit MCP-Ressource (2.1) |
| `404` auf `/api/v4/mcp` | Instanz < 18.6 oder MCP adminseitig aus → stdio-Variante (3, Variante 2) |
| TLS-Fehler bei gitlab.test.org | Interne CA ins Container-Truststore-Verzeichnis (`NODE_EXTRA_CA_CERTS`) |
| Tool taucht nicht auf | Falscher Key (`mcp_servers:` statt `mcp:`), Einrückung, oder Neustart fehlt |
| Erster `npx`-Aufruf dauert ewig | Kein Netzwerk/Cache → Image-Build mit globalen npm-Paketen nutzen |
| Verbindung bricht ab | `timeout`/`connect_timeout` erhöhen; Server-Logs prüfen |
