# Laboratoare Machine Learning — Rusu Gabriel

**Student:** Rusu Gabriel

**Grupa:** IASD 2601

Repository privat pentru lucrările individuale de laborator de Machine Learning. Caietele Jupyter sunt organizate pe teme, iar materialele profesoarei sunt păstrate în `laboratoare_classroom/materiale_profesor/`.

## Rulare

Pornește Jupyter din rădăcina repository-ului, pentru ca notebookurile să găsească directorul `data/`:

```powershell
python -m venv .venv-ml-labs
.\.venv-ml-labs\Scripts\Activate.ps1
python -m pip install -r laboratoare_classroom\requirements.txt
python -m pip install -r laboratoare_classroom\requirements-neural.txt # doar pentru Neural Networks
jupyter lab
```

## Organizare

Inventarul notebook-urilor și instrucțiunile de rulare sunt în [README-ul laboratoarelor](laboratoare_classroom/README.md).
