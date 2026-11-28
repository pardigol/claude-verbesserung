# claude-verbesserung

Dieses Repo enthält keinen Produktcode. Es enthält Claude-Konfiguration:
Agents, Skills und Slash-Commands, mit denen ich meine Arbeit mit Claude verbessere.

## Was hier liegt

- `.claude/agents/` — Agent-Definitionen. Markdown mit YAML-Frontmatter
  (`name`, `description`, optional `tools`, `model`).
- `.claude/settings.json` — Permission-Allowlist für lesende Befehle.
- `notes/` — Berichte und Befunde aus Optimierungsläufen.

## Beim Arbeiten an Agents und Skills

Die `description` im Frontmatter ist der Auslöser, nicht der Titel. Sie muss die Wörter
enthalten, die ich tatsächlich tippe, sonst löst der Agent nie aus.

Prüf Frontmatter-Felder, Settings-Keys und Hook-Events gegen
`https://code.claude.com/docs/en/<thema>`, API-Parameter und Modell-IDs gegen
`https://platform.claude.com/docs`, statt sie aus dem Gedächtnis zu schreiben. Ein erfundener
Key bricht das Setup lautlos — es gibt keine Fehlermeldung.

Änderungen hier wirken erst in einer neuen Session.
