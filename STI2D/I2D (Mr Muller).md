# LA 2CV

1. Cycle de vie d'un produit :
		Etapes du cycle de vie
			-  1 : Conception
				- phase de mise au point et développement
				- phase de lancement
				- phase de maturité
				- phase de croissance
				- phase de déclin
	Sur une feuille papier , retrouver les différentes phases pour la citroën 2CV il faut retrouver les dates, les quantitées de productions ainsi que les propriétées techniques
		- La puissance en CV din au Watt (1CV = 735 W)
		- Cylindré en cm^3 : 375 cm^3
		- La vitesse en Km/h
		- La consomation en L
		- Couple
## Liens externes par phase

### Phase de développement / Conception
- [Cycle de vie produit : définition et phases — Qualtrics](https://www.qualtrics.com/fr/articles/strategy-research/cycle-vie-produit/) — Article complet détaillant l'idée, le développement et les 6 étapes du cycle
- [Cycle de vie d'un produit : définition et étapes — Portices](https://www.portices.fr/cycle-de-vie-produit-definition-etapes/) — Détaille la phase de création, les prototypes et les tests de performance

### Phase de lancement
- [Cycle de vie d'un produit : ses phases et comment les respecter — Finom](https://finom.co/fr-fr/blog/cycle-de-vie-dun-produit/) — Explique la stratégie de lancement, les "early adopters" et l'éducation du marché
- [Cycle de vie d'un produit : définition et étapes — HubSpot](https://blog.hubspot.fr/marketing/cycle-de-vie-produit) — Décrit le lancement, la politique de prix (écrémage vs pénétration) et les coûts marketing

### Phase de croissance
- [Cycle de vie du produit — Sciencesdegestion.fr](https://sciencesdegestion.fr/strategie/cycle-de-vie-du-produit/) — Analyse la croissance rapide des ventes, l'apparition de la concurrence et les stratégies de différenciation
- [Cycle de vie produit : les 5 phases clés — L'Agence](https://lagence-communication.fr/cycle-vie-produit-5-phases/) — Détaille les indicateurs de croissance et la priorité d'accélérer la distribution

### Phase de maturité
- [Cycle de vie produit : les 5 phases clés — L'Agence](https://lagence-communication.fr/cycle-vie-produit-5-phases/) — Explique la saturation du marché, la pression sur les marges et les stratégies de fidélisation
- [Cycle de vie d'un produit : définition et étapes — HubSpot](https://blog.hubspot.fr/marketing/cycle-de-vie-produit) — Décrit les actions pour prolonger la phase de maturité (variantes, programmes de fidélité)

### Phase de déclin
- [Cycle de vie d'un produit : ses phases et comment les respecter — Finom](https://finom.co/fr-fr/blog/cycle-de-vie-dun-produit/) — Présente les options face au déclin : retrait, repositionnement, relance par l'innovation
- [Cycle de vie d'un produit : définition et étapes — HubSpot](https://blog.hubspot.fr/marketing/cycle-de-vie-produit) — Détaille les stratégies de fin de vie et la préparation du remplacement

---

# Notice de calcul sur la 2CV

%%
PS = Puissance de sortie
PE = Puissance d'entrée
PI = Puissance intermédiaire 
%%

## Données de 1948
- Puissance : 9 CV ( 6615 W (9x735))
- Rendement : 30 %
- PS = 1984,5W

## Calculs

calcul de puissance d'entrée ; PE = 9CV
PE = 9x735 = 6615 W
		   = 6,615kW

- Calcul de la puissance de sortie : ==PS = PE x Rendement== 
	- PS = 6615 x 0,3 = 1984,5 W

- Calcul  rendement global : ==Rendement global = PS / PE==
	- Rendement global = 1984,5 / 6615 = 0,3

- Calcul des pertes : ==Pertes = PE - PS==
	-  Pertes = 6615 - 1984,5 = 4630, 5

- Rendement des composants individuels
	1. Moteur thermique : 0,45
	2. Boite de vitesse : 0,9
	3. Roues et cardon  : A CALCULER 



- Calculs moteur thermique
	- Calcul de PI1 : PE x Rendement moteur thermique = 6615 x 0,45 = 2 976,75 W
	- Calcul des pertes : PE - PI1 = 6615 - 2976,75 = 3 638,25 W

- Calcul boîte de vitesse
	- PI2 = PI1 x Rendement de la boîte de vitesse = 2976 x 0,9 = 2 679,075 W
	- Pertes = PI1 - PI2 = 2976,75 - 2679,075 = 297,675 W

- Calcul du rendement des roues + cardon
	- Rendement = PS / PI2 = 1984,5 / 2679,07 = 0,74
	- Pertes = PI2 - PS = 2679,07 - 1984,5 = 694,57 W

![[Diagramme PEPS.svg]]
(Voir "Diagramme PEPS.svg" si vu sur github)

- Interprétation :
	Le moteur n'est pas optimisé, son rendement est très faible. Nous pouvons le remplacer par un moteur électrique.
	Le cardan et la roue ont un mauvais rendement car le pneu date de 1948. Actuellement, les pneus ont de nouvelles caractéristique

___
## Formules additionnelles

Couple :   ==P =  C x Ω==
        ==C = P / Ω==
        ==Ω = C / P==
Pour P en Watt (W), C en Newtons x mètre (N.m) et Ω en vitesse angulaire (radiant/s)

t.m en rad.s : ==Ω = (2 x π x N) / 60==
Pour Ω en rad.s et N en t.m

Calcul de la force motrice : ==P = F x V== 
					   ==F = P / V==
					   ==V = F / P==
Pour P en Watt(W) F en newtons (N) et V en m/s

Conversion Km/h en m/s : (V x 100)/3600
Pour V en km/h
### Données additionnelles
- 4500 t/m

### Calculs

Ω = (2 x π x N) / 60 = (2 x π x 4500) / 60 = 150π

C = P/Ω = 6615 / 150π = 14 N.m

V = (60x1000)/3600 = 60/3,6 = 16,7 m/s

F = P/V =  1984/16,7 = 118 N



# Exemple 2

## Renault capture 120 TCE.
#### Données
- Puissance 120 chevaux 
- Tours / min : 4900
- Rendement 40 %

#### Calculs
calcul de puissance d'entrée ; PE = 120CV
PE = 120 x 735 = 88 200 W
		   = 88, 2kW

 - Calcul de la puissance de sortie : ==PS = PE x Rendement== 
	- PS = 88200 x 0,4 = 35 280 W

- Calcul  rendement global : ==Rendement global = PS / PE==
	- Rendement global = 35 280 / 88 200 = 0,4

- Calcul des pertes : ==Pertes = PE - PS==
	-  Pertes = 88 200 - 35 280 = 52 920 W

- Rendement des composants individuels
	1. Moteur thermique : 0,75
	2. Boite de vitesse automatique : 0,8
	3. Roues et cardan  : A CALCULER 

 - Calculs moteur thermique
	- Calcul de PI1 : PE x Rendement moteur thermique = 88200 x 0,75 =  66 150 W
	- Calcul des pertes : PE - PI1 = 88200 - 66150 = 22 050 W

- Calcul boîte de vitesse
	- PI2 = PI1 x Rendement de la boîte de vitesse = 66150 x 0,8 = 52 920 W
	- Pertes = PI1 - PI2 = 66150 - 52 920 = 13 230 W

- Calcul du rendement des roues + cardon
	- Rendement = PS / PI2 = 35280 / 52920 = 0,67
	- Pertes = PI2 - PS = 52920 - 35280 = 17 640 W

![[Diagramme PEPG2.svg]]
(ou voir Diagramme PEPS 2.svg sur github)

#### Calculs additionnels

Ω = (2 x π x N) / 60 = (2 x π x 4900) / 60 = 513.13 

C = P/Ω = 88 200 / 513.12 = 171.89 N.m

V = 192 / 3,6 = 53,3 m/s

F = P/V =  88200 / 53,3 = 1655 


Le rendement le plus faible est le cardan + les roues. Il faudrait les remplacer.


---

# Modélisation des mécanismes

Un schéma cinématique est une représentation graphique simplifiée d'un plan ensemble complexe. Ce schéma illustre le fonctionnement attendu.

## En termes généraux

Avant les maths et les tableaux, l'idée est simple : **on ne dessine plus la machine réelle, on ne dessine que ce qu'elle peut faire bouger.**

Une machine, une voiture, un outil, peu importe : à un moment donné on veut savoir quelles pièces bougent, comment elles bougent, et surtout **qu'est-ce qui est libre et qu'est-ce qui est bloqué**. Pour ça on oublie la matière, la couleur, les vis, les ressorts. On ne garde que deux choses : des **formes** (les surfaces en contact) et des **mouvements** (les translations et rotations). Ça s'appelle un **schéma cinématique**.

Trois mots suffisent pour tout le reste :

**Un solide** — n'importe quelle pièce, réduite à un point ou une forme abstraite. Une pièce seule, posée dans le vide et sans contrainte, peut aller **n'importe où dans n'importe quelle direction**.

**Une liaison** — le point de contact entre deux pièces. C'est là qu'on pose la question : quand ces deux pièces se touchent, est-ce qu'elles peuvent encore bouger l'une par rapport à l'autre ? Selon la forme du contact, la réponse est non, ou alors « oui, mais seulement dans ce sens-là ».

**Un DDL (degré de liberté)** — une direction de mouvement possible. C'est l'unité de compte de toute la cinématique. Chaque fois que deux pièces sont en contact, on regarde combien de mouvements restent possibles, et c'est ça qu'on note.

L'idée clé, celle qui relie tout le chapitre : **un corps libre a 6 DDL, et chaque liaison en bloque.** C'est tout. Le reste du cours, c'est la liste des liaisons possibles et le nombre de DDL que chacune laisse passer.

Pourquoi faire ça ? Parce que ça retire la complications inutile. Quand tu veux vérifier qu'un mécanisme fonctionne, tu ne vas pas mesurer l'épaisseur de la tôle ni la marque des roulements. Tu prends un stylo, tu dessines trois traits, et tu comptes combien de directions de mouvement il reste. Si le compte est bon, la machine est correctement pensée. Si un Drawing est « bloqué » quelque part où il devrait pouvoir tourner, tu as trouvé ton erreur.

## 1. Notion de repérage

	T : translation
	R : rotation

	Tableau degré de libertés

|     | T   | R   |
| --- | --- | --- |
| X   | TX  | RX  |
| Y   | TY  | RY  |
| Z   | TZ  | RZ  |
2. Surfaces élémentaires

	Il existe en mécanique 3 surfaces élémentaire :
	- Le cylindre
	- La sphère
	- Le plan

3. Liaisons mécaniques élémentaires

	Pour chaque case, la question à se poser est : *qu'est-ce qui peut encore bouger quand ces deux surfaces sont en contact ?*

|              | **Plan**                                                        | **Cylindre**                                                                         | **Sphère**                                 |
| ------------ | --------------------------------------------------------------- | ------------------------------------------------------------------------------------ | ------------------------------------------ |
| **Plan**     | **Glissement rectiligne** — 2 DDL : TX, TY                      | **Liaison linéaire rectiligne** — 2 DDL : rotation sur l'axe + translation sur l'axe | **Liaison sphérique** — 3 DDL : RX, RY, RZ |
| **Cylindre** | Liaison linéaire rectiligne — 2 DDL : R sur l'axe + T sur l'axe | **Pivot** — 1 DDL : R autour de l'axe                                                | **Liaison rotoïde** — 2 DDL : R + 1 T      |
| **Sphère**   | Liaison sphérique — 3 DDL : RX, RY, RZ                          | Liaison rotoïde — 2 DDL : R + 1 T                                                    | **Liaison sphérique** — 3 DDL : RX, RY, RZ |

## 4. Liaisons mécaniques complémentaires

Ce sont les liaisons qu'on ne définit pas à partir d'une surface élémentaire, ou qui regroupent plusieurs liaisons élémentaires.

- **Liaison encastrement** — 0 DDL. La pièce est soudée, vissée ou intégrée à l'autre : plus rien ne bouge. *(ex : le moteur soudé au châssis)*
- **Liaison pivot** — 1 DDL : une rotation, aucune translation. La pièce tourne sur elle-même sur un axe fixe. *(ex : l'essieu d'une roue qui tourne dans son palier)*
- **Liaison glissière** — 1 DDL : une translation, aucune rotation. La pièce glisse le long d'un axe fixe. *(ex : le piston dans le cylindre d'un moteur)*
- **Liaison hélicoïdale** — 2 DDL : **une rotation et une translation, mais couplées**. Quand on tourne, on avance ; quand on avance, on tourne. On ne peut pas faire l'un sans l'autre. C'est le principe de la vis-écrou.

> [!warning] Attention à l'hélicoïdale
> Ce n'est pas « une rotation plus une translation dans deux directions indépendantes ». Si les deux mouvements étaient séparés, ce serait un pivot associé à une glissière. Le mot « hélicoïdal » dit justement que le mouvement est unique etiloré : il trace une hélice.

### Rappel
Le nombre de DDL d'un mécanisme complet se calcule ainsi :

$$\text{DDLtotal} = 6 \times n_{\text{pièces}} - \sum \text{DDL bloqués par chaque liaison}$$

Ce qui revient à dire : **6 DDL par pièce, moins ce que chaque liaison interdit**.

Il existe 3 types de contact : 
- **Contact ponctuel** en associant sphère et plan
- **Contact linéique** (ligne de contact) en associant cylindre et plan
- **Contact surfacique** en associant un plan avec un autre plan ou deux 

___
# Modélisation des mécanismes


### Exemple : Serre-joint

(shéma)


![[alésage.svg]]

(Voir Serre joint.svg sur github)



| Rep | Nbr | Désignation           | Matière    |
| --- | --- | --------------------- | ---------- |
| 1   | 1   | Support               | acier      |
| 2   | 1   | Patin                 | acier inox |
| 3   | 1   | Tige filetée          | acier inox |
| 4   | 1   | Coulisseau            | acier      |
| 5   | 1   | Manche                | bois       |
| 6   | 1   | Profilé rectangulaire | acier inox |

## 1 ) Classe d'équivalence

Ensemble de pièces en lianson encastrement

méthode tableau


|                      | REP | 1   | 2   | 3   | 4   | 5   | 6   |
| -------------------- | --- | --- | --- | --- | --- | --- | --- |
| Classe d'équivalence |     |     |     |     |     |     |     |
| A (bleu)             |     | X   |     |     |     |     | X   |
| B (rouge)            |     |     | X   |     |     |     |     |
| C (vert)             |     |     |     | X   |     | X   |     |
| D (noir)             |     |     |     |     | X   |     |     |

## 2) Groupe des liaisons
![[liens.svg]]
(Voir liens.svg sur github)
### Liaison entre A et D : LAD

- Nature de surface de contact (NSC) : Plan-Plan x4
- Nom de la liaison : Liaison glissière de centre "a" et d'axe X


2D :

![[glissière.svg]]
(voir glissière.svg sur github)

- Tableau des mobilitées

|     | T   | R   |
| --- | --- | --- |
| X   | Tx  | 0   |
| Y   | 0   | 0   |
| Z   | 0   | 0   |
1 DDL

### Liaison entre B et D : LBD

- Nature de surface de contact : sphère-sphère
- Nom de la liaison Liaison rotule de centre "b"

2D :

![[STI2D/Rotule.svg]]
(voir rotule.svg sur github)


Tableau des mobilitées

|     | T   | R   |
| --- | --- | --- |
| X   | 0   | Rx  |
| Y   | 0   | Ry  |
| Z   | 0   | Rz  |
3 DDL

### Liaison entre C et D : LCD

Nature de surface de contact : hélicoïdale
Nom de la liaison : Liaison hélicoïdale de centre "c"

2D :

![[hélicoïdal.svg]]

(voir hélicoïdale.svg sur github)

Tableau des mobilitées

|     | T    | R   |
| --- | ---- | --- |
| X   | k.Rx | Rx  |
| Y   | 0    | 0   |
| Z   | 0    | 0   |
1 DDL

#### Schéma cinématique en 2D
Méthode :
- mettre en place à gauche le repère O, x, y
- Positionner les centres des liaisons
- Tracer les liaisons normalisées en ces centres

![[Modélisation liaison serre-joint.svg]]

___
# Etau de modéliste


|                       | REP | 1   | 2   | 3   | 4   | 5   | 6   | 7   | 8   | 9   | 10  | 11  | 12  | 13  | 14  | 15  | 16  | 17  | 18  |
| --------------------- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Classe  d'équivalence |     |     |     |     |     |     |     |     |     |     |     |     |     |     |     |     |     |     |     |
| A                     |     | X   | X   |     |     |     |     |     |     |     |     |     |     |     |     |     |     |     |     |
| B                     |     |     |     |     |     |     |     |     |     | X   | X   | X   | X   |     |     |     |     |     |     |
| C                     |     |     |     |     |     |     |     |     |     |     |     |     | X   | X   | X   |     |     | X   | X   |
| D                     |     |     |     |     |     |     |     |     |     |     |     | X   |     |     |     | X   |     |     |     |
| E                     |     |     |     |     |     |     | X   | X   |     |     |     |     |     |     |     |     |     |     |     |
2.  Graphe des liaison
![[Liens 2.svg]]

LAB
Nature de surface de contact : Sphère-spère
Nom de la liaison : Liaison rotule de centre b
Symbole normalisée en 2D :
![[STI2D/Rotule.svg]]
(voir rotule.svg sur github)


Tableau des mobilitées

|     | T   | R   |
| --- | --- | --- |
| X   | 0   | Rx  |
| Y   | 0   | Ry  |
| Z   | 0   | Rz  |
3 

LAD

Nature de surface de contact : contact surfacique hélicoîdale
Nom de la liaison : Liaison hélicoïdale d'axe (A, x)
Symbole normalisé en 2D :
![[hélicoïdal.svg]]

|     | T    | R   |
| --- | ---- | --- |
| X   | k.Rx | Rx  |
| Y   | 0    | 0   |
| Z   | 0    | 0   |
1 DDL

LCB

Nature de surface de contact : Cylindre-cylindre
Nom de la liaison : Liaison glisière d'axe (A,x)
2D :

![[glissière.svg]]
(voir glissière.svg sur github)

- Tableau des mobilitées

|     | T   | R   |
| --- | --- | --- |
| X   | Tx  | 0   |
| Y   | 0   | 0   |
| Z   | 0   | 0   |
1 DDL

LDE

Nature de surface de contact : Cylindre-cylindre
Nom de la liaison : Liaison glissière d'axe (A,x)
2D :

![[glissière.svg]]
(voir glissière.svg sur github)

- Tableau des mobilitées

|     | T   | R   |
| --- | --- | --- |
| X   | Tx  | 0   |
| Y   | 0   | 0   |
| Z   | 0   | 0   |
1 DDL

LBD 

Nature de surface de contact : Cylindre-Cylindre
Nom de la liaison : Liaison pivot d'axe(A, x)
3D :
![[pivot.svg]]


|     | T   | R   |
| --- | --- | --- |
| X   | 0   | Rx  |
| Y   | 0   | 0   |
| Z   | 0   | 0   |
1 DDL

![[CamScanner 06-11-2026 19.32.jpg]]
(Voir CamScanner 06-11-2026 1932.jpg)

___
## Ajustements


| Ø25              | H                                   | 7                     | G                                | 6                  |
| ---------------- | ----------------------------------- | --------------------- | -------------------------------- | ------------------ |
| Diamètre minimal | Symbole de tolérabce pour l'alésage | Qualitée de l'usinage | Symbole de toléance pour l'arbre | Qualité de l'image |

### 1 ) Caréctéristique de l'alésage Ø25 H7

Alésage max = Diam minimal + écart superieur (25 + 0,021 = 25,021 mm)
Alésage Min = diamètre + écart inferieur (25 + 0 = 25 mm)

### 2 ) Caractéristique de l'arbre Ø25 g6

Arbre max = Diamètre minimal + écart supérieur (25 + (-0,007) = 24, 993 mm )
Arbre Min = Diamètre minimal + écart inferieur (25 + (- 0,02) = 24,98 mm )

### 3 ) Jeu fonctionnel

Jeu max =  Alésage maximal - arbre mini (25,021 - 24,98 = 0,041 mm )
Jeu mini = alésage min - Arbre Max (25 - 24,993 = 0,007 mm )


Exemple : Ø150 H12 d11

1)  Calculer les caractéristiques de l'alésage Ø150 H12
	- Alésage Max = 150 + 0,4 = 150,4 mm
	- Alésage Min = 150 + 0 = 150 mm
2) Calculer les caractéristiques de arbre Ø150 d11
	- Arbre Max = 150  + (-0,395) = 149,605 mm
	- Arbre Min = 150 + (-0,145) = 149,855 mm
3) Calculer  le jeu et donner le type d'ajustement
	- Jeu max = 150,4 - 149,855 =0,545 mm
	- Jeu min = 150 - 149, 605 = 0,395 mm
	- Ajustement avec jeu libre
4) Croquis

![[Diagram.svg]]

Exemple : Ø100 H11 d11

1)  Calculer les caractéristiques de l'alésage Ø150 H11
	- Alésage Max = 100 + 0,21 = 100,21 mm
	- Alésage Min = 100 + 0 = 100 mm
2) Calculer les caractéristiques de arbre Ø150 d11
	- Arbre Max = 100  + (-0,395) = 99,605 mm
	- Arbre Min = 100 + (-0,145) = 99,855 mm
3) Calculer  le jeu et donner le type d'ajustement
	- Jeu max = 100,21 - 99,855 =0,355 mm
	- Jeu min = 100 - 99, 605 = 0,395 mm
	- Ajustement avec jeu libre
4) Croquis

![[Diagram.svg]]


---
#### 2 ) Caractéristique cinématique

Z1 = 12 dents (roue motrice)
Z2 = 64 dents (roue réceptrice)
N1 ) 1000 trs/min

