# Fehlerbehebung

## `/playtest-live` startet keinen Assistenten

Mögliche Gründe:

- Deine Umgebung unterstützt keine lokalen Slash Commands.
- Der Skill wurde nicht im richtigen Skill-Ordner installiert.
- Die Umgebung hat Skills nicht neu geladen.

> [!TIP]
> **🤖 FÜR KI-AGENTEN** — Ausweich-Prompt, falls kein Slash-Command erkannt
> wird:
>
> ```text
> Nutze den PlayTest-Skill und starte einen Live-Play-Test.
> ```

Oder Installation prüfen:

```bash
ls ~/.codex/skills/playtest
ls ~/.claude/skills/playtest
```

## `PLAYTEST/` wird nicht ignoriert

Prüfen:

```bash
git check-ignore PLAYTEST/test.txt
```

Wenn nicht ignoriert:

```bash
echo "PLAYTEST/" >> .gitignore
```

> [!WARNING]
> **⚠️ FALLSTRICK** — `scripts/init_playtest.py` unterstützt den Parameter
> `--base`, um den Play-Test-Ordner umzubenennen (z. B. `--base PlayTest`).
> Die Funktion `ensure_gitignore()` im Script trägt dabei aber unabhängig vom
> gewählten `--base`-Wert immer nur den festen String `PLAYTEST/` in die
> `.gitignore` ein. Wird ein abweichender Basisordner genutzt, bleibt dieser
> **ungeschützt** und muss manuell in die `.gitignore` eingetragen werden.

## Script läuft nicht

Prüfen:

```bash
python3 --version
python3 scripts/init_playtest.py --mode local --root .
```

Wenn Python fehlt, Struktur manuell anlegen.

## Live-Test darf nicht schreiben

Dann read-only testen:

```text
Teste live nur lesend. Keine Registrierung, kein Speichern, keine Datenänderung.
```

## Kein sicherer Rückbau möglich

Nicht schreiben.

Stattdessen:

- UI öffnen,
- Validierung prüfen,
- Speichern nicht ausführen,
- fehlenden Rückbaupfad als Risiko dokumentieren.

## Playwright findet keine Texte

Manche Apps rendern stark in Canvas oder Shadow DOM.

Alternativen:

- Screenshots visuell prüfen,
- API-Endpunkte ergänzend testen,
- stabile Test-IDs einbauen,
- Accessibility/Semantics verbessern,
- Browser-Konsole und Netzwerk prüfen.

## Agent schreibt zu viel

> [!TIP]
> **🤖 FÜR KI-AGENTEN** — Nutze Caveman oder fordere kurze Protokolle:
>
> ```text
> Nutze knappe Protokolle. Keine langen Erklärungen, nur Status, Beobachtung, Bug, Todo.
> ```

> [!NOTE]
> **👤 FÜR ENTWICKLER** — Die Klon-Adresse in der README
> (`AI-PlayTest-Skill`) weicht vom tatsächlichen Repository-Namen
> (`MGD_AI-PlayTest_SKILL`) ab. Wenn ein Klon-Befehl aus README oder Wiki
> fehlschlägt, prüfe zuerst die korrekte Repository-Adresse auf GitHub. Siehe
> auch [[Schnellstart]].
