# Motos Lumière

Course de motos néon en ligne pour 2 joueurs, façon Tron, dans le navigateur (ordinateur + clavier).

👉 **Jouer : https://emmanuelpannier002.github.io/motos-lumiere/**

Un seul fichier `index.html`, rien à installer, aucun compte nécessaire. Les deux joueurs sont reliés directement (WebRTC via [PeerJS](https://peerjs.com)).

## Lancer une partie à deux

1. Ouvre le lien du jeu, entre ton pseudo, **choisis le circuit** et clique sur **Créer une partie**.
2. Clique sur **Copier le lien** et envoie-le à ton adversaire (par exemple `…/motos-lumiere/?partie=KLMR`).
   Il ou elle peut aussi taper le code de 4 lettres dans « Rejoindre avec un code ».
3. Dès que l'autre a rejoint, le circuit choisi s'affiche chez lui et le compte à rebours démarre en même temps sur les deux écrans.
4. Course en **1 tour** : le meilleur temps gagne. Cliquez tous les deux sur **Rejouer** pour relancer sur le même circuit
   (ou **Retour au menu** pour en changer).

À gauche, ta moto ; à droite, la caméra de ton adversaire. **Entraînement solo** permet de découvrir un circuit sans adversaire.

## Circuits

| Circuit | Description |
|---|---|
| **Néon City** | lignes droites, chicane et épingle, bords violets |
| **Cœur** | tracé en forme de cœur : épingle serrée dans le creux du haut, grand virage arrondi en bas, bords rose néon |
| **मेरी छोटी शेरनी** *(Ma petite tigresse)* | circuit sinueux dans la jungle : longue ligne droite, enchaînement de virages et grandes courbes rapides. Bords orange néon rayés de noir façon tigre, banians, cocotiers, manguiers et neems, des tigres qui vous suivent du regard au bord de la piste, et Ganesh qui se promène tranquillement dans la jungle (point doré sur la mini-carte). Le décor est identique sur les deux écrans. |

Pour ajouter un circuit : ajoute une entrée dans la liste `CIRCUITS` en haut de `index.html`
(nom, points du tracé, largeur, ligne de départ, emplacements des boîtes de munitions).

## Commandes

| Touche | Action |
|---|---|
| ← → | tourner |
| ↑ | accélérer |
| ↓ | freiner |
| Espace | boost (jauge qui se recharge) |
| **D** | **tirer** |
| Échap | quitter la partie |

- Les murs ralentissent (d'autant plus qu'on va vite). Les motos se percutent : celle qui va le plus vite pousse l'autre.
- **Boîtes de munitions** (jaunes) : passer dessus donne 2 munitions, 4 au maximum. Une boîte prise réapparaît 8 secondes plus tard.
- **Tir** (touche D) : le projectile part droit devant. S'il touche l'adversaire, boum : sa vitesse est divisée par deux pendant 1,5 s,
  puis il est immunisé 2 s (sa moto clignote).
- Petit secret : le pseudo **Appu** roule en vert néon.

## Réglages et dépannage

- Tous les réglages (vitesses, boost, murs, poussée, munitions, tir, ralentissement, réseau) sont des constantes en haut du script dans `index.html`.
- **Test de latence** : *Commandes et options → Debug : simuler 300 ms de latence*, ou ajoute `?lag=300` à l'adresse.
- **La connexion ne s'établit pas** (certains réseaux d'entreprise ou 4G) : renseigne un serveur relais dans la constante `SERVEURS_TURN`.
- La mise en relation utilise le serveur public gratuit de PeerJS ; ensuite, les données passent directement d'un navigateur à l'autre.

## Héberger sa propre copie

Fork ce dépôt, puis **Settings → Pages → Deploy from a branch → `main` / `(root)`**.
