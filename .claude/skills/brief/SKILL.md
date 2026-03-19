---
name: Morning Brief (Starter)
description: Taegliches Morgen-Briefing mit Kalender und Aufgaben. Vereinfachte Version zum Einstieg.
---

# Morning Brief — Starter Skill

Erstellt ein kompaktes Morgen-Briefing mit deinen heutigen Terminen und wichtigsten Aufgaben.

## Voraussetzungen

Dieser Skill braucht **2 MCP-Server** (nicht 5 wie die Vollversion):

1. **MS365 MCP** – fuer Kalender und E-Mails
   - Paket: `@softeria/ms-365-mcp-server`
   - Braucht: Azure AD App Registration mit Calendar.Read + Mail.Read

2. **ClickUp MCP** – fuer Aufgaben
   - Paket: `@anthropic/mcp-clickup`
   - Braucht: ClickUp API Key

Falls du andere Tools nutzt (Google Calendar, Todoist, Notion etc.),
passe die MCP-Calls in Schritt 2 entsprechend an.

---

## Workflow

### Schritt 1: Datum bestimmen (Hauptkontext)

Bestimme das heutige Datum und den Wochentag.
Erstelle `outputs/briefs/` falls nicht vorhanden.

### Schritt 2: Daten sammeln (Subagent)

Starte einen Subagent der folgende Daten parallel sammelt:

**Kalender (MS365):**
- Alle Termine heute (Start, Ende, Titel, Teilnehmer, Ort/Link)
- Anzahl Termine diese Woche

**Aufgaben (ClickUp):**
- Offene Aufgaben mit hoher Prioritaet (urgent + high)
- Ueberfaellige Aufgaben
- Heute faellige Aufgaben

**E-Mails (MS365):**
- Anzahl ungelesene E-Mails

Der Subagent gibt die gesammelten Daten als strukturiertes Markdown zurueck.

### Schritt 3: Brief generieren (Hauptkontext)

Generiere aus den Daten ein Briefing mit diesen 5 Bloecken:

---

**Block 1: Dein Tag auf einen Blick**
```
Datum | Wochentag | KW
Termine heute: X | Aufgaben offen: X | Ungelesene Mails: X
```

**Block 2: Termine heute**
Chronologische Liste aller Termine mit:
- Uhrzeit (Start – Ende)
- Titel
- Teilnehmer (wenn extern: Firma erwaehnen)
- Meeting-Link oder Ort

**Block 3: Top-Prioritaeten**
Maximal 5 Aufgaben, sortiert nach:
1. Ueberfaellig (rot)
2. Heute faellig
3. Hohe Prioritaet

**Block 4: Achtung**
Warnungen nur wenn zutreffend:
- Ueberfaellige Aufgaben (Anzahl + aelteste)
- Viele ungelesene Mails (> 10)
- Keine Aufgaben geplant (leerer Tag = Warnung)

**Block 5: Tipp**
Ein kurzer, konkreter Tipp basierend auf den Daten:
- Viele Termine? → "Blocke dir 30 Min fuer Deep Work"
- Ueberfaellige Tasks? → "Raeum heute mindestens 2 ab"
- Ruhiger Tag? → "Nutze die Ruhe fuer strategische Arbeit"

---

### Schritt 4: Speichern

Speichere das Briefing als:
```
outputs/briefs/YYYY-MM-DD.md
```

### Schritt 5: Ausgabe

Zeige das fertige Briefing dem User direkt im Terminal an.

---

## Erweiterungsmoeglichkeiten

Wenn der Basis-Skill funktioniert, kannst du ihn Schritt fuer Schritt erweitern:

| Erweiterung | MCP-Server | Was es bringt |
|-------------|-----------|---------------|
| CRM-Daten | HubSpot | Deal-Pipeline, Kontakt-Kontext fuer Termine |
| Finanzen | Qonto / Banking API | Kontostand, Cashflow-Warnung |
| Meeting-Summaries | Fireflies | Was im letzten Call besprochen wurde |
| PDF-Export | Python (WeasyPrint) | Branded PDF per E-Mail/Telegram |
| Audio-Version | ElevenLabs | Briefing zum Anhoeren |
| Auto-Zustellung | Telegram Bot API | Briefing aufs Handy, jeden Morgen |
| Scheduling | launchd / cron | Automatisch um 05:15 starten |

Jede Erweiterung ist unabhaengig — du kannst sie einzeln hinzufuegen.

---

## Tipps

- **Starte einfach:** Dieser Skill mit 2 Datenquellen ist absichtlich minimal. Erst wenn er zuverlaessig laeuft, erweitern.
- **Subagent-Pattern:** Der Subagent in Schritt 2 bekommt NUR die Datensammel-Aufgabe. Das haelt den Hauptkontext schlank und die Ergebnisse praeziser.
- **Anpassen:** Aendere die Bloecke, fuege welche hinzu, entferne was du nicht brauchst. Das ist DEIN System.