Calculer la vitesse N2 : ==ωs/ωe = ((-1)^n)Zmenantes/Zmenées==

ωs : Vitesse angulaire en ras/s à la sortie
ωe : vitesse Angulaire en rad/s à l'entrée
n : nombre de contact exterieur
Zmenantes : Nombre de dents de la roue motrice
Zmenées : Nombre de dents de la roue réceptrice

_Exemple: Drone_
ω1 = (2πN1)/60 = (2 x π x 1000)/60 = 104,719755 rad/s
ω2/ω1 = ((-1)^n)Zmenantes/Zmenées = ω2/104,719755 = ((-1)^1)12/64 = ω2/104,719755 = ((-1)^1 ) x 0,1875 = -0,1875 x 104,7 = 19,63 Rad/s

Calcul de N2 
N2 = (2πN2)/60 = (2 x π x ω2)/60 = (60 x ω2)/2π = -187,45 tr/min

Conclusion : La vitesse est réduite et tourne à 187 trs/min à cette vitesse le drone ne décole pas 

Pbq : Pour que le drne puisse décoler l'hélice doit tourner à 3000 trs/min
Si N2 = 3000 trs/min trouver ω2 et N1 et ω1
Si j'ai le même réducteur à savoir :
Z1 = 12 dents
Z2 = 64 dens

