# Apports à la thèse : le registre

Ce qui entre dans la thèse depuis les autres chantiers (accordeur, lutherie, banc, calcul), au fur et à
mesure. Une ligne par résultat : la valeur, son statut, sa source, où elle va dans le manuscrit. Le registre
ne remplace pas le manuscrit, il dit d'où vient chaque chiffre. Une valeur non confirmée reste marquée
comme telle tant qu'une mesure ne l'a pas tranchée. Ce dépôt est public : pas de donnée de client, pas de
séance, pas de secret du moteur privé de l'accordeur.

**Statuts.** *mesuré* : sur vraie anche ou vrai instrument. *mesuré (échantillons)* : sur banque de sons, pas
au soufflet. *relevé CAO* : lu dans un fichier CAO, jamais sur la pièce. *calculé* : formule ou simulation.
*synthèse* : signal fabriqué. *à confirmer* : il manque ce qui est dit.

## Versement du 04/11/2026 (ce qui s'était accumulé depuis le 19/10, et plus ancien jamais versé)

### A. Accordeur : la lecture des anches couplées (audits du 19 au 22/10/2026)

Sources : coffre, `Projets actifs/Accordeur d'accordéon/Savoir/` et `Audits/` ; dépôt privé de l'accordeur,
`docs/CERTIFICAT.md` § 0G.2 et la comparaison du 22/10. Manuscrit : `these_parties_2_a_5_fr.md`, section
« Lire des anches couplées », et `design_theory{,_fr}.lyx`, section « Reading coupled reeds ».

| Résultat | Valeur | Statut | Source |
|---|---|---|---|
| Somme A + B sans couplage, intervalles tempérés | mélange égal aux notes seules à 0,001-0,05 ¢, aucune composante à Ω (54 paires) | mesuré (échantillons) | Savoir, *Superposition - couplage réel ou défaut de calcul* |
| Octave en « notes choisies » | la voix haute est lue comme 2 × la basse, cache le désaccord (jusqu'à 3,3 ¢) | mesuré (échantillons) | idem |
| Part du calcul dans la fluctuation, prises H6 | 10 % (La4, La5) à 50 % (La3 à 0,59 Hz) ; le reste : modulation de phase du tirage, AM réelle, soufflet | mesuré, un instrument | idem |
| Fréquence instantanée d'une somme de deux sinus, rapport r | f_i = fA + Ω·r(r + cos 2πΩt)/(1 + r² + 2r cos 2πΩt) ; moyenne sur un battement entier = fA (r < 1) ; excursion au creux −Ω·r/(1 − r) ; fenêtre non entière : composante à Ω ≈ excursion × abs(sinc(ΩT)) | calculé | idem |
| Défaut dans le régime où le partiel k ne sépare pas | k·Ω < 1,4 Hz ; 1,2 à 1,4 ¢ crête à crête à −6 dB ; à niveaux égaux, pose au milieu fA + Ω/2 puis saut sur une raie (4 ¢) | synthèse | idem |
| Prétraitement d'amplitude (enveloppe, contrôle de gain, compresseur) | n'aide pas ; compresseur : 1,9 Hz lu pour 5 | synthèse | idem |
| Pression commune du soufflet | 0,3 ¢/s sur le H6, s'annule dans le battement | mesuré, un instrument | idem |
| Stabilité du battement contre celle des cents | 0,05 bat/min contre 0,1 à 0,3 ¢ | mesuré, un instrument | idem |
| Conversion à La4 442 Hz | 1 bat/min = 0,017 Hz = 0,065 ¢ ; 0,1 ¢ = 1,5 bat/min | calculé (vérifié le 04/11) | Savoir, *Le battement d'abord* |
| Cible à l'oreille | ±1 bat/min (2 à 3 % d'un tempo) | à confirmer : aucune référence dans la note | idem |
| Raie libre proche d'une anche | à moins de 1/(K·T), ce n'est pas une raie étrangère ; cas H6 à 0,32 Hz de l'anche forte, faux « sûr » de 0,56 ¢ | mesuré (cas), synthèse (0 faux sur 10 000 puis 3 600) | Audits n° 6 et n° 7 |
| Borne de l'AM d'une paire | deux anches à rapport ρ ne modulent l'enveloppe qu'à l'indice ρ | calculé | Audit n° 7 |
| Résidu du partiel 2 sur le H6 | 16 fois trop grand (4,8 % contre 0,3 %), toutes raies, porteuse comprise ; partiel 1 parfait | mesuré, 17 notes, un instrument ; cause à confirmer | Audit n° 7, certificat § 0G.2 |
| Partiel décalé en bloc, testé | partiel 2 : 5,02 % → 4,83 % ; abs(eps_2) médiane 0,025 Hz (max 0,16) ; témoin 0,37 → 0,33 %. Ce n'est pas un partiel décalé constant | mesuré, 17 notes (témoin 20 notes) | certificat § 0G.2 |
| Accord avec ESPRIT, 17 anches | écart type 0,14 ¢, maximum 0,26 ¢, 8 anches sur 17 sous 0,1 ¢ | mesuré, sur boucle (enregistrement rejoué) | comparaison du 22/10 |

