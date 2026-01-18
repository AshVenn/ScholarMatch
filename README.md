# ScholarMatch (KNN Pondéré)

ScholarMatch est un système de recommandation pour les étudiants en master aux États-Unis. L'outil utilise un algorithme KNN pondéré pour proposer des universités en fonction du profil et des préférences.

## Installation

1. Cloner le dépôt. Dans le dossier `src`, exécuter `pip install -r requirements.txt` pour installer les dépendances.
2. Lancer le serveur Flask avec `python recommend.py`.
3. Ouvrir le lien affiché dans le terminal.

## Utilisation

Saisissez vos informations dans l'interface. Le modèle KNN pondéré calcule ensuite les recommandations. Des exemples sont disponibles dans les captures d'écran ci-dessous.



## Données

- Le jeu de données contient les décisions d'admission pour plusieurs programmes, principalement pour l'informatique.
- Les données proviennent du web scraping de [YM Grad](https://www.ymgrad.com/admits_rejects/), complétées par [TheGradCafe](https://www.thegradcafe.com/) et [Edulix](https://www.edulix.com) via Kaggle.
- Le jeu préparé est disponible ici : [Prepared MS University Data.csv]

### Caractéristiques

1. `Major` indique la filière visée.
2. `University` indique l'université obtenue.
3. `Months` correspond à l'expérience professionnelle.
4. `Papers` représente les publications de recherche.
5. `CGPA` est la moyenne sur 4.
6. `GRE Verbal`, `GRE Quant`, `GRE AWA` sont les scores GRE.
7. `TOEFL Scores` contient les scores TOEFL (les scores IELTS sont convertis).
8. Le classement des universités est intégré via [US News Rankings](https://www.usnews.com/education/best-global-universities/united-states/computer-science).

## Credits

KHADIJA ZAAFA  
YOUNESS ZOUHAIRI  
MOUSSAOUI ABDELKARIM  
KHALID ISSIL

