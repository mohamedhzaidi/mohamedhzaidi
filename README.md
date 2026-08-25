<h1 align="center">Mohamed Zaidi</h1>
<p align="center"><b>Analyste Data</b> · fiabilisation des données, analyse et aide à la décision</p>

<p align="center">
  <a href="mailto:mohamedhzaidiL@gmail.com">📧 Email</a> ·
  <a href="https://www.linkedin.com/in/mohamedhzaidi/">💼 LinkedIn</a> ·
  <a href="https://github.com/mohamedhzaidi">🐙 GitHub</a>
</p>

---

## 👋 À propos

Analyste data en formation, je transforme des données brutes et imparfaites en analyses fiables et actionnables pour le métier. J'attache autant d'importance à la **qualité et la reproductibilité** des données qu'aux résultats eux-mêmes, et j'utilise l'IA comme un **levier testé de façon critique**, pas comme une boîte noire.

> **À propos de ce portfolio.** Il présente une sélection hiérarchisée de mes projets comme **preuves de compétences**. Chaque projet est raconté selon la même trame : **contexte → besoin métier → démarche → résultats → impact**. Une section dédiée restitue ma **veille métier et technologique**.

---

## 🛠️ Compétences

| Domaine | Outils & méthodes |
|---|---|
| **Analyse & manipulation** | Python, pandas, NumPy, SQL, Jupyter |
| **Qualité des données** | contrats de données (Pandera), nettoyage, jointures, validation |
| **Machine learning / stats** | scikit-learn, détection d'anomalies (Isolation Forest, LOF), régression, interprétabilité (SHAP) |
| **Visualisation & restitution** | Matplotlib, Seaborn, 〔à compléter : Power BI / Tableau / Plotly ?〕 |
| **Démarche** | veille, cahier des charges, reproductibilité, documentation, gestion de projet |

---

## 📂 Projets — preuves de compétences

> *Classés du plus représentatif au plus secondaire.*

### 13. ⭐ BottleNeck — Fiabilisation des données produits par l'IA

**Contexte.** BottleNeck, marchand de vin, gère son catalogue avec des outils artisanaux : un ERP, un export du site WooCommerce et une table de liaison qui ne communiquent pas entre eux. Les données comportent des erreurs de saisie et aucun garde-fou automatique.

**Besoin métier.** Fiabiliser les données de prix, de coût et de marge **avant** de consolider le reporting du CODIR, et détecter les incohérences — y compris celles invisibles à un contrôle simple.

**Démarche.** À partir d'un pipeline d'agrégation validé (nettoyage, jointure des trois sources), j'ai conçu une **chaîne qualité hybride**, appuyée sur une veille comparative :
- **Contrats de données (Pandera)** — bloquent en amont les erreurs *connues* (prix/stock négatifs, doublons, types) ;
- **Détection d'anomalies multivariée (Isolation Forest + LOF)** — découvrent en aval les incohérences *inconnues* ;
- **Interprétabilité (SHAP)** — chaque alerte est expliquée variable par variable.
Chaque choix d'outil et de méthode est justifié par des critères explicites et tracé (essais IA, variantes, décisions).

**Résultats.**
- Les 5 erreurs structurelles auparavant corrigées à la main sont désormais **interceptées automatiquement**.
- La détection multivariée capte **4/4** des erreurs de marge certaines (contre **1/4** pour la méthode univariée d'origine) et repère un produit vendu **sous son prix d'achat**, invisible à un contrôle sur le seul prix.
- Livraison d'une **liste de 41 produits à vérifier**, triée par marge, prête pour le service achats.

**Impact.** Un reporting fiabilisé, une base propre pour le futur projet de data-visualisation, un pipeline **reproductible** et un plan de formation pour les équipes métier.

`Python` · `pandas` · `scikit-learn` · `Pandera` · `SHAP` · `Jupyter`
🔗 〔à compléter : lien vers le dépôt du projet〕

---

## 🔎 Veille métier & technologique

*Résultat de la veille menée pour fiabiliser la détection d'anomalies et la qualité des données.*

**Besoin.** Dépasser une détection d'anomalies univariée (aveugle aux incohérences entre variables) et automatiser le contrôle qualité.

**Solutions comparées** (critères : qualité, robustesse, reproductibilité, interprétabilité, maintenabilité) :

| Piste | Options étudiées | Retenu | Pourquoi |
|---|---|---|---|
| Détection d'anomalies | IQR (baseline) · **Isolation Forest** · **LOF** · One-Class SVM | Isolation Forest + LOF | Multivarié, robuste ; combiner une méthode *globale* et *locale* |
| Contrats de données | **Pandera** · Great Expectations · assertions | Pandera | Léger, lisible, sans infrastructure lourde |
| Interprétabilité | Importances brutes · **SHAP** | SHAP | Explication *locale*, actionnable par le métier |

**Source récente clé.** *Bouman, Bukhsh & Heskes (2024), « Unsupervised Anomaly Detection Algorithms on Real-world Data », Journal of Machine Learning Research* — benchmark de 33 algorithmes sur 52 jeux tabulaires réels. Il confirme la performance de la famille Isolation Forest et, via sa distinction **« local / global »**, justifie empiriquement de combiner Isolation Forest et LOF. Piste d'évolution identifiée : l'**Extended Isolation Forest**.

**Décision.** Une chaîne en deux temps — contrats en amont, détection interprétable en aval — proportionnée au contexte et reproductible.

---

<p align="center"><sub>Portfolio — Mohamed Zaidi · dernière mise à jour : 08/26 </sub></p>
