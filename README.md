# claude-verbesserung

Claude-Konfiguration als Repo: Agents und Skills, die meine Arbeit mit Claude verbessern.

## Inhalt

| Pfad | Zweck |
|---|---|
| `.claude/agents/claude-optimizer.md` | Prüft das Claude-Setup eines Projekts — CLAUDE.md, Settings, Skills, Hooks, Permission-Prompts — und dazu Code, der die Claude-API aufruft |
| `.claude/settings.json` | Permission-Allowlist für lesende Befehle |
| `notes/` | Berichte aus Optimierungsläufen |

## Benutzen

In einer Session mit diesem Repo:

```
Nutze den claude-optimizer, um das Setup in <projekt> durchzusehen.
```

Projektweit statt nur hier: die Agent-Datei nach `~/.claude/agents/` kopieren.

## Cloud-Umgebung

Umgebung `claude-verbesserung` (persönlich, begrenztes Netzwerk).

Kein Setup-Skript, keine Secrets, keine Variablen — das Repo ist Markdown und JSON, es
gibt nichts zu installieren. Freigegeben ist ein einziger zusätzlicher Host:
`docs.anthropic.com`, der auf `platform.claude.com/docs` weiterleitet. Erreichbar sind
`code.claude.com`, `docs.claude.com` und `platform.claude.com` in Cloud-Sessions
ohnehin.

## Nach Änderungen

Agents werden beim Session-Start geladen. Eine Änderung an einer Agent-Datei wirkt erst
in der nächsten Session.
