# Conception : Krups Coffee Crush (SA403) -> Matter sur Thread

Statut : **conception validée** avec Majid (séance du 24-25/09/2026), puis
relue par trois relecteurs indépendants (sécurité, exactitude technique,
cohérence) et corrigée. Rien n'est encore implémenté et la machine n'a pas été
ouverte. Les faits sur la machine, Matter et la sécurité viennent de
[RECHERCHE-2026-09-24.md](RECHERCHE-2026-09-24.md) (recherche contre-vérifiée,
sources en fin de document) et de la notice officielle 8020012982.

Projet frère : [benq-screenbar-halo-matter](https://github.com/Djoko-cli/benq-screenbar-halo-matter),
dont ce projet reprend la pile (ESP32-C6, Arduino-ESP32 3.3.12, Matter sur
Thread dans Apple Maison), plusieurs mécanismes Matter et le protocole de
diagnostic.

## 0. Décisions en bref

| Sujet | Décision |
|---|---|
| Usages | Allumer/éteindre, lancer une boisson réglée, piloter chaque réglage, voir l'état et les alertes, depuis Maison, Siri et les automatisations. |
| Exclus à distance | **Vapeur** (décision de Majid). Par conséquence des autres décisions : mode café moulu, rinçage, détartrage, mouture (1.2). |
| Intrusion | Ouverture et soudure acceptées par Majid. La machine est sous garantie jusqu'en 2028 et l'ouvrir l'annule : choix assumé. |
| Stratégie | **Ouverture de diagnostic d'abord** (P1). Puis approche **bus** si une liaison série relie les cartes, approche **câblée** (touches + voyants) sinon. |
| Nœud | Un ESP32-C6 SuperMini **hors de la machine**, sur son propre chargeur USB. La machine n'alimente que le côté machine des isolateurs. |
| Isolation | **Une barrière sur chaque ligne, toujours** ; jamais de masse commune entre l'ESP et la machine. Barrière **renforcée** tant que l'isolation de la logique de la machine n'est pas établie (7.1). |
| Firmware | En couches ; seule `MachineIO` dépend du matériel. Un simulateur permet de tout écrire et tester avant d'ouvrir. |
| Maison | Option A : 13 tuiles (Machine, 5 boissons, 3 curseurs de réglage, 4 capteurs). Favoris par les scènes Maison. |
| Sécurité d'usage | Automate vérifié pas à pas, abandon au moindre écart, une seule boisson à distance par passage humain constaté (verrou tiroir). |
| Diagnostic | CLI série dès P0 ; mode JSON compatible avec le protocole v1 du Halo en P4, pour la future app compagnon SwiftUI. |

## 1. Objectif et périmètre

### 1.1 Ce que le produit fait

- **Allumer** la machine à distance (préchauffage) et **l'éteindre**.
- **Lancer** Espresso, Lungo, Café filtre, Cold brew ou Eau chaude, avec les
  réglages que chaque recette accepte (intensité, volume, température : table
  par recette établie en P0 ; l'eau chaude, par exemple, n'a pas d'intensité).
- **Régler** intensité (1-3), volume (S/M/L) et température (3 niveaux).
- **Voir l'état** : éteinte, prête, en préparation ; alertes réservoir, tiroir,
  rinçage, détartrage, blocage, surpression ; notifications Maison.
- **Se diagnostiquer** : CLI série, puis app compagnon (P4).

### 1.2 Ce qu'il ne fait pas

- **Vapeur** : jamais à distance (décision de Majid, confirmée par la notice :
  la vapeur ne s'arrête que sur un nouvel appui).
- **Mode café moulu** : la dose se verse à la main ; il n'est pas dans
  l'option A et n'est jamais une consigne.
- **Rinçage, détartrage** : ce sont des combinaisons de deux touches,
  impossibles par construction (G2) ; le détartrage demande en plus produit et
  récipient.
- **Mouture** : molette mécanique.
- **Arrêt d'une boisson lancée** depuis Maison en v1 (4.3). L'annulation
  **avant** le lancement, elle, est possible.
- Pas de second contrôleur (Home Assistant, Google) visé ; rien ne l'empêche.

### 1.3 Contrainte d'usage à connaître

Le marc reste dans le tiroir et **doit être vidé après chaque préparation**
(notice, section 5.6 ; alerte tiroir dédiée). Un café à distance suppose donc
un passage humain avant : tiroir vidé, tasse posée. Le produit refuse
d'enchaîner deux boissons à distance sans passage humain constaté (G7).

## 2. La machine

Krups **Coffee Crush Experience**, SA403BE0 (FR/BE), sortie au 1er trimestre
2026. 220-240 V, 1150-1370 W, cordon fixe, pompe 15 bars. Aucun démontage public,
aucun projet de domotisation connu : **l'intérieur est inconnu**.

### 2.1 Façade (notice, section 1)

15 éléments. Les réglages ont leurs indicateurs au-dessus des touches rondes.

| Élément | Touche | Indicateurs |
|---|---|---|
| Espresso, Lungo, Café filtre, Cold brew | oui (4) | icône de recette |
| Intensité (« Grains ») | oui | 3 grains + icône café moulu (4e position) |
| Volume | oui | S, M, L |
| Température | oui | 3 tirets |
| Eau chaude | oui | icône |
| Vapeur | oui | icône |
| START/STOP | oui | anneau orange |
| Alertes | non | tiroir, eau, rinçage (RINSE), détartrage (CALC) |

Comportements documentés :

- START/STOP a **quatre rôles** : allumer (appui), éteindre (appui de 2 s),
  lancer, arrêter une préparation en cours.
- Arrêt automatique après 8 min sans action. Après une coupure secteur, il faut
  un appui sur START/STOP pour rallumer.
- Café et eau chaude s'arrêtent seuls au volume choisi ; filtre et cold brew
  durent « quelques minutes ».
- Eau chaude : volume S/M/L et température ~70/80/90 °C, par la buse (la même
  que la vapeur, orientable).
- Rinçage : Grains + Espresso **ensemble**, puis START/STOP selon la section 9
  de la notice ; la section 4 dit au contraire qu'il démarre et finit seul. On
  considère donc que **la combinaison seule peut lancer un rinçage** (raison
  d'être de G2 et de la règle d'écart de 5.2). Les icônes de recette
  redeviennent fixes à la fin.
- Détartrage : Grains + Lungo maintenus 3 s, puis START/STOP ; fin quand
  toutes les icônes de recette s'allument ensemble et que CALC disparaît.
- CALC apparaît à 200 cycles ; **à 230 cycles, la machine refuse** toute
  boisson.
- Surpression : tiroir + eau + CALC + anneau START/STOP allumés ensemble.

### 2.2 Inconnues, et où elles se lèvent

P0 = vidéo de la façade par Majid, tasse en place ; P1 = ouverture de
diagnostic ; P2 = premier contact électrique.

| Inconnue | Levée en |
|---|---|
| Ordre des cycles Intensité / Volume / Température ; bouclage | P0 |
| **Réglages actifs par recette** (eau chaude : intensité ? cold brew : température ? filtre : volume ?) et indicateurs allumés pour chacune | P0 |
| Valeurs par défaut au réveil et au choix d'une recette ; mémorisation | P0 |
| Eau au bec à l'allumage (rinçage auto) ? à l'extinction, manuelle ou automatique ? | P0 |
| Une touche neutre (Volume, Température) réveille-t-elle la machine ? Une recette est-elle présélectionnée au réveil ? | P0 |
| Effet de START/STOP sans recette choisie | P0 |
| **Un appui de 2 s sur START/STOP lance-t-il la recette choisie avant d'éteindre ?** Action au toucher ou au relâchement ? | P0 |
| Blocage d'une nouvelle boisson tant que le tiroir n'est pas vidé ? | P0 |
| **Alerte tiroir** : survit-elle à l'arrêt de 8 min, à l'extinction, au débranchement ? S'éteint-elle au retrait du tiroir ? Un retrait machine éteinte est-il visible ? | P0 |
| Aspect des voyants : éteint, atténué, allumé, clignotant (période) ; chauffe, prête, en cours | P0 |
| Signe qui distingue la veille d'une lecture perdue (voyant de veille, trame, tension) | P0, P1 |
| Nombre de cartes, contrôleur tactile, liaison entre cartes, niveaux logiques | P1 |
| **Isolation de la logique vis-à-vis du secteur** | P1 |
| Classe (I ou II) sur la plaque ; type de vis | P1 |
| Durée d'appui minimale reconnue ; retard de relâchement vu par le contrôleur | P2 |

## 3. Architecture

### 3.1 Nœud et installation

- **ESP32-C6 SuperMini** (flash 4 Mo, `huge_app.csv`), même plateforme que le
  Halo : pioarduino `55.03.312-1` = Arduino-ESP32 3.3.12, ESP-IDF 5.5.5,
  Matter 1.5, `Matter.selectNetwork(THREAD)`, rôle MED.
- **Pas de mise à jour OTA** : `huge_app` sur 4 Mo n'a pas de partition OTA.
  Les mises à jour se font par USB (règles de 7.1 et G9).
- **Boîtier séparé, hors de la machine**, loin de la buse, de la zone tasse et
  du dessus (vapeur). Alimenté par un **chargeur USB de marque**. L'ESP ne tire
  aucune alimentation de la machine : il consomme plus que toute la veille de
  la machine (0,25 W), et il hériterait du potentiel de sa masse. Seul le côté
  machine des isolateurs est alimenté par la machine (7.3).
- **Un câble fin** entre dans la machine. Les barrières d'isolation sont à
  l'intérieur, près de la carte : le câble ne porte que la très basse tension
  côté ESP. Passage, arrêt de traction et absence de chemin d'eau décidés sur
  les photos de P1.
- Voyant d'état : WS2812 d'IO8. Bouton BOOT (IO9) : désappairage, comme le Halo.

### 3.2 Couches du firmware

```
 Maison / Siri          CLI série (P0)      app compagnon (P4)
      |                      |                     |
  MatterUI  ----------->  Requêtes  <--------  JsonMode
      ^                      |
      |                  Sequencer  <---  Guards (prédicats purs)
      |                      |
      +------ Snapshot <-- MachineState
                             ^
                           Panel
                             |
              MachineIO : SimIO | BusIO | WiredIO
```

| Unité | Rôle | Dépend de |
|---|---|---|
| `Panel` | Aspect de chaque indicateur de la façade (3.3), horodaté, avec `valide` et le **signe de vie** de la chaîne de lecture. Point de rencontre de tous les backends. | rien |
| `MachineIO` (interface) | `press(Key, ms)` : l'appui **et son relâchement** sont exécutés par une tâche dédiée (3.5), jamais par `loop()`. Un seul appui à la fois (verrou interne). Durée bornée par touche (G6). `panel()`. | matériel |
| `SimIO` | Modèle logiciel de la machine : cycles, délais, alertes, tiroir, clignotements ; injection de pannes (main humaine, alerte, délai dépassé, lecture perdue, redémarrage). | rien |
| `BusIO` | Approche 1 : décode les trames du bus en `Panel` ; commande par trames sous conditions strictes, ou par touches câblées (variante 1b, 7.3). | P1/P2 |
| `WiredIO` | Approche 2 : PhotoMOS sur les électrodes, lecture des lignes de voyants. | P1/P2 |
| `MachineState` | `Panel` -> `Snapshot` : phase, alertes, sélection ; détecte la main humaine (3.4). | `Panel` |
| `Guards` | Prédicats purs : peut-on accepter cette requête, peut-on appuyer sur cette touche maintenant ? | `Snapshot` |
| `Sequencer` | Exécute une requête en étapes vérifiées ; émet des événements. | `MachineIO`, `MachineState`, `Guards` |
| `MatterUI` | Endpoints Matter <-> requêtes et `Snapshot`. | Matter |
| `Cli`, `JsonMode` | Diagnostic humain puis machine. | tout le reste, en lecture |

`Key` est une énumération **sans Vapeur** : `Espresso, Lungo, Filtre,
ColdBrew, Intensite, Volume, Temperature, EauChaude, StartStop`.

`Panel`, `MachineState`, `Guards`, `Sequencer` et `SimIO` sont du **C++ pur,
sans Arduino**, dans `lib/coeur/`, compilés pour la carte et pour l'hôte
(tests natifs, section 10). Le backend de `MachineIO` est **choisi à la
compilation**, par env (section 12).

### 3.3 Modèle de la façade (`Panel`)

Un aspect par indicateur, parmi `eteint`, `faible`, `allume`, `clignote`
(`faible` et `clignote` existent parce que la notice décrit des icônes qui
« redeviennent fixes » et des icônes qui « s'allument toutes ensemble » ;
leur réalité se vérifie en P0).

Indicateurs : `espresso`, `lungo`, `filtre`, `cold_brew`, `eau_chaude`,
`vapeur`, `grain1`, `grain2`, `grain3`, `moulu`, `vol_s`, `vol_m`, `vol_l`,
`temp1`, `temp2`, `temp3`, `anneau`, `alerte_tiroir`, `alerte_eau`,
`alerte_rinse`, `alerte_calc`. La liste se corrige après P0.

**Mémoire des alertes** : une alerte vue allumée ou clignotante dans les
`alerte_memoire_ms` dernières millisecondes est **présente**, même si elle est
éteinte à l'instant (clignotement). `alerte_memoire_ms` vaut au moins deux
fois la plus longue période de clignotement observée en P0 (2000 au départ).

**Signe de vie** : un signal qui n'existe que si la chaîne de lecture
fonctionne et que la machine est sous tension (trame de veille sur le bus,
rail logique de la façade lu à travers la barrière, ou balayage des voyants).
Il est choisi en P0/P1. Sans lui, `valide` est faux.

### 3.4 `Snapshot`

| Champ | Valeurs |
|---|---|
| `phase` | `eteinte`, `reveil`, `prete`, `preparation`, `service`, `inconnu` |
| `alertes` | bits : `eau`, `tiroir`, `rinse`, `calc`, `blocage`, `surpression` |
| `recette` | `aucune`, `espresso`, `lungo`, `filtre`, `cold_brew`, `eau_chaude`, `vapeur` |
| `intensite` | 1, 2, 3, `moulu`, inactif, inconnu |
| `volume` | S, M, L, inactif, inconnu |
| `temperature` | 1, 2, 3, inactif, inconnu |
| `stable_ms` | durée depuis le dernier changement du `Panel` |
| `main_humaine` | voir ci-dessous |

- **`eteinte` exige une preuve positive** : façade éteinte **et** signe de vie
  présent. Façade éteinte sans signe de vie = `inconnu`. Une lecture en panne
  (câble, optocoupleur, isolateur non alimenté, balayage perdu) ne peut donc
  jamais passer pour une machine éteinte.
- `inconnu` (Panel invalide, lecture incohérente) bloque toute action.
- Un réglage `inactif` (réglage que la recette choisie n'utilise pas, d'après
  la table de P0) n'est pas `inconnu`.
- **`main_humaine`** (définition unique, reprise en 3.2 et 5.3) : changement de
  recette, d'intensité, de volume ou de température que n'expliquent ni l'appui
  en cours du firmware, ni la table de P0 (réglages remis par défaut au choix
  d'une recette) ; ou apparition de `preparation` sans lancement par le
  firmware. Les transitions que la machine fait seule (chauffe puis prête, fin
  de préparation, alerte, arrêt automatique) relèvent de « phase ou alerte
  inattendue », pas de `main_humaine`.

Les règles qui traduisent le `Panel` en phase s'écrivent après P0, avec des
vecteurs de test tirés de la vidéo.

### 3.5 Tâches et concurrence

Principes repris du Halo (`benq/src/matter_bridge.cpp`, protocole JSON section 1) :

- **Appuis hors de `loop()`** : l'appui et son relâchement sont exécutés par
  une tâche `MachineIO` de priorité supérieure (ou un `esp_timer`), qui fait
  aussi les écritures I2C vers l'extenseur. Le relâchement est programmé au
  moment de l'appui. Ainsi, une `loop()` qui attend le verrou de la pile CHIP
  (des centaines de ms pendant une session PASE/CASE, mesuré sur le Halo) ne
  peut pas allonger un appui.
- **Rappels Matter** (tâche CHIP) : un rappel **par attribut**
  (`onChangeOnOff`, `onChangeLevel`, `onChangeSpeedPercent`), jamais
  `onChange()` (dont la version variable transmet la valeur en cache de
  l'autre attribut). Le rappel pose la requête dans une file **sans attente**
  (délai 0) ; une file pleine compte l'ordre comme perdu. Il n'appuie sur rien.
- **Écho** : un rappel qui s'exécute dans la tâche `loop` est l'écho d'une
  écriture du firmware ; il rend vrai sans rien mettre dans la file (`ownEcho()`
  du Halo : comparaison de la tâche appelante). Pas de drapeau, qui ferait
  perdre un ordre de Maison arrivé au même moment.
- **Un seul producteur** : `loop()` vide la file, fait avancer `Sequencer`,
  met à jour `MachineState` et publie l'état vers Matter **seulement sous
  `TryLockChipStack`** ; si le verrou est pris, elle réessaie au passage
  suivant (comme `reflect()` du Halo).
- **Chiens de garde** des tâches, en mode panique, sur `loop()` et sur la tâche
  `MachineIO`. **Aucune écriture série bloquante** (`availableForWrite()` avant
  chaque écriture, comme le JSON du Halo).

## 4. Représentation dans Maison

Matter n'a aucun type « machine à café » (vérifié jusqu'à 1.7) et Maison
n'affiche pas Mode Select. On utilise donc des types qu'Apple affiche, tous
disponibles comme classes de la bibliothèque Arduino 3.3.12.

### 4.1 Endpoints (13, limite applicative : 31)

| Tuile | Classe Arduino | Sens |
|---|---|---|
| **Machine** | `MatterOnOffPlugin` | Reflète `phase != eteinte`, et seulement sur un `Snapshot` valide ; en `inconnu`, garde sa dernière valeur (comme les capteurs). Allumer = requête « réveil » ; éteindre = requête « extinction ». |
| **Espresso**, **Lungo**, **Filtre**, **Cold brew**, **Eau chaude** | `MatterOnOffPlugin` × 5 | Allumer = requête « boisson » avec la consigne des réglages actifs de la recette. Reste allumée pendant la séquence et la préparation, repasse à éteint à la fin, à l'abandon ou à l'annulation. |
| **Intensité**, **Volume**, **Température** | `MatterDimmablePlugin` ou `MatterFan` (choix au banc P0) | Curseur à 3 paliers, qui **affiche toujours la consigne** à sa valeur canonique. Prise variable (niveau Matter 1-254) : palier 1 = niveaux 1-85, 2 = 86-169, 3 = 170-254 ; valeurs écrites 84, 168, 254. Ventilateur (pourcentage) : 1-33, 34-66, 67-100 % ; valeurs écrites 33, 66, 100. **0 % et « éteindre » ne sont jamais un palier** : ignorés, la tuile revient à la consigne. |
| **Café en cours** | `MatterOccupancySensor` | Occupé = `phase == preparation`. |
| **Tiroir à vider** | `MatterContactSensor` | Ouvert = alerte tiroir. |
| **Réservoir** | `MatterContactSensor` | Ouvert = alerte eau. |
| **Entretien** | `MatterContactSensor` | Ouvert = rinçage, détartrage, blocage ou surpression. |

En état `inconnu`, les capteurs gardent leur dernière valeur ; un capteur ne
s'ouvre que sur une alerte réellement lue. Le mode café moulu n'a aucune
représentation.

### 4.2 Consigne de réglages, favoris, rafales

- La **consigne** (intensité, volume, température) vit dans le firmware et
  change **par événement, le dernier écrivain gagne** : (a) un ordre de
  curseur ; (b) tout changement de réglage lu sur la façade hors séquence et
  non causé par un appui du firmware, **y compris** la remise par défaut qui
  suit une recette choisie à la main (le café suivant repart ainsi des
  réglages que la machine affiche). Elle **ne recopie jamais la façade en
  continu**.
  Le suivi de la façade est suspendu pendant la fenêtre de consolidation et
  pendant toute séquence.
- Une requête « boisson » ouvre une **fenêtre de consolidation de 500 ms** :
  les réglages reçus pendant cette fenêtre (scène Maison, ordres dans un ordre
  non garanti) sont intégrés avant le départ de la séquence.
- **Favoris** : scènes Maison, par exemple « Mon café du matin » = Intensité
  100 % + Volume 33 % (S) + Espresso allumé. Dans une scène, régler S entre 1
  et 33 %, jamais 0 %.
- **Rafales** : plusieurs boissons dans la fenêtre (typiquement « allume
  tout ») sont toutes rejetées. Toute autre demande de boisson reçue **avant
  l'appui de lancement** (étape 6 de 5.2) **annule** la séquence en cours sans
  aucun appui. Événement `rafale` dans les deux cas.

### 4.3 Règles Matter

- **Aucun attribut persistant n'est cru au démarrage.** esp-matter restaure
  depuis la NVS les attributs non volatils (OnOff, CurrentLevel, FanMode), sans
  rappel, alors que les caches de la bibliothèque Arduino partent des
  arguments de `begin()` ; ses setters (`setOnOff`, `setLevel`,
  `setSpeedPercent`) ne font rien si la valeur égale leur cache. Après
  `Matter.begin()`, le firmware réaligne donc chaque attribut par
  `getAttributeVal` puis `updateAttributeVal` si la valeur diffère (comme
  `syncAttr` du Halo), jamais par les setters :
  - tuiles boisson : OnOff faux ;
  - tuile Machine : faux jusqu'au premier `Snapshot` valide, puis
    `phase != eteinte` ;
  - curseurs : OnOff vrai (pour `MatterFan` : FanMode différent d'Off) ;
    niveau restauré ramené à sa valeur canonique, qui devient la **consigne
    initiale** (tuiles et consigne concordent). Si la valeur restaurée n'est
    dans aucun palier (0 %, FanMode Off, NVS vide), la consigne initiale est le
    palier par défaut relevé en P0 (2 d'ici là) et la tuile est réécrite à
    cette valeur ;
  - capteurs de contact : **fermés** (la bibliothèque les démarre ouverts, ce
    qui déclencherait trois fausses alertes et leurs notifications à chaque
    redémarrage), puis état réel dès le premier `Snapshot` valide.

  Ensuite, invariant : l'attribut d'un curseur égale toujours la consigne. Ne
  pas reprendre l'exemple officiel `MatterOnOffPlugin`, qui restaure le
  dernier état.
- **Éteindre une tuile boisson** : avant l'appui de lancement, **annule** la
  séquence sans aucun appui ; après, n'arrête rien en v1 (appuyer sur
  START/STOP au moment où la boisson finit en relancerait une) et la tuile se
  rallume jusqu'à la fin réelle ; l'arrêt se fait sur la machine.
- **Types prise, jamais lumière**, pour que « éteins les lumières » n'agisse
  pas. Au banc P0, vérifier que la prise variable n'est pas présentée comme
  une lumière (essayer « éteins les lumières » et « mets les lumières à 50 % »
  dans toute la maison) ; si elle l'est, prendre `MatterFan`. Tuiles rangées
  dans une pièce dédiée ; renommage manuel une fois (Maison nomme d'après le
  type).
- **Accès** : sans armement local, la seule barrière d'accès est Maison. Retirer
  le contrôle à distance aux membres du domicile qui n'en ont pas besoin
  (réglage par personne dans Maison).
- **Abonnements** : reprendre les leviers validés sur le Halo (plafond
  d'intervalle maximal des abonnements, MED dès l'initialisation) pour que
  Maison se réabonne vite après un redémarrage.
- **Identité** (même approche que le Halo) : fabricant « Djoko-CLI », modèle
  « Pont Coffee Crush », programme interne `<version>-<commit court>`,
  numéro de série `KRUPS-<MAC>`, VID/PID de test.
- **Voyant** (signature validée sur le Halo) : bleu clignotant = pas appairé ;
  orange lent = appairé sans Thread ; éteint avec lueur blanche toutes les 10 s
  = OK ; flash vert = requête acceptée ; rouge × 3 = refus ou abandon ;
  arc-en-ciel = Identifier.

## 5. Automate

### 5.1 Requêtes

| Requête | Source | Condition d'acceptation (`Guards`) |
|---|---|---|
| `reveil` | tuile Machine allumée, CLI | `phase == eteinte` (donc signe de vie présent), aucune séquence. Si P0 montre de l'eau au bec à l'allumage : soumise aussi au verrou G7. |
| `extinction` | tuile Machine éteinte, CLI | `phase == prete`, aucune séquence, recette lue ni vapeur ni eau chaude, dernière activité vue il y a moins de 7 min 30 s (au-delà, ne rien appuyer et laisser l'arrêt automatique). Si P0 montre qu'un appui long agit au toucher : refusée tant qu'une recette est sélectionnée. Si P0 montre de l'eau au bec à l'extinction : soumise aussi au verrou G7. |
| `boisson(recette, consigne)` | tuile boisson, CLI | `phase == prete`, ou `eteinte` si P0 ne montre pas d'eau au bec à l'allumage ; aucune alerte ; aucune séquence ; une seule boisson dans la fenêtre ; **verrou G7 levé** |
| `consigne(réglage, palier)` | curseurs, CLI | toujours (ne fait qu'écrire la consigne) |
| `annulation` | tuile boisson éteinte, rafale | seulement avant l'appui de lancement |

Une requête refusée renvoie sa raison (événement `refus`) et remet la tuile
dans l'état réel.

### 5.2 Séquence d'une boisson

1. **Consolidation** : 500 ms (4.2).
2. **Réveil** si `eteinte` : si P0 montre qu'une touche neutre (Volume ou
   Température) réveille la machine sans rien lancer, on réveille avec elle ;
   sinon appui court sur StartStop, permis seulement par `phase == eteinte`.
   Attendre `prete` (90 s au plus).
3. **Recette** : un appui ; vérifier que la recette lue est la bonne.
4. **Réglages actifs** de la recette (table de P0), un à la fois : un appui,
   relire, recommencer jusqu'à la cible, **4 appuis au plus** par réglage. Un
   réglage inactif n'est ni appuyé ni vérifié. **Juste après Espresso ou Lungo,
   le premier réglage traité n'est jamais Intensité** ; entre l'une de ces
   recettes et Intensité, au moins `ecart_recette_grains_ms` et une relecture
   qui montre la façade stable (combinaison de rinçage, 2.1). Traverser
   `moulu` en faisant le tour d'Intensité est permis ; s'y arrêter ne l'est pas.
5. **Vérification complète** : recette et réglages actifs égaux à la cible,
   `moulu` éteint, aucune alerte (mémoire des alertes, 3.3), signe de vie
   présent, `stable_ms` suffisant (5.4).
6. **Lancement** : le **verrou G7 est posé** (en NVS) ; puis un appui court sur
   StartStop, permis seulement si la recette lue il y a moins de 1 s est la
   cible. `preparation` doit apparaître dans les 3 s, sinon abandon.
   **Jamais de second appui de lancement.**
7. **Suivi** jusqu'à `prete` ou alerte tiroir (délai max 10 min). La tuile
   repasse à éteint.

`reveil` = étape 2 seule. `extinction` = un appui de 2,5 s sur StartStop dans
les conditions de 5.1, puis vérification de `eteinte` dans les 5 s.

### 5.3 Abandon

Abandon **immédiat, sans aucun autre appui**, si :

- `main_humaine` (3.4) ;
- phase ou alerte inattendue pour l'étape ;
- `Snapshot` `inconnu` ou signe de vie perdu ;
- délai d'étape dépassé ;
- `MachineIO` en échec.

**Seule exception** : si, dans les 3 s qui suivent un appui du firmware sur
StartStop (réveil ou lancement), la façade valide montre une préparation qui
n'est pas la cible (après un réveil : n'importe quelle préparation ; la vapeur
en particulier, qui ne s'arrête pas seule), le firmware fait **un seul** appui
court sur StartStop pour l'arrêter, puis plus rien. Ce cas suppose une lecture
fausse juste avant ; il est testé au simulateur et en P3.

Chaque abandon émet un événement `sequence` avec l'étape et la raison, et
remet la tuile à l'état réel. Une préparation déjà lancée continue : la
machine la termine seule. Un appui humain garde toujours la priorité.

### 5.4 Paramètres (valeurs de départ)

| Paramètre | Départ | Calibré en |
|---|---|---|
| `appui_ms` | 200 | P2 |
| `appui_max_ms`, toutes touches | 300 | P2 |
| `extinction_ms` (StartStop, requête `extinction` seulement) | 2500 | P2 |
| `ecart_min_ms` entre deux appuis | 300, et au moins 3 fois le retard de relâchement mesuré | P2 |
| `ecart_recette_grains_ms` | 1000 | P2 |
| `consolidation_ms` | 500 | P0 (scènes) |
| `alerte_memoire_ms` | 2000, et au moins 2 fois la période de clignotement | P0 |
| `stable_ms` | 300, et au moins 1,5 fois la période de clignotement | P0 |
| `reveil_max_s` | 90 | P0 |
| `lancement_max_s` | 3 | P2 |
| `preparation_max_s` | 600 | P3 |
| `appuis_max_par_reglage` | 4 | P0 (cycles) |
| `inactivite_max_extinction_s` | 450 | P0 |

## 6. Garde-fous

| # | Règle | Garantie par | Vérifiée par |
|---|---|---|---|
| G1 | Jamais la vapeur à distance | `Key` sans Vapeur ; électrode non câblée (approche 2) ou trame absente de la liste blanche (approche 1) ; StartStop exige une recette lue qui est la cible (étape 6) ; exception d'arrêt de 5.3 | revue + tests natifs + P3 |
| G2 | Jamais deux touches à la fois (combinaisons de service) | verrou unique dans `MachineIO` ; écart d'après Espresso/Lungo avant Intensité (5.2) | tests natifs + P2 (retard de relâchement) + P3 |
| G3 | Jamais StartStop à l'aveugle | réveil : `phase == eteinte` avec signe de vie ; lancement : `prete` et recette cible lue il y a moins de 1 s ; extinction : conditions de 5.1 ; arrêt : uniquement l'exception de 5.3 (un seul appui, dans les 3 s qui suivent un appui du firmware sur StartStop, préparation non ciblée lue sur une façade valide) | tests natifs |
| G4 | Jamais lancer en mode moulu | étape 5 | test natif (SimIO) |
| G5 | Rien pendant une alerte, un service, un état inconnu ou sans signe de vie | `Guards`, mémoire des alertes (3.3) | tests natifs + P3 |
| G6 | Appuis bornés | durée max par touche dans `MachineIO` (300 ms ; 2500 ms pour StartStop et la seule requête `extinction`) ; relâchement par la tâche `MachineIO` (3.5) ; **borne matérielle** sur chaque touche câblée, approche 2 et variante 1b (commande par couplage capacitif, environ 0,5 s ; 3 s pour StartStop, dimensionnée en P2) | tests natifs + P2 à l'analyseur |
| G7 | Une boisson à distance par passage humain constaté | voir ci-dessous | tests natifs + P3 |
| G8 | L'humain garde la main | abandon sur `main_humaine` ; aucun appui maintenu | SimIO + P3 |
| G9 | Démarrage, reset, plantage, flash USB : sorties au repos, aucune séquence reprise | RESET de l'extenseur tenu à la masse tant que le firmware ne le libère pas (7.5) ; sorties hors strapping ; réalignement des attributs (4.3) | P2 : `esp_restart()` et blocage volontaire de `loop()` pendant un appui, à l'analyseur |
| G10 | Rafales et annulations sans appui | fenêtre de consolidation et annulation avant lancement (4.2, 4.3) | tests natifs + banc Maison |

**G7, verrou « passage humain »** :

- **Posé** au moment de l'appui de lancement (étape 6), quel qu'en soit le
  résultat ; à toute `preparation` observée, même lancée à la main ; après une
  eau chaude comme après un café ; au premier démarrage ; si la NVS est
  illisible.
- **Persistant** en NVS (écrit seulement quand il change) : un redémarrage de
  l'ESP ne le lève pas.
- **Levé** seulement par un passage humain observé **machine allumée sans
  interruption** et `Panel` valide : alerte tiroir apparue puis disparue sans
  extinction ni `inconnu` entre les deux. La règle définitive (autres preuves
  possibles : retrait du tiroir détecté, appui humain sur la façade après une
  eau chaude, qui ne donne pas d'alerte tiroir) est fixée d'après les réponses
  de P0 sur l'alerte tiroir. La CLI peut le lever à la main (`verrou leve`).
- Si la machine s'éteint avant le passage humain, le verrou reste posé.

Limite assumée : un firmware amateur n'est pas un logiciel de protection au
sens de l'IEC 60335-1 ; les vraies protections restent celles de la machine.
D'où un périmètre minimal et la vapeur non câblée.

### 6.1 Écarts assumés

Décisions de Majid qui s'écartent des recommandations de la recherche
(section 4 de la recherche), consignées pour qu'un lecteur ne prenne pas les
deux documents pour contradictoires :

| Recherche | Décision | Compensation |
|---|---|---|
| U7 : armement local obligatoire | pas d'armement local (garde-fous sans matériel en plus) | G7 (passage humain constaté), G8, restriction d'accès dans Maison (4.3) |
| U1 : eau chaude non exposée | eau chaude exposée (option A) | mêmes gardes qu'un café, dont G7. Reste un risque : G7 prouve qu'un humain est passé, pas qu'un récipient est sous la buse. |
| U2 : ne pas câbler Eau chaude | Eau chaude câblée | G2, G6 ; la borne matérielle de durée d'appui est, elle, retenue (G6) |
| Recettes figées, 8 à 10 endpoints | option A, 13 tuiles, réglages en curseurs | consigne par événements (4.2), réalignement au démarrage (4.3) |
| Architecture extérieure (faux doigt) | ouverture de diagnostic puis bus ou câblage | règles de 7.1 |
| Débrancher la machine sans surveillance (notice) | machine branchée en permanence | — |

## 7. Matériel et sécurité électrique

### 7.1 Règles non négociables

- **E1. Isolation de la logique.** Elle n'est **établie** que si l'on constate
  **tout** ceci, machine débranchée :
  - transformateur ou flyback, optocoupleur de retour et fente d'isolement ;
    seuls le transformateur, les optocoupleurs et un condensateur Y
    franchissent la fente ;
  - chaque charge secteur est commandée à travers la fente : triac par
    optotriac (MOC30xx), ou relais ; détection de passage par zéro isolée
    aussi ; aucune sonde ni capteur relié directement au côté secteur ;
  - aucune résistance de quelques centaines de kΩ à quelques MΩ entre la masse
    logique et L ou N, dans les deux sens (signe d'un montage non isolé).

  Un seul critère manquant ou douteux : **non isolée**. Une lecture « OL » au
  multimètre ne prouve rien. Les prises FR/BE se branchent dans les deux sens :
  un neutre peut se retrouver à la phase.
- **E2. Barrière sur chaque ligne, toujours.** Jamais de masse commune entre
  l'ESP et la machine. Barrière **renforcée** (7.3, 7.4) si E1 n'a pas établi
  l'isolation ; barrière au moins de base sinon (elle constitue alors la
  seconde couche). Côté machine, **jamais de fil Dupont, de plaque d'essai ni
  de pince, y compris en P2** : toute liaison côté machine est soudée et tenue
  mécaniquement, machine débranchée.
- **E3. Instruments.** Jamais de PC, de ST-Link ni d'instrument relié à la
  terre en liaison **galvanique** avec la logique de la machine pendant qu'elle
  est branchée. Derrière la barrière de 7.3, l'ESP, sa CLI USB, l'analyseur
  logique et l'app sont autorisés machine branchée.
- **E4. Alimentation de l'ESP.** L'ESP est hors de la machine, sur un chargeur
  USB de marque ; il ne tire aucune alimentation de la machine ; pas de module
  secteur (HLK-PM01 ou autre). E4 ne vise que l'ESP : le côté machine des
  isolateurs est alimenté par la machine (7.3).
- **E5. À l'intérieur.** Barrières près de la carte ; câble côté très basse
  tension à double isolation, arrêt de traction, loin de la chaleur et de
  l'eau. Distances entre les deux côtés d'une barrière :
  - barrière **renforcée** (isolation non établie ou douteuse) : au moins
    8 mm, mesurés sur le montage (référence IEC 60335-1, article 29 ; valeurs
    normatives non vérifiées, 8 mm retenus par prudence) ;
  - barrière **de base** (isolation établie, seconde couche) : celles du
    boîtier choisi, que le montage ne doit pas réduire (aucune piste, aucun
    composant ni connecteur qui rapproche les deux côtés).
- **E6. Rebranchement.** On ne rebranche la machine que capots remis, sans
  aucune partie secteur accessible, câble sorti par son passage définitif, sur
  une prise protégée par un différentiel 30 mA. Tout changement côté machine se
  fait débranché. **Chaque ouverture**, en P2 et P3 comme en P1, applique 7.2 :
  vérification de décharge avant de toucher une carte, contrôles avant de
  refermer.

### 7.2 P1 : ouverture de diagnostic

**Avant de toucher une carte** : machine débranchée depuis au moins 10 min ;
mesurer au multimètre (calibre continu d'au moins 600 V) la tension aux bornes
du gros condensateur électrolytique et du condensateur X2 ; au-dessus de 5 V,
décharger par une résistance d'environ 10 kΩ 5 W tenue par une pince isolée.
Laisser refroidir le bloc de chauffe. Relever la classe (I ou II) sur la
plaque.

Photographier :

- les deux faces de chaque carte, les références des puces ;
- la nappe ou le connecteur entre les cartes (nombre de fils, sérigraphie) ;
- l'alimentation et les liaisons qui franchissent la fente (critères de E1) ;
- la commande des triacs ou relais et la détection de passage par zéro ;
- le contrôleur tactile et les électrodes des touches ;
- le rail logique de la façade (pour le signe de vie et l'alimentation côté
  machine des isolateurs) ;
- le chemin possible pour le câble vers l'extérieur.

Noter le type de vis (embout triangulaire possible chez Krups).

**Avant de refermer** : cosses de terre remises ; continuité de quelques
dixièmes d'ohm au plus entre la broche de terre de la fiche et le bloc de
chauffe et toute pièce métallique accessible ; aucun fil pincé ; câble ajouté
loin du bloc et des parties secteur.

### 7.3 Décisions à la sortie de P1

**Bus ou câblage :**

| Constat | Décision |
|---|---|
| Liaison série entre carte façade et carte puissance | **Approche 1, bus.** P2 = écoute seule. Si les trames portent tout l'état de la façade, `BusIO` en tire le `Panel`. Commande par trames **seulement si** (a) les trames injectées sont des **événements de touche**, au même niveau qu'un doigt, jamais des ordres d'actionneurs (pompe, chauffe, moulin), et une liste blanche est possible ; (b) l'ESP n'est **jamais en série** sur la liaison sans contournement matériel sûr par défaut : un commutateur normalement fermé reconnecte façade et carte de puissance dès que l'ESP cesse de le commander ; sa commande est **dynamique** (train d'impulsions entretenu par la tâche `MachineIO`, détecté côté machine par un monostable ou une pompe de charge), si bien qu'un signal figé, haut ou bas, reconnecte la façade : ESP planté, ou non alimenté (sortie haute par défaut de l'ISO7721). Sinon **variante 1b** : bus en lecture seule + touches câblées comme l'approche 2. |
| Pas de liaison série exploitable | **Approche 2, câblage.** PhotoMOS sur les 9 électrodes utiles (pas Vapeur), lecture des lignes de voyants. |

**Barrières :**

| Constat E1 | Barrière de chaque ligne |
|---|---|
| Isolation **établie** | Au moins de base : isolateur numérique (même en boîtier étroit), PhotoMOS basse capacité (AQY221N2S : 1 500 Vrms, sans classe d'isolation certifiée ; il ne compte que comme seconde couche derrière une alimentation isolée), optocoupleurs. |
| Isolation **non établie** ou doute | **Renforcée, certifiée, en boîtier large** (7.4), 8 mm mesurés sur le montage. Touches : PhotoMOS à isolation renforcée, avec condensateur série à calibrer en P2 (leur capacité au repos, 45 à 80 pF, simulerait sinon un doigt posé). Voyants : optocoupleurs à isolation renforcée, version à pas large. |

**Isolateur numérique, règles communes :**

- Côté machine (VCC2/GND2) **alimenté par le rail logique de la machine**,
  pris au plus près du bus (quelques mA). **Jamais** de VCC2 tiré de l'ESP (cela
  relierait les masses), jamais de convertisseur continu isolé non certifié
  renforcé.
- Pour une ligne ESP -> machine (UART TX), variante dont la sortie par défaut
  est **haute** (ISO7721, pas ISO7721F) : la ligne reste au repos si l'ESP
  n'est pas alimenté.
- En écoute seule, le canal ESP -> machine n'est **pas connecté** côté machine.
- L'analyseur logique écoute **côté ESP** de l'isolateur.

### 7.4 Achats

Nomenclature **chiffrée à la sortie de P1**. Si elle dépasse 20 EUR, Majid la
valide avant toute commande ; sinon on réduit le périmètre (moins de voyants
lus, 7.5) ou on groupe les achats chez un seul fournisseur. À titre
d'ordre de grandeur, 9 AQY221N2S coûtent à eux seuls environ 40 USD.

Composants selon les décisions de 7.3 :

- Bus : **ISO7721DWV** (SOIC-8 large, 8,5 mm, renforcé VDE/CSA) ou
  **ISO7721DW** (SOIC-16 large, 8 mm), soudé sur une carte d'adaptation qui
  garde au moins 8 mm entre les deux côtés (fente sous le boîtier si possible).
  L'ISO7721 a un canal dans chaque sens : pour écouter les deux sens d'une
  liaison bidirectionnelle, prendre un **ISO7720** (deux canaux dans le même
  sens, mêmes boîtiers DWV ou DW) ou deux ISO7721 (canal inverse non connecté
  côté machine).
  **Pas** d'ADuM1201 ni d'ISO7721 en boîtier D (SOIC-8 étroit) comme barrière
  unique en logique non isolée : isolation de base, 4 mm. **Aucun module du
  commerce**, sauf distances mesurées d'au moins 8 mm et sans convertisseur
  isolé embarqué.
- Câblage : 9 PhotoMOS (référence selon 7.3), optocoupleurs pour les voyants,
  un ou deux extenseurs I2C MCP23017 (7.5), condensateurs et résistances de la
  borne matérielle de G6, câble multibrins fin.
- Éventuellement : embout de vis.

Les PhotoMOS à forte capacité au repos (AQY212GS ~230 pF, TLP222A ~130 pF,
AQY212EH ~80 pF) sont exclus sans condensateur série : au repos, ils
simuleraient déjà un doigt posé.

### 7.5 Broches

- Approche 1 : 2 ou 3 broches (UART, éventuellement le signe de vie).
  Variante 1b : ces broches, plus les 9 sorties de l'approche 2 sur MCP23017,
  RESET et borne matérielle de G6 compris.
- Approche 2 : 9 sorties (4 recettes, 3 réglages, eau chaude, StartStop) et
  jusqu'à 21 entrées de voyants, soit 30 lignes : **deux MCP23017** (adresses
  0x20 et 0x21), ou une liste réduite et justifiée des voyants lus (ceux dont
  `MachineState` et `Guards` ont besoin). Voyants multiplexés : broches directes
  de l'ESP, échantillonnage synchronisé sur le balayage.
- **RESET du ou des MCP23017** relié à une GPIO de l'ESP avec une résistance
  de 10 kΩ vers la masse : l'extenseur reste en reset, toutes broches en
  haute impédance (PhotoMOS éteints), tant que le firmware ne le libère pas,
  donc pendant tout reset, plantage ou flash de l'ESP (le MCP23017 ne revient
  seul à ses valeurs par défaut qu'à sa propre mise sous tension).
- Commande des PhotoMOS **active haute** (sortie à 1 = LED allumée), pour que
  OLAT = 0 soit le repos. Au démarrage : libérer le RESET (le MCP repart avec
  IODIR tout en entrée et OLAT = 0), écrire OLAT à 0, puis IODIR, puis relire
  OLAT et IODIR avant tout appui.
- Réservées : IO8 (WS2812), IO9 (BOOT), IO12/13 (USB), SDA, SCL, RESET des
  MCP23017 (et INT si utilisé).
- À éviter pour les sorties et pour le RESET des MCP23017 : broches de
  strapping du C6 (**IO4, IO5, IO8, IO9, IO15**), IO6 (MTCK, rappel au niveau
  haut après reset), UART0 (IO16/17).
- Broches réellement disponibles : à recompter sur la sérigraphie de la carte
  utilisée.

## 8. Diagnostic et app compagnon

### 8.1 CLI série (dès P0)

Même style que le Halo. Premier jeu de commandes :

| Commande | Effet | Builds |
|---|---|---|
| `etat` | `Snapshot` et `Panel` lisibles | tous |
| `boisson <recette> [i v t]` | requête boisson, soumise aux `Guards` ; seuls les réglages actifs de la recette sont pris | tous |
| `machine on\|off` | requêtes réveil / extinction | tous |
| `consigne <reglage> <palier>` | comme un curseur | tous |
| `seq` | séquence en cours, dernière raison d'abandon | tous |
| `verrou [leve]` | état du verrou G7 ; levée manuelle | tous |
| `matter` | état Matter et Thread, identité, endpoints | produit, sim |
| `journal` | derniers événements | tous |
| `sim ...` | pilotage de `SimIO` : main humaine, alertes, tiroir, délais, lecture perdue | sim seulement |
| `appui <touche> [ms]` | appui brut pour le banc, **300 ms au plus, StartStop refusé** (passer par `boisson` ou `machine`), soumis à G1, G2, G6 et à une machine au repos | diag seulement |

### 8.2 Protocole JSON (P4)

Le firmware parle le **protocole v1 du Halo** ([PROTOCOLE-JSON.md](https://github.com/Djoko-cli/benq-screenbar-halo-matter/blob/main/docs/PROTOCOLE-JSON.md)) :

- ligne machine = octet RS (0x1E) + objet JSON compact + LF, 1024 octets au plus ;
- sessions `json 1` / `json 0` avec bail, rien de persistant ;
- enveloppe `v`, `t`, `n`, `ms`, `bloc` ; entiers seulement ; énumérations
  ASCII minuscules ;
- messages `hello` (blocs `base` et `identite`), `config`, `etat`, `reseau`,
  `hb`, `fin`, `reponse` ;
- commandes = lignes de la CLI préfixées `id=<n>` ;
- plus tard, même transport UDP sur Thread (port 5480, HMAC-SHA256, liste
  blanche de commandes à distance, dont `appui` et `verrou leve` exclus).

Ce qui est propre à la machine :

- `hello.identite.id.produit` = « Pont Coffee Crush », pour que l'app choisisse
  sa vue ;
- `caps` selon le build : `matter`, `thread`, `sim`, `bus` ou `cable`, `log`,
  puis `udp`, `cle` ;
- `etat` : blocs `machine` (`Snapshot`), `facade` (`Panel`), `consigne`,
  `sequence`, `verrou` ;
- événements `sequence` (étape, abandon, raison), `refus`, `rafale`, et en
  approche 1 `trame` (trames du bus, pour le banc).

On ne crée pas de bibliothèque commune aux deux projets maintenant ; les
modules `json_*` du Halo sont repris et adaptés en P4. Une bibliothèque
commune (firmware et Swift) se justifiera au troisième appareil.

## 9. Phases

| Phase | Contenu | Critère de sortie |
|---|---|---|
| **P0** sans ouvrir | Vidéo de la façade par Majid (questions de 2.2). `lib/coeur/` + `SimIO` + tests natifs. Build `esp32c6sim` dans Maison : rendu des curseurs (prise variable vs ventilateur, et non présentée comme lumière), niveaux reçus pour 1, 33, 34, 66, 67 et 100 %, scènes, Siri, « allume tout », annulation, réalignement au démarrage, capteurs fermés au démarrage, noms. | Règles `Panel` -> `Snapshot` et table des réglages par recette écrites avec des vecteurs tirés de la vidéo ; règle de levée de G7 fixée ; tests natifs verts ; représentation Maison validée par Majid. |
| **P1** diagnostic | Ouverture débranchée, décharge, photos, fermeture (7.2). | Décisions de 7.3 prises et consignées ; signe de vie choisi ; nomenclature chiffrée (7.4). |
| **P2** premier contact | Build `esp32c6diag`. Approche 1 : écoute du bus derrière l'isolateur, décodage. Approche 2 : câblage d'une touche (**Volume**, la moins risquée) et d'un voyant. Calibrage des durées et du retard de relâchement. Vérification que le doigt fonctionne toujours. | `Panel` réel conforme à la façade ; un appui injecté reconnu 20 fois sur 20 ; aucun appui fantôme en 1 h ; sorties au repos pendant le boot ; appui relâché à temps malgré `esp_restart()` et une `loop()` bloquée (mesuré à l'analyseur). |
| **P3** intégration | Câblage ou `BusIO` complet ; essais avec Majid, tasse en place, chaque boisson ; pannes provoquées : réservoir retiré, tiroir non vidé, touche effleurée pendant une séquence, reset de l'ESP en pleine séquence, coupure Thread, câble de lecture débranché ; durée d'appui mesurée à l'analyseur pendant une séquence `boisson` avec une session CASE ouverte depuis Maison (build produit). | Chaque garde-fou de la section 6 observé au moins une fois ; mise en service dans Maison. |
| **P4** app | Mode JSON (8.2), transport USB puis UDP. | L'app compagnon lit `hello` et `etat`. |

## 10. Essais

- **Tests natifs** (env PlatformIO `native`, Unity), sur `lib/coeur/` :
  - traduction `Panel` -> `Snapshot` (vecteurs P0), dont « tout noir sans signe
    de vie = `inconnu` » et la mémoire des alertes clignotantes ;
  - chaque garde-fou G1-G8 et G10 ;
  - séquences complètes contre `SimIO` : nominale pour chaque boisson (réglages
    actifs seulement), réveil, extinction (dont inactivité proche de 8 min),
    main humaine à chaque étape, alerte à chaque étape, lecture perdue, délais,
    rafale et annulation avant lancement, verrou G7 (pose, persistance, levée,
    extinction avant passage humain), tour d'Intensité par `moulu`, écart
    Espresso -> Intensité, exception d'arrêt de 5.3.
- **Banc Maison** (P0, build `esp32c6sim`) : critères de P0 ; redémarrage
  pendant une séquence simulée (tuiles réalignées, rien ne repart, verrou
  conservé) ; réabonnement après redémarrage.
- **Banc machine** (P2, P3) : critères de la section 9, toujours avec Majid
  présent, tasse en place, vapeur jamais concernée, règles E1-E6 appliquées.

## 11. Risques et questions ouvertes

| Risque | Parade |
|---|---|
| Logique non isolée | Règles E1-E6, barrières renforcées partout (7.3). |
| Pas de bus exploitable | Approche 2, prévue dès le départ. |
| Voyants multiplexés ou pilotés en PWM, difficiles à lire | Échantillonnage synchronisé ; au pire, lecture optique interne ou externe par phototransistors. |
| Barrière renforcée trop capacitive pour les touches | Condensateur série calibré en P2 ; à défaut, approche 1 avec commande par trames si P2 a montré qu'elle respecte 7.3 ; sinon optocoupleur à transistor en travers de la touche (piste non vérifiée). Si rien ne marche en logique non isolée, la commande des touches est suspendue et le produit se limite à la lecture d'état : décision à reprendre avec Majid. |
| Contrôleur tactile qui recalibre sa référence | Appuis courts ; vérification « aucun appui fantôme en 1 h » en P2. |
| Rendu des curseurs dans Maison peu lisible, ou présenté comme lumière | Choix au banc P0 entre prise variable et ventilateur ; repli : option B (recettes figées). |
| Eau chaude sans récipient sous la buse | Écart assumé (6.1) ; restriction d'accès (4.3). |
| Machine refusant une boisson hors de toute alerte connue | État `inconnu` -> refus ; journal pour comprendre. |
| Nomenclature au-delà du budget | Validation par Majid ou périmètre réduit (7.4). |
| Garantie et homologation perdues | Décision de Majid, prise en connaissance de cause. |

## 12. Structure prévue du dépôt

```
platformio.ini          envs (backend de MachineIO choisi à la compilation) :
                          esp32c6thread  produit : BusIO ou WiredIO ; ni SimIO, ni appui, ni sim
                          esp32c6sim     Matter + SimIO, banc Maison de P0, jamais relié à la machine
                          esp32c6diag    MachineIO réel + appui, sans Matter, banc P2
                          native         tests de lib/coeur/ sur l'hôte
lib/coeur/              Panel, MachineState, Guards, Sequencer, SimIO (C++ pur)
src/                    main, matter_ui, cli, io_bus ou io_cable, status_led
test/test_coeur/        tests natifs Unity
docs/                   conception, recherche, puis protocole et câblage
tools/                  git_rev.py (repris du Halo)
```

## 13. Références

- [RECHERCHE-2026-09-24.md](RECHERCHE-2026-09-24.md) : synthèse contre-vérifiée
  et toutes les sources.
- Notice Krups SA403 (IFU 8020012982) :
  https://dam.groupeseb.com/m/71ab942ba0ce1c41/original/8020012982-IFU-pdf.pdf
- Protocole JSON du Halo :
  https://github.com/Djoko-cli/benq-screenbar-halo-matter/blob/main/docs/PROTOCOLE-JSON.md
- Bibliothèque Matter Arduino 3.3.12 :
  https://github.com/espressif/arduino-esp32/tree/3.3.12/libraries/Matter/src/MatterEndpoints
- TI ISO772x (boîtiers D, DW, DWV et certifications) :
  https://www.ti.com/product/ISO7721
- Microchip MCP23017 (RESET, POR) :
  https://www.microchip.com/en-us/product/mcp23017
- Espressif ESP32-C6, fiche technique (broches de strapping, état après reset) :
  https://documentation.espressif.com/esp32-c6_datasheet_en.pdf
