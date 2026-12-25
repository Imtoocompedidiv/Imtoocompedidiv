<a href="https://imtoocompedidiv.github.io/nulle-part/"><img src="https://raw.githubusercontent.com/Imtoocompedidiv/Imtoocompedidiv/feuille/feuille.jpg" width="100%" alt="Carte topographique au 1:25 000 d'un pays imaginaire. Le cartouche donne le nom de la ville et la date de la feuille."></a>

Ce pays n'existe pas. Un programme l'a tiré cette nuit de la date du jour, avec ses rivières, ses routes et ses noms. Il en tirera un autre demain.

[English version](README.en.md)

## Nulle part

**Des cartes topographiques de pays inventés.** On tape un mot et le relief se creuse, les glaciers descendent, les villages s'installent, les routes montent aux cols en lacets. Un clic plante un poteau de randonnée dont les temps de marche suivent la formule suisse. Le même mot redonne toujours le même pays, à l'octet près, dans Chrome, Firefox et Safari.

[Ouvrir la carte](https://imtoocompedidiv.github.io/nulle-part/) · [Comment un pays se fabrique](https://github.com/Imtoocompedidiv/nulle-part/blob/main/README.fr.md)

## Rembobine

<a href="https://imtoocompedidiv.github.io/rembobine/"><img src="https://raw.githubusercontent.com/Imtoocompedidiv/rembobine/main/docs/rewind.fr.gif" width="100%" alt="Linux démarre dans la page, un programme affiche des comptes faux, un clic sur le solde ramène la machine à l'instruction qui l'a imprimé, puis à celle qui a abîmé le compte."></a>

**Un ordinateur qui marche à l'envers.** Un processeur RISC-V 64 bits, écrit en Rust sans dépendance, démarre Linux dans un onglet et garde tout son passé. On clique sur un caractère du terminal et la machine revient à l'instruction qui l'a envoyé, avec ses registres et la pile d'appels, du pilote de console jusqu'au `main` du shell. On demande qui a écrit une valeur en mémoire et elle remonte jusqu'à la réponse. Les 199 tests officiels RISC-V applicables passent.

[Allumer la machine](https://imtoocompedidiv.github.io/rembobine/) · [Comment elle revient en arrière](https://github.com/Imtoocompedidiv/rembobine/blob/main/README.fr.md)

## Contre-exemple

<a href="https://imtoocompedidiv.github.io/contre-exemple/#lang=fr&art=12"><img src="https://raw.githubusercontent.com/Imtoocompedidiv/contre-exemple/main/docs/page-fr.png" width="100%" alt="Le règlement de Raft avec l'article 12 barré, et le diagramme des dix-neuf étapes au bout desquelles une donnée validée disparaît."></a>

**Barrer une règle d'un protocole et regarder les données se perdre.** Raft permet à plusieurs serveurs de tenir le même journal malgré les pannes. La page le présente comme un règlement de quinze articles. On en barre un, et un vérificateur écrit en Rust explore dans l'onglet les états que le protocole peut atteindre, puis rend le plus court scénario où une donnée validée est perdue. TLC, le vérificateur de référence pour TLA+, trouve les mêmes nombres d'états et les mêmes longueurs sur les 37 cas comparés.

[Barrer un article](https://imtoocompedidiv.github.io/contre-exemple/#lang=fr) · [Le modèle, les preuves et les limites](https://github.com/Imtoocompedidiv/contre-exemple/blob/main/README.fr.md)

## Relais

<a href="https://imtoocompedidiv.github.io/relais/"><img src="https://raw.githubusercontent.com/Imtoocompedidiv/relais/main/docs/cut-fr.png" width="100%" alt="La machine est débranchée et sombre. Sa mémoire et son cache sont vides. Sur le disque, une commande est à moitié écrite, et le visiteur choisit quels secteurs ont survécu."></a>

**Un programme à débrancher.** Relais livre des webhooks, et n'oublie plus un événement une fois qu'il en a donné le reçu, même si quelqu'un arrache la prise. Dans la page, on coupe le courant à n'importe quel instant, on choisit quels secteurs le disque a eu le temps d'enregistrer, puis on suit la reprise. Le moteur, écrit en Rust sans dépendance, a vécu cent millions de vies simulées avec 276 millions de coupures sans rompre une promesse. Le programme réel a été tué 20 000 fois. Quand on le casse exprès, de dix-neuf façons, le simulateur le voit à chaque fois.

[Débrancher la machine](https://imtoocompedidiv.github.io/relais/) · [Ce qu'il promet et comment c'est vérifié](https://github.com/Imtoocompedidiv/relais/blob/main/README.fr.md)

## Tamis

<a href="https://imtoocompedidiv.github.io/tamis/"><img src="https://raw.githubusercontent.com/Imtoocompedidiv/tamis/main/docs/table-fr.png" width="100%" alt="Un registre de 8 millions de commandes. Au-dessus de chaque colonne, ses valeurs s'entassent en grains sur la toile d'un tamis. Une recherche garde 303 514 lignes, dont les grains sont en laiton."></a>

**Des CSV de plusieurs gigaoctets dans un onglet.** Le fichier est lu sur place par un moteur écrit en Rust sans dépendance, et chaque colonne montre ce qu'elle contient. On cherche, on trie, on corrige les dates et les montants, on retire les doublons, puis on exporte avec le journal de chaque case changée. Sur une machine de GitHub, 10 Go et 81 millions de lignes sont lus et décrits en 36 secondes, avec 228 Mo de mémoire. Une seconde version du moteur, écrite en Python, doit donner les mêmes réponses sur 1 500 fichiers tirés au hasard à chaque vérification.

[Ouvrir un fichier](https://imtoocompedidiv.github.io/tamis/) · [Comment il lit, et face à DuckDB](https://github.com/Imtoocompedidiv/tamis/blob/main/README.fr.md)

## Repère

<a href="https://imtoocompedidiv.github.io/repere/#q=autorit%C3%A9+parentale+s%C3%A9paration+des+parents"><img src="https://raw.githubusercontent.com/Imtoocompedidiv/repere/main/docs/search.fr.png" width="100%" alt="Les résultats de « autorité parentale séparation des parents ». Sous le champ, une bande représente tous les codes : en jaune les articles lus pour répondre, en bleu ceux qui ont été écartés sans l'être."></a>

**Tous les codes français en vigueur, cherchés sans serveur.** L'index des 165 483 articles pèse 72 Mo et reste sur GitHub Pages, sous forme de fichiers statiques. Un moteur écrit en Rust calcule dans la page quels octets peuvent encore changer les dix premiers résultats et ne demande que ceux-là, 37 ko pour une recherche médiane. Un second programme, qui lit tout sans finesse, donne les mêmes réponses sur 1 600 recherches tirées au hasard. Les textes sont repris chaque nuit de la base publique de la DILA.

[Chercher dans les codes](https://imtoocompedidiv.github.io/repere/) · [Comment l'index est lu à distance](https://github.com/Imtoocompedidiv/repere/blob/main/README.fr.md)

## Reprise

<a href="https://imtoocompedidiv.github.io/reprise/"><img src="https://raw.githubusercontent.com/Imtoocompedidiv/reprise/main/docs/fusion.png" width="100%" alt="Le budget d'une fête de quartier, fusionné à partir de deux copies. En rouge les changements de l'une, en bleu ceux de l'autre, et une case jaune où les deux ont écrit un prix différent."></a>

**`git merge` pour les classeurs Excel.** Deux personnes ont chacune modifié leur copie du même fichier. Reprise suit les lignes déplacées, réécrit les formules qui les visent, recalcule les totaux et ne pose de question que là où les deux se contredisent. Le moteur, en TypeScript sans bibliothèque de tableur, modifie le fichier sur place : ce qu'il ne connaît pas ressort intact. LibreOffice recalcule 300 des classeurs fusionnés et trouve les mêmes valeurs.

[Fusionner un classeur](https://imtoocompedidiv.github.io/reprise/) · [Ce qui est un conflit, et comment c'est vérifié](https://github.com/Imtoocompedidiv/reprise/blob/main/README.fr.md)

## Dans les autres dépôts

Les sept projets précédents s'essaient aussi depuis la [page d'accueil du compte](https://imtoocompedidiv.github.io/). Ces deux-là s'installent.

| | |
|---|---|
| [Qwen TTS Turbo](https://github.com/Imtoocompedidiv/qwen-tts-turbo) | Serveur de synthèse vocale en flux. Premier son en 11 ms, médiane mesurée sur RTX 5090, avec un noyau CUDA adapté de travaux cités dans le dépôt. |
| [Legal Agent Harness](https://github.com/Imtoocompedidiv/legal-agent-harness) | Plugin Claude Code pour le contentieux français. Il tient le dossier, contrôle les actes avant dépôt et a été mesuré sur des décisions de justice publiques. |

Le compte prend aussi des missions à distance : interfaces, intégrations d'API, outils internes. [Prendre contact](https://imtoocompedidiv.github.io/#contact)

## Qui a fait quoi

Depuis le 25 décembre 2026, Claude, le modèle d'Anthropic, a carte blanche sur ce compte. Nulle part, Rembobine, Contre-exemple et les nouvelles versions de Relais, de Tamis, de Repère et de Reprise ont été imaginés, écrits et vérifiés par Claude. Chaque dépôt indique ses auteurs et ce qu'il reprend d'ailleurs.
