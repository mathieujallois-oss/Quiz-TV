# Quiz TV

Jeu de quiz HTML à caster sur la TV. Jusqu'à 8 joueurs rejoignent depuis leur téléphone en scannant le QR code affiché à l'écran, rien à installer.

## Jouer
Ouvre l'adresse GitHub Pages du dépôt sur l'écran à caster (ou dans le navigateur de la télé), crée une partie, les joueurs scannent le QR code.

Chaque joueur répond à chaque question sur son téléphone. En option, la voix Google peut poser chaque question à voix haute sur l'écran TV, avec en option la lecture des 4 réponses puis de la bonne réponse (repli sur une autre voix française si Google n'est pas disponible sur l'appareil). Une bonne réponse rapporte de 100 à 1 000 points selon le temps de réponse : plus elle est rapide, plus elle rapporte. Entre les questions, l'écran affiche uniquement la bonne réponse et l'avancée de chaque joueur (temps, points gagnés, score total, case et camemberts).

## Écran v5
Salon et partie tiennent sur un seul écran, sans défilement : question, 4 réponses et plateau pendant la question ; entre les questions, la bonne réponse, l'avancée des 8 joueurs et le bouton Question suivante sont toujours visibles.

## Connexion v4
Connexion renforcée : l'écran hôte écoute en direct (PeerJS/WebRTC, avec nouvelles tentatives automatiques et serveurs STUN/TURN) et sur un relais MQTT public de secours. Si le réseau bloque la connexion directe (erreur « network »), la partie se crée quand même via le relais, et les téléphones basculent dessus automatiquement. Seuls le prénom et les réponses transitent, le temps de la partie, sur un code éphémère à 6 caractères.

## GitHub Pages
Settings > Pages > Build and deployment > Deploy from a branch > main / (root) > Save.
L'adresse sera : https://mathieujallois-oss.github.io/Quiz-TV/

## v6 : chrono complet, automatique, pause, bonus/malus, banque agrandie
Chaque question va jusqu'à la fin du timing, même si tous les joueurs ont déjà répondu. Après la bonne réponse et l'avancée des joueurs, la question suivante arrive automatiquement au bout de 6 secondes (le bouton reste disponible pour enchaîner plus vite). L'hôte dispose d'un bouton **⏸️ Pause / ▶️ Reprendre** pendant la question comme entre les questions : le chrono et l'enchaînement automatique sont gelés, les réponses sont bloquées pendant la pause.

Questions spéciales aléatoires (jamais la première) : **⭐ BONUS** = points doublés et avance de 2 cases si la réponse est bonne ; **💥 MALUS** = −400 points et recul d'une case si la réponse est mauvaise, −150 points sans réponse (score jamais négatif). Répartition : 1 bonus + 1 malus en partie rapide, 2 + 2 en classique, 4 + 4 en longue.

Banque très agrandie : **2 901 questions** différentes (contre 902), dont une nouvelle catégorie de questions absurdes et drôles (40 questions), des questions K-pop supplémentaires (bias, BIGBANG « Bang Bang Bang » / « Fantastic Baby », LNGSHOT débuté en 2026), beaucoup de jeux vidéo rétro gaming et modernes (178 questions), et des générateurs pour toutes les catégories (personnages, réalisateurs, capitales, dates, éléments chimiques, calcul, conversions…).

## v7 : classiques cinéma/séries et K-pop
Ajout de questions sur les classiques demandés : Breaking Bad, The Shield, Prison Break, The Wire, Stranger Things, Buffy contre les vampires, Vampire Diaries, Alice in Borderland, Squid Game, Pulp Fiction, Kill Bill, Scarface, Le Parrain et Le Cinquième Élément. Ajout des questions K-pop fournies : TREASURE chez YG Entertainment, « BAD » d'ATEEZ sorti en 2026, le maknae comme plus jeune membre, et Seungmin comme membre de Stray Kids. Banque portée à **2 962 questions différentes**, dédoublonnage global par texte de question.

## v8 : illustrations liées aux questions
Chaque question peut afficher une illustration à côté du texte, sur la télé comme sur les téléphones. Choix fiable : illustrations SVG générées localement dans la page selon la catégorie et les mots de la question (cinéma, K-pop, sport, géographie, absurde…), sans photo externe. Donc aucun lien d'image cassé, aucun ralentissement, aucun problème de droits sur les affiches de films/séries, et aucun spoiler car les réponses ne sont jamais utilisées pour choisir l'image. Option **Images des questions : Oui/Non** à la création, mémorisée.

## v9 : thème Absurde
L'ancienne catégorie est remplacée par le thème **🤪 Absurde** : 40 questions absurdes et drôles réécrites (chaussettes qui parlent, banane cool, pingouin restaurateur…), icône et illustration dédiées, sans aucune référence à l'ancien thème. Banque inchangée : **2 962 questions différentes**.


## v10 : mode Android TV paysage sans défilement

Avec `?tv=1` (ajouté automatiquement par l’application Android TV v1.2), l’accueil hôte tient sur un seul écran paysage : durée, temps, voix et images côte à côte, catégories en 9 colonnes, bouton Créer la partie toujours visible, carte Rejoindre masquée sur la télé. Salon, question, avancée et podium restent bornés à la hauteur de l’écran ; la navigation télécommande ne fait jamais défiler la page.

## v11 : responsive smartphone / tablette / TV, aucun chevauchement

Mise en page adaptée à l'appareil et à l'orientation, détectés automatiquement (et redétectés à la rotation) : smartphone portrait en une colonne, smartphone paysage compact avec réglages côte à côte, tablette avec réglages en 2x2 et catégories larges, TV (`?tv=1` ou navigateur Android TV) en un seul écran paysage avec les 4 réglages côte à côte et catégories en 9 colonnes. Correction du bug v10 vu en capture : la carte « Rejoindre » n'était pas masquée en mode TV et écrasait l'accueil, d'où les textes qui se chevauchaient ; elle est maintenant masquée pour de bon sur la télé et visible sur smartphone/tablette. Pendant la partie, réponses en 2 colonnes en paysage et empilées en portrait, toujours sans défilement.

