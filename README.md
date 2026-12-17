# Detektiv-Rätsel Studio

Zweistufiger Logik-Rätsel-Generator für Kinder-Detektivfälle:

1. **Stufe 1 (Deterministischer Solver & Generator):**
   - Exakter Permutations-/Bitmask-CSP-Solver (garantiert exakt 1 Lösung)
   - Minimalitäts-Pruning (keine überflüssigen Füllsätze)
   - Anti-Spoiler-Sperre für den Täter
   - 14 Hinweistypen & frei wählbare Indizienkategorien (`Ort`, `Gegenstand`, `Motiv`, `Uhrzeit`, `Spur`, eigene Kategorien) für 3–6 Verdächtige

2. **Stufe 2 (Storytelling):**
   - **Web-App (`webapp/`):** Node.js/Express-App mit SSE-Streaming, Gemini-Free-Tier-Integration (`gemini-4-hydrogen`, `gemini-3.8-flash`, `gemini-3.5-flash-lite`, `gemini-4-neon`, `gemini-2.5-flash`), Denkzeit-Steuerung und Live-KI-Schnittstellen-Log.
   - **Python-CLI (`main.py`, `generator.py`, `storyteller.py`):** Unterstützt `--provider gemini` und `--provider ollama`.

## Schnellstart (Web-App)
```bash
cd webapp
npm install
npm start
```

## Schnellstart (Python-CLI & Tests)
```bash
python3 -m unittest -v test_generator.py
python3 main.py --difficulty leicht --seed 42 --blueprint-only
```