### B. Lib RT : cinématique des leviers et rapport 1,05 (26/10 au 04/11/2026)

Détail dans `research/data/librt_leviers_20261026/` et `design_practical/02c_main_gauche_chaine_librt_{fr,en}.md`.
Aucune de ces valeurs n'a été mesurée sur la pièce.

| Résultat | Valeur | Statut | Source |
|---|---|---|---|
| Rapport levée/course, avant correction, six chaînes | A1 0,629 ; A2 1,022 ; A3 1,104 ; B1 0,745 ; B2 1,140 ; B3 1,289 | calculé sur relevé CAO | `propositions.json`, AVANT |
| Rapport après P5 retenue | 1,05 sur 5 chaînes, A1 non tranché (0,629) | calculé sur relevé CAO | `plan_global_trous.json` |
| Levée et effort à 1,05 | 5,25 mm pour 5 mm ; 186 g (177 g × 1,05) | calculé ; base 177 g pour un trou de 300 mm² à confirmer | `propositions.json` |
| Écart petits angles contre exact | jusqu'à 6 % (B2 : 1,213 contre 1,140) | calculé | `propositions.json` |
| Décision | P5 validée, trou sur l'axe de la mécanique, toute la tige décalable | décision d'Ewen, 26/10/2026 | `decisions.json` CAO, `leviers-P5` |
| Temps mort par chaîne | 0,2 à 0,3 mm | calculé ; à mesurer | audit Fable du 26/10 |
| Force de ressort au trou | 2,1 / 4,0 / 5,8 N pour r1 / r2 / r3 | calculé | audit Fable du 26/10 |

### C. Banc 2023 : f0, répétabilité, résistance de la source (analyse du 01/10/2026, jamais versée)