ω2 = (2πN2)/60 = (2 x π x 3000)/60 = 100π rad/s
ω2/ω1 = ((-1)^n)Zmenantes/Zmenées = 100π/ω1 = ((-1)^1)12/64  = ((-1)^1 ) x 0,1875 =  100π/ -0,1875 = -1 675,5160 Rad/s

N1 = (2πN1)/60 = (2 x π x ω1)/60 = (60 x -1 675,5160 )/2π = -15999,99922 tr/min

Exemple 2 : pedalight

Z1 : 32 dents
Z2 : 18 dents
Z3 : 38 dents
Z4 : 10 dents
Module : 0,6

La vitesse de pédalage du cycliste vaut 100 tours /min

Premièrement , calculez les caractéristique géométriques de la roue 1 et 2
**Diamètre primitif :**

$d=m\times Z$
**Rayon primitif :**

$r=\frac{d}{2}$

**Diamètre extérieur :**

$d_e=m(Z+2)$

**Diamètre de pied :**

$d_f=m(Z-2,5)$

### **Roue 1 :** \(Z_1=32\)

- Diamètre primitif :

$d_1=0,6\times32=\boxed{19,2\ mm}$

- Rayon primitif :

$r_1=\frac{19,2}{2}=\boxed{9,6\ mm}$