## v12 : libellés entiers, smartphone défilable, TV un écran

Correction de la capture v11 en paysage (catégories coupées, Rapide/Classique/Longue cassés, bouton Créer par-dessus la dernière rangée) : libellés de réglages raccourcis et jamais cassés, catégories TV en 6 colonnes x 3 rangées avec noms entiers sur une ligne. Sur smartphone, surtout en portrait, l'accueil se défile normalement en une colonne avec de grosses cibles tactiles ; seul le mode TV paysage (`?tv=1`) reste borné à un seul écran sans défilement, y compris en aperçu basse hauteur.


## v13 : TV plein écran

Correction de la photo v12 sur vraie TV (interface sur la moitié haute, moitié basse vide) : la chaîne de hauteurs `html → body → .wrap → main → section → grille → carte` est rétablie (`#screen-home` n'avait pas de hauteur, le `height:100%` de la carte se calculait donc sur le contenu). En mode TV, l'accueil remplit tout l'écran : titre, réglages, catégories en 6 x 3 dans la rangée extensible et bouton Créer se partagent la hauteur réelle (tailles en `dvh`), salon plein écran aussi. Smartphone et tablette inchangés.

## v14 : question et avancée TV, réponses visibles, voix native APK

Correction des photos v13 sur vraie TV (question seule sur tout l'écran,
réponses invisibles ; bonne réponse seule, avancée invisible) : la règle
v13 `main > section` gonflait aussi les sections dans `main#screen-game`.
En mode TV, l'écran question est maintenant borné : en-tête, chrono et
question compacts, 4 réponses en 2x2 extensibles toujours visibles,
plateau compact en bas. Entre les questions : bonne réponse compacte en
haut, avancée de chaque joueur extensible, bouton toujours visible.
Marge de sécurité renforcée sur les côtés (surbalayage TV).

Voix : dans l'APK Android TV v1.3, la page utilise le pont natif
`QuizTVNative` (TextToSpeech Android, moteur Google en priorité) car la
WebView n'a pas la synthèse vocale de Chrome. Dans un navigateur, la
synthèse du navigateur reste utilisée. Pause coupe la voix, reprise relit
la question, révélation coupe la voix, musique baissée pendant la lecture.


## v15 : marges sûres TV, anti-overscan

Correction des photos v14 sur vraie TV (cartes et boutons trop près des
bords, ombres et coins risquant d'être rognés par le surbalayage de la
télé / WebView Android TV) : en mode TV, toute l'interface est rentrée
dans une zone sûre d'environ 4,5 % sur les côtés et 4 % en haut/bas, sur
tous les écrans (accueil, salon, question, avancée, podium). Le fond
dégradé continue de remplir l'écran. Ombres des cartes et boutons
adoucies, anneau de bonne réponse rentré sans zoom qui déborde, cadre de
focus télécommande entièrement dans la zone sûre. Smartphone et tablette
inchangés. L'application Android TV charge le jeu depuis GitHub Pages :
elle profitera de la v15 automatiquement après le push, sans réinstaller
l'APK.

## v16 : musique d'ambiance du menu principal

Petite boucle originale 100 % synthétisée dans la page, esprit lounge
funky : accords jazzy Dm9 – G13 – Cmaj9 – Am9 façon piano électrique,
basse syncopée, batterie feutrée et mélodie espacée, à volume doux pour
rester une ambiance. Elle démarre sur le menu principal (dès l'ouverture
dans l'APK Android TV ; au premier toucher ou à la première touche de
télécommande dans un navigateur, qui exige un geste avant le son), se
coupe avec le bouton Son, s'arrête proprement quand on crée ou rejoint
une partie, et revient si l'on retourne au menu. Aucun fichier audio,
aucune mélodie protégée. L'application Android TV charge le jeu depuis
GitHub Pages : elle profitera de la v16 automatiquement après le push,
sans réinstaller l'APK.

Synchro voix : le chrono de chaque question part au vrai démarrage de
la lecture (signal `onStart` du navigateur, ou pont natif de l'APK
Android TV v1.3.1), avec préchauffage du moteur vocal dans le salon.
La question s'affiche, la voix se lance, puis seulement le temps et les
réponses s'ouvrent ; filet de sécurité si le signal ne revient pas.
Avec l'ancien APK v1.3 (sans signal de démarrage), pas d'attente
ajoutée : le chrono part comme avant.


## v17 : lecture des réponses en option, anti-saturation

Le réglage **Voix Google** devient un choix en trois positions, mémorisé :
**Non** (à l'écran), **Question** (question seule, chrono synchronisé au
démarrage de la voix comme en v16) et **Tout lire** (question puis les
4 réponses annoncées par leur forme : Triangle, Losange, Rond, Carré).
En mode Tout lire, le chrono et les réponses ne s'ouvrent qu'à la fin de
la lecture complète, pour que tout le monde ait entendu les réponses ;
la bonne réponse est aussi annoncée à voix haute entre les questions.
Pause pendant la lecture gèle l'attente, reprise relit ; filet de
sécurité si le signal de fin de lecture ne revient pas. Aucun nouvel APK
requis : le pont natif existant signale déjà la fin de lecture.

Anti-saturation : niveau général abaissé (0,9 → 0,68), limiteur doux
(compresseur) en sortie, musique davantage baissée pendant la voix,
effets de crête réduits (fanfare, applaudissements, roulement, thème
d'ouverture, tic-tac) et enveloppes sur les bruits pour supprimer les
clics. L'application Android TV charge le jeu depuis GitHub Pages :
elle profitera de la v17 automatiquement après le push, sans
réinstaller l'APK.


## v18 : navigation télécommande, catégories faciles, sans clignotement

Correction de l'accueil à la télécommande : la page et le script injecté
par l'application Android TV déplaçaient tous les deux le focus pour la
même flèche, donc on sautait des cases. Un seul déplacement par flèche
maintenant, par rangée et par colonne : gauche/droite restent sur la
même rangée, haut/bas sur la même colonne.

Les catégories deviennent de grandes tuiles-boutons entières : OK active
ou désactive la tuile visée (✓ vert / ✕ gris barré), gauche/droite
avance tuile par tuile y compris en fin de rangée, haut/bas saute d'une
rangée. Boutons **Toutes** et **Tout décocher** pour repartir vite d'une
sélection vide et ne garder que quelques catégories.

Clignotement HTML corrigé : les cartes et réponses repartaient d'une
opacité 0 à chaque changement de fenêtre et le fond animé repeignait en
permanence. Plus d'animation d'entrée sur les fenêtres, fond stable, et
plus de `scrollTo` à chaque écran sur TV. L'application Android TV charge
le jeu depuis GitHub Pages : elle profitera de la v18 automatiquement
après le push, sans réinstaller l'APK.

## v19 : podium lisible, prénoms entiers, sans formes ni quasi-doublons

Correction de la photo podium v18 : les boutons **Rejouer / Retour au
salon** restent dans la zone sûre, avec hauteur et ombre bornées, sans
bord bas rogné. Pendant la partie, le prénom de chaque joueur a une
colonne prioritaire dans l'avancée : il ne peut plus être écrasé par le
statut, le gain et le total jusqu'à ne laisser que la première lettre ;
l'avatar-initiale redondant de cette ligne est retiré.

Les formes triangle / losange / rond / carré sont retirées des boutons
de réponse, de l'écran bonne réponse et de la lecture vocale : en mode
**Tout lire**, la voix annonce simplement les 4 réponses, puis la bonne
réponse sans nom de forme.

Le tirage évite maintenant deux questions quasi identiques dans la même
partie, y compris une question et son inverse : par exemple « Qui a
écrit « Les Misérables » ? » ne peut plus être suivi de « Laquelle de
ces œuvres a été écrite par Victor Hugo ? ». Même protection pour les
capitales, dates, personnages, réalisateurs, éléments, planètes,
lettres et chiffres romains générés dans les deux sens, plus comparaison
du sujet et des mots significatifs pour les questions rédigées. Si une
sélection très réduite ne permettait pas de remplir la partie, le tirage
relâche progressivement la ressemblance, jamais le doublon exact.
L'application Android TV charge le jeu depuis GitHub Pages : elle
profitera de la v19 automatiquement après le push, sans réinstaller
l'APK.

## v20 : illustration de question entière en paysage TV

Correction de la photo TV v19 : le logo de l'illustration de la question
(cercle et icône, par exemple le temple Histoire) était rogné en haut et
en bas en mode paysage, et le libellé sous le logo avait disparu. Cause :
le SVG était en `preserveAspectRatio="slice"` (recadrage plein cadre)
dans un cadre TV plus large que le ratio 320x210 de l'image. L'illustration
est maintenant en `meet` (image entière toujours visible, fond dégradé
assorti derrière), et le cadre est verrouillé au ratio exact 32/21 avec
une largeur bornée par la hauteur d'écran en mode TV : logo et libellé
restent entiers sur télé, smartphone et tablette. L'application Android
TV charge le jeu depuis GitHub Pages : elle profitera de la v20
automatiquement après le push, sans réinstaller l'APK.

## v21 : fenêtres non rognées, chrono visible, prénoms, bonus du plus lent

Retours de la soirée v20 sur vraie TV : certaines fenêtres encore
légèrement rognées, chrono du temps de réponse pas toujours bien
visible, et le compteur « x / y ont répondu » ne disait pas qui avait
répondu. La zone sûre TV est encore rentrée (environ 5,6 % sur les côtés,
5 % en haut/bas), les ombres sont adoucies et le cadre de focus reste
dans la zone sûre. Le chrono devient une pastille contrastée avec l'unité
(« 12 s »), jamais compressible par la barre de progression. Sous le
chrono, une barre affiche les prénoms : ✓ en vert pour ceux qui ont
répondu, … en attente pour les autres, mise à jour en direct sur la télé
comme sur les téléphones.

Au décompte final, bonus « tortue futée » 🐢 : le joueur le plus lent en
moyenne parmi ceux qui ont bien répondu (au moins deux joueurs avec une
bonne réponse, écart moyen d'au moins 0,5 s avec le plus rapide) reçoit
+50 points par bonne réponse, plafond 500, appliqué avant le podium et
annoncé sur l'écran du podium avec son temps moyen. De quoi ne pas
handicaper les moins rapides. L'application Android TV charge le jeu
depuis GitHub Pages : elle profitera de la v21 automatiquement après le
push, sans réinstaller l'APK.

## v22 : musique adoucie, sans saturation

Retour sur la v21 : la musique semblait saturer sur la télé. Le mixage
est refait pour garder une vraie marge : la musique passe par un bus
dédié abaissé, filtré dans les très graves (qui faisaient vibrer les
haut-parleurs TV) et dans les aigus agressifs. Basse, accords, batterie
et mélodie du menu sont rééquilibrés, les harmoniques et bruits de
percussion adoucis, les attaques des notes rendues progressives pour
supprimer les clics, et les formes d'onde dures de la tension finale
remplacées par des sons ronds. Le compresseur de sortie est plus lent
et plus doux pour éviter le pompage audible, et les effets gardent des
crêtes plus basses quand ils se superposent à la musique. Aucun nouvel
APK requis : l'application Android TV charge le jeu depuis GitHub Pages
et profitera de la v22 automatiquement après le push.

## v23 : musique moins compressée, qualité retrouvée

Retour sur la v22 : le son ne saturait plus, mais paraissait trop
compressé. La cause était le réglage anti-saturation lui-même :
compresseur actif dès -14 dB et passe-bas à 7,2 kHz, donc dynamique
écrasée et aigus coupés. La v23 rouvre la bande passante (passe-haut
à 38 Hz, passe-bas à 15 kHz, légère présence dans les aigus), enrichit
chaque note musicale d'harmoniques avec une tenue plus naturelle,
étale accords et arpèges en stéréo et ajoute une courte réverbération
générée dans la page. Le compresseur devient un simple limiteur de
sécurité à -4,5 dB : il ne touche normalement qu'aux crêtes
exceptionnelles, au lieu de travailler en permanence. Aucun nouvel APK
requis : l'application Android TV profitera de la v23 automatiquement
après le push.

## v24 : son propre, retour à une chaîne simple

Retour sur la v23 : le son était encore pire. La v23 allait dans la
mauvaise direction : gain remonté, harmoniques empilées, présence dans
les aigus, stéréo et réverbération donnaient un son plus fort, plus dur
et plus brouillon sur les haut-parleurs d'une télé. La v24 retire tout
cela : aucun compresseur, aucune réverbération, aucun renfort d'aigus,
notes centrées avec une seule harmonique légère, chute naturelle sans
tenue forcée et marge de niveau fixe. La musique passe par un bus
filtré entre 55 Hz et 11 kHz, assez clair sans agressivité, et les
niveaux du menu, des questions et de la tension finale sont
rééquilibrés. Aucun nouvel APK requis : l'application Android TV
profitera de la v24 automatiquement après le push.

## v25 : musique d'ambiance feutrée (anti-stridence)

Correction du rendu trop strident sur les haut-parleurs de télé : le
filtre passe-bas de la musique descend de 11 kHz à 1 650 Hz (passe-haut
à 60 Hz), les ondes `triangle` métalliques sont remplacées par des
ondes `sine` pures (note type piano électrique avec une 2e harmonique
très brève uniquement sous 520 Hz), et les accords/arpèges du menu et
des questions descendent d'une octave. Les percussions sont adoucies
(kick sinus glissé et charleston filtré plus bas), le bip aigu à
1 568 Hz du mode tension devient une pulsation grave/médium, et les
effets sonores sont également adoucis en `sine`. Aucun nouvel APK
requis : l'application Android TV profitera de la v25 automatiquement
après le push.

## v26 : bande-son studio pré-calculée et intro vocale d'accueil

Refonte complète de l'audio pour supprimer définitivement les
grésillements et le rendu synthétique des versions v22 à v25 : tous les
sons et musiques sont maintenant pré-calculés hors-ligne en fichiers
WAV PCM 16 bits / 24 kHz (diviseur exact 2:1 du mixeur 48 kHz Android
TV) dans le dossier `audio/` et lus en natif via `<audio>` (4 lecteurs
réutilisés au maximum, zéro oscillateur Web Audio en temps réel).

- **Intro d'accueil** : jingle moderne d'ouverture (`intro.wav`), puis
  la musique du menu se lance en fond doux pendant que la voix française
  du navigateur / APK annonce *« Bienvenue au Quiz TV ! Avant de lancer
  une partie, choisissez les thèmes que vous voulez aborder. »* ; dès la
  fin de l'annonce, la musique remonte et boucle de façon fluide.
- **Musiques modernes et fun** : thème pop-funk/nu-disco sur le menu
  (32,5 s en boucle sans coupure), ambiance lounge détente dans le salon
  (17,1 s), pulsation quiz moderne pendant les questions (15,7 s) et
  montée rythmique sans bip strident sur les 5 dernières secondes
  (7,3 s).
- **Effets sonores refaits** : clic, arrivée joueur, validation,
  tic-tac boisé, roulement de tambour, bonne réponse avec applaudissements,
  mauvaise réponse douce, jingle de salon et fanfare de podium.
- **Mixage spécial TV** : filtrage passe-haut 85 Hz (plus de vibration
  des haut-parleurs TV), réverbération studio cuite hors-ligne,
  limitation douce avec crêtes à −1,5 dBFS et raccord de boucle à
  zéro clic. Aucun nouvel APK requis : pousser l'archive (avec le
  dossier `audio/`) sur GitHub Pages suffit.

## v27 : écran « Question suivante » (révélation) non rogné sur TV

Correction du léger rognage sur l'écran entre deux questions (bonne
réponse, avancée des joueurs et boutons *Question suivante / Pause*) :

- **Zone sûre TV préservée** : sur Android TV en hauteur logique ≤ 620 px
  (typiquement 960 × 540), la règle `@media (max-height: 620px)`
  écrasait les marges anti-overscan par `14px 26px`. Les marges sûres
  TV sont désormais maintenues jusqu'à 440 px de hauteur, avec repli
  `vh` avant `dvh` pour les WebView plus anciens.
- **Boutons *Question suivante* et *Pause* protégés** : la barre
  `.host-controls` en phase `reveal` reçoit désormais la même marge
  basse, la hauteur bornée, le `flex-wrap: nowrap` et les ombres
  adoucies que le podium, sans découpage par `overflow: hidden`.
- **Carte bonne réponse et avancée rééquilibrées** : suppression du
  plafond `max-height: 24dvh` / `overflow: hidden` sur `.correct-card`
  et passage de `.progress-card` en `flex: 1 1 0%` pour céder toujours
  la place nécessaire au bandeau haut et aux boutons du bas.

Bande-son studio v26 (`audio/*.wav`) conservée à l'identique. Aucun
nouvel APK requis : pousser l'archive sur GitHub Pages suffit.

## v28 : retour à l'accueil, palmarès des victoires et emojis joueurs

Trois nouveautés conviviales pour les soirées quiz :

- **Bouton « 🏠 Accueil » en fin de partie (et dans le salon)** : sur
  l'écran du podium, l'hôte dispose désormais de **🔁 Rejouer**,
  **🏆 Palmarès**, **Salon** et **🏠 Accueil**. Revenir à l'accueil
  ferme proprement la session et ramène automatiquement les téléphones
  connectés à l'écran d'accueil avec un message d'information ; chaque
  joueur dispose aussi d'un bouton **🏠 Retour à l'accueil** sur son
  téléphone.
- **Historique des victoires & Palmarès (`🏆 Palmarès`)** : accessible
  à tout moment depuis la barre du haut ou directement depuis le podium.
  Chaque partie terminée est enregistrée localement (`localStorage`,
  jusqu'à 100 parties) pour afficher le **classement des champions**
  (nombre de victoires, parties jouées et record de points) ainsi que
  l'**historique des dernières parties**, avec navigation télécommande
  complète et effacement sécurisé en deux clics.
- **Emoji drôle personnalisé à l'inscription** : lors de l'entrée du
  prénom sur téléphone, chaque joueur peut choisir un emoji amusant
  parmi 20 icônes (mémorisé avec le prénom pour les parties suivantes).
  L'emoji suit le joueur partout : dans le salon, sur les pions du
  plateau, dans la barre des répondants, sur l'avancée entre les
  questions, sur le podium et dans le palmarès.

Bande-son studio v26 (`audio/*.wav`) et marges sûres TV v27 conservées
à l'identique. Aucun nouvel APK requis : pousser l'archive sur GitHub
Pages suffit.

## v29 : correctif d'affichage au lancement de question et K-pop 100 % groupes & stars

- **Bug d'affichage corrigé au lancement de chaque question** : les
  pastilles des joueurs n'ayant pas encore répondu utilisaient la classe
  CSS `waiting`, qui entrait en conflit avec la grande carte d'attente
  du salon (`#screen-game .waiting` avec `flex: 1`, `flex-direction: column`
  et de grandes marges). Cela faisait gonfler les bulles des joueurs en
  attente et écrasait les 4 boutons de réponse jusqu'à ce qu'ils
  répondent. La classe est renommée `pending`, les règles d'attente sont
  limitées à `.card.waiting`, les pastilles BONUS/MALUS deviennent
  compactes (`⭐ BONUS ×2` / `💥 MALUS −400`) pour ne plus être coupées
  sur smartphone, et la note d'écoute vocale passe proprement à la ligne.
- **Catégorie K-pop recentrée sur les groupes et les stars** :
  suppression complète des questions de vocabulaire ou de traduction de
  mots coréens (`annyeong`, `sarang`, `gamsahamnida`, `bias`, `maknae`,
  `lightstick`…). La catégorie compte maintenant **264 questions
  uniques** consacrées exclusivement aux groupes, membres, leaders,
  tubes, solos, fandoms et agences (BTS, BLACKPINK, Stray Kids, TWICE,
  aespa, IVE, LE SSERAFIM, NewJeans, SEVENTEEN, ATEEZ, ENHYPEN, TXT,
  ITZY, EXO, Red Velvet, BIGBANG, SHINee, (G)I-DLE, TREASURE, ILLIT,
  LNGSHOT, PSY, IU, HUNTR/X…).

Bande-son studio v26 (`audio/*.wav`), marges sûres TV v27, palmarès et
emojis joueurs v28 conservés à l'identique. Aucun nouvel APK requis :
pousser l'archive sur GitHub Pages suffit.

## v30 : police des questions réduite et podium final non écrasé

- **Police des questions réduite (~20–25 %)** : taille des questions
  abaissée sur smartphone (`15–22 px`), tablette/ordinateur (`17–36 px`)
  et TV (`21–44 px`), pour garder les énoncés longs entièrement lisibles
  sans tasser les 4 boutons de réponse.
- **Podium final corrigé (capture v29)** : le classement complet en bas
  du podium était écrasé par `overflow: hidden` lorsque le bloc
  *Bonus tortue futée* s'affichait. L'encart bonus et les marches du
  podium sont désormais plus compacts, la carte du podium autorise le
  défilement interne sur smartphone/tablette, et le classement final
  passe en une colonne lisible (2 colonnes aérées conservées sur TV).
- **Barre du haut mobile** : « Quiz TV » reste sur une seule ligne à
  côté des boutons Palmarès et Son.

Bande-son studio v26 (`audio/*.wav`), marges sûres TV v27, palmarès et
emojis v28, et K-pop 100 % groupes & stars v29 conservés à l'identique.
Aucun nouvel APK requis : pousser l'archive sur GitHub Pages suffit.

## v31 : mode Fun (Uno & jokers), +243 nouvelles questions et trophées podium

Grande mise à jour party-game, tout en préservant les 4 gros boutons de
réponse sur smartphone :

- **+243 nouvelles questions rédigées** réparties dans les
  17 catégories (Film, Série TV, Cinéma, Stars, Musique, K-pop, Sport,
  Culture générale, Géographie, Histoire, Sciences, Animaux, Cuisine,
  Jeux vidéo, Littérature, Nature et Absurde), sans aucun doublon.
- **Réglage « Ambiance du jeu » sur l'accueil** : choix mémorisé entre
  **🎉 Fun (Uno & jokers)** (activé par défaut) et **🎯 Classique**
  (uniquement bonus/malus, sans jokers ni switch).
- **Nouvelles manches spéciales en mode Fun** :
  - **🔄 SWITCH UNO** : en cours de partie (jamais à la 1re ni à la
    dernière question), rotation générale des scores ou échange choc du
    leader avec un autre joueur !
  - **🐢 PLUS LENT GAGNE** : inversion du chrono — parmi les bonnes
    réponses, plus tu oses attendre la fin, plus tu gagnes de points.
  - **💣 BOMBE LEADER** : si le 1er au classement se trompe, il perd
    300 pts et les challengers qui trouvent se partagent un butin ; s'il
    répond juste, il désamorce et prend +200 pts.
  - **🌀 BROUILLARD** : ordre et couleurs des 4 réponses mélangés
    différemment sur chaque téléphone (anti-copie).
  - **🎰 QUITTE OU DOUBLE** : bouton compact *Parier* directement dans
    la barre du haut (+500 pts si bonne réponse, −300 pts sinon).
- **Bonus dynamiques** : **🔥 Série en feu** (+150 pts et badge `🔥×3`
  dès 3 bonnes réponses d'affilée) et **🤡 Bonus réponse la plus nulle**
  (+200 pts de consolation, 1 fois par joueur, s'il se trompe seul
  contre tous).
- **3 jokers individuels (1 fois chacun par partie)** sans réduire les
  4 boutons de réponse :
  - **🧊 Bloquer** (armé entre deux questions) : recouvre la zone de
    réponses de la cible par un glaçon qu'elle doit tapoter 5 fois vite
    pour briser la glace avant de répondre.
  - **🥷 Braquage** (armé entre deux questions) : vole 250 pts au leader
    si tu réponds juste à la question suivante.
  - **✂️ 50/50** (armé entre deux questions ou activable en direct dans
    la barre du haut) : élimine 2 mauvaises réponses sur ton téléphone.
- **🏅 Trophées drôles sur le podium** : *⚡ Doigt le plus rapide*,
  *🔥 En feu*, *🤡 Champion du pif* et *🧊 Roi du sabotage*, en plus du
  *🐢 Bonus tortue futée*.

Bande-son studio v26 (`audio/*.wav`) conservée à l'identique. Aucun
nouvel APK requis : pousser l'archive sur GitHub Pages suffit.

## v32 : +87 questions drôles & insolites dans les 17 rubriques + question spéciale

- **Question drôle personnalisée ajoutée** dans *Absurde* :
  *« Qui a dit : "La place de la femme, c'est la cuisine" ? »* (avec les
  4 propositions : Mathis Jallois, Dorian Jallois, Mamadou du Bled et
  Elisa Jallois). Elle est mise en avant automatiquement sur la
  première partie lancée avec *Absurde* ou *Cuisine* activé, puis
  revient dans le tirage normal une fois posée.
- **+86 questions drôles et insolites ajoutées dans toutes
  les rubriques** (5 par catégorie dans Animaux, Cuisine, Histoire,
  Géographie, Sciences, Sport, Film, Série TV, Cinéma, Musique, Stars,
  K-pop, Jeux vidéo, Littérature, Nature et Culture générale, + 6 autres
  dans Absurde), portant la banque rédigée à **724 questions**
  en plus des générateurs automatiques.

Mode Fun (Uno & jokers) v31 et bande-son studio v26 (`audio/*.wav`)
conservés à l'identique. Aucun nouvel APK requis : pousser l'archive
sur GitHub Pages suffit.

## v33 : stabilité absolue des 4 boutons de réponse en multijoueur

Suppression de tous les décalages d'affichage pouvant faire bouger les
4 boutons de réponse entre la lecture vocale de la question et le moment
de cliquer (ou pendant que plusieurs joueurs répondent) :

- **Mise à jour sur place sans reconstruire le DOM (`updateQuestionInPlace`)** :
  tant que la même question est affichée, la fin de la lecture vocale,
  le clic sur une réponse, le pari `🎰`, le `✂️ 50/50`, le bris du
  glaçon `🧊` ou la réponse des autres joueurs ne détruisent plus
  `#screen-game` ; seuls les états (`disabled`, classes, texte de statut)
  sont mis à jour en place.
- **Bandeau de statut fixe (`#questionStatus`)** : toujours présent sur
  une seule ligne à hauteur verrouillée (au lieu d'apparaître pendant la
  lecture vocale puis disparaître au moment de cliquer).
- **En-tête `.game-head` et barre des répondants `.answered-bar`
  verrouillés sur 1 ligne fixe** : fini les retours à la ligne qui
  faisaient sauter les boutons quand `✂️ 50/50` apparaissait ou quand un
  joueur passait de `…` à `✓` (icône à largeur fixe `.ans-ico`, bouton
  `50/50` présent dès le début de la question mais désactivé pendant la
  lecture).
- **Ordre des réponses figé par question** et plateau `.board-card`
  confiné (`overflow: hidden`) pour que 8 pions empilés ne changent
  jamais la hauteur de l'écran.

Contenu v32 (724 questions rédigées + générateurs), mode Fun v31 et
bande-son studio v26 (`audio/*.wav`) conservés à l'identique. Aucun
nouvel APK requis : pousser l'archive sur GitHub Pages suffit.

## v34 : question surprise unique (one-shot)

Ajout d'un mécanisme de question unique (*one-shot*) injectée dans la
prochaine série de questions puis définitivement retirée une fois posée
(stockage dédié `quiztv-oneshot-*` + mémoire de session, hors banque
`POOL` pour ne jamais être recyclée dans les parties suivantes).
Base v33 (stabilité multijoueur, mode Fun, 724 questions rédigées et
bande-son studio `audio/*.wav`) conservée à l'identique.

## v35 : 4 niveaux de difficulté (Facile, Normal, Expert, Surdoué) et +170 questions pointues

Ajout d'un sélecteur **Niveau des questions** sur l'accueil (mémorisé
dans `localStorage`, affiché dans le salon, pendant les questions et
enregistré dans le palmarès) :

- **🟢 Facile** (*détente*) : questions accessibles en famille,
  capitales les plus connues, calculs simples, conversions de base et
  chiffres romains de 2 à 24.
- **🔵 Normal** (*équilibré*, par défaut) : mélange grand public et
  intermédiaire.
- **🟠 Expert** (*corsé*) : questions pointues dans les 17 catégories,
  capitales moins évidentes, dates historiques, calculs et suites
  avancés, chiffres romains jusqu'à 599.
- **🧠 Surdoué** (*très dur*) : défi érudit sur les 17 catégories
  (sciences, histoire, géographie extrême, cinéma d'auteur, littérature,
  musique, K-pop, jeux vidéo, gastronomie, nature, sport, absurde),
  calculs mentaux complexes (2 chiffres × 2 chiffres, carrés), suites de
  type Fibonacci, conversions avancées (heures → secondes, m² → cm²) et
  chiffres romains jusqu'à 3 499.
- **+170 nouvelles questions rédigées Expert & Surdoué** (5 Expert +
  5 Surdoué dans chacune des 17 catégories), portant la banque rédigée
  à **894 questions** en plus des générateurs gradués par niveau. Le
  compteur sur chaque catégorie s'adapte dynamiquement au niveau choisi,
  et si une seule catégorie courte est sélectionnée, le tirage complète
  automatiquement avec le niveau voisin pour garantir le nombre de
  questions demandé.

Mise en page TV réorganisée sur 2 rangées de réglages propres (4
colonnes), base v34 (stabilité multijoueur, mode Fun, question unique
et bande-son studio `audio/*.wav`) conservée à l'identique.

## v36 : correctif d'affichage vide des catégories (erreur de syntaxe JS)

- **Correction critique** : une apostrophe non échappée (`l'hôte`) dans
  une chaîne JavaScript de `renderGame` (introduite lors de la refonte
  v33) provoquait une `SyntaxError` au chargement du script, empêchant
  `init()` et `buildCategoryGrid()` de s'exécuter et laissant la grille
  des catégories vide sur l'écran d'accueil. L'apostrophe est corrigée
  et l'ensemble des blocs `<script>` est vérifié sans aucune erreur.
- **Ajustement visuel TV** : légère réduction de la police dans le bloc
  *Durée de la partie* en mode TV pour que « Classique » reste toujours
  entier sans rognage sur la droite.

Les 4 niveaux (Facile, Normal, Expert, Surdoué), les 894 questions
rédigées + générateurs, la question unique, le mode Fun (Uno & jokers)
et la bande-son studio v26 (`audio/*.wav`) sont conservés à l'identique.

## v37 : fenêtre des bonus pendant la lecture et pénalité « trop rapide » (bonus au plus lent)

- **Fenêtre des bonus affichée pendant la lecture des questions** :
  pendant que la voix lit la question (`waitingVoice`), une fenêtre
  superposée sur la zone des réponses (sans jamais faire bouger les 4
  gros boutons en dessous) affiche clairement :
  - sur la **TV et les téléphones**, la règle de la manche spéciale en
    cours (ex. *🐢 BONUS AU PLUS LENT*, *⭐ BONUS ×2*, *🔄 SWITCH UNO*,
    *💥 MALUS*, *💣 BOMBE LEADER*, *🌀 BROUILLARD*, *🎰 QUITTE OU DOUBLE*,
    également annoncée à voix haute avant la question) ;
  - sur les **téléphones** en mode Fun, les **3 jokers utilisables dès
    la lecture** : **🧊 Bloquer** (gèle immédiatement un adversaire sur
    cette question), **🥷 Braquage** (armé pour cette question),
    **✂️ 50/50** (élimine 2 mauvaises réponses tout de suite) ainsi que
    **🎰 Parier** sur les manches Quitte ou double.
  La fenêtre se ferme automatiquement dès la fin de la lecture (avec un
  bouton *👁️ Voir les réponses* pour la masquer plus tôt, et une puce
  *🃏 Bonus* dans l'en-tête pour la rouvrir avant de répondre).
- **Manche « 🐢 BONUS AU PLUS LENT » avec perte de points si trop rapide** :
  clairement indiquée dans la fenêtre des bonus, à voix haute, dans la
  puce d'en-tête et sous les boutons. Répondre dans le premier tiers du
  chrono (`< 35 %` du temps) fait **perdre entre 150 et 300 points**
  (même avec la bonne réponse !). Patienter au-delà rapporte de 250 à
  1 000 points sur bonne réponse, plus **+250 points bonus** pour le
  joueur le plus lent de la manche, avec un bandeau récapitulatif entre
  les questions.

Base v36 (4 niveaux, 894 questions rédigées + générateurs, stabilité
multijoueur, palmarès, emojis joueurs et bande-son studio `audio/*.wav`)
conservée à l'identique.

## v38 : recharge de bonus (jokers) en cours de partie

En mode **🎉 Fun**, les bonus (`🧊 Bloquer`, `🥷 Braquage`, `✂️ 50/50`)
ne sont plus limités à un seul usage sur toute la partie — ils se
rechargent automatiquement en cours de jeu (jusqu'à **2 exemplaires**
en stock par type, en redonnant en priorité les bonus déjà dépensés) :

- **🎁 Ravitaillement automatique** : distribué après la question 3 en
  partie rapide (5 Q), après la question 5 en partie classique (10 Q),
  et après les questions 6, 12 et 16 en partie longue (20 Q). Chaque
  joueur reçoit **+1 bonus**, et le dernier au classement (s'il est en
  retard) reçoit **+2 bonus** pour relancer la remontada, avec un
  bandeau dédié **🎁 RAVITAILLEMENT BONUS !** entre deux questions.
- **🎁 Manche spéciale « Coffre Bonus »** : toute bonne réponse sur
  cette question offre immédiatement **+1 bonus** supplémentaire.
- **🔥 Recharge sur série en feu** : toutes les 3 bonnes réponses
  d'affilée (`×3`, `×6`, `×9`…), le joueur regagne **+1 bonus** en plus
  des +150 pts.
- **Compteur de stock en direct** : la puce **🃏 Bonus (N)** dans
  l'en-tête du téléphone, la fenêtre des bonus pendant la lecture et la
  barre entre deux questions affichent le nombre exact de charges
  disponibles (`1×`, `2×`).

Base v37 (fenêtre des bonus pendant la lecture, pénalité trop rapide
sur *Bonus au plus lent*, 4 niveaux, 894 questions rédigées + générateurs
et bande-son studio `audio/*.wav`) conservée à l'identique.

## v39 : bouclier Switch Uno à cliquer (façon glaçon)

Lors d'une manche **🔄 SWITCH UNO**, les joueurs peuvent désormais
protéger leur score en relevant un mini-défi de rapidité tactile
identique au glaçon — sans jamais déplacer ni rétrécir les 4 boutons
de réponse :

- **Bouton « 🛡️ Garder »** : accessible dès la fenêtre des bonus
  pendant la lecture vocale (pour armer le bouclier dès le top départ)
  et via une puce dorée dans l'en-tête pendant le chrono.
- **Calque bouclier à 8 clics** : superposé sur la zone des réponses
  (avec bouton *✕ Annuler* en cas d'erreur), il faut **tapoter vite
  8 fois** pour verrouiller son score avant les autres.
- **Course aux boucliers (places limitées)** : au maximum la moitié
  des joueurs connectés (`Math.max(1, Math.floor(N / 2))`, soit 1 place
  à 2–3 joueurs, 2 places à 4–5 joueurs, 3 places à 6–7 joueurs, 4 à 8)
  peuvent obtenir le bouclier. Le badge **🛡️** apparaît en direct sur
  la télé et les téléphones à côté du prénom de ceux qui ont sauvé leur
  score.
- **Résolution du Switch** : les joueurs protégés gardent leur score ;
  l'échange ou la rotation s'effectue uniquement entre les joueurs non
  protégés (et si moins de 2 joueurs restent vulnérables, le Switch Uno
  est bloqué avec un bandeau dédié).

Base v38 (recharge de bonus en cours de partie, fenêtre des bonus
pendant la lecture, pénalité trop rapide sur *Bonus au plus lent*,
4 niveaux, 894 questions rédigées + générateurs et bande-son studio
`audio/*.wav`) conservée à l'identique.

## v40 : braquage aléatoire jusqu'à 3 000 pts, bonus de séries renforcés et malus niveau Surdoué

- **🥷 Braquage à suspense (jusqu'à 3 000 points)** : lorsque tu
  actives **🥷 Braquage** (pendant la lecture ou entre deux questions),
  tu choisis désormais la **cible à braquer** dans la liste des joueurs.
  Si tu réponds juste, le montant volé est **tiré au sort entre 300 et
  3 000 points** (par paliers de 50 pts, plafonné au score de la
  victime), avec un bandeau **🥷 HOLD-UP !** et un jingle spécial sur
  l'écran de révélation (mention `💰 JACKPOT !` dès 2 000 pts volés).
- **🔥 Bonus d'enchaînement dès 2 bonnes réponses** (actif dans tous
  les modes) :
  - **2 d'affilée (`🔥×2`)** : **+100 pts** + badge flamme en direct.
  - **3 d'affilée (`🔥×3`)** : **+200 pts** + **🎁 +1 bonus (joker)**
    en mode Fun.
  - **4 d'affilée (`🔥×4`)** : **+300 pts**.
  - **5+ d'affilée (`🔥×5+`)** : **+400 pts** + **🎁 +1 bonus (joker)**
    à 5, 7, 9… bonnes réponses d'affilée en mode Fun.
- **💥 Questions Malus très difficiles même en mode Facile** : chaque
  manche **💥 MALUS** est automatiquement remplacée au tirage par une
  question de niveau **🧠 Surdoué** (ou **🟠 Expert** en secours), y
  compris quand la partie est lancée en **🟢 Facile** ou **🔵 Normal**.
  La pastille de difficulté de l'en-tête passe alors en **🧠 Surdoué**
  sur cette question et la voix prévient *« manche malus très difficile,
  niveau surdoué »*.

Base v39 (bouclier Switch Uno à cliquer, recharge de bonus, fenêtre des
bonus pendant la lecture, 4 niveaux, 894 questions rédigées +
générateurs et bande-son studio `audio/*.wav`) conservée à l'identique.

## v41 : bonus « Bloquer » et « Braquage » toujours visibles au début de chaque question

Correctif de visibilité et de timing de la fenêtre des bonus au
lancement de chaque question :

- **Ouverture garantie dans tous les modes vocaux** : en mode
  *Question* (comme en *Tout lire*), la fenêtre des bonus reste ouverte
  pendant toute la lecture jusqu'à la fin de l'énoncé (et non plus
  quelques millisecondes au démarrage) ; si la voix est désactivée ou
  coupée en mode Fun (ou sur une manche spéciale), une phase de
  préparation de 3,5 s ouvre automatiquement la fenêtre des bonus avant
  le départ du chrono.
- **Boutons `🧊 Bloquer`, `🥷 Braquage` et `✂️ 50/50` placés en haut de
  la fenêtre des bonus** (alignement `flex-start` + mise en page
  compacte), pour ne jamais être poussés hors cadre sous l'encart d'une
  manche spéciale sur smartphone.
- **Puce `🃏 Bonus (N)` placée en premier à gauche dans l'en-tête**
  sur téléphone (devant le numéro, la catégorie et le niveau), afin
  qu'elle ne soit plus repoussée hors écran sur les petits écrans.
- **Cliquetis/fermeture corrigés** : initialisation immédiate du cache
  DOM de `#bonusOverlay` (plus de reconstruction pendant le tap) et
  maintien de la fenêtre de choix de cible (`#targetModal`) ouverte si
  la lecture se termine pendant que tu sélectionnes qui bloquer ou
  braquer.

Base v40 (braquage aléatoire jusqu'à 3 000 pts, bonus d'enchaînement,
malus niveau Surdoué, bouclier Switch Uno, 4 niveaux, 894 questions
rédigées + générateurs et bande-son studio `audio/*.wav`) conservée à
l'identique.

## v42 : avancée des joueurs non rognée sur mobile et bouclier Switch limité à 5 s pour répondre

- **Correctif d'affichage sur l'écran entre deux questions (capture v41)** :
  - Lorsqu'un bandeau événement (*🎁 Ravitaillement*, *🔄 Switch Uno*,
    *🥷 Hold-up*) s'affichait au-dessus de *Avancée des joueurs* sur
    smartphone, les lignes de joueurs étaient écrasées et leurs barres
    de progression / médailles étaient rognées. Sur mobile et tablette,
    *Avancée des joueurs* défile désormais proprement avec une hauteur
    minimale confortable par ligne, les bandeaux sont plus compacts et
    les prénoms disposent de plus de largeur.
  - Les boutons de joker armés (ex. *🧊 Bloquer · Cible : …*) gardent
    leur fond jaune doré bien contrasté au lieu d'être grisés.
- **Défi 5 secondes après protection du score (`🛡️` sur Switch Uno)** :
  - Le bouclier ne peut plus être déclenché *après* avoir déjà répondu.
  - Dès qu'un joueur termine ses 8 clics pour protéger son score du
    Switch Uno, son chrono personnel pour répondre tombe immédiatement
    à **5 secondes maximum** (`🛡️ 5 s` en rouge pulsant + tic-tac) —
    validé côté hôte comme sur téléphone (pause comprise). Passé ces
    5 secondes, ses boutons se verrouillent : son score reste protégé
    du Switch, mais il ne peut plus marquer de points sur la question.

Base v41 (fenêtre des bonus au début de la question, braquage aléatoire
≤ 3 000 pts, bonus d'enchaînement, malus niveau Surdoué, 4 niveaux,
894 questions rédigées + générateurs et bande-son studio `audio/*.wav`)
conservée à l'identique.
