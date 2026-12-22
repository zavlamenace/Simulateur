# Recherche de mots-clés : cluster « billard sur mesure »

Version du 22 décembre 2026. À compléter avec les volumes (planificateur Google Ads, Haloscan) et les comparaisons de résultats Google.

## 1. Pourquoi ce fichier ne contient pas encore de volumes

- Aucun outil de volumes n'est branché à cette session : un volume écrit ici serait inventé.
- Le moteur de recherche disponible ici n'est pas Google France. Sur « billard sur mesure », il ne montre ni Breton ni la page principale de Toulet, ce qui ne correspond pas à ce qu'on observe sur google.fr. Il ne peut donc pas servir à comparer les pages de résultats.
- Les vraies données viendront de trois sources : la Search Console (ce que vos pages reçoivent déjà), le planificateur de mots clés Google Ads (volumes) et l'outil du freelance (volumes, difficulté, pages de résultats de google.fr).

## 2. Méthode de décision

1. **Volumes** : pour chaque requête, volume mensuel en France (et en Belgique, en Suisse et à Monaco si l'outil le permet).
2. **Intention** : on regarde les 10 premiers résultats de google.fr pour chaque requête. Fiches produit, catégories, guides ou fabricants : cela dit quel type de page Google attend.
3. **Résultats communs** : on compare les 10 premiers résultats de deux requêtes (méthode du recouvrement des pages de résultats).

   | Résultats communs dans le top 10 | Décision |
   |---|---|
   | 7 à 10 | Même page : la nouvelle page porte les deux requêtes |
   | 4 à 6 | Même ensemble : une section de la page ou une page satellite reliée |
   | 2 à 3 | Pages voisines, reliées par des liens |
   | 0 ou 1 | Autre page (catégorie existante ou nouvelle page) |

4. **Grille finale**, une ligne par requête : volume, intention, type de pages en tête, résultats communs avec « billard sur mesure », décision (cette page, section, page satellite, catégorie existante).

## 3. Liste de départ

Les requêtes navigationales (« billard Lafuge ») vont à la page de marque.

**Cœur de la page**
- billard sur mesure ; billard sur-mesure ; table de billard sur mesure
- billard fait sur mesure ; fabricant billard sur mesure ; billard sur mesure fabriqué en France
- prix billard sur mesure ; combien coûte un billard sur mesure

**Convertible**
- billard convertible table sur mesure ; billard table sur mesure
- billard table à manger sur mesure ; table à manger billard sur mesure
- billard convertible haut de gamme ; billard transformable en table

**Personnalisation (à tester contre le cœur)**
- billard personnalisé ; table de billard personnalisée ; billard personnalisable
- personnaliser son billard ; billard laqué ; billard couleur sur mesure

**Par jeu**
- billard snooker sur mesure ; table de snooker sur mesure
- billard français sur mesure ; billard carambole sur mesure
- billard américain sur mesure
- billard mixte français américain ; billard 2 en 1 ; bandes interchangeables billard
- billard russe sur mesure ; billard pyramide

**Matière et fabrication**
- billard artisanal ; billard fait main ; billard ébéniste
- billard bois massif ; billard chêne massif ; billard noyer ; billard érable
- billard d'exception

**Taille**
- billard 2m10 ; billard 2m40 ; billard 2m80 ; billard 3m10
- billard 7 pieds ; billard 8 pieds ; billard 9 pieds ; billard 12 pieds
- quelle taille de billard pour ma pièce

**Déjà portées par des catégories (contrôle de cannibalisation)**
- billard de luxe ; billard haut de gamme ; billard en bois ; billard convertible ; billard snooker ; billard russe ; table de billard

## 4. Ce que Xavier peut fournir

**Search Console, propriété billardsdefrance.fr** (et billard-lafuge.fr si elle est vérifiée)
1. Performances, Résultats de recherche ; période : 16 derniers mois ; type : Web.
2. Filtre Requête, « Requête personnalisée (regex) » :
   `sur.?mesure|personnalis|lafuge|convertible|billard.?table|table.?de.?billard|luxe|haut de gamme|massif|artisan|snooker|russe|pyramide`
3. Exporter (Google Sheets ou CSV) : l'export contient les onglets Requêtes, Pages, Pays et Appareils.
4. Puis, sans le filtre de requête, un export par page avec le filtre Page « URL contenant » : 55-billards-lafuge, content/35, 86-billard-convertible, 102-billard-de-luxe, 88-billard-en-bois. L'onglet Requêtes de chaque export montre ce que la page reçoit.
5. Limite : l'interface exporte au plus 1 000 lignes par tableau.

**Planificateur de mots clés Google Ads**
1. Outils, Planification, Planificateur de mots clés, « Obtenir le nombre de recherches et les prévisions ».
2. Coller la liste de la section 3 ; zone : France (puis Belgique, Suisse, Monaco) ; langue : français ; 12 derniers mois.
3. Télécharger le résultat. Sans dépense publicitaire régulière, Google n'affiche que des fourchettes : les chiffres précis viendront de l'outil du freelance.
