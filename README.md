# 🎬 Movie Review Sentiment Analysis: A Complete NLP Pipeline

## 📌 Contexte du Projet
Ce projet consiste à concevoir et développer un pipeline complet de **Text Mining et de Traitement du Langage Naturel (NLP)** pour classer automatiquement les avis de films (positifs ou négatifs). 

## 📊 Dataset
Nous avons utilisé le célèbre **IMDB Dataset of 50K Movie Reviews**, qui contient 50 000 avis en anglais parfaitement équilibrés (25 000 positifs et 25 000 négatifs).
🔗 **Lien pour télécharger le dataset :** [IMDB Dataset of 50K Movie Reviews sur Kaggle](https://www.kaggle.com/datasets/lakshmi25npathi/imdb-dataset-of-50k-movie-reviews?resource=download)

## ⚙️ Architecture du Pipeline
Notre approche couvre l'intégralité du cycle de vie d'un projet NLP :
1. **Exploration des données (EDA) :** Analyse de la distribution, longueur des textes, et génération de nuages de mots (WordCloud).
2. **Prétraitement Textuel (NLTK) :** - Nettoyage via Expressions Régulières (Regex) pour supprimer les balises HTML et la ponctuation.
   - Tokenisation.
   - Suppression des mots vides (Stopwords).
   - Lemmatisation pour extraire la racine canonique des mots.
3. **Extraction de Features & Réduction de Dimension :**
   - Implémentation et comparaison de deux méthodes de vectorisation : **Bag of Words (BoW)** et **TF-IDF**.
   - Application du **LSI (Latent Semantic Indexing)** via **TruncatedSVD** pour réduire la dimensionnalité de 5000 termes à seulement 300 concepts sémantiques latents, éliminant ainsi le bruit textuel.
4. **Modélisation :** Entraînement d'un modèle de Régression Logistique.

## 🚀 Résultats et Performances
- **Modèle Bag of Words (BoW) :** Précision de **87.30%**.
- **Modèle TF-IDF + LSI (SVD) :** Précision de **87.47%**.

**Conclusion de l'analyse :** Bien que les scores soient proches, l'approche **TF-IDF couplée au LSI** s'est avérée être la plus robuste et optimisée. En réduisant la matrice de plus de 94% (de 5000 à 300 dimensions), nous avons drastiquement réduit le coût de calcul et de mémoire tout en augmentant la précision grâce au filtrage du bruit et à la gestion de la synonymie.

## 🛠️ Technologies Utilisées
- **Langage :** Python
- **Bibliothèques :** NLTK, Scikit-learn, Pandas, NumPy, Matplotlib, Seaborn, WordCloud.
