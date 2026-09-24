> **Note du 2026-09-24.** Synthese produite par un workflow de recherche (4 axes,
> chacun contre-verifie par un agent sceptique). Elle a ete redigee AVANT que
> Majid fixe ses contraintes : il accepte d'ouvrir et de souder, possede
> multimetre et analyseur logique, et accepte ~20 EUR d'achats. Le classement
> de la section 2 (qui privilegie l'exterieur) est donc a relire a la lumiere
> de ces choix ; les faits, eux, restent valables. La recommandation Maison de
> la section 3 et les regles U1, U2 et U7 de la section 4 ont ete tranchees
> autrement : voir CONCEPTION-2026-09-25.md, section 6.1 (ecarts assumes).
> Plusieurs faits sont aussi corriges par la conception : l'AQY221N2S n'a
> aucune classe d'isolation certifiee ; l'echo Matter se reconnait a la tache
> appelante, pas a un drapeau ; IO2 n'est pas une broche de strapping sur le
> C6 ; pas d'OTA avec huge_app sur 4 Mo. En cas de desaccord, la conception
> prevaut. Notice officielle : 8020012982 (lien en fin de document).

# Synthèse critique : Krups SA403, ESP32-C6, Matter sur Thread et Apple Maison (phase de conception)

## 0. En bref

- **La machine est identifiée sans ambiguïté.** C'est une Krups Coffee Crush Experience, référence SA403BE0 en France et en Belgique. Elle a 10 touches tactiles. Le « 5e format » cité par Majid n'est pas une touche : c'est le mode café moulu, 4e position de la touche Intensité.
- **Tout l'intérieur est inconnu.** Il n'existe aucun démontage public ni projet de domotisation de la gamme Coffee Crush. Je l'ai revérifié le 24/09/2026.
- **Une seule voie respecte à la fois « pas d'ouverture », « pas de soudure » et la garantie.** C'est de l'actionnement externe de la façade et de la lecture optique externe des voyants. Rien ne prouve encore qu'un faux doigt électrique déclenche les touches. Un essai gratuit de 10 minutes suffit à trancher.
- **Côté Apple Maison.** Matter n'a aucun type « machine à café », et Maison n'affiche pas Mode Select. Il faut donc passer par des prises On/Off momentanées et des capteurs. Je recommande un modèle à recettes figées, plutôt que le modèle « réglages en ventilateurs » proposé par le chercheur.
- **Sécurité.**
  - Aucune liaison électrique avec l'intérieur de la machine.
  - L'ESP32 est placé dehors et alimenté par un chargeur USB séparé.
  - La vapeur n'est jamais pilotable à distance, l'eau chaude ne l'est pas par défaut.
  - La télécommande doit être autorisée par un geste fait sur place (« armement local »).
  - Lire l'état de la machine est quasi obligatoire, parce que START/STOP a quatre rôles : allumer, éteindre, lancer et arrêter.
- **À annoncer à Majid.** Le tiroir est à dose unique et se vide à la main après chaque café. Il faut donc un passage humain par tasse.

---

## 1. Identité de la machine

### Sûr (source primaire lue et confirmée par un vérificateur)

**Identité et dates**
- « SA403 » désigne la famille Krups **Coffee Crush Experience**.
- Références commerciales :
  - SA403BE0 pour la France et la Belgique (CMMF 8010001480, EAN 3016661181603) ;
  - SA403BCH pour la Suisse ;
  - SA403BM0 pour Hong Kong ;
  - « SA403B » chez Darty.
- La notice officielle complète porte en couverture « SA403 User Manual COFFEE CRUSH ».
- Ce n'est ni une EA8xxx/EA9xxx, ni une Sensation, Intuition ou Evidence. Rien de ce qu'on sait sur ces plateformes ne s'applique.
- Sortie au 1er trimestre 2026 : la fiche SEB est datée du 11/02/2026. Fabriquée en Chine.
- Garantie 2 ans et pièces disponibles 15 ans. La machine est donc presque certainement encore sous garantie.

**Électricité et gabarit**
- 220-240 V, 50-60 Hz, 1150-1370 W, **cordon fixe**, pompe 15 bars.
- 150 × 360 × 295 mm, 4 kg, réservoir de 1,8 L, trémie de 150 g.
- Veille à 0,25 W après 8 min. La consommation en « mode arrêt » est notée NA. Aucun interrupteur général n'est documenté.

**Façade**
- Il y a **10 touches** : Espresso, Lungo, Café filtre, Cold brew, Intensité, Volume (S/M/L), Température, Eau chaude, Vapeur et START/STOP.
- Le mode café moulu n'est pas une touche. On l'atteint en appuyant plusieurs fois sur Intensité. La fiche SEB compte 5 « boissons au café », ce qui explique le « 5 » de Majid.
- Les indicateurs sont placés **au-dessus** des boutons ronds, pas dessus :
  - 3 grains et l'icône moulu au-dessus d'Intensité ;
  - S M L au-dessus de Volume ;
  - 3 tirets au-dessus de Température.
- Un anneau orange entoure START/STOP.
- Les alertes sont rouges : tiroir, eau, RINSE, CALC. La figure de la notice ne montre aucune zone alphanumérique.
- La façade est bien tactile. Un test tiers (Vanden Borre) confirme que les touches répondent à un « léger effleurement ». Krups écrit seulement « panneau de commande intuitif », ce que j'ai relu le 24/09.

**START/STOP**
- Un appui allume la machine, un appui de 2 s l'éteint.
- La touche lance aussi une boisson et l'arrête en cours de route. Elle démarre et arrête la vapeur.
- La machine s'éteint seule au bout de 8 min sans action.
- Après une coupure secteur, il faut appuyer sur START/STOP pour la rallumer. **Une prise connectée seule ne peut donc pas l'allumer.**

**Fin des boissons**
- Le café et l'eau chaude s'arrêtent seuls.
- **La vapeur ne s'arrête pas seule** : il faut un nouvel appui sur START/STOP.
- Le café filtre et le cold brew prennent « quelques minutes ».

**Rinçage, détartrage et blocages**
- Rinçage : Grains + Espresso en même temps, puis START/STOP (section 9 de la notice). La section 4 (première utilisation) dit au contraire que le rinçage « démarre et se termine automatiquement ». La notice se contredit.
- Détartrage : Grains + Lungo maintenus 3 s, puis START/STOP.
- L'alerte CALC apparaît à 200 cycles. À 230 cycles, la machine refuse de préparer une boisson et affiche CALC, la tasse Lungo et le grain. C'est documenté dans la notice SA403 elle-même.
- Surpression : les icônes tiroir, eau, CALC et l'anneau START/STOP s'allument ensemble.

**Contraintes mécaniques**
- Le tiroir contient une seule dose. L'alerte correspondante dit : « le café moulu de la dernière préparation reste dans le tiroir ».
- La mouture se règle à la molette (5 crans), uniquement pendant le broyage. Elle reste donc manuelle.
- En mode café moulu, on verse le café dans le tiroir. Si l'on tombe sur ce mode par erreur, l'eau passe sur un tiroir vide ou sur du marc.

**Sécurité selon Krups** (livret de sécurité générique pour les expressos Krups)
- « N'ouvrez jamais l'appareil… danger de mort ».
- Toute ouverture non autorisée annule la garantie.
- Toute « transformation ou modification… est interdite » (question d'homologation).
- Le livret demande aussi de débrancher l'appareil s'il reste longtemps sans surveillance, et en cas d'orage.

**Documentation disponible**
- La notice complète 8020012982 (36,9 Mo, 799 pages) est lisible et a été lue (lien en fin de document ; section française aux pages 46 à 62).
- J'y ai relu la section française : aucune mention de mémorisation des réglages ni de valeurs par défaut.

### Probable (non prouvé)

- **Classe I (prise avec terre).** C'est ce qu'exige le livret, mais ce livret est générique. À confirmer sur la plaque signalétique.
- **Des icônes rétroéclairées par LED derrière une façade opaque, plutôt qu'un écran TFT.** La figure de la notice et plusieurs tests vont dans ce sens. Konbini parle toutefois d'un écran « aux airs de liseuse », et un résumé de moteur de recherche évoque un « écran tactile couleur » sans que je l'aie trouvé dans une source lue.
- **Une détection capacitive.** Le caractère tactile est confirmé, mais on ne sait pas si c'est de la capacité propre (une électrode par touche) ou mutuelle (grille de lignes émettrices et réceptrices).
- **Deux cartes** (façade et puissance) : simple inférence.
- **Machine prête environ 18 s après l'allumage** : test Coffee Spirit, source secondaire.

### Inconnu

- La matière et l'épaisseur de la façade, et le type de détection (capacité propre ou mutuelle).
- Le contrôleur tactile, le nombre de cartes, l'existence d'un bus et les niveaux logiques.
- **Si l'alimentation logique est isolée du secteur ou non.**
- Le type de vis. La révision exacte : des suffixes /S6A et /VSA apparaissent chez les vendeurs de pièces.
- Plusieurs comportements :
  - l'ordre du cycle Intensité, et si Volume et Température bouclent ;
  - si le choix d'une recette remet les réglages à des valeurs par défaut, et si les réglages sont mémorisés ;
  - si une autre touche que START/STOP réveille la machine, et si une recette est présélectionnée au réveil ;
  - si la machine bloque tant que le tiroir n'a pas été vidé ;
  - si la vapeur s'arrête seule au bout d'un certain temps.

---

## 2. Options d'interfaçage, classées

Chaque option est évaluée sur 7 critères : faisabilité, fiabilité, matériel, soudure, isolation, réversibilité, retour d'état.

### 2.1 Sans ouverture

**A1. Faux doigt électrique externe.** On colle une pastille conductrice sur la touche, et un interrupteur la relie à la masse de l'ESP32. Cette masse est couplée à la terre par le chargeur USB.

- **Faisabilité : non démontrée. C'est l'inconnue n°1 du projet.**
  - Physique (note Infineon AN85951) : la capacité ajoutée par la pastille vaut CF = ε0·εr·A/d. Quand l'interrupteur est ouvert, la pastille reste reliée à la masse par Cx, la capacité parasite de l'interrupteur et du fil. La variation vue par la machine vaut ΔC = CF²/(CF+Cx).

    | Pastille Ø 10 mm | CF | ΔC avec Cx = 10 pF | ΔC avec Cx = 1 pF |
    |---|---|---|---|
    | Verre de 2 mm | ≈ 2,4 pF | 0,46 pF | 1,7 pF |
    | PMMA de 3 mm | ≈ 0,7 pF | 0,05 pF | 0,29 pF |

  - Les boutons ronds font environ 15-20 mm à vue sur la figure de la notice. Une pastille de cette taille multiplierait ΔC par plusieurs fois (calcul refait ici, inféré). Le seuil de détection du contrôleur est inconnu.
  - Si la détection est mutuelle, une pastille flottante peut produire un signal inverse (« anti-touch »).
  - Précédents :
    - Timberman (Hackaday) : échec sans référence à la masse, il fallait toucher quelque chose de la main.
    - SwitchBot avec ruban relié au pôle négatif de la pile : « works really well », mais c'est un appui mécanique.
    - Le brevet Pegg exige un commutateur « with low internal capacitance ».
- **Deux commutations possibles** :
  - (a) GPIO directe (sortie à 0 ou en haute impédance) avec un fil très court : zéro achat, zéro soudure, mais Cx vaut alors la capacité de la broche plus celle du fil.
  - (b) PhotoMOS AQY221N2S (1,0/1,5 pF, boîtier SOP4) collé contre la pastille : achat et soudure CMS.
  - **AQY212GS (≈ 230 pF), TLP222A (130 pF) et AQY212EH (≈ 80 pF) sont exclus.** Au repos, ils se comportent déjà comme un doigt posé en permanence.
- **Fiabilité : inconnue.** Risques identifiés :
  - le contrôleur recalibre sa référence, ce qui peut fausser un appui fait pendant le démarrage ou effacer un appui trop long ;
  - une touche voisine peut se déclencher toute seule ;
  - de l'eau ou de la vapeur peut relier deux pastilles ;
  - le chargeur peut injecter du bruit 50 Hz (inféré).
- **Matériel** : aluminium ou cuivre adhésif et du fil. En option, AQY221N2S ou film ITO (conducteur transparent), à acheter.
- **Soudure** : aucune avec (a), oui avec (b).
- **Isolation : totale.** La façade est justement la barrière prévue pour le doigt.
- **Réversible** : oui, à part les traces de colle.
- **Retour d'état : aucun.** L'ESP32-C6 n'a pas de capteur tactile : il ne voit même pas les appuis faits à la main.
- **Esthétique** : les pastilles sur les boutons ronds ne masquent pas les indicateurs. En revanche, une pastille sur START/STOP masque l'anneau orange, qui est un indicateur d'état.

**A2. Doigt mécanique.** Un servo ou un solénoïde appuie avec un embout conducteur relié à la masse de l'ESP.

- **Faisabilité : bonne en principe.** C'est un vrai appui, et l'embout s'éloigne au repos, donc aucun couplage permanent.
- **Fiabilité** : bonne, si la fixation tient.
- **Limites** : encombrant et visible. Réaliste pour START/STOP et 1 ou 2 recettes, pas pour 10 touches.
- **Matériel** : servos ou solénoïdes et un support, donc un achat probable. Le Fingerbot Touch ne parle que Bluetooth (pas de Matter), plafonne l'appui à 10 s, et sa page ne mentionne pas d'embout conducteur.
- **Soudure** : non (connecteurs de servo). **Isolation** : totale. **Réversible** : oui. **Retour d'état** : aucun.

**A3. Lecture optique externe.** On colle des phototransistors ou des photorésistances sur les voyants, masqués de la lumière ambiante.

- **Faisabilité : bonne.** Le montage externe est décrit par MakeUseOf. Attention, le lave-linge d'inspectmygadgets est un montage *interne*.
- **Fiabilité** : bonne si le masquage est soigné. Il faut filtrer le PWM et le multiplexage, et reconnaître les états fixes, clignotants ou en séquence, ainsi que les combinaisons d'alertes.
- **Matériel** : capteurs et résistances, ou modules à comparateur.
- **Budget de broches** : l'ADC n'existe que sur GPIO0 à GPIO6, dont GPIO4 et 5 sont des broches de démarrage (strapping).
- **Soudure** : non, avec des modules et des fils Dupont. C'est acceptable ici parce que tout est du côté très basse tension de l'ESP.
- **Isolation** : totale. **Réversible** : oui.
- **Retour d'état : c'est LA source d'état.** Elle donne :
  - machine allumée ou prête ;
  - recette sélectionnée ;
  - niveaux : si le bouclage des réglages est confirmé, un capteur sur le 3e niveau de chaque réglage suffit (inféré) ;
  - alertes eau, tiroir, RINSE, CALC ;
  - blocage à 230 cycles et surpression ;
  - rinçage ou détartrage en cours.

**A4. Mesure de consommation** par une prise connectée.

- **Ce qu'elle apporte** : elle distingue la veille (0,25 W), la chauffe (> 1 kW) et un cycle en cours. En complément de A3, elle confirme « machine allumée » et « boisson finie ».
- **Ce qu'elle ne fait pas** : elle ne peut pas allumer la machine.
- **Intégration** : un ESP32-C6 ne lit pas simplement une prise Matter d'une autre marque. Le traitement des données d'énergie par Maison en 2026 n'est pas vérifié. Un tore de mesure interne obligerait à séparer les conducteurs du cordon fixe : c'est invasif, donc exclu.
- **Soudure** : non. **Isolation** : totale (produit certifié). **Réversible** : oui. **Retour d'état** : partiel.

### 2.2 Avec ouverture, sans soudure

**B1. Ouverture de diagnostic seulement**, machine débranchée : photos des cartes, marquages des puces, nappe, topologie de l'alimentation.

- Elle ne commande rien et ne lit rien. Mais c'est l'information qui débloque les options C et D.
- **Coût** :
  - perte de la garantie constructeur ;
  - « modification interdite » selon le livret ;
  - un argument de refus pour le vendeur en garantie légale ;
  - peut-être des embouts de sécurité à acheter : Krups a déjà utilisé des vis à tête triangulaire (sur une KM7000).

**B2. Raccordement sans fer à souder** : faisceau serti intercalé sur un connecteur existant, ou pinces de test.

- Cela suppose un connecteur standard.
- Toute liaison vers une masse potentiellement au secteur exige une isolation renforcée et un câblage fixe. Les pinces, les fils Dupont et les plaques d'essai sont interdits. Les modules optocoupleurs génériques du commerce ne garantissent pas leurs distances d'isolement.
- **Conclusion** : sans soudure, il n'existe aucune option de commande sûre après ouverture, sauf si l'on prouve que la carte de façade est isolée du secteur.

### 2.3 Avec soudure (après ouverture)

**C1. Injection sur les électrodes.** On relie l'électrode de la touche à la masse de la carte par un commutateur.

- **Fiabilité** : très bonne en capacité propre, comme dans les exemples publiés (déshumidificateur avec un PN2222, sécheur de filament avec un 4N35). En détection mutuelle, mettre à la masse une ligne partagée agirait sur plusieurs touches à la fois.
- **Isolation : il faut arbitrer entre isolation et capacité.**
  - L'AQY221N2S a 1 pF mais seulement 1500 V : c'est une isolation de base.
  - Les AQY21xEH ont une isolation renforcée de 5 kV, mais une capacité de 45 à 80 pF au repos. Il faut alors un condensateur série de quelques pF, qui réduit la sensibilité, et vérifier que cela reste dans la plage du contrôleur.
  - Piste inférée, non vérifiée : un optocoupleur à transistor à isolation renforcée, câblé comme sur le sécheur de filament (sortie du transistor directement en travers de la touche). Sa capacité de sortie reste inconnue.
- **Placement** : les commutateurs à l'intérieur, près de la carte. Le câble qui traverse le boîtier doit être du côté très basse tension, à double isolation, arrimé contre l'arrachement et loin de la chaleur et de l'eau.
- **Matériel** : achats. **Soudure** : oui. **Réversible** : oui, si la soudure est propre. **Retour d'état** : aucun, à combiner avec A3 ou C3.

**C2. Injection sur les sorties d'un contrôleur tactile dédié**, s'il en existe un. Ce serait une injection numérique propre, mais on ne sait pas si cette puce existe.

**C3. Lecture interne des lignes de LED.** C'est plus complet que A3, mais les LED sont probablement multiplexées (résistances série d'environ 10 kΩ, isolation nécessaire). Ne vaut la peine que si la machine est déjà ouverte.

**C4. Alimenter l'ESP32 par la machine : à proscrire.**
- En Thread (rôle MED, radio toujours à l'écoute), l'ESP32-C6 consomme 0,3 à 0,4 W en continu, avec des pointes jusqu'à 305 mA. C'est plus que toute la veille de la machine (0,25 W).
- L'ESP hériterait du potentiel du secteur.
- Sur une Gaggia, l'ESP alimenté par la carte des boutons « wouldn't boot ».

### 2.4 Interception du bus interne (« MITM »)

**D.** L'ESP s'intercale sur la liaison série entre la carte de façade et la carte de puissance, comme dans le projet Philips 2200/3200.

- **Ce qu'on y gagne** : commandes et état exacts, sans rien sur la façade.
- **Ce qu'il faut** :
  - que ce bus existe, ce qui est inconnu ;
  - ouvrir, et souder ou sertir ;
  - une carte d'isolation (De'Longhi utilise même des tensions négatives sur ce lien) ;
  - un analyseur logique, que Majid n'a pas déclaré. Un ESP isolé peut servir de renifleur ;
  - une rétro-ingénierie sans aucune documentation, avec des révisions matérielles différentes.
- **Risque** : un bus interne expose aussi des commandes destructrices. Le README Jura annonce par exemple un effacement d'EEPROM, jamais testé.
- **Effort** : des semaines à des mois.

### Tableau récapitulatif

| Option | Faisabilité | Fiabilité | Soudure | Achat | Isolation | Réversible | État |
|---|---|---|---|---|---|---|---|
| A1 faux doigt externe | À tester | Inconnue | Non (a) / oui (b) | Non (a) / oui (b) | Totale | Oui | Non |
| A2 doigt mécanique | Bonne | Bonne | Non | Oui | Totale | Oui | Non |
| A3 lecture optique | Bonne | Bonne | Non | Probable | Totale | Oui | **Oui** |
| A4 consommation | Bonne | Bonne | Non | Oui (prise) | Totale | Oui | Partiel |
| B ouverture sans soudure | Diagnostic seulement | — | Non | Embouts ? | À établir | — | — |
| C1 injection électrodes | Probable | Très bonne | Oui | Oui | Arbitrage | Moyen | Non |
| C3 lecture LED interne | Probable | Très bonne | Oui | Oui | Requise | Moyen | Oui |
| D bus interne | Inconnue | Excellente si OK | Oui | Oui | Requise | Moyen | Exact |

### Classement, pour les contraintes connues

1. **A3 + A1**, si l'essai gratuit est concluant.
2. **A3 + A2**, limité à START/STOP et 1 ou 2 recettes.
3. **B1 puis C1 + A3.** Ouverture assumée, de préférence après la fin de la garantie.
4. **D**, en projet de recherche seulement.

A4 est un complément facultatif dans tous les cas.

---

## 3. Représentation Matter et Apple Maison

### Limites vérifiées

- **Aucun type « machine à café » dans Matter 1.3 à 1.7.** J'ai listé les fichiers `data_model/*/device_types` du SDK. Les seuls types électroménager sont réfrigérateur, cave, climatiseur, lave-vaisselle, lave-linge, sèche-linge, four, micro-ondes, plaque, hotte et robot aspirateur.
- **Mode Select existe (0x0027) mais Maison ne l'affiche pas.**
  - Réponse d'un ingénieur Apple en 2024 : la prise en charge Matter de HomeKit est « fairly narrow ».
  - Le tableau matter.js marque Mode Select « - » pour Apple (colonne datée d'iOS 17.1).
  - Le code de home-assistant-matter-hub (HAMH) note que les contrôleurs ne savent pas l'afficher.
  - Aucun signe de changement dans iOS 26 ou 27, mais aucun test sur iOS 27 non plus.
- **Types reconnus par Maison** selon le guide darwin.md du SDK (tableau « non exhaustif, peut être obsolète ») :
  - On/Off Plug-in Unit 0x010A, Dimmable Plug-in 0x010B ;
  - Generic Switch, en bouton momentané uniquement ;
  - capteurs Contact 0x0015, Occupancy 0x0107 et Light ;
  - Fan 0x002B, Bridges ;
  - et d'autres.

  La page Apple 102135 du 7 mai 2026 cite climatiseurs, ponts, lumières, serrures, prises, interrupteurs, thermostats, stores et capteurs.
- **iOS 27 est sorti le 14/09/2026.** Il apporte Thread 1.4 et l'onglet Énergie. Selon Matter Alpha (bêta 1), le gros électroménager n'y est pas pris en charge. De toute façon, aucun type café n'existe.
- **Notifications** : Apple les réserve à « certains accessoires comme les serrures et les capteurs ». Pour recevoir des alertes, il faut donc des endpoints capteurs.
- **Generic Switch** fonctionne uniquement de l'appareil vers Maison. On ne peut pas l'utiliser pour commander la machine.
- **Bibliothèque Arduino 3.3.12** : 21 classes d'endpoint. Il n'y a ni Mode Select, ni bridge.
  - Un endpoint esp-matter brut reste possible, mais coûteux.
  - Le Kconfig d'esp-matter fixe par défaut le nombre d'endpoints Mode Select à 0, et le lib-builder ne le change pas. Le serveur Mode Select précompilé pourrait donc ne rien accepter.
- **Limite d'endpoints** : 32 sur le C6, endpoint racine compris, soit **31 endpoints applicatifs** (defconfig du lib-builder). Le sdkconfig réellement embarqué n'a pas été lu. Précision : `MAX_DEVICE_TYPE_COUNT` compte les types par endpoint, pas les endpoints.
- **Noms** :
  - Maison nomme les endpoints d'après leur type (esp-matter #917). Il faudra renommer à la main.
  - Un bridge (endpoint agrégateur, un nœud par commande, `NodeLabel`) est la méthode connue pour obtenir des noms propres (#914). Il demande du code esp-matter brut.
  - L'option « tuiles séparées » n'est pas vérifiable sur une documentation Apple récente.
- **Accès** :
  - Maison ne demande aucune confirmation pour une prise. Le déverrouillage de l'appareil n'est exigé que pour les accessoires de sécurité (page 105027).
  - On peut retirer à un membre du domicile le droit de « contrôler les accessoires à distance » (page 102386).

### Recommandation : « recettes + état »

Je m'écarte ici du chercheur, qui recommandait des réglages exposés en ventilateurs à 3 paliers. Ma proposition :

- **1 prise (MatterOnOffPlugin) « Machine ».**
  - On : réveille la machine, seulement si la lecture d'état confirme qu'elle est éteinte.
  - Off : appui de 2 s, seulement si la machine est allumée et hors cycle.
  - Sinon, le callback refuse la commande et renvoie l'état réel.
- **3 ou 4 prises momentanées « recettes »** (par exemple Espresso, Lungo, Filtre, Cold brew). Intensité, taille et température sont figées dans le firmware.
  - La prise reste sur On pendant la préparation, détectée optiquement, puis revient à Off.
  - **Un Off envoyé par Maison est ignoré** : ce n'est pas un Stop.
- **Capteurs Contact ou Occupancy** : « Café en cours / prêt », « Réservoir », « Tiroir à vider », « Entretien » (RINSE, CALC, blocage), et « Télécommande armée ». Ce dernier est en lecture seule : on ne peut pas armer depuis Maison.
- **Rien d'autre n'est exposé** : ni vapeur, ni eau chaude, ni rinçage, ni détartrage, ni réglages bruts.

**Soit 8 à 10 endpoints, tous en classes Arduino natives.** Les raisons de ce choix :
- chaque commande est une macro complète, lancée depuis un état connu (exigence de l'axe sécurité) ;
- il n'y a pas d'ordre d'actions à gérer dans les scènes ;
- on ne dépend pas du rendu non vérifié des ventilateurs ;
- l'exposition aux commandes groupées (« allume tout ») est minimale ;
- le modèle colle à la réalité d'une tasse par passage humain.

### Alternatives

- **A (chercheur)** : Machine, 6 boissons et 3 réglages en MatterFan.
  - La classe Arduino n'active pas la fonction multi-vitesses. L'affichage dans Maison (probablement un curseur en %) n'est pas vérifié.
  - « Éteins les ventilateurs » agirait sur les réglages.
  - Il y a 10 à 12 tuiles à renommer.
- **B** : 16 prises utilisées en boutons radio. Les niveaux sont exacts, mais l'exposition aux commandes groupées est maximale et chaque Off automatique rappelle le callback.
- **Bridge** : noms propres par endpoint, mais code esp-matter brut. À prototyper à part.
- **D Mode Select** : invisible dans Maison, et bloqué par la configuration précompilée. Ne servirait qu'avec un second contrôleur, comme Home Assistant.
- **Rôle Thread** : on garde le rôle MED du projet ScreenBar. Comme le nœud est sur secteur, un rôle routeur (FTD) est envisageable (inféré, non vérifié dans la bibliothèque Arduino).

### Pièges du firmware vérifiés dans le code

1. **L'état On/Off est persistant.** L'attribut est `ATTRIBUTE_FLAG_NONVOLATILE`, relu depuis la NVS à la création de l'endpoint, et il écrase l'`initialState` passé à `begin()`. De plus, `setOnOff(false)` sort immédiatement si `onOffState == false`.
   - Conséquence : après une coupure pendant une préparation, Maison afficherait la boisson sur On. La restauration ne déclenche pas de callback, donc aucune boisson ne part.
   - Correctif : au démarrage, lire `getAttributeVal()` puis forcer `updateAttributeVal(false)`, avec un drapeau de garde.
2. **`setOnOff()` rappelle le callback `onChange`**, depuis la boucle principale et sous le verrou Matter (CHIP). Le firmware doit distinguer un Off qu'il a lui-même généré d'un Off venant de Maison.
3. **L'exemple officiel MatterOnOffPlugin restaure le dernier état** via Preferences. Ne pas le reprendre.
4. **Le callback s'exécute dans la tâche Matter, avant la mise à jour de l'attribut.** Il ne doit rien bloquer. La séquence d'appuis se déroule dans `loop()` ou dans une tâche dédiée.
5. **Commandes en rafale** (scène ou « allume tout ») : une seule recette par fenêtre de temps, et toute rafale est rejetée. Utiliser le type Plug-in Unit, jamais Light. Vérifier le réglage « Afficher comme » de Maison (source communautaire seulement).
6. **Tester l'appairage réel sur les concentrateurs** en iOS/tvOS 27 avant de figer la représentation. On peut le faire dès maintenant, sans la machine.

---

## 4. Sécurité électrique et d'usage : règles non négociables

### Électrique

- **E1. Considérer toute masse interne comme au potentiel du secteur** tant que la topologie de l'alimentation n'a pas été identifiée à l'œil.
  - Transformateur ou flyback, optocoupleur de retour et fente d'isolement : alimentation isolée.
  - Condensateur X2 en chuteur, circuit LNK ou VIPer sans transformateur, triacs commandés sans optotriac : alimentation non isolée.
  - Au multimètre, une lecture « OL » **ne prouve pas** l'isolation. Une lecture de quelques centaines de kΩ à quelques MΩ indique au contraire une alimentation non isolée (résistance de décharge d'un X2).
  - Les fiches françaises et belges se branchent dans les deux sens : un neutre peut se retrouver à la phase.
- **E2. Aucune liaison électrique entre l'ESP32 et l'intérieur** sans barrière à isolation renforcée. Ne jamais « relier les masses ». Ni fils Dupont, ni plaque d'essai, ni pinces du côté machine.
- **E3. Ne jamais brancher un PC en USB, le ST-Link ou un oscilloscope relié à la terre** sur un montage relié à l'intérieur quand la machine est branchée. Aucune mesure sous tension. N'ouvrir que machine débranchée, et après un temps de décharge.
- **E4. ESP32 hors de la machine**, dans son propre boîtier, alimenté par un chargeur USB de marque (classe II).
  - Loin de la buse, de la zone tasse et du dessus (vapeur). Pas dans un meuble.
  - Aucune alimentation prise sur la machine.
  - Pas de module HLK-PM01 dans ce projet : c'est un choix de conception (câblage 230 V, 60 °C maximum près d'un bloc chauffant de 1,3 kW).
- **E5. En cas d'ouverture** :
  - commutateurs d'isolation à l'intérieur, câble traversant côté très basse tension, double isolation, arrêt de traction, aucun chemin d'eau créé ;
  - distances d'isolement d'au moins 6 à 8 mm, comme marge prudente. La référence normative est l'IEC 60335-1, article 29 ; les valeurs pour 250 V n'ont pas été vérifiées.
- **E6. Ouvrir** fait perdre la garantie constructeur et l'homologation, et donne au vendeur un argument de refus en garantie légale. C'est à Majid de décider.

### Usage

- **U1. Jamais la vapeur à distance**, puisqu'elle ne s'arrête pas seule. L'eau chaude n'est pas exposée par défaut (90 °C, buse orientable, risque de brûlure).
- **U2. Jamais deux touches actionnées en même temps**, et jamais Grains avec Espresso ou Lungo.
  - Considérer que Grains + Espresso peut lancer le rinçage directement (contradiction de la notice).
  - Mieux vaut l'empêcher par le matériel : ne pas câbler Vapeur ni Eau chaude, et limiter la durée d'impulsion par un circuit RC si possible.
- **U3. Impulsions courtes et bornées**, de l'ordre de 150 à 300 ms. Jamais 2 s ou plus, sauf pour une extinction volontaire, et seulement quand l'état lu confirme que la machine est allumée.
- **U4. Jamais START/STOP « à l'aveugle ».** Toujours sélectionner explicitement une recette et vérifier optiquement avant d'appuyer. Sinon, on risque de lancer une vapeur ou une eau chaude laissée sélectionnée, ou d'éteindre la machine au lieu de l'allumer.
- **U5. Ne jamais tomber en mode café moulu.** Vérifier optiquement l'icône moulu.
- **U6. Refuser toute commande** en cas d'alerte eau ou tiroir, de blocage CALC à 230 cycles, de surpression, ou pendant un rinçage ou un détartrage.
- **U7. Armement local obligatoire.** Bouton BOOT (IO9) et LED WS2812 (IO8) de la SuperMini, sans rien acheter. L'armement expire après une boisson ou un délai. On s'inspire de l'IEC 60335-1, articles 22.49 à 22.51 (texte de l'édition 2010, numérotation à confirmer dans l'édition en vigueur).
- **U8. Les commandes locales gardent la priorité.** Le montage ne doit ni maintenir une touche, ni désensibiliser les vrais doigts : à vérifier pendant l'essai. L'arrêt d'urgence reste le bouton physique.
- **U9. Au démarrage, au reset, pendant une mise à jour OTA ou une chute de tension**, toutes les sorties restent au repos.
  - Résistances de rappel à la masse externes.
  - Pour piloter les touches, éviter les broches de démarrage IO2/4/5/8/9/15 et IO16/17 (UART0).
  - Aucune restauration d'état. Appliquer le correctif NVS de la section 3.
- **U10. Toute la logique de sécurité tourne sur l'ESP**, pas dans Maison. Mais un firmware amateur n'est pas un « logiciel de protection de classe B ou C » au sens de l'IEC 60335-1 (article 22.46). Les seules vraies protections restent celles de la machine : il faut garder le périmètre minimal.
- **U11. Dans Maison** : retirer le contrôle à distance aux membres du domicile qui n'en ont pas besoin, et ranger les endpoints dans une pièce dédiée.

### Écart assumé, à dire à Majid

La notice demande de débrancher la machine quand elle reste longtemps sans surveillance, et en cas d'orage. Une machine pilotable à distance, elle, reste branchée en permanence.

---

## 5. Questions et observations à demander, classées par impact

### Niveau 1 : elles tranchent l'architecture

1. **Contraintes du projet**
   - Accepte-t-il d'ouvrir la machine ? Quelle est la date d'achat ?
   - La soudure est-elle exclue, y compris un composant CMS SOP4 ?
   - Quels achats accepte-t-il (cuivre adhésif, phototransistors, AQY221N2S, servos, prise connectée) ?
   - Possède-t-il un multimètre ?
2. **Essai gratuit du faux doigt**, machine fermée et allumée
   - Poser un carré d'aluminium de 8-10 mm sur Espresso, puis un autre de la taille du bouton.
   - Le relier par un fil court au GND d'un ESP32-C6 alimenté par son chargeur USB.
   - Essayer successivement : (a) toucher le fil avec le doigt ; (b) passer par une GPIO à 0 puis en haute impédance ; (c) un fil de 30 cm ; (d) un ESP sur batterie plutôt que sur chargeur.
   - Observer :
     - si la touche se déclenche ;
     - si une touche voisine se déclenche aussi ;
     - si la touche se déclenche toute seule au moment où l'on pose la pastille ;
     - si le vrai doigt fonctionne encore avec la pastille en place.
   - Filmer.
3. **Photos de la façade allumée**, de près et en lumière rasante.
   - Matière (verre ou plastique) et épaisseur mesurée au bord si possible.
   - Diamètre des boutons ronds et écart entre eux.
4. **Usage réel voulu**
   - Quelles commandes à distance ?
   - Veut-il une automatisation à heure fixe ? Cela suppose une tasse posée, le tiroir vidé et l'armement faits la veille.
   - Ou seulement un préchauffage ?
   - Combien de tuiles tolère-t-il ? Utilise-t-il aussi Home Assistant avec Maison (multi-admin) ?

### Niveau 2 : lecture d'état et automate

5. **Vidéo des réglages**
   - Le cycle d'Intensité est-il 1 → 2 → 3 → moulu → 1 ? Volume et Température bouclent-ils ?
   - Choisir une recette remet-il les réglages à des valeurs par défaut ?
   - Les réglages sont-ils mémorisés après extinction, puis après débranchement ?
6. **Réveil**
   - Un effleurement bref de START/STOP suffit-il, ou faut-il un appui long ?
   - Une autre touche réveille-t-elle la machine ?
   - Au réveil, une recette est-elle présélectionnée ?
   - Que fait START/STOP si aucune recette n'est choisie ?
7. **Tiroir**
   - L'alerte s'allume-t-elle après chaque café ?
   - La machine refuse-t-elle une nouvelle boisson tant que le tiroir n'a pas été retiré ?
   - L'alerte s'éteint-elle dès qu'on retire le tiroir ?

   Si oui, cette alerte sert naturellement de verrou « une tasse par passage humain ».
8. **Voyants**
   - Les pictogrammes non sélectionnés sont-ils éteints ou seulement atténués ?
   - Comment voit-on « en chauffe », « prête » et « en cours » (anneau fixe ou clignotant) ?
9. **Observations tasse en place**
   - De l'eau sort-elle à l'allumage ?
   - La vapeur s'arrête-t-elle seule au bout d'un certain temps ?
   - Par où sort l'eau chaude ?
10. **Broches disponibles**
    - Quelles broches sont réellement exposées sur la SuperMini (sérigraphie) ?
    - Accepte-t-il d'utiliser un second ESP32-C6, qu'il possède déjà, comme extension d'entrées-sorties reliée par fil ?

### Niveau 3 : seulement en cas d'ouverture

11. Plaque signalétique : code « Type », suffixe de révision, symbole de classe I ou II.
12. Photos de l'arrière et du dessous : interrupteur ? Type de vis ?
13. Machine débranchée, photos des deux faces des cartes :
    - marquages des puces ;
    - nappe (nombre de fils, sérigraphie) ;
    - alimentation (transformateur, optocoupleur et fente, ou X2 / LNK / VIPer) ;
    - commande des triacs (MOC30xx ?).
14. Mesures machine débranchée, en ohmmètre, mode diode et calibre MΩ, dans les deux sens, entre la masse de la carte de façade et les broches L et N. À interpréter avec la prudence de E1.
15. Possède-t-il un analyseur logique ou un oscilloscope ?

### Niveau 4 : Matter et installation

16. Versions iOS/tvOS des concentrateurs (HomePod, Apple TV). Membres du domicile, enfants compris. Y a-t-il un HomePod dans la cuisine ?
17. Où peut-on placer le boîtier de l'ESP32 autour de la machine ?

---

## 6. Affirmations réfutées ou invérifiables, à ne pas reprendre

### Réfutées ou corrigées

- « La notice complète SA403 est illisible, il faut demander le PDF à Majid. » Faux : la notice 8020012982 se lit et a été lue.
- « La notice liée par Darty est celle de la SA403. » Faux : c'est celle des EA815 à EA817.
- « Il y a 5 formats. » Il y en a 4, plus le mode café moulu, qui n'est pas une touche.
- « Le blocage à 230 cycles n'est documenté que pour les SA400 et SA402. » Il est documenté dans la notice SA403.
- « Grains + Lungo 3 s est l'appui long d'une seule touche. » C'est une combinaison de deux touches. Et la notice se contredit sur la nécessité de START/STOP après la combinaison de rinçage.
- « L'auteur de la Gaggia a déclenché un détartrage par accident. » Il met en garde contre ce risque, il ne raconte pas l'avoir vécu.
- « L'AQY212EH convient pour simuler un doigt. » Sa capacité au repos est d'environ 80 pF.
- « Pastilles strictement plus petites que le pictogramme. » Cela contredit ΔC ≈ CF². La bonne règle : aussi grande que l'électrode, sans déborder sur la voisine.
- « Un OL au multimètre signifie une alimentation isolée. » Faux.
- « `MAX_DEVICE_TYPE_COUNT = 32` est une limite d'endpoints. » C'est une limite de types par endpoint. La vraie limite est de 31 endpoints applicatifs.
- « Un `setOnOff(false)` au démarrage suffit. » Faux, à cause de la restauration NVS et de la sortie anticipée de la fonction.
- « Le callback n'est appelé que dans la tâche Matter. » Faux : `setOnOff()` le rappelle.
- « Un endpoint non reconnu est ignoré sans effet par Maison. » Non démontré. Matterbridge décrit un bridge devenu instable à cause d'un type mal géré.
- « Relier les masses, comme le conseille Tasmota. » Tasmota ne le conseille qu'appareil débranché, pour le flashage.
- « Le Philips 2200 utilise un UART 5 V. » Seule l'alimentation en 5 V est vérifiée. Et l'allumage passe par l'envoi de la trame « power on » plus une coupure de l'alimentation de l'afficheur.
- La coquille française « Appuyez 2 min » : c'est 2 secondes.

### Invérifiables ou seulement inférées

- « Un test dit que ce n'est pas un écran LCD classique. » Source introuvable.
- « Les icônes clignotent pendant le rinçage. » La notice dit seulement qu'elles « redeviennent fixes » à la fin.
- « Le verre isole. » La matière de la façade est inconnue. L'isolation vient de la façade, quelle que soit sa matière.
- Un contrôleur Holtek, Cmsemicon ou autre, un LinkSwitch dans la Krups, une conception par un ODM chinois, une carte de puissance commune à toute la gamme (au mieux à l'intérieur d'une même zone de tension) : ce sont des exemples ou des inférences, sans preuve.
- « Une détection minimale de 0,1 pF » (vrai seulement pour un PSoC réglé), et « une référence d'au moins 100 pF est nécessaire » (extrapolation : le SwitchBot sur pile fonctionne).
- L'embout conducteur du Fingerbot Touch, et « le Pegg vise la capacité mutuelle ». Le lien Amazon B0BJZWBV57 est inaccessible.
- « Coffee Maker » chez matterdevices.io ; Maison affichant un ventilateur en curseur % ; l'option « tuiles séparées » ; l'absence d'ordre dans les scènes ; « Allume tout » déclenchant toutes les boissons ; l'exclusion des notifications pour les prises. Tout cela est plausible mais non sourcé.
- Les distances d'isolement de 2,5 / 5 mm à 250 V, et le « minimum de 6 mm » attribué à lygte-info (qui ne dit pas cela).
- La mouture 1-3 des SA400/401, les dimensions légèrement différentes données par Hong Kong, et la présence de la SA403BE0/S6A parmi 47 variantes chez Miss Pièces (extrait de moteur de recherche, page en erreur 403).

---

## 7. Ce qui manque pour choisir une architecture

1. **La donnée physique décisive** : le faux doigt externe fonctionne-t-il ? Réponse avec l'essai n°2, gratuit.
2. **Le comportement de la façade** : cycles, valeurs par défaut, réveil, tiroir. Cinq minutes de vidéo suffisent. Cela décide s'il faut piloter Intensité, Volume et Température, et combien de capteurs prévoir.
3. **Le besoin réel.** Sans lui, on ne peut arbitrer ni le périmètre, ni le nombre de canaux, ni le niveau de sécurité. Le tiroir à dose unique réduit fortement l'intérêt d'une commande à distance.
4. **Le budget de broches.** Avec 5 à 8 sorties et 5 à 9 capteurs, on dépasse probablement la dizaine de broches vraiment libres de la SuperMini (inféré, à recompter). D'où trois solutions : réduire le périmètre, ajouter un second C6 comme extension, ou acheter un extenseur.
5. **La validation dans Maison**, faisable sans la machine : rendu des prises, capteurs et ventilateurs ; noms ; correctif NVS ; comportement avec « Allume tout ».
6. **La politique d'ouverture, de soudure et d'achat**, que seul Majid peut fixer.
7. **Ce qu'aucun axe n'a couvert** :
   - l'analyse des défaillances : perte de Thread ou redémarrage de l'ESP en pleine séquence, arrêt automatique à 8 min pendant une séquence, appui manuel au même moment. Il faut détecter une intervention humaine et abandonner la séquence ;
   - les durées : réveil (environ 18 s, source secondaire), filtre et cold brew (plusieurs minutes), durée d'appui minimale reconnue par le contrôleur ;
   - la tenue des adhésifs à la chaleur et à la vapeur, et le nettoyage d'une façade couverte de pastilles ;
   - le catalogue de pièces détachées : une « carte électronique » vendue avec photo révélerait l'architecture sans ouvrir. Piste bloquée pour l'instant (Miss Pièces en erreur 403).

**Architecture candidate provisoire**, à confirmer après les questions de niveau 1 :
- **Nœud** : un ESP32-C6 SuperMini hors de la machine, sur chargeur USB, avec la même pile Thread et Matter que la ScreenBar.
- **Commande** : pastilles externes sur START/STOP et 3 ou 4 recettes. Intensité, Volume et Température seulement si nécessaire.
- **État** : 4 à 6 capteurs optiques externes.
- **Maison** : Machine, recettes, capteurs et « Armé ».
- **Sécurité** : armement local par BOOT et la LED, ni vapeur ni eau chaude, combinaisons de service exclues.

Replis dans l'ordre : doigts mécaniques, puis ouverture de diagnostic suivie d'une injection interne avec isolation renforcée. L'interception du bus reste un projet de recherche.

---

## Sources confirmées en ligne

**Machine**
- https://www.krups.be/fr/Caf%C3%A9/Expresso-avec-broyeur-%C3%A0-grain/Coffee-Crush-SA403BE0-Machine-%C3%A0-Expresso-automatique-%C3%A0-grain---Design-compact---Cold-brew-et-buse-vapeur/p/8010001480 (relue le 24/09)
- https://dam.groupeseb.com/m/71ab942ba0ce1c41/original/8020012982-IFU-pdf.pdf
- https://dam.groupeseb.com/m/754585b4226e82ab/original/8020013586-QSG-pdf.pdf
- https://boulanger.scene7.com/is/content/Boulanger/3016661181603_f_0
- https://media.but.fr/products/media/3016661181603/3016661181603_FP.pdf
- https://dam.groupeseb.com/m/4ec4c1691b3d4cb8/original/8020013479-Safety.pdf
- https://dam.groupeseb.com/m/4ec4c1691b3d4cb8/original/1520019279-Safety.pdf
- https://www.krups.ch/fr/cafe/expresso-avec-broyeur-a-grain/9100063113
- https://krupshk.com/coffee-crush/en/
- https://www.maxicoffee.com/images/pdf/Notice%20Krups%20Coffee%20Crush.pdf
- https://dam.groupeseb.com/m/50e81379cd737f27/original/IFU-EXTRA-BRESIL-SA4028B1.pdf?timestamp=20260508104555
- https://leclaireur.fnac.com/article/cp70447-krups-coffee-crush-experience-lexpresso-broyeur-qui-revolutionne-vos-petits-espaces/
- https://www.rowenta.fr/krups/MaKrupsCoffeeCrush/Reparer-hors-garantie
- https://www.journaldugeek.com/test/prise-en-main-de-la-krups-coffee-crush-experience-la-surprenante-machine-a-cafe-en-grains-ultra-compacte/
- https://blog.vandenborre.be/fr/en-cuisine/teste-pour-vous-krups-coffee-crush/
- https://www.coffeeness.de/krups-coffee-crush-test/
- https://www.homap.fr/article/1839/avec-sa-machine-coffee-crush-krups-veut-convaincre-les-hesitants-du-grain
- https://www.coffee-spirit.maxicoffee.com/guide/krups-coffee-crush-test/ (source secondaire)
- https://forum.adepem.com/t/krups-coffee-crush/19831
- https://fc.darty.com/notices/e/4/5/b/e45b4b8e519abad48e5969b1b9bdad8fc4880823.pdf (contre-exemple : EA815-817)
- https://github.com/markkolich/blog/blob/master/content/entries/fixing-broken-krups-km7000-coffee-maker-triangle-head-tamper-proof-screws-too.md

**Interfaçage**
- https://github.com/TillFleisch/ESPHome-Philips-Smart-Coffee
- https://github.com/TillFleisch/ESPHome-Philips-Smart-Coffee/blob/main/protocol.md
- https://github.com/COM8/esp32-jura
- https://github.com/prototux/delonghi-re
- https://github.com/TTWNO/esphome-dedica-ec
- https://diziet.dreamwidth.org/17079.html
- https://andybradford.dev/2021/11/23/hacking-some-smarts-into-a-basic-coffee-machine/
- https://github.com/ludodefgh/esp32-dehumidifier-controller
- https://simplymaker.net/electronics/how-to-hack-a-capacitive-touch-spring-button-with-esphome/
- https://www.infineon.com/dgdl/Infineon-AN85951_-_PSoC_4_and_PSoC_6_MCU_CapSense_Design_Guide-ApplicationNotes-v70_00-EN.pdf?fileId=8ac78c8c7cdc391c017d0723535d4661
- https://datasheet.octopart.com/AQY212GS-Panasonic-datasheet-110099.pdf
- https://www.farnell.com/datasheets/461023.pdf
- https://datasheet.octopart.com/AQY212EH-Panasonic-datasheet-109895.pdf
- https://industry.panasonic.com/global/en/products/control/relay/photomos/number/aqy221n2s
- https://files.seeedstudio.com/wiki/Grove-Touch_Sensor/res/TTP223.pdf
- https://ww1.microchip.com/downloads/en/DeviceDoc/QTouch-Modular-Library-Peripheral-Touch-Controller-40001986C.pdf
- https://esphome.io/components/binary_sensor/esp32_touch/
- https://hackaday.com/2014/07/26/pwning-timberman-with-electronically-simulated-touchscreen-presses/
- https://alexmeub.com/automating-capacitive-buttons-with-switchbot/
- https://www.adaprox.io/products/fingerbot-touch
- https://patents.google.com/patent/US10310677B2/en
- https://www.makeuseof.com/ways-monitor-your-appliances-with-esp32-no-smart-plugs/
- https://community.home-assistant.io/t/modifying-a-gaggia-brera-coffee-machine-to-integrate-with-home-assistant/457858
- https://github.com/tentone/krups-piccolo-esphome

**Matter et Apple Maison**
- https://github.com/project-chip/connectedhomeip/tree/master/data_model/1.6.1/device_types
- https://github.com/project-chip/connectedhomeip/blob/master/data_model/1.5/clusters/ModeSelect.xml
- https://github.com/project-chip/connectedhomeip/blob/master/docs/guides/darwin.md
- https://developer.apple.com/forums/thread/763865
- https://github.com/matter-js/matter.js/blob/main/docs/ECOSYSTEMS.md
- https://riddix.github.io/home-assistant-matter-hub/supported-device-types
- https://support.apple.com/en-us/102135
- https://support.apple.com/en-us/105042
- https://support.apple.com/en-us/105027
- https://support.apple.com/en-us/102386
- https://www.macrumors.com/guide/ios-27-home/
- https://www.matteralpha.com/industry-news/ios-27-apple-home-thread-1-4-4k-energy
- https://matterbridge.io/README.html
- https://github.com/espressif/esp-matter/issues/914
- https://github.com/espressif/esp-matter/issues/917
- https://github.com/espressif/arduino-esp32/tree/3.3.12/libraries/Matter/src/MatterEndpoints
- https://github.com/espressif/arduino-esp32/blob/3.3.12/libraries/Matter/src/MatterEndpoints/MatterOnOffPlugin.cpp
- https://github.com/espressif/esp-matter/blob/release/v1.5/components/esp_matter/data_model/esp_matter_attribute.cpp
- https://github.com/espressif/esp-matter/blob/release/v1.5/components/esp_matter/Kconfig
- https://github.com/espressif/esp32-arduino-lib-builder/blob/master/configs/defconfig.esp32c6
- https://docs.espressif.com/projects/arduino-esp32/en/latest/matter/ep_on_off_plugin.html

**Sécurité**
- https://www.power.com/sites/default/files/documents/linkswitch-tn_family_datasheet.pdf?language=en
- https://ww1.microchip.com/downloads/en/AppNotes/00954A.pdf
- https://tasmota.github.io/docs/devices/Shelly-1/
- https://tasmota.github.io/docs/Getting-Started/
- https://www.ti.com/lit/pdf/slup419
- https://lygte-info.dk/review/Power%20Mains%20to%205V%200.6A%20Hi-Link%20HLK-PM01%20UK.html
- https://documentation.espressif.com/esp32-c6_datasheet_en.pdf
- https://openthread.io/guides/thread-primer/node-roles-and-types
- https://github.com/esphome/esphome/issues/16509
- https://www.service-public.gouv.fr/particuliers/vosdroits/F11094
- https://cdn.standards.iteh.ai/samples/106294/5c0d2b2d9f6646e3a6ffdbba23cfa537/IEC-60335-2-15-2024.pdf
- https://media.adeo.com/media/1381208/media.pdf
- https://us.jura.com/-/media/global/pdf/manuals-global/accessories/joe/download_manual_joe_android_us.pdf?sc_lang=en&la=en&hash=5B19497F319282A91ECA30895FA398AB
- https://karlquinsland.com/improved-esphome-coffee-automation/