- Diamètre extérieur :

$d_{e1}=0,6(32+2)=\boxed{20,4\ mm}$

- Diamètre de pied :

$d_{f1}=0,6(32-2,5)=\boxed{17,7\ mm}$

### **Roue 2 :** \(Z_2=18\)

- Diamètre primitif :

$d_2=0,6\times18=\boxed{10,8\ mm}$

- Rayon primitif :

$r_2=\frac{10,8}{2}=\boxed{5,4\ mm}$

- Diamètre extérieur :

$d_{e2}=0,6(18+2)=\boxed{12\ mm}$

- Diamètre de pied :

$d_{f2}=0,6(18-2,5)=\boxed{9,3\ mm}$

Deuxièmement, calculez le rapport de transmission entre 1 et 2, 3 et 4 puis le rapport global

## **2. Calcul des rapports de transmission**

On utilise la formule du rapport de transmission d'un engrenage :

$r=\frac{N_{\text{sortie}}}{N_{\text{entrée}}} =\frac{Z_{\text{menante}}}{Z_{\text{menée}}}$

### **A. Rapport entre les roues 1 et 2**

La roue 1 entraîne la roue 2.

$r_{12}=\frac{Z_1}{Z_2} =\frac{32}{18}$

$\boxed{r_{12}=1,78}$