Données : `research/data/mesures_2023/`. Pression en Pa : plausible, unité à confirmer au tube en U. Manuscrit :
`these_parties_2_a_5_fr.md` (section d'ouverture), `experiences_a_mener.md` (E1).

| Résultat | Valeur | Statut |
|---|---|---|
| Sons exploitables | 2 162 (1 024 + 395 + 743), dont 1 388 avec pneumatique lisible | mesuré |
| f0 médiane par campagne | 73,37 Hz (13/04), 77,75 Hz (16/04), 61,66 Hz (11/09) | calculé sur `mesures_2023.csv`, 04/11/2026 |
| Pente de f0 | −1,7 ¢/100 Pa (d1_L), −0,9 (D#0), −1,9 (septembre) ; R² ≈ 0,3 ; jusqu'à −2,5 à 150 mm², environ −1 à 75 mm² | mesuré ; unité à confirmer |
| Répétabilité, deux passages | −0,9 ¢ ± 0,4 (381 paires) ; −0,8 ¢ ± 0,9 (260 paires) | mesuré |
| Dérive thermique | 17,5 → 21,7 °C et 30,3 → 33,0 °C ; environ −0,2 ¢/°C | température mesurée ; pente à confirmer (point témoin manquant) |
| Résistance interne de la source | 9 à 24 Pa par l/min, soit 0,5 à 1,4 × 10⁶ Pa·s/m³ (r = −0,86 à −0,98) | calculé sur mesures ; unité à confirmer |
| Silence à la plus grande section | 180 mm² : muette dans 93 à 100 % des essais (d1_L, septembre) | mesuré |
| Sections réelles | 60 à 150 mm² par pas de 15, puis 180 mm² | relevé dans les scripts |
| Seuil de démarrage d1_L | sous environ 150 Pa ; le modèle prédit 25,8 Pa | mesuré contre calculé |
| Fréquences Praat du HDF5 de septembre | fausses d'environ 5 Hz (56,5 au lieu de 61,7) : ne pas réutiliser | constaté |

### D. Sommier : le vrai trou de table sous le R12 (11/10/2026)

Corrige l'hypothèse des calculs Elmer de `research/fem/sommier/` (trou supposé). N1 et N2 restent à refaire.

| Résultat | Valeur | Statut |
|---|---|---|
| Table | 3 mm (8 mm supposés) | relevé CAO |
| Trous | 2 par note, 12 × 10 mm, entraxe 15 mm, 72 trous | relevé CAO |
| Sous la table | plaque 12 × 8 mm, glissières 12 × 12 mm ; col d'environ 94 à 144 mm² par case, sur environ 9 mm | relevé CAO ; plaque à vérifier (trou de 2 mm de profondeur dans le STL) |
| Levée de soupape | non dessinée | à mesurer sur l'instrument |

### E. Soupapes : essais de 2020 (coffre, `Domaines (permanent)/6-Recherche et ingénieurie/accordeons/etancheité accos/`)

| Résultat | Valeur | Statut |
|---|---|---|
| Effort, accordéon 2 voix, avec tastière | extérieur 81,08, intérieur 102,42 (12 soupapes) | mesuré ; unité non écrite, à confirmer |
| Effort, sans tastière | extérieur 79,75, intérieur 97,33 | mesuré ; unité à confirmer |
| Feutre contre mousse, transitoire de soupape | oscillations au contact, disparues en tastière guidée feutre | mesuré, qualitatif (volts sans étalonnage) |

## Versement du 15/11/2026 (physique mesurée sur sons réels, modèle d'auto-entretien)

Sources : audits des 14 et 15/11/2026 (hors dépôt, notes de synthèse dans le coffre, `Projets actifs/Thèse anche
libre (Evisa)/2026-11-15 Étude - physique mesurée et modèle d'auto-entretien`). Sons : une prise au Zoom H6 d'un
accordéon à deux voix (27 notes) et une banque de sons. Le modèle n'est réglé sur aucune mesure. Manuscrit :
encadrés pédagogiques (16 rédigés, à relire), chapitres « Self-sustained conditions » et « Reed coupling ».

### A. Mesuré sur les sons

| Résultat | Valeur | Statut |
|---|---|---|
| Errance propre d'une note tenue, sur 1 s (écart d'Allan, anches seules) | 0,03 ¢ aigu ; 0,1 ¢ médium ; 0,6 ¢ basses | mesuré (échantillons) |
| Marge d'erreur d'une fenêtre, sans l'errance | 10 fois trop petite ; avec l'errance ajoutée, erreur vraie = 0,54 marge | mesuré (échantillons) |
| Hauteur contre niveau, note tenue | −0,31 ¢ par dB | mesuré, un instrument |
| Croissance des harmoniques 3 à 5 avec la fondamentale | 1,1 à 2 dB par dB (3 à 5 attendus près du seuil) : l'anche jouée est loin du seuil | mesuré, un instrument |
| Attaque | exponentielle, 63 /s, 21,5 périodes ; hauteur 20 ¢ sous la note, qui glisse avec le temps et non avec le niveau | mesuré, un instrument |
| Extinction | 27 /s quelle que soit la note : lame ou salle, non décidé | mesuré, un instrument ; à confirmer (lame pincée sans air) |
| Bruit de souffle | par bouffées, une par cycle (21 notes sur 27) ; phase retournée entre deux séries (poussé contre tiré ?) | mesuré ; sens du soufflet à confirmer |
| Harmonique 2 | 13 dB sous ses voisines, 27 notes sur 27 | mesuré, un instrument |
| Partiel 2 d'une note à deux voix | bat au rythme du battement : raie à f1 + f2 (16 notes sur 16), donc un élément non linéaire commun aux deux anches | mesuré, un instrument |
| Ondulation lente de la hauteur d'une anche seule | 0,52 Hz et 0,75 Hz sur deux notes : ses raies latérales imitent une seconde anche ; l'écart d'une vraie paire grandit avec le rang du partiel, pas celui d'une ondulation | mesuré (échantillons) ; cause non décidée |
| Écart entre partiels à l'extinction | 0,5 à 12 ¢ lus, mais 10 à 12 ¢ lus aussi sur un son fabriqué harmonique coupé net : c'est l'outil | synthèse ; inharmonicité non prouvée |

### B. Calculé (modèle à lame, fente, chambre et sortie ; extensions soufflet, soupape, deux anches)

| Résultat | Valeur | Statut |
|---|---|---|
| Démarrage | Hopf sous-critique : départ à 64,8 Pa, arrêt à 62,5 Pa (hystérésis 2,25 Pa) ; aucune autre bifurcation jusqu'à 3 kPa | calculé ; à confirmer (anche seule, manomètre) |
| Coude d'amplitude quand la pointe ressort de la plaquette | à 330 Pa, pas une bifurcation ; doit se déplacer avec l'épaisseur de plaquette | calculé |
| Temps de retour au cycle après une perturbation | 105 ms à bas niveau, 42 ms à 1 kPa, 27 ms à 3 kPa | calculé |
| Périodes d'établissement pour un même Q de 167 | 47 à bas niveau, 18 à 1 kPa : l'attaque jouée fort ne donne pas le Q | calculé |
| Attaque basse | lame, fente et chambre seules : 1 à 3 ¢ ; soupape à forte perte plus soufflet de 2 L déjà comprimé : −18 à −22 ¢, glissade suivant le temps | calculé ; cause plausible, à confirmer (pression du soufflet pendant une attaque) |
| Second mode de la lame (6,27 f1) | 0,002 ¢ sur la hauteur | calculé |
| Couplage de deux anches | par le soufflet : 0,05 à 0,14 Hz ; par l'air commun près des fentes (15 mm supposés) : 0,3 à 0,5 Hz, accrochage sous 0,5 Hz d'écart | calculé ; distance à mesurer |
| Fréquence contre volume d'une cavité amont (mesure EVISA 2011 : 107, 140 puis 122 Hz de 2 à 16 cm³) | non reproduite : pas de départ aux débits mesurés ; avec le pompage de la lame dans la cavité, régime de 390 à 110 Hz ; sans lui, 115 à 143 Hz (sous la fréquence propre, comme mesuré) mais sans la bosse ; lame retournée, pas d'oscillation (comme mesuré). Source à débit supposée, terme de pompage et cotes du banc non mesurés | calculé contre mesuré ; non décidé |
| Réponse en fréquence par sinus glissant, 10 à 400 Hz (fichier de janvier 2021, objet mesuré non noté) | une résonance à 83,6 Hz, Q d'environ 100, et ses multiples 2 et 3 | mesuré ; objet à confirmer |
| Ce que le modèle rate | attaque trop lente (5 à 46 /s), dépassement 3 dB (4 à 8 mesurés), extinction à 27 /s non atteinte | calculé contre mesuré |

## Versement du 20/11/2026 (étage soufflet du modèle physique)

Le chapitre « Le soufflet » disait que la souplesse du soufflet et la main ne sont dans aucun modèle. Un étage
les met maintenant en amont de la voix : `banc_recherche/soufflet.py`, branché dans `HybridVoice.simulate`
(commande qui varie) et dans `live.Synth` (pression commune). Bornes, sources et statuts :
`data/soufflet_20261120/`. Manuscrit : `these_parties_2_a_5_fr.md`, chapitre « Le soufflet ».

| Résultat | Valeur | Statut | Source |
|---|---|---|---|
| Pentes du niveau commun de notes tenues, appliquées au bras | montée 120 dB/s, descente 190 dB/s ; bande 8 Hz | mesuré (enregistrements, sur le son) | `data/soufflet_20261120/LISEZMOI.md` |
| Passage du niveau sonore à la pression | 1 dB de son pour 1 dB de pression | non décidé (provisoire) | aucune source |
| Genou sous lequel la pente devient des Pa/s | 300 Pa | non décidé (provisoire : milieu de 100 à 1000 Pa) | chapitre « Le soufflet », seuils d'un vrai instrument |
| Temps mort au changement de sens | 20 ms | non décidé (provisoire) | aucune mesure |
| Résistance interne du bras | 1,4·10⁵ Pa·s/m³ ; borne 6,5·10⁵ pour que l'air ne ralentisse pas la descente de 190 dB/s | non décidé ; borne calculée | `soufflet.py`, `BORNES` |
| Souplesse de l'air, 10 L supposés | 7,1·10⁻⁸ m³/Pa | calculé (volume non mesuré) | V/(ρc²) |
| Changement de sens, valeurs provisoires | pression sous 300 Pa pendant au moins 138 ms | calculé sur valeurs provisoires | `tests/test_soufflet.py` |
| Accord de trois anches à 1000 Pa demandés | la pression tombe à 930 Pa (neuf anches : 810) | calculé sur valeurs provisoires | idem |
| Trémolo de 12 Hz demandé | 38 % de la profondeur passe (95 % à 1 Hz) ; poussé-tiré à 12 Hz : reste sous 300 Pa | calculé sur valeurs provisoires | idem |

## Versement du 03/12/2026 (trois anches tenues : 16', 8' et 8'+)

Un instrument, un micro, 34 notes tenues à trois voix. Les partiels impairs du 16' sont les siens seuls : sa hauteur et son mouvement s'y lisent sans les deux autres.

| Résultat | Valeur | Statut | Où |
|---|---|---|---|
| Mouvement propre de la hauteur du 16' sur une note tenue | 0,1 à 1,1 ¢ efficaces, médiane 0,43, entre 0,5 et 2 Hz ; deux à cinq fois plus que l'unisson de 8' | mesuré, un instrument | anches couplées |
| Ses partiels suivent la même trajectoire | reste de phase d'une raie droite aux partiels 1, 3, 5, 7 : 0,07, 0,22, 0,32, 0,36 rad ; trajectoire commune : 0,10 rad au partiel 7 | mesuré, un instrument | anches couplées |
| Pression commune comme cause de ce mouvement | non retrouvée : le mouvement du 16', avec une sensibilité libre par anche de 8', explique mieux l'unisson que 95 % des témoins (16' d'autres notes) sur 3 notes sur 34 (hasard : 1 à 2) ; contrôle sur synthèse avec lien : retrouvé 31 fois sur 31 | mesuré, un instrument ; réponse supposée proportionnelle et sans retard ; cause à confirmer | soufflet, anches couplées |
| Niveau de la raie f1 + f2 de deux anches de 8' | 15 dB sous 2·f1 et 2·f2 en médiane, de −22 à +9 dB ; rapportée aux fondamentales, varie de 60 dB d'une note à l'autre, donc pas la distorsion du micro | mesuré, 34 notes, un instrument | complète la ligne « Partiel 2 d'une note à deux voix » du 15/11 |

## Versement du 04/12/2026 (battement, saut, unisson : ce que la phase dit)

Deux raies, l'une plus faible que l'autre (rapport r < 1). La phase de la somme est celle de la plus forte, plus
arg(1 + r e^iθ), qui reste entre −asin r et +asin r. Elle ne s'en écarte donc jamais d'un quart de tour, ni d'un
demi-tour entre deux instants. Une anche qui change de hauteur de δ Hz prend δ·t tours, sans fin. Le demi-tour
sépare un battement d'un saut, sans constante réglée. Détail : `docs/BATTEMENT.md` § 18 du dépôt de l'accordeur.

| Résultat | Valeur | Statut | Source |
|---|---|---|---|
| Écart de phase dû à une voisine plus faible | jamais plus d'un demi-tour | démontré ; vérifié sur 2 000 tirages de synthèse par cas | audit du 04/12/2026, `demi_tour_synthese.py` |
| Temps pour voir un saut | 1/(2kδ) : 1,1 s pour 3 ¢ sur la fondamentale d'un Do4, k fois moins sur le rang k | calculé | idem |
| Changements de hauteur annoncés à tort sur une séance de 80 notes tenues | 138 sans la borne, 7 avec | mesuré (rejeu du 30/11/2026) | idem |
| Limite | deux anches de même force : la borne ne vaut plus | démontré | idem |
| Deux anches à la même hauteur | une seule raie ; le son ne les distingue pas d'une anche seule ; écart borné par un battement sur la durée d'écoute (0,37 Hz sur 2,73 s) | calculé | idem |
| Présence d'un 16' sous un 8' | ses rangs impairs sont à lui seul, ses pairs tombent sur le 8' | calculé ; 16' muet en tiré sur Do6 et Ré6, −80 à −91 dB | mesuré (séance du 30/11/2026) |
| 8' exactement à l'octave du 16' | caché sous lui | non décidé | aucune mesure |

## Reste à mesurer (geste à l'atelier)

- Levée au comparateur et effort au doigt sur les six chaînes du Lib RT, à la première pièce.
- Anche seule contre anche dans la paire : H6, même note, 8' seul, 8'+ seul, 8'+8', même pression.
- H6 avec Ω·T ≥ 4 s, ou rapport d'anches de 6 à 12 dB, pour le surplus du partiel 2.
- Tube en U à eau (1 mm d'eau ≈ 9,8 Pa) pour l'unité de pression du banc.
- Soufflet : un changement de sens sur une note tenue, manomètre ou micro (temps mort, creux) ; la vitesse de la
  main, en filmant la course avec une règle ; la loi niveau sonore contre pression d'une anche.
- Anche seule, souffle monté puis descendu lentement (10 s), pression au tube en U : seuil, hystérésis, coude.
- Lame pincée sans air, micro tout près : amortissement (Q), second mode ; tranche lame ou salle à l'extinction.
- Pression du soufflet pendant une attaque : tranche l'attaque basse de 20 ¢.
- Poussé ou tiré noté à chaque prise ; une anche bloquée au papier sur une note à deux voix (la raie f1 + f2 doit partir).
- Distance entre les deux anches d'une note sur le sommier ; cotes d'une anche et de sa plaquette.
- Banc de 2011 : données brutes (position de lame, pression, volumes), cotes du conduit et de la grande lame.
