# 🥖 Supply BoulPat — pilotage production & achats pour boulangerie

Application web qui transforme l'historique de ventes d'une boulangerie en **plan de production quotidien** et en **commande matières**. Objectif : moins d'invendus, moins de ruptures.

**Démo en ligne :** https://lamarque771.github.io/supply-boulpat/
`

---

## Ce que fait l'appli

- **Prévision de la demande** par produit pour le jour choisi (moyenne mobile + effet jour de semaine, météo, événement local).
- **Plan de production du matin** : quantité à produire par produit, avec statut *optimal / risque invendus / risque rupture*.
- **Commande matières** déduite du plan (farine, beurre, sucre, œufs → nombre de sacs / plaques).
- **Indicateurs** : invendus évités, ruptures évitées, CA sécurisé, taux de service — calculés face à une production « à plat » sans anticipation.
- **Import CSV** : chargez l'export de caisse d'une vraie boulangerie et l'appli recalcule tout sur ses données.

## Données

Démo alimentée par le jeu de données réel **French bakery daily sales**
(Kaggle · `matthieugimbert/french-bakery-daily-sales`) — 234 005 tickets d'une boulangerie française, 2021-2022.

Le bouton **« Importer un CSV de caisse »** accepte ce format ou tout export simple avec les colonnes
`date`, `article`, `quantité`, `prix` (le nom des colonnes est détecté automatiquement).

## Utilisation

Ouvrez simplement `index.html` dans un navigateur. Aucune installation, aucune dépendance.

## Mettre en ligne (GitHub Pages)

1. Créez un dépôt GitHub (ex. `supply-boulpat`) et déposez-y `index.html` (+ ce `README.md`).
2. Onglet **Settings → Pages**.
3. Section **Build and deployment → Source** : choisissez **Deploy from a branch**.
4. Branche **main**, dossier **/ (root)** → **Save**.
5. Après ~1 min, votre URL publique s'affiche en haut de la page Pages.

## Stack

HTML / CSS / JavaScript **vanilla**, graphiques en SVG. Un seul fichier, zéro build, zéro framework.

---
## Limites

La prévision repose sur une moyenne mobile pondérée avec effets
calendaires, pas sur un modèle appris. C'est un choix : sur un
historique de boulangerie, l'écart de performance avec un modèle
plus lourd est faible, et la logique reste lisible par le boulanger
— qui doit pouvoir comprendre pourquoi l'outil lui annonce 180
baguettes.

Ce que l'appli ne sait pas faire :

- **Les jours atypiques.** Fermeture exceptionnelle, jour férié
  local, travaux devant la boutique : aucun historique ne les
  annonce.
- **Les produits à faible rotation.** En dessous de quelques ventes
  par jour, le bruit dépasse le signal. L'outil les affiche mais la
  prévision n'a pas de valeur.
- **Le premier mois d'un nouveau produit.** Pas d'historique, pas
  de prévision.

Un déploiement réel se construirait sur l'export de caisse du
commerce, avec un recalage mensuel et une phase de comparaison à
l'estimation du boulanger avant de lui faire confiance.

---


*Réalisé par Benoît Lamarque — HESTIA Consulting · IA appliquée aux PME agroalimentaires.*
