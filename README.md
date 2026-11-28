# digitale-schweiz

Unabhängige **Auslegeordnung** der digitalen Verwaltung Schweiz — drei Säulen
**Identität · Handlungsfähigkeit · Zustellung**, mit EU-Vergleich und Anlaufstellen.
Gebaut mit [MkDocs Material](https://squidfunk.github.io/mkdocs-material/).

## Lokal bauen / ansehen

```sh
pip install -r requirements.txt
mkdocs serve      # http://127.0.0.1:8000
mkdocs build      # -> site/
```

## Veröffentlichung

GitHub Pages über den Workflow `.github/workflows/pages.yml` (Build bei Push auf
`main`). Pages-Quelle im Repo auf **„GitHub Actions"** stellen. Spiegel zusätzlich auf
die Forge.

## Struktur

- `docs/` — die Inhalte (Markdown), eine Datei je Säule
- `mkdocs.yml` — Navigation, Theme, Erweiterungen
- *(folgt)* `hooks/` — Diagramm-Erzeugung (PlantUML) + ausgeblendete Subsektionen,
  nach dem Hausmuster aus `lingdeem-node`
- *(folgt)* `buch/` — Buch-Auslieferung (LaTeX → PDF) in die Bibliothek

Stand 28.11.2026 · Inhalt CC BY 4.0 · keine amtliche Quelle.
