# Motos Lumière

Course de motos néon en ligne pour 2 joueurs, façon Tron, dans le navigateur (ordinateur + clavier).

👉 **Jouer : https://emmanuelpannier002.github.io/motos-lumiere/**

Un seul fichier `index.html`, rien à installer, aucun compte nécessaire. Les deux joueurs sont reliés directement (WebRTC via [PeerJS](https://peerjs.com)).

## Lancer une partie à deux

1. Ouvre le lien du jeu, entre ton pseudo, **choisis le circuit, le nombre de tours (1 à 9) et ton véhicule**,
   puis clique sur **Créer une partie**.
2. Clique sur **Copier le lien** et envoie-le à ton adversaire (par exemple `…/motos-lumiere/?partie=KLMR`).
   Il ou elle peut aussi taper le code de 4 lettres dans « Rejoindre avec un code ».
3. Ton adversaire choisit son propre véhicule avant de rejoindre. Dès qu'il ou elle a rejoint, le salon affiche
   le circuit, le nombre de tours (« Circuit : Cœur — 3 tours »), le véhicule de chacun et la taille des motos,
   puis le compte à rebours démarre en même temps sur les deux écrans.
4. Le gagnant est celui qui boucle **tous les tours** avec le meilleur temps total. L'écran de fin affiche le temps total
   et le meilleur tour de chacun. Cliquez tous les deux sur **Rejouer** pour relancer sur le même circuit
   (on peut changer de véhicule juste avant), ou **Retour au menu** pour changer de circuit ou de nombre de tours.

À gauche, ta moto ; à droite, la caméra de ton adversaire. **Entraînement solo** permet de découvrir un circuit sans adversaire.

## Circuits

| Circuit | Description |
|---|---|
| **Néon City** | lignes droites, chicane et épingle, bords violets. Ville cyberpunk de nuit vue du ciel : gratte-ciel en perspective (antennes, héliports, climatiseurs, toits-terrasses), fenêtres qui s'allument et s'éteignent, enseignes néon clignotantes (HÔTEL, RAMEN, OUVERT 24/24, ARCADE…), rues éclairées avec lampadaires et petites voitures, quelques véhicules volants et une légère brume |
| **Cœur** | tracé en forme de cœur : épingle serrée dans le creux du haut, grand virage arrondi en bas, bords rose néon. Un monde tout en cœurs : arbres, buissons et fleurs en cœur, étangs en cœur avec reflets et ponts, chemins, maisons au toit en cœur, nuages et ballons qui flottent, petits cœurs qui s'envolent, frise de cœurs néon le long de la piste, et une gerbe de cœurs autour de la moto à chaque passage de la ligne |
| **मेरी छोटी शेरनी** *(Ma petite tigresse)* | circuit sinueux dans la jungle : longue ligne droite, enchaînement de virages et grandes courbes rapides. Bords orange néon rayés de noir façon tigre, banians, cocotiers, manguiers et neems, des tigres qui vous suivent du regard au bord de la piste. Avant chaque départ, Ganesh se tient au bord de la ligne et bénit les motos (son auréole brille pendant le compte à rebours), puis il part se promener dans la jungle (point doré sur la mini-carte). Le décor est identique sur les deux écrans. |
| **Lune Rouge** | lune rocheuse rouge façon Mars : la piste file au fond de ravins (falaises en strates, ombres portées, éboulis, crevasses), avec par endroits le ciel étoilé et une planète géante. Poussière soulevée par les motos, petites chutes de cailloux, bords néon rouge-orangé qui pulsent. **Circuit à pièges** (voir plus bas) |

Sauf les pièges de Lune Rouge, les décors sont purement visuels : rien n'est dessiné sur la piste, ils ne changent ni le tracé ni la physique,
et ils sont identiques sur les deux écrans (tirage fixé par circuit, animations calées sur l'horloge commune de la course).

Pour ajouter un circuit : ajoute une entrée dans la liste `CIRCUITS` en haut de `index.html`
(nom, points du tracé, largeur, ligne de départ, emplacements des boîtes de munitions,
et éventuellement des rochers et des crabes).

### Les pièges de Lune Rouge

- **Rochers** (gris, une dizaine, toujours contournables) : on les casse en fonçant dessus avec assez d'élan
  (poids × vitesse). Le Lourd les casse facilement, le Moyen un peu au-dessus de sa vitesse de croisière (petit boost),
  le Léger seulement en boost. Le rocher explose et la moto perd environ 60 % de sa vitesse ; sans assez d'élan,
  il tient bon comme un mur. Un rocher cassé revient 15 s plus tard (s'il n'y a pas une moto dessus), au même moment
  sur les deux écrans.
- **Crabes géants** (4, carapace rouge sombre) : ils marchent de côté, en travers et le long de la piste, avec des pauses
  et des changements de direction, toujours dans leur zone et jamais près de la ligne de départ. Il reste toujours
  un passage d'au moins 65 px d'un côté. Leurs déplacements sont calculés à partir de l'horloge de la course :
  ils sont exactement au même endroit sur les deux écrans. Les percuter fait rebondir la moto et lui fait perdre
  environ 70 % de sa vitesse (le crabe lève les pinces, mais ne bouge pas).
- Rochers et crabes arrêtent les projectiles. Sur la mini-carte : rochers en gris, crabes en rouge.
- Tous leurs réglages sont regroupés dans la constante `PIEGES` en haut du script.

## Véhicules

Chaque joueur choisit le sien (dans le menu, ou sur l'écran de fin avant de rejouer) :

| Véhicule | Taille | Poids | Accélération | Vitesse de pointe | Maniabilité | Munitions par boîte | Munitions max |
|---|---|---|---|---|---|---|---|
| **Léger** | petite (−15 %) | faible | élevée | un peu plus basse que le Moyen | très bonne | 1 | 4 |
| **Moyen** | la moto d'origine +10 % | moyen | moyenne | moyenne | bonne | 2 | 6 |
| **Lourd** | grande (+25 %) | élevé | faible | un peu plus haute | presque celle du Moyen | 4 | 10 |

- Les trois sont équilibrés : sur un tour seul (sans adversaire ni tir), leurs temps restent à moins de 3 % d'écart
  sur chaque circuit. Le Léger gagne dans les virages et les relances, le Lourd en ligne droite.

- La taille compte pour le dessin **et** les collisions (murs, autre moto, projectiles) : un Lourd est plus facile à toucher.
- Dans les chocs, c'est la quantité de mouvement (poids × vitesse) qui compte : un Lourd lancé éjecte un Léger,
  un Léger fait à peine bouger un Lourd.
- Le boost (+100 % de la vitesse de croisière), le frottement contre les murs et le ralentissement après un tir reçu
  fonctionnent de la même façon pour les trois.
- Toutes les valeurs sont dans le tableau `VEHICULES` en haut du script.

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
- **Boîtes de munitions** (jaunes) : passer dessus donne des munitions selon le véhicule
  (Léger 1, max 4 · Moyen 2, max 6 · Lourd 4, max 10), seulement ce qui manque pour atteindre le maximum. Une boîte prise réapparaît 8 secondes plus tard.
- **Tours** : un tour ne compte que si on fait vraiment le tour du circuit (couper ou faire des allers-retours
  sur la ligne ne sert à rien). Un message « Tour 3/5 » puis « Dernier tour ! » s'affiche au passage de la ligne.
- **Tir** (touche D) : le projectile part droit devant. S'il touche l'adversaire, boum : sa vitesse est divisée par deux pendant 1,5 s,
  puis il est immunisé 2 s (sa moto clignote).

## Couleurs

- **🎨 Personnaliser** (dans le menu) : 8 couleurs néon au choix (cyan, orange, rouge, rose, violet, bleu, jaune, blanc),
  avec un aperçu de ton véhicule. La couleur s'applique à la moto, à la traînée, aux projectiles, au HUD et à la mini-carte.
  Elle est envoyée à l'adversaire et retenue par le navigateur.
- Si les deux joueurs ont la même couleur, celui qui rejoint en reçoit automatiquement une autre pour la course
  (un petit message l'indique dans le salon).
- Couleurs exclusives : le pseudo **Appu** roule en vert néon (le vert n'est disponible pour personne d'autre),
  le pseudo **PD** roule en arc-en-ciel (moto, traînée, projectiles et pastille qui changent de couleur en continu).

## Réglages et dépannage

- Tous les réglages (véhicules, boost, murs, poussée, munitions, tir, ralentissement, tours, réseau) sont des constantes en haut du script dans `index.html`.
- **Réglages test → Taille des motos** (80 % à 150 %) : agrandit ou réduit tous les véhicules, dessin et collisions compris.
  En multijoueur, c'est la valeur du créateur de la partie qui s'applique aux deux joueurs. La dernière valeur est retenue par le navigateur.
- **Test de latence** : *Commandes et options → Debug : simuler 300 ms de latence*, ou ajoute `?lag=300` à l'adresse.
- **La connexion ne s'établit pas** (certains réseaux d'entreprise ou 4G) : renseigne un serveur relais dans la constante `SERVEURS_TURN`.
- La mise en relation utilise le serveur public gratuit de PeerJS ; ensuite, les données passent directement d'un navigateur à l'autre.

## Héberger sa propre copie

Fork ce dépôt, puis **Settings → Pages → Deploy from a branch → `main` / `(root)`**.
