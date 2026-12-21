# Laboratoare Machine Learning — Rusu Gabriel

**Student:** Rusu Gabriel

**Grupa:** IASD 2601

**Program:** USM, Facultatea de Matematică și Informatică, masterat, anul I

**Pregătire anterioară:** CEITI — Web Design; USM FMI — Game Design

Notebookurile sunt separate pe laboratoare. Explicațiile folosesc termeni și exemple intuitive, iar graficele sunt folosite acolo unde ajută analiza. Seturile de date sunt citite direct din ../data/; fișierele profesoarei rămân nemodificate în materiale_profesor/.

## Integritate academică

Aceste materiale au fost pregătite cu asistență AI. Înainte de orice utilizare academică, verifică rezultatele, contribuie cu propria analiză și respectă regulile USM, FMI și ale profesoarei pentru folosirea și declararea asistenței. Fiecare soluție trebuie să poată fi explicată independent la susținere.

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

Python 3.13 este folosit pentru mediul verificat.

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

Notebookurile folosesc seed-uri fixe. Lab10, MNIST și CIFAR-10 limitează o parte din date pentru ca experimentele să poată rula pe CPU; acest lucru este explicat în notebook și rezultatele trebuie interpretate ca experimente pe eșantion.

## Predarea indicată în Classroom

- Pentru laboratorul 1, profesoara cere partajarea caietului practic `01_RO_Lab1_` în Google Colab cu `nlupasco.usm@gmail.com`. Caietul practic este deschis în Colab, iar dialogul de acces îl arată pe adresa profesoarei ca Editor.
- Cele 14 notebookuri din laboratoarele 2–12 și Neural Networks au fost predate în cele șapte teme Classroom corespunzătoare. Classroom afișează predarea întârziată pentru temele cu termen trecut.
- Pentru laboratorul 1, cele două caiete de soluție sunt atașate în secțiunea „Your work”, dar Classroom dezactivează „Turn in” și afișează că tema nu mai poate fi predată după termenul din 1 octombrie 2026. Starea rămâne „Missing”.
- Anunțul profesoarei din 14 decembrie cere încărcarea laboratoarelor și a prezentării până la 17 decembrie 2026. Prezentarea și autoevaluarea sunt teme separate și nu fac parte din acest pachet de laboratoare.
- Comentariul profesoarei din 16 noiembrie la tema de autoevaluare spune că tabelul prezentărilor a fost actualizat și cere respectarea datei prezentării.
- Repository-ul privat GitHub al proiectului: [agentzek007/IASD2601-Machine-Learning-Labs](https://github.com/agentzek007/IASD2601-Machine-Learning-Labs).