Calcul de la vitesse de la roue 2 :

$N_2=N_1\times r_{12}$

$N_2=100\times1,78$

$\boxed{N_2=177,78\ tr/min}$

### **B. Rapport entre les roues 3 et 4**

La roue 3 entraîne la roue 4.

$r_{34}=\frac{Z_3}{Z_4} =\frac{38}{10}$

$\boxed{r_{34}=3,8}$

Puisque les roues 2 et 3 sont solidaires du même arbre :

$N_3=N_2=177,78\ tr/min$

Calcul de la vitesse de sortie :

$N_4=N_3\times r_{34}$

$N_4=177,78\times3,8$

$\boxed{N_4=675,56\ tr/min}$

### **C. Rapport global de transmission**

Le rapport global est le produit des deux rapports :

$r_g=r_{12}\times r_{34}$

$r_g=1,78\times3,8$

En utilisant les valeurs exactes :

$r_g=\frac{32}{18}\times\frac{38}{10}$

$\boxed{r_g=6,756}$

**Interprétation :** la vitesse de sortie est environ 6,76 fois supérieure à la vitesse de pédalage. Il s'agit donc d'un système multiplicateur de vitesse.

Troisièmement : Représenter le résultat sous forme de schéma bloc en précisant la vitesse d'entrée, la vitesse intermédiaire et de sortie

![[Pasted image 20261217135436.png]]

Quatrièmement : Si la puissance musculaire du cycliste vaut 100w et que le rendement par contact vaut 0,95, calculez la puissance intermédiaire et de sortie

**Données :**

$P_{\text{entrée}}=100\ W$

\[ \eta=0,95 \]

La formule du rendement est :

\[ \eta=\frac{P_{\text{sortie}}}{P_{\text{entrée}}} \]

Donc :

\[ P_{\text{sortie}}=\eta\times P_{\text{entrée}} \]

### **A. Puissance intermédiaire**

Après le premier contact entre les roues 1 et 2 :

\[ P_{\text{int}}=0,95\times100 \]

\[ \boxed{P_{\text{int}}=95\ W} \]

### **B. Puissance finale de sortie**

Après le deuxième contact entre les roues 3 et 4 :

\[ P_{\text{sortie}}=0,95\times95 \]

\[ P_{\text{sortie}}=90,25 \]

\[ \boxed{P_{\text{sortie}}=90,25\ W} \]

Le rendement global est donc :

\[ \eta_g=0,95\times0,95 \]

\[ \boxed{\eta_g=0,9025=90,25\%} \]