# 🐍 Projet de Stéganographie LSB (Python)

Ce projet implémente une solution de stéganographie simple et rapide en Python pour dissimuler un message texte dans le **bit de poids faible (LSB)** de la couche bleue d'une image. Il inclut également des outils d'analyse pour évaluer l'impact statistique de la dissimulation des données.

## ✨ Fonctionnalités Clés

* **Encodage LSB rapide** : Utilisation d'opérateurs **bit à bit (`&`, `|`)** pour une manipulation des pixels rapide et optimisée.
* **En-tête de Message** : Les 16 premiers pixels stockent la longueur du message pour garantir un décodage précis.
* **Analyse d'Impact** : Fonction intégrée pour calculer le **PSNR** et comparer les **histogrammes** des images originale et stéganographiée.
* **Discrétion** : Les altérations sont visuellement imperceptibles.

---

## 🛠️ Prérequis et Installation

Ce projet nécessite Python (version 3.x) et les bibliothèques de traitement d'images.

### 📦 Installation des dépendances

```bash
  pip install opencv-python numpy matplotlib
````

### 📂 Structure de Projet Recommandée

Pour utiliser les chemins relatifs efficacement, organisez vos fichiers comme suit :

```text
SteganographieProjet/
├── Code/
│   ├── encodeur.py      <-- Script d'encodage
│   ├── decodeur.py      <-- Script de décodage
│   └── analyse.py       <-- Script d'analyse
├── Images/
│   └── james_bond.jpeg  <-- Image source
└── Resultats/
    └── (image_secrete.png sera sauvegardée ici)
```

-----

## 🚀 Utilisation

### 1\. Configuration des Chemins Relatifs

Dans vos scripts (`encodeur.py`, `decodeur.py`, `analyse.py`), assurez-vous que les chemins d'accès utilisent la notation **`..`** (remonter d'un niveau) pour pointer correctement vers les dossiers `Images/` et `Resultats/`.

**Exemple de chemin dans `encodeur.py` :**

```python
nom_image_source = "../Images/james_bond.jpeg" 
nom_image_sortie = "../Resultats/image_secrete.png"
```

### 2\. Encodage et Sauvegarde

1.  Ouvrez `encodeur.py` et modifiez le `message_texte`.
2.  Exécutez l'encodeur.
    ```bash
    python Code/encodeur.py
    ```
3.  L'image stéganographiée est sauvegardée en format **PNG** dans le dossier `Resultats/`.

### 3\. Décryptage

1.  Ouvrez `decodeur.py`.
2.  Exécutez le script :
    ```bash
    python Code/decodeur.py
    ```
3.  Le message secret sera affiché dans la console.

### 4\. Analyse de l'Impact

1.  Ouvrez `analyse.py`.
2.  Mettez à jour les variables `ORIGINAL_IMAGE_PATH` et `STEGO_IMAGE_PATH` (en utilisant le chemin relatif `../Images/...` et `../Resultats/...`).
3.  Exécutez le script :
    ```bash
    python Code/analyse.py
    ```
4.  Le script affichera la valeur **PSNR** et les histogrammes comparatifs pour le canal bleu.

-----

## 📊 Analyse et Validation

### 1\. Impact Statistique (PSNR)

Le PSNR (Peak Signal-to-Noise Ratio) est la métrique standard pour évaluer la qualité d'une image modifiée.

  * **Résultat Attendue** : Étant donné que le LSB ne modifie qu'un seul bit, le PSNR doit être très élevé (généralement **\> 45 dB**), ce qui confirme que l'altération est minimale et imperceptible visuellement.

### 2\. Impact Visuel (Histogrammes)

L'affichage des histogrammes du canal bleu (la couche modifiée) permet de vérifier la distribution des pixels.

  * **Observation** : Les deux histogrammes seront presque superposés. Cependant, un examen attentif (ou par des outils spécialisés) révélerait une très légère perturbation dans les paires de valeurs de pixels, typique de l'encodage LSB.

-----

## 🛑 Limites de la Technique LSB Simple

Bien que la stéganographie LSB soit discrète à l'œil, elle présente des faiblesses importantes :

1.  **Fragilité Extrême (Robustesse nulle) :**

      * Le message est détruit par toute **opération courante** sur l'image :
          * **Compression JPEG** (avec perte).
          * **Redimensionnement** ou **Rotation**.
          * Application de filtres (flou, netteté).
      * Pour que le message survive, l'image doit être transmise ou stockée uniquement dans des formats sans perte (PNG, BMP).

2.  **Détectabilité (Stéganalyse) :**

      * La modification du bit de poids faible crée des **anomalies statistiques** dans la distribution des paires de couleurs.
      * Des outils d'analyse statistique spécialisés (comme le test RS ou l'analyse d'histogrammes) peuvent facilement détecter la présence d'un message caché, même si l'image semble identique visuellement.

<!-- end list -->