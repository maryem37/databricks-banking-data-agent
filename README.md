# Databricks Banking Data Agent

Agent IA qui répond en langage naturel à des questions sur des données bancaires, avec Databricks, LangGraph, GPT-5 mini et Langfuse.

## Architecture

```
Question de l'utilisateur
  → Agent LangGraph (GPT-5 mini)
  → Outil de base de données : génération puis validation du SQL
  → Databricks SQL Warehouse
  → Table Delta workspace.banking.bank_marketing
  → Réponse en langage naturel

Traçage : Langfuse
```
<img width="1067" height="717" alt="image" src="https://github.com/user-attachments/assets/898e96dd-41e5-43f3-92bc-96dc87f8b16d" />

## Fonctionnalités

- Préparation d'un échantillon reproductible de 4 000 lignes et 21 colonnes (graine 42)
- Chargement du CSV dans un volume Unity Catalog, puis création d'une table Delta
- Conversion des questions en SQL
- Validation du SQL avant exécution
- Agent construit avec l'API de haut niveau, puis avec un graphe LangGraph explicite
- Suivi des traces, de la latence, des tokens et des coûts dans Langfuse
- Évaluation sur 7 questions avec réponses de référence
- Démonstration séparée avec un agent Databricks Genie

## Prérequis

- Un espace de travail Databricks avec Unity Catalog et un SQL Warehouse
- Un jeton d'accès Databricks
- Une clé API OpenAI
- Un projet Langfuse (clé publique et clé secrète)
- Python, en local ou dans Google Colab

## Installation

```bash
pip install databricks-sdk langchain langgraph langchain-openai langfuse pandas
```

## Configuration

Créez un fichier `.env` (à ne jamais publier) :

```env
DATABRICKS_HOST=
DATABRICKS_TOKEN=
OPENAI_API_KEY=
LANGFUSE_PUBLIC_KEY=
LANGFUSE_SECRET_KEY=
LANGFUSE_HOST=
```

Si vous utilisez Google Colab, enregistrez ces valeurs dans les secrets de Colab.

## Utilisation

1. Préparer les données et créer le schéma `banking`, le volume `raw` et la table `bank_marketing`.
2. Sélectionner le SQL Warehouse.
3. Tester l'outil de base de données seul.
4. Lancer l'agent et poser une question.
5. Consulter la trace dans Langfuse.
6. Exécuter l'évaluation.

## Définitions des données

| Colonne | Signification |
|---|---|
| `y` | `yes` si le client a souscrit au dépôt à terme |
| `duration` | Durée de l'appel en secondes |
| `campaign` | Nombre de contacts avec le client pendant la campagne en cours |
| `credit_default` | Colonne `default` renommée pour éviter un conflit avec la syntaxe SQL |

Le total des appels de campagne par mois est la somme de `campaign`, et non le nombre de lignes.

## Sécurité SQL

- Une seule instruction par requête
- Uniquement `SELECT`, ou `WITH` suivi de `SELECT`
- Opérations d'écriture et d'administration interdites
- Référence à la table autorisée obligatoire

Ces contrôles sont pédagogiques. En production, limitez aussi les droits du jeton à la lecture de la table.

## Évaluation

Résultats rapportés dans le cours d'origine : 7 réponses correctes sur 7. La méthode vérifie que la valeur attendue figure dans la réponse de l'agent.

| Indicateur | Valeur de référence |
|---|---|
| Nombre de lignes | 4 000 |
| Âge moyen | 40,0 |
| Taux de souscription | 11,2 % |
| Profession la plus fréquente | admin |
| Mois avec le plus d'appels de campagne | mai (3 394) |
| Taux de prêts personnels | 16,5 % |
| Durée moyenne d'appel des souscripteurs | 554 secondes |

## Databricks Genie

Créez un agent Genie, connectez la table `workspace.banking.bank_marketing`, puis ajoutez les définitions des données dans les instructions. Genie est indépendant de l'agent Python.

## Crédits

Projet réalisé à partir d'un cours d'ingénierie de l'IA. Ajoutez ici le nom de son auteur et le lien vers la vidéo.
