# Fonctionnalités SMART du programme

## 1. Génération/Suppression de données

- **Spécifique** : Le programme permet de générer des fichiers CSV pour simuler des données réelles qui seront traitées. Chaque fichier représente un département (ville) de l'entreprise, et chaque ligne de données représente un produit avec des informations sur son ID, son fournisseur, son pays d'origine, sa marque, sa quantité en stock et son prix unitaire.
- **Mesurable** : L'utilisateur peut paramétrer le nombre de fichiers générés et le nombre de lignes par fichier.
- **Atteignable** : Utilise la bibliothèque Faker pour générer des données aléatoires et réalistes.
- **Réaliste** : Les données produites reflètent les scénarios réels pour des entreprises gérant des stocks.
- **Temporellement défini** : Les fichiers sont créés immédiatement dans un répertoire prédéfini.

Le programme donne également à l'utilisateur la possibilité de supprimer le contenu du répertoire dédié.

## 2. Consolidation des données

- **Spécifique** : Le script parcourt l'ensemble des fichiers CSV dans le répertoire dédié et assemble les données en un seul set tout en conservant un format de données unique.
- **Mesurable** : Le nombre de fichiers consolidés et les lignes traitées sont suivis et affichés.
- **Atteignable** : Utilise des opérations standard sur les fichiers CSV pour combiner les données efficacement.
- **Réaliste** : Génère un fichier consolidé utilisable pour des analyses globales.
- **Temporellement défini** : Le processus est réalisé à la demande de l'utilisateur.

## 3. Récupération de données

- **Spécifique** : Récupère les données en appliquant des filtres, tri et sélection de colonnes.
- **Mesurable** : Les résultats affichés correspondent exactement aux critères donnés.
- **Atteignable** : Basé sur des opérations standards de manipulation des données avec Python.
- **Réaliste** : Prend en charge les scénarios complexes de recherche et filtrage dans des données volumineuses.
- **Temporellement défini** : Les données sont affichées directement après traitement.

## 4. Génération de statistiques

- **Spécifique** : Génère des statistiques sur les colonnes numériques et textuelles.
- **Mesurable** : Affiche les minimums, maximums, moyennes, totaux et comptages d'occurrences.
- **Atteignable** : Exploite les outils de calcul natifs de Python pour analyser les données rapidement.
- **Réaliste** : Les statistiques fournissent une vue d’ensemble précise des données.
- **Temporellement défini** : Les statistiques sont affichées à la suite de chaque requête.

## 5. Export des données

- **Spécifique** : Permet d’exporter les résultats de la requête en format JSON, avec ou sans statistiques.
- **Mesurable** : Les fichiers JSON sont créés directement dans le répertoire spécifié par l’utilisateur.
- **Atteignable** : Utilise des opérations simples d’écriture de fichiers JSON.
- **Réaliste** : Pratique pour partager les données extraites et analyser les résultats en dehors du terminal.
- **Temporellement défini** : L’exportation est immédiate et suit directement une requête.

## 6. Validation des entrées

- **Spécifique** : Chaque commande entrée est validée par un message de confirmation.
- **Mesurable** : Les erreurs d’entrée sont limitées grâce aux messages clairs.
- **Atteignable** : Implémentation directe avec des prompts utilisateur en Python.
- **Réaliste** : Réduit les erreurs humaines et garantit un flux de travail fluide.
- **Temporellement défini** : La validation est instantanée et précède chaque action.
