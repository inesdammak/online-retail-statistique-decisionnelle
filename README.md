# 📊 Analyse Stratégique E-Commerce — Online Retail

Projet de groupe réalisé dans le cadre de la matière **Statistique Décisionnelle**
— MSc 2 Manager in Data Marketing (INSEEC).

## 👥 Équipe (Groupe 4)

- Youssef LACHIBI
- Amal ZOUAOUI
- Hamza AZGAR
- Manel FRIKHA
- Ines DAMMAK
- Amine NIDMHAN

## 🎯 Contexte

À l'ère du e-commerce, l'exploitation des données transactionnelles est un
levier stratégique majeur. Ce projet analyse les ventes **Online Retail**
réalisées entre décembre 2010 et décembre 2011, sur un périmètre de :

- 13 mois d'historique
- 38 pays couverts
- ~4 300 clients identifiés
- ~4 000 produits analysés

**Objectifs :** identifier les comportements clients émergents, détecter les
tendances du marché, et saisir les opportunités marketing inexploitées.

## 📂 Structure du projet

```
online-retail-statistique-decisionnelle/
├── README.md
├── requirements.txt
├── .gitignore
├── notebooks/
│   └── Projet_Statistique_Decisionnelle.ipynb
└── docs/
    └── Rapport_Presentation_Groupe4.pdf
```

## 📑 Plan de l'analyse

1. **Introduction** — contexte, périmètre et problématique de l'étude
2. **Préparation des données** — nettoyage, doublons, valeurs manquantes,
   transactions annulées, ajustement "bad debt"
3. **Analyse exploratoire (EDA)** — concentration géographique, produits
   stars, saisonnalité, intensité d'activité
4. **Analyses statistiques** :
   - Statistiques descriptives & matrice de corrélation
   - Régression linéaire multiple (R² = 0.80)
   - ANOVA / test de Kruskal-Wallis (variance du CA par pays)
5. **Segmentation client** — clustering (4 segments : Mégaclients, VIP
   Potentiel, Client de masse, Inactif/Perdu) et plan d'action marketing
   associé par segment
6. **Conclusion** — diagnostic data et feuille de route prioritaire

## 🔑 Résultats clés

- **10 pays = 97 % du CA**, avec une dépendance critique au marché UK (84 %)
- **5 produits stratégiques** identifiés (top 10 en quantité ET en volume)
- Pic de saisonnalité massif en **novembre** (anticipation des fêtes)
- Le montant moyen des commandes **diffère significativement selon les
  pays** (test de Kruskal-Wallis, p < 0.001)
- Segmentation en 4 clusters, avec un segment "Mégaclients" (9 comptes)
  pesant 97x le panier moyen

## 🗂️ Données

Le projet utilise le jeu de données public **Online Retail** (UCI / Kaggle),
couvrant les transactions d'un e-commerçant britannique entre 2010 et 2011.
Les données ne sont pas incluses dans ce dépôt (voir `.gitignore`).

## 🛠️ Installation

```bash
git clone https://github.com/TON_USER/online-retail-statistique-decisionnelle.git
cd online-retail-statistique-decisionnelle
pip install -r requirements.txt
jupyter notebook notebooks/Projet_Statistique_Decisionnelle.ipynb
```

## 📦 Stack technique

- Python (pandas, numpy)
- Visualisation : matplotlib, seaborn
- Statistiques : scipy, statsmodels (régression, ANOVA, Kruskal-Wallis)
- Machine Learning : scikit-learn (clustering)

## ✍️ Auteurs

Groupe 4 — MSc 2 Manager in Data Marketing, INSEEC.
