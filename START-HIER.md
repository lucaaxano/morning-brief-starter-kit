# Morning Brief Starter Kit

Alles was du brauchst, um dir dein eigenes KI-Morgen-Briefing zu bauen.

## Was ist drin?

```
CLAUDE.md                              ← Dein System-Template (anpassen!)
.claude/skills/brief/SKILL.md          ← Morning Brief Skill (sofort nutzbar)
morning-brief-architektur.excalidraw   ← Architektur-Diagramm (editierbar)
```

## Schnellstart (5 Minuten)

### 1. Claude Code installieren
```bash
npm install -g @anthropic-ai/claude-code
```

### 2. Projektordner anlegen
```bash
mkdir mein-ki-system
cd mein-ki-system
```

### 3. Dateien aus diesem Kit kopieren
Kopiere `CLAUDE.md` und den `.claude/` Ordner in deinen Projektordner.

### 4. CLAUDE.md anpassen
Oeffne `CLAUDE.md` und ersetze alle `[PLATZHALTER]` mit deinen Daten.

### 5. MCP-Server einrichten
Der Starter-Skill braucht mindestens einen MCP-Server:
- **MS365** fuer Kalender + Mails → [Anleitung](https://github.com/softeria-labs/ms-365-mcp-server)
- **ClickUp** fuer Aufgaben → [Anleitung](https://github.com/anthropics/mcp-clickup)

### 6. Testen
```bash
claude
# Im Claude Code Terminal:
/brief
```

## Diagramm oeffnen

Die `.excalidraw` Datei kannst du auf zwei Wegen oeffnen:
- **Browser:** Geh auf excalidraw.com → Menue → Open → Datei auswaehlen
- **VS Code:** Installiere die "Excalidraw" Extension → Datei direkt oeffnen

Alles ist editierbar — ziehen, skalieren, Texte aendern.

## Naechste Schritte

1. Brief laeuft? → Erweitere um CRM-Daten (HubSpot, Pipedrive etc.)
2. Mehr Daten? → Fuege Finanzen hinzu (Banking API)
3. Automatisch? → Richte launchd/cron ein (laeuft jeden Morgen von alleine)
4. Aufs Handy? → Telegram Bot einrichten fuer Push-Zustellung

## Fragen?

- YouTube: Vollstaendiges Tutorial im Video
- LinkedIn: Luca Montalti
