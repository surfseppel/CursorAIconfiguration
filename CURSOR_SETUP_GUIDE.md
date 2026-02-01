# Cursor Setup Guide (Windows)

## Voraussetzungen

- **Eigener Windows-Nutzer anlegen** (empfohlen)

## Installation

1. Download von https://cursor.sh (Windows `.exe` Installer)
2. Installer ausführen und Anweisungen folgen
3. Cursor starten und Konto erstellen/anmelden

## PlatformIO Setup

1. Extension installieren: `Strg+Shift+X` → "PlatformIO IDE" suchen → Install

## Git Setup (Optional), wenn man mit Github herumspielen möchte

1. Git installieren: https://git-scm.com/download/win (muss separat installiert werden, nicht über Extensions)
2. Konfiguration im Terminal (`Strg+Shift+Ö`):
   ```bash
   git config --global user.name "Ihr Name"
   git config --global user.email "ihre.email@example.com"
   ```

## Wichtige Shortcuts

| Aktion | Shortcut |
|--------|----------|
| Command Palette | `Strg+Shift+P` |
| Datei suchen | `Strg+P` |
| Terminal | `Strg+Shift+Ö` |
| Source Control | `Strg+Shift+G` |
| Cursor Chat | `Strg+L` (Cursor KI-Chatfenster öffnen) |
| Composer | `Strg+I` (Composer-Fenster für längere Prompts öffnen) |
| Formatierung | `Shift+Alt+F` |

## Settings Cursor

Öffnen: `Strg+,`

### Empfohlene Einstellungen

- **Auto Run** (unter "Agents"): "Run Everything" aktivieren

### Empfohlene Regel

In Cursor Settings (`Strg+Shift+P` → "Rules and Commands: User Rules") hinzufügen:

```
Assume the development environment is Windows 11. Use Windows paths and PowerShell or CMD commands unless explicitly told otherwise. Use platformio with esp32 for arduino projects.

Always generate:
- shortest functionally equivalent code
- descriptive variable names (no i,j,k)
- modern syntax where appropriate
- inline comments only for complexity
- no unnecessary abstractions
```

## Wichtige Prompts für Cursor Chat

Formuliere Aufgaben eher als **Auftrag** statt als einzelne Codefrage, z. B. „Implementiere einen neuen PWM‑Treiber für ESP32 in diesem PlatformIO‑Projekt und schreibe Tests“.

### Für komplexere Code-Strukturen

- "Write tests first, then the code, then run the tests and update the code until tests pass."
- "Let's add a few more test cases, then make sure the code passes."

### Debugging

- "Please add logs to the code to get better visibility into what is going on so we can find the fix. I'll run the code and feed you the logs results."
- "Here's the log output. What do you now think is causing the issue? And how do we fix it?"

### Wenn sich die Maschine im Kreis dreht

- "Wait, wait, wait, you're way off track here. Reset, recalibrate, get back on the right track."

##Weitere Prompts

### Code-Verbesserung

- "Refactoriere diesen Code für bessere Lesbarkeit"
- "Optimiere die Performance dieses Codes"
- "Füge Fehlerbehandlung zu dieser Funktion hinzu"


### Code-Erklärung

- "Erkläre, was dieser Code macht"
- "Warum funktioniert dieser Code nicht?"
- "Welche Verbesserungen kannst du vorschlagen?"

### Code-Generierung

- "Erstelle eine Funktion, die [Beschreibung]"
- "Schreibe eine Klasse für [Zweck]"

### Dokumentation

- "Erstelle Dokumentation für diese Funktion"
- "Füge Kommentare zu diesem Code hinzu"
- "Schreibe eine README für dieses Projekt"
