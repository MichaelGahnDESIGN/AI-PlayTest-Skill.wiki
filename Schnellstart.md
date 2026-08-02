# Schnellstart

Der Skill ist ein normales Markdown-Skill-Repository. Du kannst ihn in verschiedenen Agentenumgebungen verwenden.

> [!NOTE]
> **👤 FÜR ENTWICKLER** — Die Installation ist ein einmaliger, manueller
> Schritt: Repository in den Skill-Ordner deiner Umgebung klonen. Ein
> Paketmanager oder Installer existiert laut Repository nicht.

## Codex

```bash
mkdir -p ~/.codex/skills
git clone https://github.com/MichaelGahnDESIGN/AI-PlayTest-Skill.git ~/.codex/skills/playtest
```

## Claude Code

```bash
mkdir -p ~/.claude/skills
git clone https://github.com/MichaelGahnDESIGN/AI-PlayTest-Skill.git ~/.claude/skills/playtest
```

> [!WARNING]
> **⚠️ FALLSTRICK** — Die Klon-Befehle in der README verweisen auf
> `github.com/MichaelGahnDESIGN/AI-PlayTest-Skill`. Der tatsächliche
> Git-Remote dieses Repositories lautet jedoch
> `github.com/MichaelGahnDESIGN/MGD_AI-PlayTest_SKILL` (mit `MGD_`-Präfix und
> Unterstrich statt Bindestrich vor „SKILL"). Prüfe vor dem Klonen, welche der
> beiden Adressen tatsächlich erreichbar ist.

## Projektlokal

Du kannst den Skill auch direkt in ein Projekt legen:

```bash
mkdir -p .ai-skills
git clone https://github.com/MichaelGahnDESIGN/AI-PlayTest-Skill.git .ai-skills/playtest
```

Dann dem Agenten sagen:

```text
Nutze den Skill in .ai-skills/playtest und mache einen Play-Test.
```

## Erster Einsatz

Danach kannst du in einem Projekt zum Beispiel schreiben:

> [!TIP]
> **🤖 FÜR KI-AGENTEN** — Kopierfertiger Einstiegs-Prompt für einen lokalen
> Play-Test:
>
> ```text
> /playtest
> Teste die neue Registrierungsstrecke aus Sicht eines neuen Nutzers.
> ```

Oder für eine Live-Umgebung:

> [!TIP]
> **🤖 FÜR KI-AGENTEN** — Kopierfertiger Einstiegs-Prompt für einen
> Live-Play-Test:
>
> ```text
> /playtest-live
> Teste den Admin-Editor live. Erstelle vorher ein Backup, nutze nur temporäre Testdaten und setze am Ende alles zurück.
> ```

`/playtest` und `/playtest-live` sind Prompt-Konventionen. Ob sie als echte Slash-Commands erscheinen, hängt von deiner Agentenumgebung ab. Der Skill reagiert auch auf normale Formulierungen wie „Mach einen lokalen Play-Test“ oder „Teste das live aus Nutzersicht“.

## Slash Commands

Das Repository enthält Vorlagen für:

```text
.claude/commands/playtest.md
.claude/commands/playtest-live.md
.codex/commands/playtest.md
.codex/commands/playtest-live.md
```

Ob diese automatisch als echte Slash Commands erscheinen, hängt von deiner Umgebung ab. Wenn nicht, funktionieren die Prompts trotzdem:

```text
Nutze den PlayTest-Skill und starte /playtest-live.
```

## Funktionstest nach Installation

In einem beliebigen Testprojekt:

```bash
python3 ~/.codex/skills/playtest/scripts/init_playtest.py --mode local --root .
```

Erwartet:

```text
PLAYTEST/
└── Playtest-local_DD-MM-YYYY-1/
    ├── Test-Aufgabe.md
    ├── Test-Protokoll.md
    ├── Test-Auswertung.md
    ├── Test-Bugfix.md
    ├── Test-Todo.md
    ├── Test-Verbesserungsvorschlaege.md
    └── Artefakte/
```

Außerdem sollte `.gitignore` den Eintrag `PLAYTEST/` enthalten.

> [!NOTE]
> **👤 FÜR ENTWICKLER** — Das Script `scripts/init_playtest.py` ist
> abhängigkeitsfrei (nur Python-Standardbibliothek) und trägt bei jedem Lauf
> unabhängig vom `--base`-Parameter fest den String `PLAYTEST/` in die
> `.gitignore` ein. Details und ein bekannter Sonderfall dazu stehen in
> [[Fehlerbehebung]].
