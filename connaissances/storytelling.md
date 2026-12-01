# Storytelling et réassurance (idée du 20/11, à développer)

## Quand
Une fois terminé le Sheet tarifaire de tous les produits (chantier Lafuge compris), avant la page de saisie et le PDF.

## L'idée
Un bloc court par gamme, qui raconte pourquoi le client fait le bon choix. Le ton varie selon ce que le client achète :

| Gamme | Ce que le client cherche | Ton du bloc |
|---|---|---|
| Lafuge | Une image de marque, un design, une histoire d'entreprise | **Très storytelling, premium** |
| Design, Prestige | Le meilleur billard convertible de fabrication française ; le Prestige ajoute la fonctionnalité (rangements et plateaux intégrés, tiroirs abattants) | À définir |
| Référence | Le meilleur produit du marché pour ce prix | Storytelling, mais **d'abord de la réassurance**. Jamais d'origine de fabrication. |

## Inspiration : Artmeta
Captures : `sources/inspiration-artmeta-1.jpg` à `-3.jpg`.
- **On reprend le sens et le contenu des textes, pas la mise en page.** Une photo pleine largeur à côté d'un panneau de couleur prendrait trop de place dans un PDF.
- **Thèmes relevés** :
  - l'élégance d'une pièce de caractère (« Élégance moderne ») ;
  - le retour aux racines : le bois massif, son toucher, son veinage qui rend chaque pièce unique (« Renouer avec nos racines ») ;
  - l'artisanat français comme acte engagé : faire vivre un savoir-faire, miser sur l'excellence plutôt que sur l'obsolescence ;
  - une pièce unique, faite à la main dans notre atelier ;
  - une livraison soignée ;
  - « un choix qui a du sens : une pièce d'exception qui va traverser le temps ».
- **Procédé** : un titre court, puis deux ou trois phrases qui parlent du client et de son choix.

## Sources
- **Histoire Lafuge** : je cherche sur le site billardsdefrance.fr et soumets un brouillon ; l'utilisateur valide.
- **Déjà connu** :
  - atelier de Miribel-les-Échelles (parc de Chartreuse) ;
  - un seul ébéniste du début à la fin ;
  - « on part du tronc d'arbre » ;
  - marque historique, rachetée en 2018 par Billards de France.
- **Photos** : celles de l'utilisateur (ateliers, bois), à recevoir, et celles du site. Elles peuvent être retouchées par IA pour un rendu de photographe, sans jamais trahir le produit réel.

## Garde-fous
Les règles de `CLAUDE.md` s'appliquent :
- pas d'origine pour la Référence ;
- références clients uniquement sur Lafuge ;
- rien qui rende le client frileux ;
- pas d'« AI slop ».

## Bloc Lafuge : proposition du 26/11 (à valider)
**Place dans le PDF** :
- page 2 du devis Lafuge, avant « Caractéristiques de votre billard » ;
- à gauche, une photo d'atelier ou de bois en gros plan ; à droite, le texte ;
- environ 120 mots : le client doit le lire en trente secondes.

**Structure** : un titre, puis trois temps courts tournés vers le client (le lieu, la main, le temps), puis une signature.

**Brouillon**

> **Votre billard naîtra en Chartreuse**
>
> **Le lieu.** Au cœur du parc naturel régional de la Chartreuse, notre atelier de Miribel-les-Échelles ne fabrique que des pièces uniques. Aucun Lafuge n'attend en stock : le vôtre commencera le jour de votre commande.
>
> **La main.** Un seul ébéniste le suivra du début à la fin. Il part du bois brut, choisit chaque pièce, l'ajuste à la main, ponce et lustre chaque surface. Ce sont ses gestes que vous retrouverez sous vos doigts.
>
> **Le temps.** Huit semaines au moins pour le fabriquer, des générations pour en profiter. Puis nos équipes le livrent, l'installent et le règlent chez vous.
>
> *Billard Lafuge, maison du groupe Billards de France. Trois générations de la famille Fitan au service du bois massif depuis 1946.*

**Faits utilisés**, tous sur nos pages (preuves dans `arguments-lafuge.md`) :
- atelier de Chartreuse, pièce unique, aucun stock ;
- un seul artisan, « on part du tronc d'arbre » ;
- délai de 8 semaines minimum (Sheet) ;
- installation par nos équipes ;
- famille Fitan depuis 1946.

**Photos nécessaires** :
- ébéniste au travail sur un cadre ;
- veinage du bois en très gros plan ;
- atelier ou paysage de Chartreuse.

**Garde-fous** :
- jamais « 0 SAV » ;
- références clients uniquement sur Lafuge ;
- aucune promesse invérifiable (« meilleur du marché », « le plus… ») ;
- la Référence n'a jamais ce bloc.

## Maquette de la page 2 (26/11, à valider)
Maquettes en images fixes, une par gamme : `devis/maquettes/page2/rendus/`. Générateur : `devis/maquettes/page2/generer.py`.

