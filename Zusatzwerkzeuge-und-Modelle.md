# Zusatzwerkzeuge und Modelle

Der PlayTest-Skill bleibt absichtlich allgemein. Zusatzwerkzeuge können ihn deutlich stärker machen.

## Der Skill fragt zuerst

> [!TIP]
> **🤖 FÜR KI-AGENTEN** — Vor der Nutzung von Zusatzwerkzeugen erst fragen,
> außer der Nutzer hat sie bereits ausdrücklich angefordert:
>
> ```text
> Ich habe Playwright, Superpowers und einen DEV-Skill gefunden.
> Darf ich sie für diesen Play-Test nutzen?
> ```

## Empfohlene Zusatzwerkzeuge

### Playwright oder Browser-Tools

Gut für:

- echte Klickpfade,
- Screenshots,
- Konsolenfehler,
- Netzwerkfehler,
- mobile Viewports,
- Regressionstests.

### Superpowers-Skills

Gut für:

- strukturierte Planung,
- systematisches Debugging,
- Test-Driven Development,
- Verifikation vor Abschluss,
- Code Review.

### Caveman-Skills

Gut für:

- sehr kurze Statusmeldungen,
- kompakte Protokollzusammenfassungen,
- geringeren Tokenverbrauch.

### Sub-Agenten und Multi-Agenten

Gut für:

- mehrere Nutzerrollen,
- Admin und Nutzer parallel,
- Spieler und Spielleiter,
- Käufer und Support,
- Reviewer und Redakteur.

### DEV-/Deploy-Skills

Gut für:

- Backup,
- Restore-Plan,
- Staging,
- Live-Checks,
- Deploy-Prüfung,
- Rückbau.

## Modell-Empfehlungen

> [!NOTE]
> **👤 FÜR ENTWICKLER** — Welches Modell du für die Agentenumgebung wählst,
> ist eine Konfigurationsentscheidung von dir, nicht des Skills selbst.

Kurzfassung:

- einfache lokale Tests: schnelles, günstiges Coding-/Reasoning-Modell reicht oft.
- komplexe Live-Tests: stärkeres Reasoning-/Coding-Modell nutzen.
- riskante Admin-, Datenbank-, Zahlungs- oder Deploy-Tests: bestes verfügbares Modell nutzen.

Beispiele laut README:

- Claude Code: Sonnet 4.6 oder höher, bei sehr riskanten Aufgaben Opus 4.8 oder aktueller.
- ChatGPT Codex: GPT-5-Codex oder neuestes Codex-Modell.
- ChatGPT Cowork: GPT-5.5 oder aktuelles bestes Reasoning-/Coding-Modell.

> [!WARNING]
> **⚠️ FALLSTRICK** — Modellnamen ändern sich schnell. Die obigen Beispiele
> stammen aus der aktuellen README und können bereits veraltet sein. Nutze im
> Zweifel das aktuell beste Coding-/Agentenmodell deiner Umgebung statt dich
> starr an die genannten Versionsnummern zu halten.
