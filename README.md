# Guide de révision : Réseaux fixes

Ce dossier contient deux pages HTML interactives pour réviser le module **Réseaux fixes** (CM1 à CM4 et le TD). Ce guide explique comment t'en servir et résume tout ce qu'il faut savoir le jour de l'examen.

> Pas besoin d'installer quoi que ce soit : ouvre les fichiers `.html` dans un navigateur (Chrome, Firefox, Edge…). Ta progression est enregistrée dans ce navigateur.

---

## Sommaire

1. [Les deux outils du dossier](#1-les-deux-outils-du-dossier)
2. [Méthode de révision conseillée](#2-méthode-de-révision-conseillée)
3. [Chapitre 1 : introduction et supports filaires](#3-chapitre-1--introduction-et-supports-filaires)
4. [Chapitre 2 : supports immatériels (hertzien et satellite)](#4-chapitre-2--supports-immatériels-hertzien-et-satellite)
5. [Chapitre 3 : technologies d'accès fixe haut débit](#5-chapitre-3--technologies-daccès-fixe-haut-débit)
6. [Chapitre 4 : FTTx et GPON](#6-chapitre-4--fttx-et-gpon)
7. [Calculs : décibels et bilan de liaison optique](#7-calculs--décibels-et-bilan-de-liaison-optique)
8. [Les pièges classiques du QCM](#8-les-pièges-classiques-du-qcm)
9. [Antisèche : les chiffres à connaître](#9-antisèche--les-chiffres-à-connaître)
10. [Gestes pour mémoriser](#10-gestes-pour-mémoriser)
11. [Auto-évaluation](#11-auto-évaluation)
12. [Checklist de la veille de l'examen](#12-checklist-de-la-veille-de-lexamen)

---

## 1. Les deux outils du dossier

### [Réseaux fixes à manipuler.html](<Réseaux fixes à manipuler.html>) : comprendre

C'est la page qui sert à **comprendre** le cours en manipulant. Elle contient 11 ateliers d'environ 5 minutes chacun. Chaque atelier comporte :

- une **animation** que tu pilotes avec des curseurs et des boutons ;
- un **geste** pour mémoriser ;
- un encadré **« À retenir »** ;
- deux **mini-défis** ;
- un bouton **« J'ai compris cet atelier »** pour suivre ta progression.

| # | Atelier | Chapitre |
|---|---------|----------|
| 1 | Le débit, c'est un tuyau | Ch. 1 |
| 2 | Ouvre les câbles (coaxial, paire torsadée, fibre) | Ch. 1 |
| 3 | Fais voyager la lumière (types de fibre, dispersion) | Ch. 1 |
| 4 | Le signal s'épuise : les décibels | Ch. 1 et 2 |
| 5 | Vise l'autre antenne : faisceau hertzien et zone de Fresnel | Ch. 2 |
| 6 | Lance un satellite (GEO, MEO, LEO) | Ch. 2 |
| 7 | Partage le satellite : FDMA, TDMA, CDMA | Ch. 2 |
| 8 | Éloigne la maison du central : ADSL et VDSL2 | Ch. 3 |
| 9 | Où s'arrête la fibre ? FTTN, FTTC, FTTB, FTTH | Ch. 4 |
| 10 | Construis ton arbre GPON | Ch. 4 |
| 11 | Ton porte-monnaie de décibels : le bilan de liaison | TD |

À la fin de la page, des **cartes à retourner** permettent de réciter : lis la question, dis la réponse à voix haute, puis retourne la carte.

### [QCM Réseaux fixes.html](<QCM Réseaux fixes.html>) : s'entraîner

C'est la banque de **161 questions** au format du professeur : quatre choix, une seule bonne réponse. Chaque correction est expliquée et renvoie à la diapo du cours.

| Partie | Nombre de questions |
|--------|---------------------|
| Ch. 1 : introduction et supports filaires | 53 |
| Ch. 2 : supports immatériels | 35 |
| Ch. 3 : accès fixe haut débit | 26 |
| Ch. 4 : FTTx et GPON | 35 |
| Calculs : bilan de liaison | 12 |

Elle a quatre onglets :

- **Entraînement** : filtre par partie (Ch. 1 à 4, Calculs) et par niveau (Moyen, Difficile). Raccourcis clavier : `A` à `D` pour répondre, `→` pour passer à la suivante.
- **Examen blanc** : 20 questions tirées au hasard (4 par partie), avec un chronomètre. Tu réponds à tout, puis tu cliques sur « Corriger ma copie ».
- **Fiches de résumé** : une fiche par chapitre, avec les chiffres clés et les tableaux.
- **Mes erreurs** : les questions que tu as ratées la dernière fois, avec la bonne réponse. Refais-les jusqu'à ce que la liste soit vide.

> Ta progression reste dans le navigateur. Si tu changes d'ordinateur, de navigateur, ou si tu vides le cache, elle repart de zéro.

---

## 2. Méthode de révision conseillée

| Étape | Outil | Ce que tu fais | Durée |
|-------|-------|----------------|-------|
| 1 | Ateliers | Fais les 11 ateliers dans l'ordre. Bouge les curseurs, fais le geste, réponds aux mini-défis. | ≈ 1 h |
| 2 | Fiches de résumé | Relis la fiche de chaque chapitre, ou les sections 3 à 7 de ce guide. | 30 min |
| 3 | QCM, niveau Moyen | Une seule partie à la fois. Commence par le **ch. 4**, puis le **ch. 3**, puis le ch. 2, le ch. 1 et les calculs. | 1 h |
| 4 | QCM, niveau Difficile | Même ordre. | 1 h |
| 5 | Mes erreurs | Refais tes erreurs jusqu'à ce que la liste soit vide. | 30 min |
| 6 | Examen blanc | Fais-en au moins 2 ou 3 en conditions réelles. Vise 16/20 ou plus. | 20 min chacun |
| 7 | Cartes et antisèche | La veille : cartes à retourner + [antisèche](#9-antisèche--les-chiffres-à-connaître) + [pièges](#8-les-pièges-classiques-du-qcm). | 20 min |

Conseils :

- **Les calculs rapportent des points faciles** : refais l'exercice 2 du TD à la main sans regarder le corrigé.
- Une question est « maîtrisée » quand ta **dernière** réponse est juste. Une bonne réponse au hasard ne compte pas : lis toujours l'explication.
- Quand tu te trompes, retourne à l'atelier correspondant et refais le geste.

---

## 3. Chapitre 1 : introduction et supports filaires

### Le débit

- **Débit** : quantité d'information transmise sur un canal pendant un intervalle de temps. Il s'exprime en **bits** par seconde (kbps, Mbps), pas en octets.
- **1 octet = 8 bits**, donc Mo × 8 = Mbit. Par exemple 8 Mbit/s = 1 Mo/s.
- **Réception (download)** : de l'opérateur vers ton ordinateur. C'est **le plus important**. Une offre « 20 Méga » parle du débit de réception.
- **Émission (upload)** : de ton ordinateur vers l'extérieur. Il est bien plus faible (par exemple 1 Méga).
- La différence de débit se voit sur les **gros fichiers**, pas sur l'affichage d'une page web (quelques centièmes de seconde).
- **Uplink** = terminal → station. **Downlink** = station → terminal.

**Exemple :** 100 Mo à 20 Mbit/s → 100 × 8 = 800 Mbit → 800 / 20 = **40 s**.

### Haut débit

- Il se compare au modem analogique (**56 kb/s**) et au RNIS (**1 × ou 2 × 64 kb/s**).
- **Haut débit : > 256 kbit/s**, en général > 512 kbit/s, soit environ **9 fois** une ligne téléphonique (512 / 56 ≈ 9).
- Offres actuelles : **20 à 28 Méga en ADSL**, **100 à 200 Méga en fibre FTTH**.
- Usages : streaming, partage de fichiers, e-administration, visioconférence, jeux en ligne, TV HD, télétravail.

### Architecture et métriques (TD)

| Notion | Définition |
|--------|------------|
| Boucle locale | Abonné ↔ DSLAM / OLT |
| Collecte (backhaul) | DSLAM / OLT → cœur de réseau |
| Switch Ethernet | Couche 2 : achemine selon les adresses **MAC** |
| Routeur | Couche 3 : choisit l'interface selon l'**IP de destination** et sa table de routage |
| Throughput | Débit utile réellement observé |
| BER | Bits erronés / bits transmis (5 erreurs sur 10⁹ bits → 5 × 10⁻⁹) |
| E-Line | Liaison louée Ethernet point-à-point avec débit garanti |

### La fibre en Mauritanie

| Réseau | À retenir |
|--------|-----------|
| Total national | ≈ **6 000 km** le long des axes routiers + ≈ **900 km** de boucles urbaines |
| Mauritel | **24 FO** enterrées sur **480 km** NKC–NDB ; 2 FO du câble OMVS (≈ 450 km) ; NKC–Boutilimit–Aleg–Kiffa–Aïoun–Kobeni (> 1 500 km) |
| OMVS | Câbles de garde à fibre sur les **lignes haute tension** : NKC–Rosso ≈ 208 km, Rosso–Podor–Kaédi–Matam ≈ 304 km |
| SOMELEC | Câble aérien sur les **lignes haute tension**, NKC–NDB ≈ 455 km |
| SNIM | NDB–Choum–Zouérate, **665 km** le long du **chemin de fer** |
| WARCIP | Boucle de **144 FO** à Nouakchott (IMT, Université, station SOGEM) |

### Câbles sous-marins

- **ACE** (Africa Coast to Europe) : ≈ **17 000 km**, 21 atterrissements de Penmarch (France) à Cape Town. **Nouakchott** est le n° 4.
- **ELLALINK** : Europe (Sines/Lisbonne) ↔ Brésil (Fortaleza). Nouadhibou est en projet.
- **Côte ouest** : SAT3/SAFE, MainOne, GLO-1, WACS, ACE, SAex, WASACE, SACS.
- **Côte est** : SEAS, TEAMs, Seacom, Lion/Lion2, **EASSy**, BRICS.
- **Méditerranée** : SEA-ME-WE 4, I-ME-WE, EIG.

### Choisir un support

On choisit selon trois besoins, **vitesse, distance et coût**, en tenant compte des contraintes : climat, obstacles, interférences et bruit.

### Le câble coaxial

- C'est le **premier support des LAN**. Il offre plus de bande passante et de protection électromagnétique que la paire torsadée, et environ **10 Mbit/s sur 1 km**.
- Structure, de l'extérieur vers le centre : gaine extérieure → tresse métallique (blindage) → isolant → âme en cuivre.

| Câble | Impédance | Usage |
|-------|-----------|-------|
| RG-8/U | 50 Ω | Ethernet épais |
| RG-58/U | 50 Ω | Ethernet fin |
| RG-59/U | **75 Ω** | **TV par câble** |

### La paire torsadée

- Deux fils enroulés en hélice pour **limiter les interférences et la diaphonie**. C'est le support historique du téléphone.
- Débit : quelques kbit/s en longue distance, du Mbit/s au Gbit/s en LAN.

| Type | Protection |
|------|------------|
| **UTP** | Aucun blindage. C'est **le plus utilisé**. |
| **FTP** | Feuille d'aluminium (écran) |
| **STP** | Tresse métallique |
| **SFTP** | Feuille + tresse |

- L'**affaiblissement** (dB/km) et la **diaphonie NEXT** augmentent avec la **fréquence** et la **longueur**. La NEXT augmente aussi aux **connecteurs RJ45**.

### La fibre optique

- **Cœur** en silice, entouré d'une **gaine optique d'indice plus faible** qui confine la lumière dans le cœur.
- C'est le média conseillé par l'ISO et l'EIA/TIA pour les **backbones**.
- La propagation est **unidirectionnelle** : une liaison utilise donc **2 fibres**.
- Sources : **LED** (0,1 mW) ou **laser ILD** (0,5 mW, infrarouge). La **monomode n'utilise que le laser**.

| Type | Principe | Bande passante | Usage |
|------|----------|----------------|-------|
| Multimode à **saut d'indice** | Cœur large, grande dispersion (les rayons zigzaguent) | 20–300 MHz·km | Peu utilisée |
| Multimode à **gradient d'indice** | Indice décroissant du centre vers le bord, trajectoire **sinusoïdale** ; 62,5 ou 50 µm | 600–3000 MHz·km | **La plus employée en LAN** |
| **Monomode** (8/125 µm) | Cœur ≈ longueur d'onde, propagation quasi directe (~50 km) | > 10 GHz | **WAN** ; chère, grand rayon de courbure |

Dimensions cœur/gaine : **monomode 8/125 µm**, **multimode 62,5/125 ou 50/125 µm**.

| | DEL (LED) | Laser |
|--|-----------|-------|
| Mode | Multimode | Multi ou monomode |
| Fenêtres | 800–900 / 1250–1350 nm | **1300 / 1550 nm** |
| Bande passante | < 200 MHz | > 1 GHz |
| Distance | Courte | Longue |
| Température | Sensibilité moyenne | Très sensible |
| Durée de vie | **100 000 h** | **10 000 h** |
| Coût | Faible | Élevé |

**Grandeurs de la fibre (TD)**

- La fenêtre **1550 nm** a l'**atténuation la plus faible** en monomode (≈ 0,2 à 0,25 dB/km).
- Unités : atténuation linéique en **dB/km** ; dispersion chromatique en **ps/(nm·km)** ; produit bande passante × longueur en **MHz·km**.
- **WDM** : plusieurs longueurs d'onde sur une même fibre (multiplexage en longueur d'onde).
- Face au cuivre, la fibre offre une **bande passante plus élevée** et l'**immunité CEM**.

---

## 4. Chapitre 2 : supports immatériels (hertzien et satellite)

### Vue d'ensemble

- Les systèmes **à vue directe** sont l'infrarouge (LAN), le laser et les faisceaux hertziens.
- Un faisceau hertzien est directif mais **reste de la diffusion**, ce qui pose un **problème de sécurité**.
- La fibre n'est **pas** un support immatériel : la lumière y est guidée dans un câble.
- Atténuation comparée : **coaxial ≈ 60 dB/km**, guide circulaire ≈ 2 dB/km, **fibre ≈ 0,5 dB/km**.

### Le faisceau hertzien (FH)

- C'est une transmission numérique, mono- ou bidirectionnelle, généralement permanente, **entre deux sites fixes**.
- Porteuses de **1 à 86 GHz** (micro-ondes), concentrées par des antennes directives.
- L'antenne est placée **au foyer d'une parabole**. Le faisceau parallèle est concentré, ce qui réduit la dispersion et la puissance d'émission nécessaire. En réception, tout converge au foyer.
- Il est sensible aux **obstacles** (relief, végétation, bâtiments), à la **réfractivité de l'atmosphère et au climat**, et aux **perturbations électromagnétiques**.
- **Bande la plus utilisée : 4 à 6 GHz.**

| Avantages | Inconvénients |
|-----------|---------------|
| Pas de support physique : idéal pour les mobiles et la diffusion (un émetteur, beaucoup de récepteurs) | Spectre partagé : **gestion stricte des fréquences**, une bande allouée par système |
| Moins cher que câbler une ville | **Confidentialité** : interception possible en espace libre, d'où le **cryptage** |

Exemples de liaisons hertziennes : radio AM/FM, télévision, talkie-walkie, VHF des avions et bateaux, FH, téléphonie sans fil et mobile, Wi-Fi. L'ADSL n'en fait **pas** partie.

| Bandes | Emploi |
|--------|--------|
| **7 et 8 GHz** | Longues distances (**25–50 km**) |
| 11, 13, 15 GHz | Portées plus longues, **limitées par la pluie** |
| **18 à 38 GHz** | Liaisons courtes, cellulaire urbain dense (**0–10 km**) |

- Portée jusqu'à **≈ 100 km** sans relais, débits ≈ **155 Mbit/s**.
- Au-delà, il faut des **relais**. Un relais **passif** est un simple réflecteur (relief, vallée). Un relais **actif** remet le signal en forme, l'amplifie et le retransmet.

### La zone de Fresnel

Pour une transmission en espace libre, l'**ellipsoïde de Fresnel** doit être **complètement dégagé**. C'est lui qui fixe la hauteur minimale des antennes.

```
R = 17,3 × √( d × (D − d) / (D × f) )      D et d en km, f en GHz, R en m
r = √( d₁ × d₂ / (d₁ + d₂) × λ )
```

- R est **maximal au milieu** (d = D/2) et nul aux antennes.
- **Exemple :** D = 30 km, f = 10 GHz, au milieu → R = 17,3 × √(15 × 15 / 300) = 17,3 × 0,866 ≈ **15 m**.

### Satellites et VSAT

- Les relais terrestres sont difficiles sur les longues distances (transocéaniques), d'où l'usage de **satellites relais** dès les années 1960.
- La **voie montante** va de la station au satellite. La **voie descendante** va du satellite à la Terre.
- Le satellite n'est qu'un **simple répéteur** : il régénère les signaux et les réémet.
- On distingue le **segment spatial** (le satellite) et le **segment terrestre** (les stations au sol).
- Un satellite dispose d'une bande passante de **500 MHz**, partagée entre des **répéteurs de 36 MHz**. On peut y placer au maximum 13 répéteurs complets (500 / 36 ≈ 13,9).
- **GEO** : orbite équatoriale et cône de 120°. **3 satellites** couvrent la Terre, **sauf les pôles**.

### Accès multiple au satellite

| Technique | Principe | Mot-clé |
|-----------|----------|---------|
| **FDMA** | La bande est divisée en **sous-bandes de fréquence**, une par voie | Étages de fréquence |
| **TDMA** | Une porteuse commune, mais chaque voie a son **intervalle de temps** | **Synchronisation** |
| **CDMA** | Un **code** par voie, tout le monde émet en même temps, on sépare par **décodage** | Code |

### GEO, MEO, LEO

Les orbites MEO et LEO ont été définies **à cause du temps de propagation des GEO**.

| | GEO | MEO | LEO |
|--|-----|-----|-----|
| Altitude | **36 000 km** | 2 000 – 12 000 km | **800 – 2 000 km** |
| Orbite | Circulaire, équatoriale | Elliptique ou circulaire, plan quelconque | Elliptique ou circulaire, plan quelconque |
| Temps Terre–satellite | **≈ 240 ms** | 110 – 150 ms | **≈ 50 ms** |
| Permanence | Oui, 3 satellites (sauf pôles) | Non : orbite défilante, **constellation** | Non : orbite défilante, **constellation** |
| Applications | Téléphonie fixe, TV, données | Téléphonie mobile, données | Téléphonie mobile, données |
| Débit | Jusqu'à 155 Mbit/s | 9,6 – 38 kbit/s | 2,4 kbit/s – 155 Mbit/s |

Un satellite **GEO** paraît **fixe** pour un observateur au sol : il fait un tour par jour, comme la Terre. On pointe donc l'antenne une fois pour toutes.

---

## 5. Chapitre 3 : technologies d'accès fixe haut débit

Idée centrale : **la distance affaiblit le signal**. Seule la **FTTH** garantit un vrai haut débit.

### ADSL

- Il utilise la **ligne téléphonique**, indépendamment du service voix.
- La bande est divisée en **3 parties : voix, upload et download**.
- Débit **jusqu'à 13,7 Mb/s** (valeur du cours).
- Seuils d'affaiblissement :
  - **> 40 dB** : pas de **TV** par internet ;
  - **> 70 dB** : pas d'**internet haut débit**. C'est la limite d'éligibilité.
  - Exemple : une ligne à 55 dB a internet, mais pas la TV.
- Plus on est proche du central, plus le débit est élevé. L'**ADSL2+** atteint ≈ 24 Mb/s près du central et rejoint l'ADSL vers **2,5–3 km**.
- Installation : prise **RJ11** → **filtre** (sépare voix et données) → téléphone d'un côté, modem de l'autre → PC et décodeur TV.

### VDSL2

- Il passe sur le cuivre téléphonique classique : **120 Mb/s descendant, 60 Mb/s montant**.
- Il est très rapide près du central, mais **au-delà de 1,6 km** il ne fait pas mieux que l'ADSL2+. Il n'est avantageux que **jusqu'à 1 500 m**.
- Son déploiement coûte environ **10 fois moins cher que la fibre**, car il réutilise le cuivre existant.
- Il est très déployé en Belgique et délaissé en France au profit de la fibre.

### La fibre, vue du chapitre 3

- Un fil de verre ou de plastique conduit la **lumière**, ce qui la rend **insensible aux perturbations électriques**.
- Jusqu'à **200 Mbit/s** en réception (≈ 4 fois l'ADSL) ; fichiers jusqu'à 100 fois plus rapides.
- **Débit stable jusqu'à 10 km du central.**
- Points forts : sécurité, stabilité, évolutivité. Point faible : **coût élevé**, rentable surtout en **zone dense**.

### Internet par satellite

| | Avantages | Inconvénients |
|--|-----------|---------------|
| **Unidirectionnel** (remontée par la ligne téléphonique, peu utilisé) | Installation économique et facile | **Ligne téléphonique et abonnement FAI obligatoires**, connexion non permanente, ping élevé |
| **Bidirectionnel** (**le plus répandu**) | Débit rapide, **pas de ligne téléphonique** | Installation onéreuse, volume limité, ping élevé |

Le **ping élevé** est commun aux deux types : le signal fait l'aller-retour jusqu'à 36 000 km.

### Récapitulatif xDSL

| Techno | Signification | Mode | Descendant | Montant | Distance |
|--------|---------------|------|------------|---------|----------|
| HDSL | High bit rate DSL | **Symétrique**, 2B1Q | 1,5 Mbps | 1,5 Mbps | 4,5 km |
| SDSL | Symmetric DSL | **Symétrique**, 2B1Q | 768 kbps | 768 kbps | 3,6 km |
| HDSL2 | High bit rate DSL 2 | **Symétrique**, 2B1Q | 1,5 Mbps | 1,5 Mbps | 4,5 km |
| ADSL | Asymmetric DSL | Asymétrique, **CAP / FDM** | 1,5 – 9 Mbps | 16 – 640 kbps | **5,4 km** |
| RADSL | **Rate Adaptive** DSL | Asymétrique, CAP / FDM | 0,6 – 7 Mbps | 0,128 – 1 Mbps | 5,4 km |
| VDSL | Very high data rate DSL | Asymétrique, CAP / FDM | **13 – 53 Mbps** | 1,5 – 2,3 Mbps | **1,5 km** |

> **Règle d'or :** sur cuivre, **plus le débit monte, plus la portée baisse**. Toutes les xDSL utilisent la paire de cuivre téléphonique.

---

## 6. Chapitre 4 : FTTx et GPON

### Très haut débit (THD)

**THD = download > 50 Mbit/s ET upload > 5 Mbit/s.** Les deux conditions sont obligatoires : une offre à 100 Mbit/s ↓ et 2 Mbit/s ↑ n'est **pas** du THD.

### Pourquoi la fibre ?

Elle offre une haute bande passante et une faible atténuation (longues distances sans répéteur). Elle est légère et fine. Elle n'a **pas de conducteur métallique**, donc ni problème de mise à la terre ni diaphonie. Elle est **passive** (pas d'alimentation) et **difficile à pirater**.

> 2 400 paires de cuivre transportent ≈ 100 Gbps sur 1 km. **Une seule fibre** transporte **> 50 Tbps sur > 5 000 km**.

### Les sigles FTTx

| Sigle | La fibre va jusqu'à… |
|-------|----------------------|
| **FTTH** (Home) | Les prises murales du logement : 100 % fibre |
| **FTTO** (Office) | Comme FTTH, mais pour les **entreprises** |
| **FTTP** (Premises) | Les locaux |
| **FTTB** (Building) | Le **pied de l'immeuble**, puis du cuivre |
| **FTTC** (Curb) | Le **sous-répartiteur**, puis du cuivre en **VDSL2** |
| FTTCab (Cabinet) | Le sous-répartiteur (l'armoire) |
| **FTTN** (Node) | Le quartier / nœud (répartiteur) |
| FTTS (Street) | La rue |
| **FTTLA** | Le **dernier amplificateur** (réseaux câblés, fin en coaxial) |

Les quatre grandes familles sont FTTN, FTTC, FTTB et FTTH. **Plus la fibre s'arrête loin de l'abonné, plus le cuivre est long** : FTTN > FTTC > FTTB > FTTH (aucun cuivre).

### Équipements

| Équipement | Type | Emplacement |
|------------|------|-------------|
| **OLT** (Optical Line Terminal) | **Actif** | Au central (NRO) |
| **ONT** (Optical Network Terminal) | **Actif** | Chez l'abonné |
| **Coupleur** (splitter) | **Passif**, sans électricité | Au point de mutualisation (PM) |

- **Sens descendant** : le coupleur copie tout vers toutes les maisons, et chaque ONT ne garde que ses paquets.
- **Sens montant** : l'OLT doit pouvoir **distinguer les signaux de chaque ONT**, qui partagent la même fibre. Chacun émet donc à son tour.

### P2P, PON ou WDM-PON

| | **P2P** (FTTH dédié) | **PON** (fibre partagée) | **WDM-PON** |
|--|----------------------|--------------------------|-------------|
| Principe | **Une fibre par abonné** jusqu'au NRO | Un coupleur partage une fibre | **Une longueur d'onde par abonné** |
| Côté central | **Switch actif** | OLT + splitter passif | — |
| Débit | 100 Mb/s – 1 Gb/s par abonné | 100 Mb/s ou 1 Gb/s **partagés** | ≈ 1 Gb/s dédié dans les deux sens |
| Plus | **Le plus évolutif**, le FAI contrôle les débits | Moins coûteux | Portée supérieure au GPON |
| Moins | Plus cher, **freins administratifs** (syndic, copropriété) | Débit difficile à ajuster | Technologie émergente |

### Architecture GPON du cours

```
Dorsale Internet ──(fibre 10 Gb/s)──> NRO (OLT) ──(1 fibre = 1 arbre, 2,5 Gb/s)──> PM (coupleur passif) ──> Logements (ONT)
```

- Jusqu'à **64 abonnés par arbre**. Un arbre est une fibre entre le PM et le NRO.
- Débit partagé : **2488 Mb/s descendant** et **1244 Mb/s montant**.
- Longueurs d'onde : **1490 nm descendant**, **1310 nm montant**. Portée typique : **20 km**.
- Si les 64 abonnés saturent l'arbre en même temps : 2488 / 64 ≈ **38,9 Mb/s** chacun. Avec 16 abonnés : 2488 / 16 = **155,5 Mb/s**.
- On vend pourtant des offres de plusieurs centaines de Mb/s, car le risque de saturation est **statistiquement quasi nul** : c'est la mutualisation.
- Pour **monter en débit**, il faut changer **en même temps l'OLT et les ONT** de tous les abonnés.
- Topologies de base : anneau, maillage, étoile et **arbre** (celle du PON).

| | GPON actuel | GPON suivant | GE-PON actuel | GE-PON suivant | Point-à-point |
|--|-------------|--------------|---------------|----------------|---------------|
| Descendant | 2,4 Gbps total | 10 Gbps total | 1,2 Gbps total | 10 Gbps total | 100–1000 Mbps / abonné |
| Montant | 1,2 Gbps total | 10 Gbps total | 1,2 Gbps total | 10 Gbps total | 100–1000 Mbps / abonné |
| Distance | 20 km | 20 km | 20 km | 20 km | 20 km |
| λ ↓ / ↑ (nm) | **1490 / 1310** | 1577 / 1270 | 1550 / 1310 | 1577 / 1270 | 1550 / 1310 |

### Chaîne d'équipements FTTH

```
ODF (répartiteur 144 FO, au NRO) → boîte de jonction (24/72/144 FO) → SRO (sous-répartiteur optique)
→ splitter SC/APC (1×4 … 1×64) → boîte pied d'immeuble → boîte d'étage → câble 1FO/2FO → PTO → ONT
```

- **PTO** : prise terminale optique, chez l'abonné.
- Connecteurs : **LC** et **SC** portent 1 fibre (le LC est plus petit) ; **MPO** porte **12 fibres** en ruban.
- Câbles : tube à structure libre (loose buffer) ou câble ruban.
- Ports de l'ONU/ONT : **RJ11** pour le téléphone, **RJ45** pour les données, et une entrée fibre monomode.

---

## 7. Calculs : décibels et bilan de liaison optique

### Les décibels en 5 règles

1. Les **pertes en dB s'additionnent** : perte fibre = α × d.
2. **−3 dB** divise la puissance par 2. **−10 dB** la divise par 10. **−20 dB** la divise par 100.
3. Le **dBm** est une puissance absolue, avec 1 mW comme référence : P(dBm) = 10 × log(P / 1 mW).
4. Repères : **0 dBm = 1 mW**, **+10 dBm = 10 mW**, **−30 dBm = 1 µW**.
5. dBm − dBm = **dB**. Une puissance en dBm moins une perte en dB donne des **dBm**.

### Les formules du bilan

| Grandeur | Formule |
|----------|---------|
| Budget de puissance | **Budget = Ptx − Prx,min** |
| Pertes fixes | **nc × Lc + né × Lé (+ splitter) + M** |
| Distance maximale | **dmax = (Budget − pertes fixes) / α** |
| Puissance reçue | **Prx = Ptx − (α × d + connecteurs + épissures + splitter)** |
| Marge résiduelle | **Prx − Prx,min** |
| Condition de fonctionnement | **Prx ≥ Prx,min** |

Légende : Ptx = puissance émise ; Prx,min = sensibilité du récepteur ; nc, né = nombre de connecteurs et d'épissures ; Lc, Lé = perte de chacun ; M = marge système ; α = atténuation en dB/km.

> La **marge système M** (souvent 3 dB) sert de réserve pour le vieillissement, les réparations et les variations de température. **Ce n'est pas une perte physique** : on la compte dans les pertes fixes pour calculer dmax, mais **on ne la retire pas** quand on calcule Prx.

### Corrigé de l'exercice 2 du TD (à savoir refaire seul)

**Données :** Ptx = +2 dBm ; Prx,min = −26 dBm ; α = 0,25 dB/km ; 2 connecteurs de 0,5 dB ; 8 épissures de 0,1 dB ; M = 3 dB.

| Question | Calcul | Résultat |
|----------|--------|----------|
| a) Budget | 2 − (−26) | **28 dB** |
| b) Pertes fixes + marge | 2 × 0,5 + 8 × 0,1 + 3 = 1 + 0,8 + 3 | **4,8 dB** |
| c) Distance maximale | (28 − 4,8) / 0,25 = 23,2 / 0,25 | **92,8 km** |
| d) Puissance reçue à 40 km | Pertes = 40 × 0,25 + 1,8 = 11,8 dB → Prx = 2 − 11,8 | **−9,8 dBm** |
| d) Marge résiduelle à 40 km | −9,8 − (−26) | **16,2 dB** (soit 13,2 dB au-delà des 3 dB exigés) |
| e) Distance max avec un splitter de 10,5 dB | (28 − 4,8 − 10,5) / 0,25 = 12,7 / 0,25 | **50,8 km** |

### Autres calculs à savoir faire

| Énoncé | Calcul | Résultat |
|--------|--------|----------|
| Fibre de 0,2 dB/km sur 60 km | 0,2 × 60 | 12 dB |
| 6,25 dB de perte sur 25 km | 6,25 / 25 | α = 0,25 dB/km |
| Ptx = 0 dBm, Prx,min = −28 dBm | 0 − (−28) | Budget = 28 dB |
| Budget 28 dB, pertes fixes 4,6 dB, α = 0,35 dB/km | (28 − 4,6) / 0,35 | dmax ≈ 66,9 km |
| Même liaison avec un splitter de 17 dB | (28 − 4,6 − 17) / 0,35 | dmax ≈ 18,3 km |
| Prx calculée = −27 dBm, sensibilité = −26 dBm | −27 < −26 | La liaison **ne fonctionne pas** (1 dB trop faible) |
| BER : 5 erreurs pour 10⁹ bits | 5 / 10⁹ | 5 × 10⁻⁹ |
| 500 MHz en répéteurs de 36 MHz | 500 / 36 ≈ 13,9 | 13 répéteurs complets |

---

## 8. Les pièges classiques du QCM

| Piège | Ce qu'il faut retenir |
|-------|----------------------|
| **Bits ou octets** | Le débit est en **bits/s**. Divise par 8 pour avoir des octets : 8 Mbit/s = 1 Mo/s. |
| **Haut débit ou très haut débit** | HD : > 256 kbit/s (ch. 1). THD : > 50 Mbit/s ↓ **et** > 5 Mbit/s ↑ (ch. 4). |
| **« 20 Méga »** | C'est le débit de **réception**, pas d'émission. |
| **Bandes des faisceaux hertziens** | La bande dépend de la diapo : **2–40 GHz** (intro), **1–86 GHz** (définition), **2–30 GHz** (distance et débit). La plus utilisée est **4–6 GHz**. Lis bien l'énoncé. |
| **Portée de la fibre** | **10 km** de débit stable (ch. 3) ≠ **20 km** de portée typique GPON/P2P (ch. 4). |
| **Débit de l'ADSL** | **13,7 Mb/s** dans le texte du ch. 3, mais **1,5 – 9 Mbps** dans le tableau xDSL. Repère quelle source la question cite. |
| **Débit de la fibre** | 200 Mbit/s (ch. 3), 2488 Mb/s partagés (GPON, ch. 4), 100–1000 Mb/s par abonné (P2P). |
| **dB ou dBm** | dB = rapport ou perte. dBm = puissance absolue (référence 1 mW). α est en **dB/km**, jamais en dBm. |
| **La marge système** | Elle compte dans dmax, mais **pas** dans le calcul de Prx. |
| **Seuils ADSL** | **40** dB → plus de TV ; **70** dB → plus d'internet HD. Ne les inverse pas. |
| **VDSL2** | Avantageux jusqu'à **1 500 m** ; identique à l'ADSL2+ **au-delà de 1,6 km**. |
| **Actif ou passif** | OLT et ONT sont **actifs**. Le coupleur est **passif** (le « P » de PON). |
| **Symétrique ou asymétrique** | HDSL, HDSL2 et SDSL sont **symétriques** (2B1Q). ADSL, RADSL et VDSL sont **asymétriques** (CAP/FDM). |
| **Monomode et LED** | La monomode n'utilise **que le laser**. La multimode accepte LED ou laser. |
| **Indice de la gaine** | La gaine a un indice **plus faible** que le cœur. |
| **Fibre « immatérielle » ?** | Non : la fibre est un support **matériel**. |
| **Durée de vie** | DEL **100 000 h** > laser **10 000 h**. |
| **Satellite unidirectionnel** | C'est lui (et non le bidirectionnel) qui **exige une ligne téléphonique**. Le bidirectionnel est le plus répandu. |
| **Fresnel** | R est **maximal au milieu**, nul aux antennes. |
| **ACE et EASSy** | ACE est sur la côte **ouest** (Nouakchott). EASSy est sur la côte **est**. |
| **Switch et routeur** | Le switch travaille en couche 2 (**MAC**), le routeur en couche 3 (**IP de destination**). |

---

## 9. Antisèche : les chiffres à connaître

| Thème | Chiffre |
|-------|---------|
| Modem analogique / RNIS | 56 kb/s / 1 × ou 2 × 64 kb/s |
| Haut débit | > 256 kbit/s (en général > 512 kbit/s) |
| Très haut débit | > 50 Mbit/s ↓ et > 5 Mbit/s ↑ |
| Offres actuelles | ADSL 20–28 Méga ; FTTH 100–200 Méga |
| Fibre en Mauritanie | ≈ 6 000 km + ≈ 900 km urbains |
| Câble ACE | ≈ 17 000 km, 21 atterrissements, Nouakchott = n° 4 |
| SNIM / SOMELEC / Mauritel | 665 km (chemin de fer) / 455 km (lignes HT) / 24 FO sur 480 km |
| WARCIP Nouakchott | Boucle de 144 FO |
| Coaxial | ≈ 10 Mbit/s sur 1 km ; RG-59 = 75 Ω (TV) |
| Fibre monomode / multimode | 8/125 µm / 62,5/125 ou 50/125 µm |
| Saut / gradient d'indice | 20–300 / 600–3000 MHz·km |
| Monomode | > 10 GHz, ~50 km, laser seul |
| LED / laser | 0,1 mW / 0,5 mW ; 100 000 h / 10 000 h |
| Fenêtres du laser | 1300 et 1550 nm (1550 = atténuation minimale) |
| Atténuation des supports | Coaxial 60, guide 2, fibre 0,5 dB/km |
| dBm | 0 dBm = 1 mW ; +10 = 10 mW ; −30 = 1 µW |
| Faisceau hertzien | 4–6 GHz le plus utilisé ; ≈ 100 km ; ≈ 155 Mbit/s |
| Bandes FH | 7–8 GHz : 25–50 km ; 18–38 GHz : 0–10 km |
| Fresnel | R = 17,3 √(d(D−d)/(Df)) ; 30 km et 10 GHz → 15 m |
| Satellite | 500 MHz, répéteurs de 36 MHz |
| GEO | 36 000 km, 240 ms, 3 satellites |
| MEO | 2 000–12 000 km, 110–150 ms |
| LEO | 800–2 000 km, ≈ 50 ms |
| ADSL | 13,7 Mb/s ; > 40 dB : pas de TV ; > 70 dB : pas d'internet HD |
| ADSL2+ | ≈ 24 Mb/s près du central, = ADSL vers 2,5–3 km |
| VDSL2 | 120 ↓ / 60 ↑ Mb/s ; ≤ 1 500 m ; = ADSL2+ après 1,6 km ; 10 fois moins cher que la fibre |
| Fibre (ch. 3) | 200 Mbit/s, ≈ 4 fois l'ADSL, stable jusqu'à 10 km |
| GPON | 64 abonnés ; 2488 ↓ / 1244 ↑ Mb/s ; 1490 / 1310 nm ; 20 km |
| Dorsale → NRO | 10 Gb/s |
| Splitters | 1×4, 1×8, 1×16, 1×32, 1×64 |
| MPO | 12 fibres |
| Une fibre | > 50 Tbps sur > 5 000 km |
| TD ex. 2 | Budget 28 dB ; pertes fixes 4,8 dB ; dmax 92,8 km ; avec splitter 50,8 km |

---

## 10. Gestes pour mémoriser

Ces gestes viennent des ateliers. Ils paraissent bizarres, mais ils aident vraiment à retrouver une notion pendant l'examen.

| Notion | Geste |
|--------|-------|
| **Débit** | Tire une grosse corde vers toi à deux mains : c'est la réception. Pousse un petit fil d'un doigt : c'est l'émission. |
| **Câbles** | Croise tes index et fais-les tourner l'un autour de l'autre : paire torsadée. Serre un poing dans l'autre main : coaxial. |
| **Types de fibre** | Main à plat qui zigzague : saut d'indice. Main qui ondule : gradient d'indice. Un doigt pointé tout droit : monomode. |
| **Décibels** | Descends un escalier avec ta main : chaque km enlève α dB. Après 10 marches de 1 dB, la puissance est divisée par 10. |
| **Fresnel** | Tes deux poings levés sont les antennes. Dessine un ballon de rugby entre eux : il est plus gros au milieu, et rien ne doit y entrer. |
| **Satellites** | Ton poing est la Terre. Tourne loin et lentement : GEO, toujours au même endroit. Tourne près et vite : LEO, qui passe et disparaît. |
| **FDMA / TDMA / CDMA** | Mains empilées à plat : chacun son étage de fréquence. Applaudir chacun son tour : créneaux de temps. Tout le monde parle en même temps, chacun dans sa langue : codes. |
| **ADSL et distance** | Bras tendu : l'épaule est le central, la main est la maison. Parle fort près de l'épaule, puis de plus en plus bas vers la main. |
| **FTTx** | Épaule = central ; coude = quartier (N) ; poignet = trottoir (C) ; paume = immeuble (B) ; bout des doigts = maison (H). |
| **GPON** | Ton bras est la fibre du NRO, ta main ouverte est le coupleur, tes doigts sont les ONT. Jusqu'à 64 « doigts ». |
| **Bilan de liaison** | Main grande ouverte : c'est ton budget. Replie un doigt à chaque perte. Poing fermé : la lumière n'arrive plus. |

---

## 11. Auto-évaluation

Réponds dans ta tête, puis clique pour vérifier.

<details>
<summary>1. Combien de temps faut-il pour télécharger 100 Mo à 20 Mbit/s ?</summary>

**40 s.** 100 Mo × 8 = 800 Mbit, et 800 / 20 = 40 s.
</details>

<details>
<summary>2. Une offre propose 100 Mbit/s ↓ et 2 Mbit/s ↑. Est-ce du très haut débit ?</summary>

**Non.** L'upload doit dépasser 5 Mbit/s.
</details>

<details>
<summary>3. Quelle paire torsadée est protégée par une feuille d'aluminium ?</summary>

**FTP.** Pour rappel : UTP = sans blindage, STP = tresse, SFTP = les deux.
</details>

<details>
<summary>4. Quelle fibre est la plus employée en LAN ?</summary>

**La multimode à gradient d'indice** (62,5 ou 50 µm, 600–3000 MHz·km).
</details>

<details>
<summary>5. À combien de µW correspondent −30 dBm ?</summary>

**1 µW**, car −30 dBm = 10⁻³ mW.
</details>

<details>
<summary>6. Quel est le rayon de Fresnel au milieu d'une liaison de 30 km à 10 GHz ?</summary>

**≈ 15 m.** R = 17,3 × √(15 × 15 / 300) ≈ 17,3 × 0,866.
</details>

<details>
<summary>7. Quelle technique d'accès multiple impose une synchronisation ?</summary>

**TDMA**, car chaque station a son créneau de temps.
</details>

<details>
<summary>8. Pourquoi a-t-on défini les orbites MEO et LEO ?</summary>

**À cause du temps de propagation des GEO** (≈ 240 ms Terre–satellite).
</details>

<details>
<summary>9. Une ligne ADSL a 55 dB d'affaiblissement. Que peut-on avoir ?</summary>

**Internet haut débit, mais pas la TV**, car 55 dB est entre 40 et 70 dB.
</details>

<details>
<summary>10. Quelle technologie xDSL adapte son débit à la qualité de la ligne ?</summary>

**RADSL** (Rate Adaptive DSL).
</details>

<details>
<summary>11. En FTTC, quelle technologie utilise la partie cuivre ?</summary>

**Le VDSL2.**
</details>

<details>
<summary>12. Quel équipement d'une chaîne PON ne nécessite aucune alimentation ?</summary>

**Le coupleur optique (splitter).** Il est passif.
</details>

<details>
<summary>13. Quel débit descendant obtient chaque abonné si les 64 abonnés d'un arbre GPON téléchargent à fond ?</summary>

**≈ 38,9 Mb/s** (2488 / 64).
</details>

<details>
<summary>14. Pourquoi est-il difficile d'augmenter le débit d'un réseau GPON existant ?</summary>

Parce qu'il faut **changer en même temps l'OLT et les ONT** de tous les abonnés.
</details>

<details>
<summary>15. Ptx = +2 dBm, Prx,min = −26 dBm, α = 0,25 dB/km, pertes fixes avec marge = 4,8 dB. Quelle est la distance maximale ?</summary>

**92,8 km.** (28 − 4,8) / 0,25 = 92,8 km.
</details>

<details>
<summary>16. La puissance reçue calculée est de −27 dBm, pour une sensibilité de −26 dBm. La liaison fonctionne-t-elle ?</summary>

**Non.** Le signal est 1 dB sous la sensibilité, alors qu'il faut Prx ≥ Prx,min.
</details>

Pour aller plus loin, la page [QCM Réseaux fixes.html](<QCM Réseaux fixes.html>) contient les 161 questions du module.

---

## 12. Checklist de la veille de l'examen

- [ ] J'ai fait les 11 ateliers et coché « J'ai compris » partout.
- [ ] Je sais refaire **l'exercice 2 du TD** sans regarder le corrigé.
- [ ] Je connais les formules du bilan : Budget, pertes fixes, dmax, Prx, marge résiduelle.
- [ ] Je connais le tableau **GEO / MEO / LEO** : altitude, latence, permanence.
- [ ] Je connais le tableau **xDSL** : symétrique ou asymétrique, débits, distances.
- [ ] Je sais situer FTTN, FTTC, FTTB et FTTH, et je sais lequel laisse le plus de cuivre.
- [ ] Je connais les chiffres GPON : 64, 2488/1244, 1490/1310, 20 km.
- [ ] Je connais les seuils ADSL (40 / 70 dB) et les limites du VDSL2 (1 500 m / 1,6 km).
- [ ] J'ai relu la section [Les pièges classiques](#8-les-pièges-classiques-du-qcm).
- [ ] Ma liste « Mes erreurs » est **vide**.
- [ ] J'ai eu **16/20 ou plus** à au moins deux examens blancs.

Bon courage et bonnes révisions ! 💪
