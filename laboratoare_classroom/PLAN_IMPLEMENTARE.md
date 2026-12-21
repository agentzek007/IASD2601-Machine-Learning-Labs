# Planul de implementare pentru laboratoare

Planul a fost stabilit după inventarierea paginilor de laborator din Google Classroom, citirea textului din notebookurile atașate și verificarea datelor existente în repository. Notebookurile profesorului se păstrează ca surse nemodificate în `materiale_profesor/notebooks/`.

## Inventar și limite

- Classroom conține 16 notebookuri pentru laboratoarele 1–5 și 7–12, plus trei notebookuri pentru tema Neural Networks; notebookul model de la laboratorul 1 este inclus în cele 16.
- Nu există un laborator 06 separat. Tema de autoevaluare și „Evaluare 1” sunt elemente separate de lucrările de laborator.
- Opt fișiere CSV din `../data/` sunt identice, byte cu byte, cu descărcările Classroom. Ele vor fi folosite direct, fără copii suplimentare.
- „Asets” are 14 atașamente imagine, dintre care două perechi sunt duplicate exacte. Tema Neural Networks are încă patru imagini. Cele 15 imagini unice se păstrează în `materiale_profesor/assets/`.
- Explicațiile și notițele vor rămâne în celule Markdown, în limba notebookului original: română, engleză unde este folosită în modelul profesorului, respectiv rusă pentru laboratoarele 11–12 și temele NN.

## Plan per laborator

| Folder | Sursa și limba | Date | Sarcini care vor fi completate |
|---|---|---|---|
| `lab01` | modelul introductiv și exercițiul practic, română | Iris | analiză inițială, curățarea speciei, statistici și interval, grupări, agregare, scatter, histogramă simplă și suprapusă, boxploturi, pairplot, întrebări despre framework și prerechizite, patch-ul Intel explicat corect |
| `lab02` | modelul KNN și exercițiile extinse, română | Orange Telecom Churn | preprocesarea și KNN, acuratețea pe eșantionul de train și capcana memorării, alegerea lui k, cardinalitate, scalare și distanțe, benchmark opțional Intel, implementare `CustomKNN`, 5-fold CV, dezechilibru, sensibilitate la zgomot, dimensionalitate, regresie și `Pipeline`/`GridSearchCV` |
| `lab03` | șablonul de regresie, texte de lucru în română | Ames Housing | tipuri și număr de categorii, one-hot versus set numeric, împărțiri identice, comparație MSE, scalare fără leakage și grafic real–predicție |
| `lab04` | regularizare și gradient descent, română | sinusoidă și Ames Housing | funcția sinusoidală de bază, polinom grad 20, Ridge/Lasso și coeficienți, pregătirea Ames, RMSE, grilă Ridge, RidgeCV/LassoCV/ElasticNetCV, comparație SGD înainte și după scalare |
| `lab05` | clasificare logistică și metrici, română | Human Activity Recognition | auditul datelor și scalării, codificarea etichetelor, corelații, histogramă, split stratificat, logistică fără regularizare, L1/L2 cu CV, coeficienți multiclasă, probabilități, metrici agregate și matrici de confuzie |
| `lab07` | SVM și kernels, română | Wine Quality | țintă culoare, perechi și corelații, LinearSVC cu suprafață de decizie, SVC RBF pentru gamma/C, timpi SVC versus Nystroem+SGD și replicarea controlată a setului |
| `lab08` | arbori de decizie, română | Wine Quality | codificarea culorii, split stratificat după calitate, arbore neîngrădit și erori, căutare de hiperparametri, regresie pentru `residual_sugar`, predicții reale versus model; Q6 opțional va fi ilustrat cu `plot_tree` |
| `lab09` | bagging, română | Orange Telecom Churn | curățare, split stratificat, curbe OOB pentru Random Forest și ExtraTrees, evaluare și matrice de confuzie, ROC/PR și importanța caracteristicilor |
| `lab10` | boosting și ensembles, română | Human Activity Recognition | codificare, sweep Gradient Boosting, grilă, AdaBoost, comparație de metrici; cerința de `VotingClassifier` va fi rezolvată, iar un `StackingClassifier` va ilustra titlul laboratorului |
| `lab11` | clustering, rusă | Wine Quality | tipuri și frecvențe, distribuții pe culoare, corelație/asimetrie și scalare, K-Means cu două clustere și inerție 1–20, aglomerare și dendrogramă pe un eșantion reproductibil, comparația ROC-AUC cu/fără cluster și one-hot K-Means 1–20 cu logistică |
| `lab12` | reducerea dimensionalității, rusă | Wholesale Customers și Human Activity Recognition | profilare, transformare și scalare, pipeline verificabil, PCA 1–5 cu varianță și scor de importanță, KernelPCA RBF, efectul numărului de componente într-un pipeline PCA+logistică cu 5-fold stratificat |
| `neural_networks/nn02` | introducere NN și backpropagation, rusă | exemple sintetice din notebook | porțile AND/NOR/NAND/XOR, calcule forward pe un vector și pe o matrice, implementarea propagării inverse și graficele de acuratețe/pierdere pentru toate modelele de date oferite |
| `neural_networks/nn03` | Keras, rusă | Pima Diabetes și MNIST | baseline Random Forest, NN pentru Pima și grafice, model cu două straturi de 6 neuroni și ROC, MNIST model de bază și modelul cerut 400/300 cu dropout, comparații și reflecții |
| `neural_networks/nn04` | CNN și augmentare, rusă | CIFAR-10 | modelul de bază, CNN mai adâncă cu stride 1 și numărul de parametri, cinci epoci, comparație de timp/metrici și experimente cu augmentare pentru ambele arhitecturi |

## Verificare planificată

1. Copierea notebookurilor originale și a materialelor descărcate fără editare.
2. Crearea notebookurilor de soluții în foldere separate, cu răspunsuri Markdown lângă pașii de cod relevanți.
3. Folosirea seed-urilor fixe și a spliturilor cerute; când notebookul însuși permite reducerea setului pentru timpul de execuție, această alegere va fi explicată lângă cod.
4. Rularea fiecărei celule a fiecărui notebook de soluție dintr-un kernel Jupyter curat, de sus în jos. Erorile se corectează în copia de soluție, nu în sursa profesorului.
5. Revalidarea notebookurilor (`nbformat`), verificarea ieșirilor și a trimiterilor la date/imagini, apoi documentarea versiunilor de biblioteci și a limitărilor de runtime.
