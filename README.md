# 💎 Nexus Glass

[![Rejoindre le Discord Nexus](https://img.shields.io/badge/Discord-Rejoindre-5865F2?logo=discord&logoColor=white)](https://discord.gg/KV7V337FuM)

> 💬 **Une question, une idée, un bug ?** Rejoignez le Discord Nexus : https://discord.gg/KV7V337FuM
>
> ⭐ **Ce projet vous est utile ?** Mettez-lui une étoile, en haut à droite de cette page : cela aide les autres à le trouver.

*Anciennement « Glassmorphism Blue Neon ».*

<img src="img/apercu.jpg" alt="Panneaux de verre dépoli sur un fond néon bleu, cyan et violet" width="60%" />

*L’ambiance du thème : verre dépoli et néon. C’est le fond d’écran fourni, pas une capture de tableau de bord.*

[![HACS](https://img.shields.io/badge/HACS-Default-blue.svg)](https://github.com/hacs/integration)
[![License](https://img.shields.io/badge/Licence-MIT-green)](LICENSE)
[![Maintenance](https://img.shields.io/badge/Maintained%3F-yes-green.svg)](https://github.com/xez7082/glass-theme/graphs/commit-activity)

Un thème moderne et immersif pour Home Assistant, basé sur l'esthétique **Glassmorphism** (effet de verre dépoli) et des accents **Néon Cyan (#00f9f9)**.

---

## ✨ Caractéristiques

* **Glassmorphism profond** : Effet de flou dynamique (`backdrop-filter`) sur toutes les cartes.
* **Accents Néon** : Bordures et icônes en bleu vibrant `#00f9f9`.
* **Interactivité (Hover)** : Les cartes s'élèvent et s'illuminent au passage de la souris.
* **Icônes Vivantes** : Effet de halo lumineux (Glow) sur les icônes actives.
* **Scrollbar Stylisée** : Barre de défilement ultra-fine et lumineuse.

## 📸 Installation

### 1. Prérequis
Vous devez impérativement avoir installé [Card-Mod](https://github.com/thomasloven/lovelace-card-mod) via HACS pour que les effets visuels fonctionnent.

### 2. Téléchargement
1. Copiez le fichier `glass_theme.yaml` dans votre dossier `themes/` de Home Assistant.
2. Ajoutez ceci à votre `configuration.yaml` :
   ```yaml
   frontend:
     themes: !include_dir_merge_named themes
