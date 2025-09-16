# Prédiction des pourboires de taxi à New York

## Aperçu
**Objectif** : Développer des modèles de régression linéaire multiple et de forêt aléatoire pour prédire si un passager donne un pourboire élevé (>20 %) ou non. Ce projet utilise les données des trajets en taxi jaune à New York en 2017.  
- **Résultats** : Le modèle de forêt aléatoire a atteint une précision de 86 % et une précision de 72 %, identifiant la durée, la distance et le coût du trajet comme les principaux facteurs déterminant un pourboire généreux.

## Contexte métier
Selon Salary.com, le salaire moyen d’un chauffeur de taxi à New York est d’environ 45 000 $, bien inférieur au salaire médian de 6 500 $ par mois. Comprendre les facteurs encourageant les pourboires élevés est crucial pour aider les chauffeurs à atteindre un salaire viable.

## Données utilisées
- **Source** : Données de la NYC Taxi and Limousine Commission (NYC.gov), comprenant ~408 000 trajets uniques et 18 caractéristiques (durée, destination, fournisseur, péages, type de paiement).  
- **Préparation** : Création d’une caractéristique pour les trajets en heure de pointe, suppression des colonnes redondantes et formatage des types de données.  
- **Visualisation** : Un graphique en barres montre la répartition des pourboires généreux (>20 %) vs non généreux (<20 %).

## Modélisation et évaluation
- **Modèle** : Forêt aléatoire avec 100 arbres de décision pour identifier l’importance des caractéristiques.  
- **Résultats** : La durée, la distance et le coût du trajet sont les 3 facteurs les plus influents. Précision : 86 %, précision : 72 %.  
- **Visualisation** : Un graphique illustre l’importance des caractéristiques.

## Conclusion
Ce modèle aide les chauffeurs à anticiper les pourboires généreux. Une analyse paramétrique future pourrait quantifier l’impact de chaque variable sur le montant du pourboire. Intégrer l’historique de pourboires des passagers pourrait également optimiser les résultats pour les parties prenantes.

## Outils utilisés
- **Langages** : Python  
- **Bibliothèques** : Scikit-learn, Pandas, Matplotlib, Seaborn  
- **Liens** : [Notebook](#) | [Visualisations](#) 
