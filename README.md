Anemia Detection Project
?? Contexte et Objectif

Ce projet utilise des données réelles provenant de laboratoires pour mesurer et analyser la variation de paramètres biochimiques et hématologiques.

L’étude a été réalisée dans trois wilayas : Constantine, Annaba et Tébessa -ALGERIE- :

Les paramètres hématologiques ont été mesurés avec un automate FNS.
Les paramètres biochimiques ont été évalués avec un spectrophotomètre.

La prévalence de l’anémie a été estimée à partir des valeurs FNS.
L’objectif est de prévoir la présence d’anémie chez les patients grâce à un pipeline complet de Data Science et Machine Learning, et de visualiser les résultats dans un dashboard interactif.

?? Structure du projet
anemia-project/
??? data/                   
?   ??? anemia.db           
?   ??? anemia_final_with_predictions.csv
?   ??? anemia_final_with_predictions.xlsx
?   ??? feature_importance.csv
?   ??? feature_importance.xlsx
??? notebooks/              
?   ??? analysis.ipynb
??? src/                    
?   ??? model.py
??? sql/                    
??? dashboard/              
?   ??? power.bi
??? README.md               
??? requirements.txt        
?? Pipeline Complet
Extraction SQL – Données extraites depuis la base SQLite.
Nettoyage et préparation (Python)
Gestion des valeurs manquantes (NaN)
Correction des types de colonnes
Détection et suppression des outliers
Normalisation pour analyse ACP et ML
Analyse exploratoire (EDA)
Histogrammes, heatmaps
Corrélations et relations entre paramètres
Machine Learning
Création de la variable cible Anemia selon l’âge et le taux d’Hb
Modèle : Random Forest (testé aussi Decision Tree et Logistic Regression)
Évaluation : Accuracy, matrice de confusion, feature importance
Visualisation (Power BI)
Histogrammes Hb réel vs prédit
Top features importantes
Nuage Probabilité Anémie vs Age
Slicers interactifs pour filtrer par âge
?? Tableau des variables (Abréviations)
Abréviation	Description complète
Age	Âge du patient (années)
HG	Hémoglobine (g/dL)
GR	Globules rouges (10^6/µL)
HM	Hématocrite (%)
VGM	Volume globulaire moyen (fL)
TCMH	Teneur corpusculaire moyenne en Hb (pg)
CCMH	Concentration corpusculaire moyenne en Hb (g/dL)
Neutrophils	Neutrophiles (10^3/µL)
Lymphocytes	Lymphocytes (10^3/µL)
Anemia	Variable cible : 1 = anémie, 0 = pas d’anémie
Pred_Anemia	Prédiction du modèle : 1 = anémie, 0 = pas d’anémie
Prob_Anemia	Probabilité d’anémie selon le modèle

Ce tableau aide à comprendre quelles colonnes sont utilisées dans le ML et dans le dashboard.

?? Résultats clés et interprétation
Proportion d’anémie estimée : ~25% des patients
Paramètres les plus importants pour la prédiction : HG, VGM
Le modèle Random Forest atteint ~85% de précision pour prédire l’anémie
Interprétation :
Patients avec HG faible ? forte probabilité d’anémie
VGM montre une relation inverse avec GR, cohérente avec la physiopathologie de l’anémie
Le dashboard Power BI permet d’explorer les distributions, les probabilités et de filtrer par âge
??? Installation et Usage
Installer les dépendances Python :
pip install -r requirements.txt
Exécuter le script Python pour générer les fichiers finaux :
python src/model.py
Ouvrir le fichier Power BI pour visualiser le dashboard :
dashboard/power.bi


?? Compétences et présentation dans le CV

Titre du projet :
End-to-End Data Science Project on Anemia Detection

Objectif :
Prédire la présence d’anémie chez les patients à partir de paramètres hématologiques et biochimiques, avec un pipeline complet allant de l’extraction SQL au dashboard Power BI interactif.

Compétences démontrées :

SQL : extraction de données réelles depuis une base SQLite
Python : 
Nettoyage et préparation des données (pandas)
Machine Learning (scikit-learn) : Random Forest, Decision Tree, Logistic Regression
Analyse exploratoire et feature importance
R : analyse en composantes principales (ACP) avec FactoMineR
Data Visualization : Power BI pour dashboard interactif
Pipeline Data Science complet : du SQL au modèle ML et à la visualisation

