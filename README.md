<p>
  ☕ <strong>Si cette carte vous est utile, vous pouvez soutenir le projet :</strong>
</p>

<div style="white-space: nowrap; line-height: 0;">
  <a
    href="https://www.buymeacoffee.com/Marlboro62"
    target="_blank"
    rel="noopener noreferrer"
    style="display: inline-block; text-decoration: none; vertical-align: middle;"
  ><img
    src="https://img.buymeacoffee.com/button-api/?text=Offrir%20un%20caf%C3%A9&emoji=%E2%98%95&slug=Marlboro62&button_colour=FF5F5F&font_colour=ffffff&font_family=Cookie&outline_colour=000000&coffee_colour=FFDD00"
    alt="Offrir un café sur Buy Me a Coffee"
    height="45"
    style="display: block; border: 0;"
  ></a>&nbsp;&nbsp;<a
    href="https://ko-fi.com/M4M2QL45X"
    target="_blank"
    rel="noopener noreferrer"
    style="display: inline-block; text-decoration: none; vertical-align: middle;"
  ><img
    src="https://storage.ko-fi.com/cdn/kofi6.png?v=6"
    alt="Soutenir le projet sur Ko-fi"
    height="45"
    style="display: block; border: 0;"
  ></a>
</div>

# Carte Lumières

