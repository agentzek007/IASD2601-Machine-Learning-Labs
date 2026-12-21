# Laboratoare Machine Learning — Rusu Gabriel

**Student:** Rusu Gabriel

**Grupa:** IASD 2601

Notebookurile sunt organizate pe laboratoare, iar seturile de date se află în `../data/`. Materialele originale din Classroom sunt păstrate în `materiale_profesor/`.

## Structură

~~~text
laboratoare_classroom/
├── lab01/                    # model + caiet practic
├── lab02/                    # KNN + exerciții practice
├── lab03/
├── lab04/
├── lab05/
├── lab07/
├── lab08/
├── lab09/
├── lab10/
├── lab11/                    # explicații în rusă
├── lab12/                    # explicații în rusă
├── neural_networks/
│   ├── nn02/                 # rusă
│   ├── nn03/                 # rusă
│   └── nn04/                 # rusă
└── materiale_profesor/
    ├── notebooks/            # atașamente originale
    ├── assets/               # imagini originale
    └── data.rar              # arhiva de date primită
~~~

Nu există un Laborator 06 separat în lista Classroom verificată. Evaluare 1, întrebările pentru autoevaluare și prezentarea sunt teme distincte, nu laboratoare incluse în aceste directoare.

## Deschidere și rulare în Jupyter

Cerință recomandată: Python 3.13.

~~~powershell
python -m venv .venv-ml-labs
.\.venv-ml-labs\Scripts\Activate.ps1
python -m pip install -r laboratoare_classroom\requirements.txt
# Doar pentru notebookurile Neural Networks:
python -m pip install -r laboratoare_classroom\requirements-neural.txt
python -m ipykernel install --user --name codex_ml_labs --display-name "Python (ML Labs)"
jupyter lab
~~~

Deschide notebookurile din directoarele lab01–lab12 și neural_networks. Selectează kernelul **Python (ML Labs)**, apoi folosește Run All. Rulează requirements-neural.txt pentru notebookurile cu TensorFlow. Dataseturile MNIST și CIFAR-10 sunt descărcate de Keras la prima rulare; Pima Diabetes este descărcat din OpenML.

Notebookurile au seed-uri fixe. Lab10, MNIST și CIFAR-10 limitează o parte din date pentru ca experimentele să poată rula pe CPU; acest lucru este explicat în notebook și rezultatele trebuie interpretate ca experimente pe eșantion.

