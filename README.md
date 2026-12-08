# Motos Lumière

Course de motos néon en ligne de 1 à 4 joueurs, façon Tron, dans le navigateur (ordinateur + clavier).

👉 **Jouer : https://emmanuelpannier002.github.io/motos-lumiere/**

Un seul fichier `index.html`, rien à installer, aucun compte nécessaire. Les joueurs sont reliés directement (WebRTC via [PeerJS](https://peerjs.com)) : le créateur de la partie sert de relais aux autres.

## L'écran d'accueil

Ton **pseudo**, l'aperçu de **ta moto** (véhicule et couleur) avec le bouton **🎨 Personnaliser**, puis deux gros boutons :
**Jouer solo** et **Multijoueur**. Les *Réglages test* (taille des motos, latence simulée) sont repliés tout en bas.

- **🎨 Personnaliser** ouvre un panneau avec le choix du **véhicule** (Léger, Moyen, Lourd, avec leurs caractéristiques)
  et de la **couleur**, et un aperçu en direct. Les choix sont retenus par le navigateur. C'est le même panneau
  à l'accueil, sur l'écran solo et dans le salon d'attente.
- **Jouer solo** : choix du circuit (avec l'aperçu du tracé) et du nombre de tours (1 à 9), puis **Partir**.
- **Multijoueur** : **Créer une partie** ou **Rejoindre une partie** (code à 4 lettres).
- Clavier : **Entrée** valide, **Échap** revient à l'écran précédent (et quitte la course pendant une partie).

## Lancer une partie (2 à 4 joueurs)

1. **Multijoueur → Créer une partie** : tu arrives dans le salon d'attente, avec le **code** de la partie bien visible.
2. Clique sur **Copier le lien** et envoie-le aux autres (par exemple `…/motos-lumiere/?partie=KLMR`), jusqu'à 3 personnes.
   Le lien mène directement au salon (on demande d'abord un pseudo s'il n'y en a pas encore). On peut aussi passer par
   **Multijoueur → Rejoindre une partie** et taper le code.
3. **Le salon** montre chaque joueur avec l'aperçu de sa moto (véhicule et couleur), son pseudo, son ping et une pastille **Prêt**.
   - Jusqu'au lancement, chacun peut modifier son **pseudo** et ouvrir **🎨 Personnaliser ma moto** : chaque changement
     s'affiche en direct chez tout le monde. Changer de moto ne retire pas le statut « Prêt ».
   - Le créateur choisit le **mode** (Course simple ou Grand Prix, voir plus bas), le **circuit** et le **nombre de tours**
     jusqu'au lancement ; les autres voient ces choix en direct.
   - Son bouton **Lancer la course** s'active dès qu'il y a au moins 2 joueurs et que tout le monde est prêt.
   - Au lancement, véhicules, couleurs et pseudos sont **figés** et envoyés une dernière fois à tous :
     tous les écrans utilisent exactement les mêmes valeurs.
4. **Grille de départ** : 4 places en quinconce (2 rangées de 2) derrière la ligne, dans l'ordre d'arrivée dans le salon
   (le créateur en pole).
5. Le gagnant est celui qui boucle **tous les tours** avec le meilleur temps total. **La course attend tout le monde** :
   seul le **dernier pilote encore en course** a une limite. Dès que l'avant-dernier passe la ligne, il a **1 minute**
   pour finir (compte à rebours bien visible chez lui et chez les autres) ; sinon il est « Non classé », à la dernière place.
   Ceux qui ont fini restent sur la piste en **spectateurs** : leur moto devient transparente et ne touche plus personne,
   et leur grande vue suit un pilote encore en course (← → pour en changer).
   L'écran de fin affiche, du 1er au 4e : pseudo, véhicule, temps total et meilleur tour.
6. **Rejouer** ramène tout le monde au salon, sur le même circuit : on peut de nouveau tout changer, chacun se remet
   **Prêt** et le créateur relance.

**Affichage** : à 2 joueurs, l'écran est coupé en deux (toi à gauche, l'adversaire à droite). À 3 ou 4, ta vue prend
environ 70 % de la largeur et les autres sont empilés dans une colonne à droite (pseudo, couleur, position et tour).
Le HUD complet n'est que dans ta vue ; la mini-carte montre toutes les motos et le classement en direct (1er à 4e)
s'affiche sous les chronos. Ton ping s'affiche en petit en bas de l'écran.

**Arrivées et départs** :
- On ne peut pas rejoindre une course déjà lancée (« Course en cours, attends la fin »), un Grand Prix en cours
  (« Grand Prix en cours, attends la fin ») ni une partie pleine (4 joueurs).
- Si un invité quitte la partie en pleine course, sa moto disparaît (« X a quitté la course ») et la course continue.
- Si le créateur quitte la partie, tout le monde est prévenu et revient au menu.

**Solo** : on roule seul, en plein écran, sans limite de temps.

## Grand Prix

Dans l'écran **Jouer solo** comme dans le salon (choix du créateur), on choisit le mode **Course simple** ou **Grand Prix**.
En Grand Prix, le choix du circuit est remplacé par la liste des circuits, dans l'ordre ; le nombre de tours choisi (1 à 9)
vaut pour toutes les courses. De 1 à 4 joueurs.

- **Les 5 circuits à la suite** : Néon City, Cœur, मेरी छोटी शेरनी, Lune Rouge, LOSAM (ordre réglable dans la constante `GRAND_PRIX`).
- **Avant chaque course** : présentation du circuit (nom, « Course 2/5 », aperçu du tracé), puis le compte à rebours habituel.
- **Après chaque course** : le classement de la course (avec les points gagnés), puis le **classement général** :
  place, pseudo et couleur, points de la dernière course (petite animation « +10 »), total, et flèche de progression
  (▲ places gagnées, ▼ places perdues).
- **Points** selon le nombre de pilotes **au départ de la course** (constante `POINTS_GP`) :

  | Pilotes | 1er | 2e | 3e | 4e |
  |---|---|---|---|---|
  | 2 | 10 | 5 | – | – |
  | 3 | 10 | 6 | 3 | – |
  | 4 | 10 | 7 | 5 | 2 |

  « Non classé » : 0 point. Si un joueur quitte le Grand Prix, le barème de chaque course suivante dépend du nombre de joueurs
  encore là au départ.
- **Égalité de points** : on départage au nombre de 1res places, puis de 2es places, etc., puis au temps total cumulé.
- **Entre deux courses**, chacun peut changer de véhicule et de couleur (**🎨 Personnaliser**) puis cliquer **Prêt** :
  la course suivante démarre quand tout le monde est prêt, ou automatiquement au bout de 30 secondes (compte à rebours affiché).
  Bombes, tirs, missiles et pouvoirs en stock sont remis à zéro à chaque course : rien ne se garde d'une course à l'autre.
- **En solo** : 10 points par course ; le classement montre surtout le **temps de chaque course**, le **temps total cumulé**
  et ton **record personnel** sur chaque circuit (retenu par ton navigateur, pour chaque nombre de tours),
  avec « Nouveau record ! » quand tu le bats.
- **Fin du Grand Prix** : podium des 3 premiers (le 1er au centre, plus haut) avec leurs motos dans leurs couleurs ou skins,
  confettis néon, et le classement complet avec les points de chaque course. **Rejouer le Grand Prix** ramène au salon avec
  les mêmes joueurs (en solo : relance directement) ; **Retour au menu**.
- **En réseau**, le créateur fait autorité : il calcule les classements et les points à partir des temps envoyés par chacun
  (horloge commune) et les diffuse ; tous les écrans affichent exactement le même classement.
  Un invité qui se déconnecte quitte la suite des courses : ses points restent affichés avec la mention « A quitté la partie »,
  classé après tous les joueurs encore présents. Si le créateur se déconnecte, tout le monde est prévenu et revient au menu.

### Réseau (pour les curieux)

- Réseau en étoile : chaque invité est relié au créateur, qui relaie tous les messages. Chaque joueur fait autorité
  sur sa propre moto et envoie son état environ 20 fois par seconde (le créateur regroupe les états des autres invités).
- L'horloge de course est calée sur celle du créateur ; les autres motos sont extrapolées selon l'âge réel du message
  (relais compris), puis lissées.
- Tirs, missiles, bombes, caisses, rochers et arrivées sont diffusés à tous. C'est la moto touchée qui détecte
  l'impact et l'annonce (toupie visible chez tout le monde). Un missile est simulé chez chacun, mais c'est le client
  de sa cible qui décide s'il touche. Une bombe n'explose qu'une fois, même si deux motos la déclenchent en même temps.
- Les points de vie des crabes et serpents sont tenus par le créateur de la partie : les invités lui signalent leurs
  touches, il diffuse dégâts, morts et heure de réapparition (horloge commune).
- Messages génériques `{ t: type, de: joueur, … }` : `diffuser(type, données)` envoie à tous, `envoyerA(joueur, type, données)`
  à un seul, `surMessage(type, fonction)` enregistre le traitement. Ajouter un nouvel objet partagé (projectile spécial,
  ennemi, caisse…) revient à déclarer un type de message et son gestionnaire.

## Circuits

| Circuit | Description |
|---|---|
| **Néon City** | lignes droites, chicane et épingle, bords violets. Ville cyberpunk de nuit vue du ciel : gratte-ciel en perspective (antennes, héliports, climatiseurs, toits-terrasses), fenêtres qui s'allument et s'éteignent, enseignes néon clignotantes (HÔTEL, RAMEN, OUVERT 24/24, ARCADE…), rues éclairées avec lampadaires et petites voitures, quelques véhicules volants et une légère brume |
| **Cœur** | tracé en forme de cœur : épingle serrée dans le creux du haut, grand virage arrondi en bas, bords rose néon. Un monde tout en cœurs : arbres, buissons et fleurs en cœur, étangs en cœur avec reflets et ponts, chemins, maisons au toit en cœur, nuages et ballons qui flottent, petits cœurs qui s'envolent, frise de cœurs néon le long de la piste, et une gerbe de cœurs autour de la moto à chaque passage de la ligne |
| **मेरी छोटी शेरनी** *(Ma petite tigresse)* | circuit sinueux dans la jungle : longue ligne droite, enchaînement de virages et grandes courbes rapides. Bords orange néon rayés de noir façon tigre, banians, cocotiers, manguiers et neems, des tigres qui vous suivent du regard au bord de la piste. **4 serpents** rampent sur la piste (voir plus bas). Avant chaque départ, Ganesh se tient au bord de la ligne et bénit les motos (son auréole brille pendant le compte à rebours), puis il part se promener dans la jungle (point doré sur la mini-carte). Le décor est identique sur tous les écrans. |
| **Lune Rouge** | lune rocheuse rouge façon Mars : la piste file au fond de ravins (falaises en strates, ombres portées, éboulis, crevasses), avec par endroits le ciel étoilé et une planète géante. Poussière soulevée par les motos, petites chutes de cailloux, bords néon rouge-orangé qui pulsent. **Circuit à pièges** (voir plus bas) |
| **LOSAM** *(le circuit tag)* | le mot LOSAM écrit d'un seul trait façon tag, départ en haut du L. Une ambiance par lettre, avec des transitions douces : **L** street art (murs de béton tagués, bombes de peinture, flaques fluo, grillages, lampadaires qui grésillent), **O** Paris la nuit (tour Eiffel vue du ciel et son ombre, immeubles haussmanniens aux toits de zinc, la Seine avec ses péniches, bouquinistes, terrasses de café, bouches de métro), **S** open space (bureaux et écrans qui scintillent, chaises, plantes, photocopieuse, machine à café, fontaine, tableaux blancs, néons du plafond), **A** grotte (parois, stalagmites, cristaux qui pulsent, eau souterraine, champignons phosphorescents), **M** fête foraine de nuit (grande roue qui tourne, montagnes russes, carrousel, stands de barbe à papa et de pop-corn, ballons, guirlandes, feux d'artifice). **Circuit à obstacles** (voir plus bas) |

Sauf les pièges de Lune Rouge, les serpents de la jungle et les obstacles de LOSAM, les décors sont purement visuels : rien n'est dessiné sur la piste, ils ne changent ni le tracé ni la physique,
et ils sont identiques sur tous les écrans (tirage fixé par circuit, animations calées sur l'horloge commune de la course).

Pour ajouter un circuit : ajoute une entrée dans la liste `CIRCUITS` en haut de `index.html`
(nom, points du tracé, largeur, ligne de départ, emplacements des caisses bonus,
et éventuellement des rochers, des crabes et des serpents).

### Les pièges de Lune Rouge

- **Rochers** (gris, une dizaine, toujours contournables) : on les casse en fonçant dessus avec assez d'élan
  (poids × vitesse). Le Lourd les casse facilement, le Moyen un peu au-dessus de sa vitesse de croisière (petit boost),
  le Léger seulement en boost. Le rocher explose et la moto perd environ 60 % de sa vitesse ; sans assez d'élan,
  il tient bon comme un mur. Un rocher cassé revient 15 s plus tard (s'il n'y a pas une moto dessus), au même moment
  sur tous les écrans.
- **Crabes géants** (4, carapace rouge sombre) : ils marchent de côté, en travers et le long de la piste, avec des pauses
  et des changements de direction, toujours dans leur zone et jamais près de la ligne de départ. Il reste toujours
  un passage d'au moins 65 px d'un côté. Leurs déplacements sont calculés à partir de l'horloge de la course :
  ils sont exactement au même endroit sur tous les écrans. Les percuter fait rebondir la moto et lui fait perdre
  environ 70 % de sa vitesse (le crabe lève les pinces, mais ne bouge pas).
- **Les crabes se détruisent** : 3 points de vie. Un tir de rafale en retire 1 (une barre de vie apparaît au-dessus
  du crabe touché) ; un missile ou l'onde de choc d'une bombe le tue d'un coup. Il explose, disparaît et revient
  15 s plus tard à son point de départ, au même moment sur tous les écrans.
- Les rochers arrêtent les tirs de rafale sans casser ; un missile ou une bombe les brise.
  Sur la mini-carte : rochers en gris, crabes en rouge.
- Tous leurs réglages sont regroupés dans les constantes `PIEGES` et `ENNEMIS` en haut du script.

### Les serpents de मेरी छोटी शेरनी

- 4 serpents néon (vert foncé ou ocre, à motifs) : 2 sur le côté gauche du circuit, 2 sur le côté droit,
  jamais en haut ni près de la ligne de départ.
- Ils rampent **sur la piste**, le long des murs, en ondulant : allers-retours, avec de petites incursions vers le milieu.
  Leurs déplacements sont calculés à partir de l'horloge de la course : identiques sur tous les écrans.
- Les percuter fait rebondir la moto et lui fait perdre environ 70 % de sa vitesse, comme un crabe.
- 1 point de vie : un seul tir suffit. Ils reviennent 15 s plus tard. Points verts ou ocre sur la mini-carte.
- Les tigres restent du décor, et Ganesh n'est jamais touché. Réglages : constante `SERPENTS`.

### Les obstacles de LOSAM

- **L — badges** (5, bouclier bleu à étoile rouge) : ils se promènent sur la piste, au même endroit sur tous les écrans.
  En toucher un **vide entièrement la jauge de boost** (flash et « BOOST VIDÉ ! »), sans ralentir ni dévier la moto.
  Indestructibles, les tirs les traversent.
- **O — flèches turbo** (10, vert foncé néon, dans le sens de la course) : passer dessus donne la vitesse maximale
  du boost pendant 1,5 s, **sans consommer la jauge**.
- **S — serpents** (5), mêmes règles que dans la jungle.
- **Caisses bonus** : le tour du A reste de loin le plus riche (12 caisses), 4 dans le M, et seulement 2 dans chacun
  des L, O et S, plus 2 sur la grande vague qui relie le M au L. Aucune dans le passage secret, et aucune sur une flèche
  turbo ni sur le trajet d'un badge ou d'un serpent.
- **A — passage secret** : La barre du A est un **passage secret**,
  fermé par un mur de briques tagué. Le mur bloque comme un mur de piste ; il se fissure à chaque tir et tombe après
  **3 tirs de rafale, 1 missile ou 1 onde de bombe**. Le passage s'ouvre alors pour tout le monde, puis le mur se
  reconstruit 20 s plus tard (seulement si aucune moto n'est dedans), au même moment sur tous les écrans.
  Le passage est plein de **boue** : sans boost on y roule à 10 % de la vitesse de croisière, avec le boost à pleine vitesse.
  Il n'est donc rentable qu'avec le boost. Les tours sont comptés pareil par la boucle ou par le passage.
- **M — un peu de tout** : 2 badges, 3 flèches turbo, 2 serpents, 4 caisses.
- Sur la mini-carte : badges en bleu, flèches en vert, mur en orange, passage en pointillés violets.
- Tous les réglages sont regroupés dans la constante `LOSAM` en haut du script.

## Véhicules

Chaque joueur choisit le sien (dans **🎨 Personnaliser**, ou sur l'écran de fin avant de rejouer) :

| Véhicule | Taille | Poids | Accélération | Vitesse de pointe | Maniabilité | Rafale | Missile | Bombe |
|---|---|---|---|---|---|---|---|---|
| **Léger** | petite (−15 %) | faible | élevée | un peu plus basse que le Moyen | très bonne | 3 tirs | 1 | 1 |
| **Moyen** | la moto d'origine +10 % | moyen | moyenne | moyenne | bonne | 5 tirs | 1 | 2 |
| **Lourd** | grande (+25 %) | élevé | faible | un peu plus haute | presque celle du Moyen | 7 tirs | 2 | 3 |

- Les trois sont équilibrés : sur un tour seul (sans adversaire ni tir), leurs temps restent à moins de 3 % d'écart
  sur chaque circuit. Le Léger gagne dans les virages et les relances, le Lourd en ligne droite.

- La taille compte pour le dessin **et** les collisions (murs, autres motos, projectiles) : un Lourd est plus facile à toucher.
- Dans les chocs, c'est la quantité de mouvement (poids × vitesse) qui compte : un Lourd lancé éjecte un Léger,
  un Léger fait à peine bouger un Lourd.
- Le boost (+100 % de la vitesse de croisière), le frottement contre les murs et la toupie après un coup reçu
  fonctionnent de la même façon pour les trois. Les trois dernières colonnes : nombre d'utilisations de chaque pouvoir.
- Toutes les valeurs sont dans le tableau `VEHICULES` en haut du script.

## Commandes

Deux jeux de contrôles au choix dans **🎨 Personnaliser → Contrôles** (choix personnel, retenu par le navigateur) :

| Action | Flèches | ZQSD |
|---|---|---|
| tourner | ← → | Q D |
| accélérer | ↑ | Z |
| freiner | ↓ | S |
| boost (jauge qui se recharge) | Espace | Espace |
| **utiliser son pouvoir** | **E** | **E** |
| quitter la partie | Échap | Échap |

En ZQSD, ce sont les touches physiques qui comptent : sur un clavier QWERTY, ce sont W A S D.

- Les murs ralentissent (d'autant plus qu'on va vite). Les motos se percutent (toutes entre elles) : celle qui a le plus d'élan pousse l'autre.
- **Caisses bonus** (caisses néon jaunes marquées « ? ») : passer dessus donne un pouvoir au hasard (petite roulette
  dans le HUD). Un seul pouvoir à la fois : si tu en as déjà un, la caisse reste en place. Une caisse prise réapparaît 8 secondes plus tard.
- **Tours** : un tour ne compte que si on fait vraiment le tour du circuit (couper ou faire des allers-retours
  sur la ligne ne sert à rien). Un message « Tour 3/5 » puis « Dernier tour ! » s'affiche au passage de la ligne.

## Pouvoirs

Le HUD affiche ton pouvoir et le nombre d'utilisations restantes (voir le tableau des véhicules).

- **Rafale** : des tirs plus rapides qu'une moto en boost. Maintiens **E** pour tirer en continu (environ 8 tirs par seconde),
  un appui court tire un seul coup.
- **Missile** : il vise l'adversaire le plus proche devant toi (juste devant au classement). Il part toujours vers l'avant :
  si tu es premier, il n'a pas de cible et file tout droit.
  Il suit la piste puis fonce sur sa cible ; plus rapide qu'une moto en boost, mais il tourne mal et peut rater un
  virage serré. Il explose contre les murs, rochers, crabes et serpents, et s'éteint au bout de 5 s. La cible est
  prévenue par une alerte « ⚠ MISSILE EN APPROCHE ». En solo, il part tout droit.
- **Bombe** : une mine néon clignotante posée derrière toi. Elle reste en place, même au tour suivant, jusqu'à ce
  qu'une moto passe dessus (toi aussi, sauf pendant les 1,5 s qui suivent la pose). Son onde de choc touche toutes
  les motos dans le rayon, tue crabes et serpents et brise les rochers. 6 bombes au plus sur le circuit :
  au-delà, la plus ancienne disparaît.
- **Touché** (rafale, missile ou onde de choc) : la moto s'arrête net et part en toupie (2 tours en 1 s, sans contrôle),
  puis repart de l'arrêt dans sa direction d'origine. Elle est ensuite immunisée 2 s (elle clignote).
- Réglages (utilisations, probabilités des caisses, vitesses, rayons, durées) : constante `POUVOIRS` en haut du script.

## Couleurs

- **🎨 Personnaliser** (accueil, écran solo, salon) : 7 couleurs néon au choix (cyan, orange, rouge, rose, violet, bleu, blanc),
  avec un aperçu de ton véhicule. La couleur s'applique à la moto, à la traînée, aux projectiles, au HUD et à la mini-carte.
  Elle est envoyée aux autres joueurs et retenue par le navigateur.
- Si plusieurs joueurs ont la même couleur, celui qui l'a prise en premier la garde ; celui qui l'a prise en dernier
  reçoit automatiquement une autre couleur libre (un petit message l'indique dans le salon, en direct).
- Couleurs exclusives : le pseudo **Appu** roule en vert néon (le vert n'est disponible pour personne d'autre),
  le pseudo **PD** roule en arc-en-ciel (moto, traînée, projectiles et pastille qui changent de couleur en continu),
  le pseudo **Anaëlle** (exactement, accents compris ; majuscules et espaces autour sans importance) roule en jaune fluo
  très lumineux avec un halo (le jaune n'est disponible pour personne d'autre ; « Anaelle » ou « Anaël » ne suffisent pas).
  Si deux joueurs prennent le même pseudo exclusif, seul celui qui l'a pris en premier garde la couleur spéciale.

## Réglages et dépannage

- Tous les réglages (véhicules, boost, murs, poussée, pouvoirs, toupie, ennemis, serpents, tours, réseau) sont des constantes regroupées en haut du script dans `index.html`.
- **Réglages test → Taille des motos** (80 % à 150 %) : agrandit ou réduit tous les véhicules, dessin et collisions compris.
  En multijoueur, c'est la valeur du créateur de la partie qui s'applique à tous les joueurs. La dernière valeur est retenue par le navigateur.
- **Test de latence** : *Réglages test → Debug : simuler 300 ms de latence*, ou ajoute `?lag=300` à l'adresse.
- **La connexion ne s'établit pas** (certains réseaux d'entreprise ou 4G) : renseigne un serveur relais dans la constante `SERVEURS_TURN`.
- La mise en relation utilise le serveur public gratuit de PeerJS ; ensuite, les données passent directement d'un navigateur à l'autre.

## Héberger sa propre copie

Fork ce dépôt, puis **Settings → Pages → Deploy from a branch → `main` / `(root)`**.