[![Release](https://img.shields.io/github/v/release/Marlboro62/lumieres-card)](https://github.com/Marlboro62/lumieres-card/releases)
[![HACS Default](https://img.shields.io/badge/HACS-Default-41BDF5.svg)](https://hacs.xyz/)
[![Marketplace Default](https://img.shields.io/badge/Marketplace-Default-41BDF5.svg)](https://www.home-assistant.io/integrations/marketplace/)
[![Licence](https://img.shields.io/github/license/Marlboro62/lumieres-card)](LICENSE)
[![Home Assistant 2025.1+](https://img.shields.io/badge/Home%20Assistant-2025.1%2B-41BDF5.svg)](https://www.home-assistant.io/)

[![CI](https://img.shields.io/github/actions/workflow/status/Marlboro62/lumieres-card/release.yml?branch=main&label=CI)](https://github.com/Marlboro62/lumieres-card/actions/workflows/release.yml)
[![Activité des commits](https://img.shields.io/github/commit-activity/y/Marlboro62/lumieres-card)](https://github.com/Marlboro62/lumieres-card/commits/main)
[![Forum HACF](https://img.shields.io/badge/forum-HACF-green.svg)](https://forum.hacf.fr/t/84944)

**Toutes vos lumières, rangées par pièce**, dans une carte Lovelace au style des cartes MyElectricalData new ([Carte Enedis Linky New](https://github.com/Marlboro62/content-card-linky-new)), des [Cartes Serveur HA](https://github.com/Marlboro62/serveur-ha-card) et des [Cartes Imprimantes](https://github.com/Marlboro62/printers) : thème bleu nuit, version claire, ou thème Home Assistant.

- **Pièces** : les lumières sont trouvées seules et rangées par pièce (zones de Home Assistant), dans l'ordre des étages. Chaque pièce affiche ses lumières allumées (2/5), se replie d'un clic et a son bouton **Éteindre**.
- **Tout éteindre** : un bouton en haut de la carte, visible dès qu'une lumière est allumée.
- **Luminosité directe** : un curseur sous chaque lumière allumée qui le permet, sans ouvrir de fenêtre.
- **Blanc et couleur** : le bouton 🎨 ouvre un curseur blanc chaud ↔ froid et dix couleurs, selon ce que permet l'ampoule.
- **Scènes** : vos scènes Home Assistant en boutons, en un clic.
- La couleur de chaque ampoule allumée teinte son icône, son curseur et sa ligne.
- **Deux affichages** : en **liste** (curseurs et couleurs directement dans la carte) ou en **boutons** (une tuile par lumière, avec son curseur de luminosité en dessous : un appui allume ou éteint, un appui long ouvre la fiche avec la couleur).
- **Aucune dépendance** : pas de button-card ni de card-mod. Éditeur visuel compris.
- **Français, anglais et polonais** (langue de Home Assistant, ou au choix).

| Soirée | Blanc et couleurs | Clair |
| --- | --- | --- |
| <img src="https://raw.githubusercontent.com/Marlboro62/lumieres-card/main/images/soiree.png" alt="Soirée" width="300"> | <img src="https://raw.githubusercontent.com/Marlboro62/lumieres-card/main/images/palette.png" alt="Blanc et couleurs" width="300"> | <img src="https://raw.githubusercontent.com/Marlboro62/lumieres-card/main/images/clair.png" alt="Clair" width="300"> |

| Affichage en boutons (`layout: buttons`) | Sur tablette ou PC |
| --- | --- |
| <img src="https://raw.githubusercontent.com/Marlboro62/lumieres-card/main/images/boutons.png" alt="Affichage en boutons" width="300"> | <img src="https://raw.githubusercontent.com/Marlboro62/lumieres-card/main/images/tablette.png" alt="Sur tablette ou PC : deux colonnes" width="460"> |

*Aperçus réalisés avec la démo : pièces, lumières et scènes fictives.*

**[▶ Essayer la démo en ligne](https://marlboro62.github.io/lumieres-card/docs/demo.html)** : allumez, éteignez, réglez la luminosité, changez la couleur, lancez une scène, en sombre ou clair, sur téléphone ou PC.

## Installation

### Avec HACS

La carte fait partie du catalogue par défaut : aucun dépôt à ajouter.

[![Ouvrir dans Home Assistant](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=Marlboro62&repository=lumieres-card&category=plugin)

1. Ouvrez **Paramètres › Marketplace** (ou HACS avant Home Assistant 2026.11), ou utilisez le bouton ci-dessus.
2. Cherchez **Carte Lumières**, téléchargez-la, puis rechargez la page (**Ctrl+F5**).

Si la carte n'apparaît pas encore dans la recherche, ajoutez-la à la main : menu **⋮** → **Dépôts personnalisés**, adresse `https://github.com/Marlboro62/lumieres-card`, type **Tableau de bord** (Dashboard), puis reprenez l'étape 2.

### Manuellement

1. Copiez `lumieres-card.js` dans `config/www/`.
2. **Paramètres › Tableaux de bord › ⋮ › Ressources** : ajoutez `/local/lumieres-card.js`, type **Module JavaScript**.

## Utilisation

```yaml
type: custom:lumieres-card
```

C'est tout : la carte trouve vos lumières et leurs pièces. Elle est aussi dans la liste des cartes (**Lumières**), avec un éditeur visuel.

| Geste | Effet |
| --- | --- |
| Clic sur l'ampoule ou l'interrupteur | Allumer ou éteindre |
| Curseur | Luminosité (envoyée au relâchement) |
| Bouton 🎨, ou clic sur le nom d'une ampoule couleur | Blanc chaud ↔ froid, couleurs et lien vers la fiche complète |
| Clic sur le nom d'une autre lumière | Fiche de Home Assistant |
| Clic sur le nom d'une pièce | Replier ou déplier la pièce (mémorisé dans le navigateur) |
| Affichage en boutons : appui | Allumer ou éteindre |
| Affichage en boutons : curseur sous la tuile | Luminosité |
| Affichage en boutons : appui long | Fiche de Home Assistant (couleur, blanc) |

### Options

| Option | Rôle | Défaut |
| --- | --- | --- |
| `title` | Titre | `Lumières` |
| `icon` | Icône du titre | `mdi:lightbulb-group` |
| `areas` | Pièces affichées, dans cet ordre (identifiants de zone) | toutes |
| `exclude` | Lumières à masquer | aucune |
| `layout` | `list` (liste, curseurs et couleurs) ou `buttons` (une tuile par lumière) | `list` |
| `show_header` | En-tête avec titre et icône ; `false` : une ligne discrète (lumières allumées, Tout éteindre), pour poser la carte sous une autre | `true` |
| `show_off` | Afficher les lumières éteintes | `true` |
| `show_scenes` | Afficher les scènes | `true` |
| `scenes` | Scènes affichées, dans cet ordre | toutes (celles des pièces choisies avec `areas`) |
| `max_scenes` | Nombre de scènes au maximum | `8` |
| `theme` | `v2` (bleu nuit), `auto` (clair si Home Assistant est en mode clair) ou `ha` (thème de Home Assistant) | `v2` |
| `language` | `auto`, `fr`, `en` ou `pl` | `auto` |

Exemple : le rez-de-chaussée, sans les lumières éteintes ni la guirlande, avec trois scènes.

```yaml
type: custom:lumieres-card
title: Rez-de-chaussée
areas:
  - salon
  - cuisine
show_off: false
exclude:
  - light.guirlande
scenes:
  - scene.soiree
  - scene.cinema
  - scene.bonne_nuit
```

### Bon à savoir

- Les lumières **masquées** dans Home Assistant et celles qui servent de réglage (catégorie « configuration » ou « diagnostic ») ne sont pas affichées.
- Une lumière sans pièce apparaît dans **Autres lumières**, en bas de la carte.
- Une carte limitée à **une seule pièce** (`areas`) n'affiche pas le cadre de la pièce : les lumières sont directement sous le titre. Pratique pour une carte par pièce, avec `title`.
- Les noms sont raccourcis : le nom de la pièce (ou une de ses parties : « Salle de bain & WC ») et le mot « Lumière » sont retirés (« Lumière Salon Centre » devient « Centre » dans la pièce Salon). Si rien ne reste, le nom complet est gardé.
- Un **groupe de lumières** apparaît comme une lumière ; masquez avec `exclude` le groupe ou ses membres pour éviter les doublons.

## Historique des versions

### 0.1.0

- ✨ Première version : lumières par pièce, tout éteindre, luminosité directe, blanc et couleurs, scènes, thèmes bleu nuit, clair et Home Assistant, français, anglais et polonais.
- ✨ Affichage en **boutons** (`layout: buttons`) avec le curseur de luminosité sous chaque tuile, appui long pour la fiche.
- ✨ Noms courts (sans la pièce ni « Lumière »), une seule pièce sans cadre, option `show_header` pour poser la carte sous une autre, pleine largeur dans les sections.
- 🐛 Éditeur visuel : libellés courts et valeurs par défaut indiquées sous les champs.

Détail de chaque version : [releases](https://github.com/Marlboro62/lumieres-card/releases).

## Signaler un problème

Ouvrez une [issue GitHub](https://github.com/Marlboro62/lumieres-card/issues), avec la version de la carte (console du navigateur, F12, ligne **LUMIERES-CARD**) et le YAML de la carte.

## Licence

[AGPL-3.0](LICENSE) © 2026 Marlboro62
