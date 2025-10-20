
# Anleitung: Projektumgebung mit `uv` einrichten

Hallo zusammen\! Bevor wir starten, richten wir unsere Python-Umgebung ein. Wir nutzen **[uv](https://docs.astral.sh/uv/)**, einen schnellen Python Package Manager, um eine saubere, isolierte virtuelle Umgebung zu erstellen. Das stellt sicher, dass unser Code bei allen gleich funktioniert.

## Schritt 1: `uv` installieren

Falls du `uv` noch nicht hast, öffne dein Terminal (oder die PowerShell unter Windows) und führe diesen Befehl aus:

```bash
pip install uv
```

*(Sollte `pip` nicht funktionieren, versuche `pip3` oder `python -m pip`)*

Sollte dies auch nicht klappen, findest du auf der [uv Installationsseite](https://docs.astral.sh/uv/getting-started/installation/) weitere Hilfe.

-----

## Schritt 2: Virtuelle Umgebung erstellen & aktivieren

Navigiere im Terminal in den Ordner, in dem die `pyproject.toml` Datei liegt.

1. **Umgebung erstellen:** Wir nennen sie `.venv`.

    ```bash
    uv venv
    ```

2. **Umgebung aktivieren:** Der Befehl ist je nach Betriebssystem unterschiedlich.

      * **Windows (PowerShell/CMD):**
        ```powershell
        .venv\Scripts\activate
        ```
      * **macOS / Linux (bash/zsh):**
        ```bash
        source .venv/bin/activate
        ```

    Wenn alles geklappt hat, siehst du jetzt `(.venv)` am Anfang deiner Terminal-Zeile.

-----

## Schritt 3: Pakete installieren

Nun installieren wir alle benötigten Bibliotheken, die in der `pyproject.toml` definiert sind. Da du dich bereits im richtigen Ordner befindest, reicht dieser Befehl:

```bash
uv sync
```

`uv` liest nun die `pyproject.toml` und installiert blitzschnell alles Notwendige (wie Jupyter, NumPy etc.). ⚡

-----

## Schritt 4: Jupyter Lab starten

Alles ist bereit\! Starte jetzt den Jupyter-Server:

```bash
uv run jupyter lab --notebook-dir=. -ip='*' --NotebookApp.token='' --NotebookApp.password=''
```

und navigieren im Browser zu `http://localhost:8888/lab`, falls die Seite nicht automatisch geöffnet wird.
Danach solltest du die Jupyter Lab Oberfläche sehen und das Notebook der jeweiligen Belegarbeit öffnen können.