**Ordre de la page** :
1. en-tête : logo(s), numéro de devis, client et date ;
2. nom du modèle (EB Garamond), configuration en une ligne ;
3. photo détourée du modèle, coins arrondis de 6 px, mention « Modèle similaire au devis, photo non représentative de votre configuration. » ;
4. positionnement de gamme en citation, avec sa phrase ;
5. « Les points forts » : 3 tuiles photo ultra zoomée + titre + phrase (le positionnement compte comme 4e argument) ; un argument sans photo devient une tuile typographique (« 12 couverts », liste des références clients) ;
6. Lafuge seulement : bloc « Votre billard naîtra en Chartreuse » avec une photo d'atelier ;
7. bandeau des pictogrammes rouges du site (truck, unloading, lock ; plus hands et wood pour Design et Prestige ; hands, sliders, unloading, lock pour Lafuge). La Référence n'a ni « Fabrication artisanale » ni « Famille d'ébénistes ».

**Texte court du bloc Lafuge retenu pour la maquette** (le brouillon long ne tenait pas sur la page) :
> **Le lieu.** Au cœur du parc naturel régional de Chartreuse, notre atelier de Miribel-les-Échelles ne fabrique que des pièces uniques.
> **La main.** Tout part du tronc d'arbre. Un seul ébéniste façonne votre billard, du choix du bois à la dernière finition.
> **Le temps.** Quelques semaines pour le fabriquer, des générations pour en profiter.
> *Trois générations de la famille Fitan au service du bois massif depuis 1946.*

« Quelques semaines » remplace « huit semaines au moins » : le délai figure déjà page 1.

**Pictogramme du paiement** : « Paiement en 3x ou 4x sans frais avec Oney » si le total est de 3 000 € ou moins ; sinon « Paiement sécurisé : carte, PayPal, Apple Pay, Wero ».

**Photos des maquettes** : fiches du site (Caracas, Paris), photos d'atelier fournies le 26/11. Les photos de Design et de bandes sont des remplaçants ; les tuiles « Photo ultra zoomée à fournir » signalent les manques (tranche de l'ardoise).

## Retour du 27/11
- Texte de la maquette du 26/11 jugé **trop racoleur**. Ton voulu : neutre, élégant, commercial sans être vendeur.
- **Lafuge en deux pages de présentation** : 1. le billard et ses points forts ; 2. le bois, l'histoire et la fabrication. Puis le devis chiffré.
- **La présentation passe en tête du PDF** (toutes gammes) : le client voit d'abord son billard et la réassurance, puis le devis.
- Photos d'atelier des points forts Lafuge : recadrer plus haut.

## Maquettes du 27/11 (à valider)
Fichiers : `devis/maquettes/page1/rendus/` ; générateur : `devis/maquettes/page1/generer.py`.
- **Ordre du PDF** : présentation du billard en page 1, puis le devis chiffré. Lafuge : 1. billard et points forts ; 2. « De l'arbre au billard » ; puis le devis.
- **Page de présentation** :
  - en-tête : logo, numéro de devis, client et date ;
  - nom du modèle, puis « Billard convertible en table · gamme » ;
  - fiche de configuration sur une ligne : taille, jeu choisi, tapis, finition, plateau ;
  - photos, deux variantes à départager :
    - A : en billard et en table, côte à côte, dans la couleur de tapis choisie quand le site a la photo ;
    - B : une grande photo en billard et une vignette en table (Lafuge : vignette de détail) ;
  - mention « Modèle similaire au devis, photo non représentative de votre configuration. » ;
  - accroche de gamme (bloc GAMME du Sheet) ;
  - 3 points forts numérotés, chacun avec sa photo (« Photo à venir » en attendant) ;
  - bandeau de pictogrammes rouges, sans montage.
- **Page histoire Lafuge**, ton neutre : « Le bois », « La main », « Le temps », trois photos d'atelier légendées, signature familiale.
- **Photos en mode table** : le site en a pour la Référence (Caracas) et le Design (Boston, dans la même pièce que les photos par couleur). Aucune pour le Prestige.

## Maquettes finales du 28/11 (version retenue)
Fichiers : `devis/maquettes/finale/rendus/` ; générateur : `devis/maquettes/finale/generer.py`. Les maquettes du 27/11 (`devis/maquettes/page1/`) sont abandonnées.
- **Base : la première version (26/11)**, pour toutes les gammes. Ajouts :
  - photo détourée rétrécie d'un quart de la largeur de la page, calée à gauche ;
  - vignette « En table » (190 px de large) à sa droite, à la même hauteur ; Lafuge sans plateau : vignette de détail ;
  - jeu choisi dans la ligne sous le titre ; « convertible en table » partout.
- **Lafuge** : logo Lafuge seul ; « Billard Lafuge, maison du groupe Billards de France » gardé en bas de page (validé).
- **Page 2 Lafuge** : aspect du bloc histoire de la V1 (photo à gauche, panneau sable à droite), en quatre étapes : le bois brut, le billard brut, les finitions selon les choix du client, la pose du drap. Signature : « Trois générations de la famille Fitan au service du bois massif depuis 1946. »
- **Réassurance validée** : « Inventeur du convertible en table, depuis 1985 » ; Lafuge : « Livré et installé par nos équipes ou notre réseau formé ».
- **Photos à fournir** : détourées en table pour Design et Prestige ; détourées en jeu et en table pour Lafuge ; gros plans des points forts.

## 01/12
- Page 2 Lafuge en quinconce : bois brut (photo à gauche), atelier (à droite), laque (à gauche), drap découpé (à droite).
- Bloc « ARGUMENTS DES CHOIX » de « Lafuge contenus » présenté comme les autres blocs : Ordre, Choix, Groupe, Texte imprimé sous la ligne, Source, Statut (liste déroulante).
