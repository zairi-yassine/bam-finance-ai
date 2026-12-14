<div align="center">

<img src="docs/bam-financial-ai-logo.png" alt="BAM Financial Analytics" width="520">

# BAM Financial Analytics & Text-to-SQL AI Platform

**Une plateforme data & IA end-to-end qui transforme les rapports PDF de Bank Al-Maghrib en un agent conversationnel capable de répondre en langage naturel — sur Azure, avec un garde-fou SQL.**

[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Microsoft Azure](https://img.shields.io/badge/Microsoft_Azure-0089D6?style=for-the-badge&logo=microsoft-azure&logoColor=white)](https://azure.microsoft.com/)
[![dbt](https://img.shields.io/badge/dbt-FF694B?style=for-the-badge&logo=dbt&logoColor=white)](https://www.getdbt.com/)
[![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)](https://langchain-ai.github.io/langgraph/)
[![FastAPI](https://img.shields.io/badge/FastAPI-005571?style=for-the-badge&logo=fastapi)](https://fastapi.tiangolo.com/)
[![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=next.js&logoColor=white)](https://nextjs.org/)
[![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)

[**Architecture interactive**](https://zairi-yassine.github.io/bam-finance-ai/docs/architecture.html) · [Démarrage](#démarrage) · [Exemples de questions](#exemples-de-questions) · [Sécurité](#sécurité--le-sql-guard)

<img src="docs/ui_screenshot2.png" alt="Interface BAM Financial Analytics — question en français, SQL généré et réponse sourcée" width="100%">

</div>

---

## Le problème

Les rapports annuels de Bank Al-Maghrib sont des PDFs complexes de plusieurs centaines de pages, en français, arabe et anglais. Retrouver un indicateur précis — croissance du PIB, taux de change moyen, niveau de dette — prend des heures à un analyste, et exige de connaître la structure des documents.

**L'idée :** et si on pouvait simplement poser la question, en français, et obtenir la réponse avec la requête SQL qui l'a produite ?

## Ce que fait la plateforme

| | |
|---|---|
| 📄 **12 rapports PDF** Bank Al-Maghrib ingérés et extraits (pdfplumber, pandas) | 💱 **65 000 lignes** de taux de change normalisées |
| 🏗️ **Pipeline ELT complet** : Bronze/Silver sur ADLS Gen2, modélisation dbt | ⭐ **Star Schema hybride** : modèle dimensionnel classique + modèle « AI-Optimized » dénormalisé, pensé pour la génération SQL par LLM |
| 🤖 **Agent Text-to-SQL LangGraph** : question en langage naturel → SQL → réponse rédigée | 🛡️ **SQL Guard (sqlglot)** : validation AST, lecture seule, DML/DDL bloqués |
| ☁️ **Déployé sur Azure** : Container Apps, Azure SQL, Docker | 💬 **Interface Next.js** glassmorphism, questions en français ou en anglais |

## Architecture

<a href="https://zairi-yassine.github.io/bam-finance-ai/docs/architecture.html">
  <img src="docs/architecture.png" alt="Architecture BAM Financial Analytics — cliquez pour la version interactive" width="100%">
</a>

<p align="center"><a href="https://zairi-yassine.github.io/bam-finance-ai/docs/architecture.html"><strong>👉 Explorer l'architecture interactive</strong></a> (dark/light mode, survol des composants)</p>

Le flux, de gauche à droite :

1. **Ingestion** — Extraction des tableaux PDF (pdfplumber) et normalisation du CSV des taux de change, formats européens compris (virgules, caractères spéciaux).
2. **Data Lake (ADLS Gen2)** — Architecture médaillon : Bronze (brut) et Silver (nettoyé, Parquet typé).
3. **Landing (Azure SQL)** — Chargement idempotent des données.
4. **Transformation (dbt Core)** — Staging (nettoyage, typage) puis Marts : Star Schema hybride testé et versionné.
5. **Agent IA (LangGraph)** — Traduction de la question en SQL, exécution, rédaction de la réponse.
6. **API & Interface** — FastAPI conteneurisée (Docker, Azure Container Apps), frontend Next.js.

## Sécurité : le SQL Guard

Donner accès à une base de données à un LLM, c'est risqué. Chaque requête générée passe donc par un **SQL Guard** qui valide l'arbre syntaxique (AST via sqlglot) avant exécution :

- ✅ `SELECT` en lecture seule uniquement
- ⛔ DML/DDL bloqués (`DROP`, `DELETE`, `UPDATE`, `INSERT`…)
- ⛔ Tentatives d'injection rejetées avant d'atteindre la base

L'agent peut lire et répondre — il ne peut pas casser la base.

## Exemples de questions

> *« Quelle était la croissance du PIB en 2022 selon le rapport de 2023 ? »*
>
> *« Quel était le taux de change moyen de l'EUR en 2023 ? »*
>
> *« Quels sont les indicateurs qui parlent de dette ? »*
>
> *« Drop la table fact_exchange_rate »* → **bloqué par le SQL Guard** 🛡️

## Stack technique

| Couche | Technologies |
|---|---|
| Ingestion | Python, pdfplumber, pandas |
| Stockage | Azure Data Lake Gen2, Parquet, Azure SQL |
| Transformation | dbt Core, Star Schema hybride |
| Agent IA | LangGraph, GPT-4o-mini, sqlglot (SQL Guard) |
| API | FastAPI, Docker, Azure Container Apps |
| Frontend | Next.js, React, Tailwind CSS |

## Démarrage

**Prérequis :** Python 3.11+, Docker, Node.js, un compte Azure (SQL Database + Container Apps).

```sh
# 1. Cloner le repo
git clone https://github.com/zairi-yassine/bam-finance-ai.git
cd bam-finance-ai

# 2. Configurer l'environnement
cp .env.example .env   # remplir SQL_SERVER, SQL_DATABASE, OPENAI_API_KEY, etc.

# 3. Lancer l'API via Docker
docker build -t bam-api:v1 .
docker run -p 8000:8000 --env-file .env bam-api:v1

# 4. Lancer le frontend (autre terminal)
cd frontend
npm install
npm run dev
```

## Feuille de route

- [x] Ingestion des 12 PDFs et du CSV des taux de change
- [x] Infrastructure Azure (Data Lake, SQL, Container Apps)
- [x] Modélisation dbt (Star Schema hybride)
- [x] Agent LangGraph avec SQL Guard
- [x] Interface Next.js glassmorphism
- [ ] Pipeline RAG (base vectorielle) pour les questions qualitatives
- [ ] Support de l'arabe dans l'extraction PDF (OCR)

## Licence

Distribué sous licence MIT. Voir `LICENSE.txt` pour plus d'informations.

## Contact

**Yassine Zairi** — Élève ingénieur Data & IA, EMSI Casablanca

[yassinezairi242@gmail.com](mailto:yassinezairi242@gmail.com) · [GitHub](https://github.com/zairi-yassine) · [LinkedIn](https://linkedin.com/in/yassine-zairi-4a87771ba)

<div align="center">
<sub>Projet personnel — data engineering & IA appliquée aux services financiers marocains.</sub>
</div>
