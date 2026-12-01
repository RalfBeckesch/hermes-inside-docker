# Coding-Subagenten aus Hermes heraus steuern (opencode, Claude Code)

Das Image bringt zwei externe Coding-Agenten als CLI mit: **OpenCode**
(`opencode`) und **Claude Code** (`claude`). Hermes ist dabei der **Orchestrator**:
Er startet die Agenten per `terminal`-Tool, füttert sie, beobachtet sie und
liefert das Ergebnis zurück — genau umgekehrt als „Hermes in Claude reinschreiben“.

## Warum sinnvoll — und wo die Grenze ist

| | Hermes selbst coden | Externer Coding-Agent |
|---|---|---|
| Kontext | Hermes kennt Workspace, Memory, Skills | Agent startet nüchtern, braucht CLAUDE.md/AGENTS.md |
| Parallelität | ein Denkstrang | mehrere Agenten parallel in Worktrees |
| Modell | Dein Hermes-Modell | separates Modell/Abo (z. B. Claude Pro/Max, OpenCode+OpenRouter) |
| Sinnvoll wenn | alles Standardmäßige | zweites Modell als Reviewer, parallele Features, Abo-Nutzung |

**Faustregel:** Nicht den Agenten wechseln, weil Hermes eine Aufgabe hat —
sondern weil das **Modell/Domäne** einen Vorteil bringt (z. B. Claude-Code-Review
mit Opus als unabhängiger Reviewer über Hermes-Code).

## Alternative OpenAI-URL + eigener Key (z. B. ai.ascas.de) — eingerichtet

opencode bekommt die alternative Basis-URL und den Key über seine eigene
Config, **ohne** dass irgendwo ein Key im Klartext steht. Setup im Container:

1. Key kommt aus der Container-Umgebung: `HERMES_CUSTOM_AI_ASCAS_DE_API_KEY`
   (liegt bereits in `hermes-config/.env`, wird von Hermes vererbt).
2. Config-Datei: `~/.config/opencode/opencode.json` (Container-HOME ist
   `/opt/data/home` → persistent in `hermes-config/home/`):

```json
{
  "$schema": "https://opencode.ai/config.json",
  "provider": {
    "ascas": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "ASCAS AI (ai.ascas.de)",
      "options": {
        "baseURL": "https://ai.ascas.de/api/v1/",
        "apiKey": "{env:HERMES_CUSTOM_AI_ASCAS_DE_API_KEY}"
      },
      "models": { "halogen-qwen3.8-flash-next": { "name": "Qwen3.8 Flash (halogen)" } }
    }
  },
  "model": "ascas/halogen-qwen3.8-flash-next"
}
```

3. Verifiziert (real gelaufen):
   `npx -y opencode-ai@latest run 'Respond with exactly: OPENCODE_SMOKE_OK'`
   → `OPENCODE_SMOKE_OK`.

Andere Provider nach demselben Muster: neuen `provider`-Block mit `npm:
"@ai-sdk/openai-compatible"`, eigener `baseURL` + `apiKey`-env-Platzhalter,
Modell-IDs müssen exakt den Namen aus `GET <baseURL>/models` entsprechen
(sonst „Model not found“). Pro-Aufruf auch möglich:
`opencode run --model ascas/<modell> '…'`.

## Vor dem ersten Einsatz: Auth einrichten (einmalig, persistent)

Die Config-Verzeichnisse liegen unter `/opt/data` (= `hermes-config/` auf dem
Host, persistent). Host-Verzeichnisse sind unter den Hermes-Namen umzubenennen:

```bash
# OpenCode: nutzt Provider-Keys aus der Umgebung ODER eigenen Login
docker compose exec hermes opencode auth login

# Claude Code: Browser-OAuth ist im Container unbequem — API-Key Weg:
# In hermes-config/.env (bzw. compose environment): ANTHROPIC_API_KEY=***
docker compose exec hermes claude auth status
```

Vorsicht: `claude` schreibt Sessions/Settings nach `~/.claude` — das ist im
Container `/opt/data/.claude`? Nur wenn `HOME=/opt/data` gesetzt ist (ist im
Hermes-Image der Fall). Sonst temporären HOME setzen: `HOME=/opt/data claude …`.

## Muster 1 — One-Shot (bevorzugt, kein PTY)

```python
# Hermes-terminal-Aufruf, den ich nutze:
terminal(command="opencode run 'Fix the retry bug in src/api.py and run the tests'",
         workdir="/opt/data/workspace/<repo>", timeout=300)

terminal(command="claude -p 'Review this diff for bugs and security issues' "
                  "--allowedTools Read --max-turns 5 --output-format json",
         workdir="/opt/data/workspace/<repo>", timeout=180)
```

Beides als **Subagent-Ersatz** nutzbar: Hermes übergibt Aufgabe + Dateien,
der Agent arbeitet autonom, Hermes verifiziert das Ergebnis (Tests, Diff) und
berichtet.

## Muster 2 — Interaktiv via tmux (iterative Arbeit)

```bash
tmux new-session -d -s oc -x 140 -y 40 'cd /opt/data/workspace/<repo> && opencode'
tmux send-keys -t oc 'Implementiere Feature X' Enter
tmux capture-pane -t oc -p -S -50        # Fortschritt lesen
tmux send-keys -t oc 'Jetzt noch Tests' Enter
tmux send-keys -t oc $'\x03'             # beenden (NICHT /exit bei opencode)
```

Claude-Code-Äquivalent: `claude -p` für One-Shot, `claude` in tmux für
Multi-Turn; Trust-Dialog beim ersten Start mit Enter bestätigen.

## Muster 3 — Parallel (mehrere Agenten, getrennte Worktrees)

```bash
git -C repo worktree add ../repo-wt1 -b feat-a
git -C repo worktree add ../repo-wt2 -b feat-b
tmux new-session -d -s a 'cd repo-wt1 && opencode run "Feature A"'
tmux new-session -d -s b 'cd repo-wt2 && claude -p "Feature B" --max-turns 20'
```

## Delegation aus einer Hermes-Sitzung heraus

In einer laufenden Hermes-Sitzung genügt der Auftrag:

> „Nutze opencode als Subagenten: …“ bzw. „Lass Claude Code den Diff reviewen: …“

Hermes (mit den Skills `opencode` / `claude-code`) wählt dann das passende
Muster selbst. Auch kombinierbar: Hermes schreibt → Claude-Code reviewt
(`claude -p` mit gepipedem `git diff`) → Hermes korrigiert.

## Kosten-/Schranken-Hinweise

- `--max-turns` (claude) bzw. klare Task-Abgrenzung (opencode) setzen — sonst
  Endlosschleifen auf Kosten des jeweiligen Anbieters.
- Die Agenten erben **keine** Hermes-Skills/Memory; Kontext gehört in CLAUDE.md /
  AGENTS.md / `-f`-Anhänge.
- `--dangerously-skip-permissions` nur in Wegwerf-Worktrees; im Container ohnehin
  die Rechte des Containers begrenzt bleiben.
- **Codex (`@openai/codex`) ist bewusst nicht installiert** — kein OpenAI-Abo
  vorhanden; auf Wunsch eine Zeile im Dockerfile ergänzen.

## Verifikation nach dem Build

```bash
docker compose exec hermes opencode --version
docker compose exec hermes claude --version
docker compose exec hermes tmux -V
docker compose exec hermes node -e "console.log(require('playwright').chromium.executablePath())"
```
