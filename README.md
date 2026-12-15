# Probeats – Maquette Figma du site e-commerce

Devoir CEF : maquettage du futur site e-commerce de **Probeats**, nouvelle marque de matériel audio haut de gamme qui vise une cible jeune et mobile.

## 🔗 Lien vers la maquette

👉 **Maquette Figma :** [Ouvrir la maquette sur Figma](https://www.figma.com/design/npR05lmTWlYJzHWPuMz9YE/Probeats---Maquette)

▶️ **Prototype :** dans Figma, onglet *Present* (▶) depuis la page *Desktop (1440)* (« Parcours desktop ») ou *Mobile (390)* (« Parcours mobile »).

📦 Le fichier source est aussi dans le dépôt : [`maquette/probeats-maquette.fig`](maquette/probeats-maquette.fig) (à ouvrir avec *Import* dans Figma).

> Le lien est partagé en mode « Anyone with the link can view ».

## 🖼️ Aperçu

| Accueil desktop | Accueil mobile |
|---|---|
| <img src="exports/desktop/01-accueil.png" width="480"> | <img src="exports/mobile/01-accueil.png" width="160"> |

L'Accueil est maquetté en haute fidélité ; les quatre autres pages sont des wireframes, en desktop et en mobile.

## 📄 Pages maquettées

Toutes les pages partagent un header et un footer communs, avec un visuel pleine page.

| Page | Contenu |
|------|---------|
| **Accueil** | Mise en avant du produit phare (le casque audio), ligne avec l'enceinte Bluetooth et l'enceinte studio, diaporama d'avis clients / extraits d'articles |
| **Produit** | Bloc produit (photo, nom, description, prix, bouton d'achat), bloc slogan + image d'ambiance, 3 caractéristiques en colonnes |
| **Commande** | Récapitulatif de la commande, informations de livraison et de paiement |
| **À propos** | Histoire de la création de la marque, points forts de l'entreprise |
| **Assistance** | Services de l'entreprise, FAQ |

Fonctionnalités représentées : achat, inscription / connexion, contact et assistance, liens vers les réseaux sociaux.

## 🎨 Identité graphique

- **Police :** Barlow (Bold, Regular, Thin, Italic), tailles pensées en unités relatives (rem) pour s'adapter au réglage du navigateur.
- **Palette :**

| Couleur | Code |
|---------|------|
| Gris anthracite | `#292A2D` |
| Bleu canard | `#009099` |
| Turquoise | `#41B4BB` |
| Bleu clair | `#7EDCE1` |
| Taupe | `#B6A299` |
| Blanc | `#FFFFFF` |

## 📁 Contenu du dépôt

```
Figma_Probeats_MATTE_Lucas/
├── README.md
├── maquette/
│   └── probeats-maquette.fig   # Fichier Figma : styles, composants, pages, prototype
├── exports/
│   ├── desktop/                # Pages en 1440 px
│   │   ├── 01-accueil.png
│   │   ├── 02-produit.png
│   │   ├── 03-commande.png
│   │   ├── 04-a-propos.png
│   │   └── 05-assistance.png
│   └── mobile/                 # Pages en 390 px + menu mobile
│       ├── 01-accueil.png … 05-assistance.png
│       └── 06-menu.png
└── assets/                     # Visuels fournis par Probeats (logo, produits, images d'ambiance)
```

## 🛠️ Outils

Figma, VS Code, Git et GitHub.

## 👤 Auteur

MATTE Lucas
