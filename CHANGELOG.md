# Changelog

Toutes les évolutions notables du projet sont documentées ici.

## [1.38.5] - 2026-12-08

### Modifié
- **C2S11 (09/12) recalée sur Nolio**, avec les consignes de Céline du 08/12. La séance passe de 61 à 72 min (Nolio : 1 h 10).
  - Équilibre : 7 min au lieu de 3, soit 7 fois (20 s pied gauche genou levé, 10 s de stepper, 20 s pied droit, 10 s de stepper).
  - Gammes en côte : 10 min au lieu de 3, soit 10 fois (15 s en montée, 45 s de récup en redescendant), dans l'ordre : montées de genoux jambe gauche, jambe droite, les deux, talons-fesses jambe gauche, jambe droite, les deux, montées de genoux puis talons-fesses avec un arrêt bref tous les 5 appuis, schtroumpf, schtroumpf.
- Moteur : `sayDuration: false` est maintenant respecté sur les items d'une `sequence` (utilisé seulement par cet équilibre ; les autres séances ne changent pas).
- 13 nouvelles phrases enregistrées avec les deux voix (641 phrases).

## [1.38.4] - 2026-12-07

### Ajouté
- **Protocole veille de course (18/12)**, d'après le Nolio de Charles (veille du Trail du 19/12) : course facile de 20, 25 ou 30 min (option, 20 par défaut), puis 6 accélérations de 15 s assez vite mais relâché (pas de sprint), chacune suivie de 45 s de retour en marchant au point de départ. Environ 26 min. 12 nouvelles phrases enregistrées avec les deux voix (631 phrases).

## [1.38.3] - 2026-12-07

### Ajouté
- **C2S11 (PMA en côte) datée du 09/12**, d'après le Nolio de Charles. Le corps de séance de Nolio est identique à celui du player ; on garde la préparation de 12 min du découpage de Céline (Nolio en annonce 16).

## [1.38.2] - 2026-12-07

### Ajouté
- **Séances datées** relevées dans le Nolio de Charles (la semaine du 07/12 et la suivante) : PAVEL 12' le 07/12 (21 min avec échauffement), CORE 30 s / 30 s en 4 tours le 10/12 et en 3 tours le 16/12. Remontée de Charles : « j'ai un PAVEL à faire mais il n'apparaît pas dans ma liste ».

## [1.38.1] - 2026-12-02

### Modifié
- **WOD KB Force (03/12)** : pause entre l'échauffement et les squats bulgares pour se mettre en place (banc, kettlebell). Le player s'arrête sur « Échauffement terminé. Mets-toi en place pour les squats bulgares, et appuie sur Démarrer quand tu es prêt. » et reprend sur Démarrer. Phrase enregistrée avec les deux voix (619 phrases).

## [1.38.0] - 2026-11-27

### Ajouté
- **Annonce de mi-séance** sur les séances de course : « Tu es à 50 % de ta séance. Aller-retour : c'est l'heure du demi-tour. » (demande de Charles, pour ceux qui partent en aller-retour).
  - Ne compte **que la sortie** : tout ce qui suit le dernier checkpoint (« Sors… »), la préparation à la maison est exclue. Sans checkpoint, toute la séance compte.
  - Séance de course = au moins 50 % du temps de sortie en steps de course (I1-I5, course, trot, EPIC, côtes…) et 10 min de sortie. Les 26 séances C1/C2 l'ont ; PAVEL, CORE, WOD et circuit élastique non.
  - Placement : 2 s après le début d'un step, en file derrière son annonce, avant le « Prépare-toi » et le décompte, jamais juste avant l'intro d'un bloc ; fenêtre de 2 à 4 s sur les 15-15. Une seule fois ; abandonnée si la moitié est dépassée de plus de 2 min (retour de veille).
  - Phrase enregistrée avec les deux voix (`collect-phrases` : phrase ajoutée).
- **Félicitations de fin variées** (idées de Charles) : 10 phrases tirées au sort au lieu de « Séance terminée. Bravo. » toujours identique (« Félicitations, tu as survécu ! », « Trop facile ! Allez, on refait un tour ? », « Bravo, t'es un monstre. », « Tes jambes te détestent, ton cœur te remercie. »…), jamais deux fois la même d'affilée (`sportSessionLastCongrats`). Toutes pré-enregistrées : `collect-phrases.cjs` ajoute `END_PHRASES` à chaque séance (618 phrases, +10 avec la mi-séance).

## [1.37.0] - 2026-11-24

Corrections de la revue du 24/11 (sécurité, fiabilité, mobile). Aucune phrase prononcée modifiée ni ajoutée (`tools/collect-phrases.cjs` : 608 phrases, inchangé).

### Sécurité
- **Mode « Coller depuis Nolio »** : le titre, les conseils et le sous-titre du Plan étaient injectés en `innerHTML` ; un texte collé contenant une balise (`<img onerror=…>`) s'exécutait. Le bloc est maintenant construit avec `createElement` + `textContent` (compatible avec le faux DOM de l'appli iPhone). Les autres `innerHTML` restants ne font que vider des conteneurs.

### Fiabilité
- **Démarrer attend les voix** (séances de la bibliothèque) : bouton désactivé avec la progression (« Voix… 60 % ») tant que les clips chargent, 15 s au plus (au-delà, le chargement continue en fond). Avant, un Démarrer trop rapide lançait la synthèse vocale, qui coupe Apple Music sur iPhone.
- Chargement en `Promise.allSettled`, **2 nouvelles tentatives par clip** (téléchargement + décodage, délai d'abandon 8 s) ; un clip manquant ne fait passer en synthèse vocale **que sa phrase**, plus toute la séance.
- **Changer de voix en pleine séance** : l'ancienne voix reste active jusqu'à ce que la nouvelle soit chargée, puis bascule d'un coup (avant : synthèse vocale pendant le chargement).
- **Clips décodés à 22 050 Hz** (leur fréquence d'origine) au lieu de 44,1 kHz : deux fois moins de mémoire. Repli 44,1 kHz si le navigateur refuse.
- **Chrono sur l'heure réelle** (`Date.now()`) : après un écran verrouillé ou un onglet gelé, le temps écoulé était jeté et la séance reprenait là où elle s'était figée. Il est maintenant **rattrapé en silence** (`catchUp`) : les étapes écoulées sont sautées sans annonce, seule l'étape où l'on retombe est annoncée, et une ligne discrète l'indique sous les boutons (« ⏱ 1 min 35 rattrapées pendant la mise en veille », 30 s). Un checkpoint atteint pendant la veille arrête le rattrapage (pause comme d'habitude).
- **Reprise après rechargement** : étape, temps restant, options et date notés à chaque étape, à chaque pause et quand la page passe en arrière-plan (`sportSessionProgress`). Au rechargement, si une séance du jour était en cours depuis moins de 3 h : « C2S7 commencée tout à l'heure. Reprendre au bloc N ? » (Reprendre / Non merci). La reprise se fait en pause, Démarrer redit l'étape en cours. Séances de la bibliothèque seulement.
- `localStorage` passe par un helper `store` (try/catch) : navigation privée ou stockage bloqué ne cassent plus le chargement.

### Ergonomie
- **Reset protégé** : premier appui = « Recommencer ? » (bouton rouge) pendant 3 s, second appui = reset. Pas de `confirm()` (absent de l'appli iPhone). Reset direct si rien n'a démarré.
- **Sur téléphone, la carte Player passe en tête** dès qu'une séance est chargée (elle était tout en bas, après les réglages, le plan et 70 % d'écran de vidéos), logo réduit, nom de la séance + lien « Changer de séance » qui remonte au sélecteur.
- **Boutons du player plus grands sur téléphone** : 56 px de haut, Démarrer / Pause / Reset sur une ligne, RWD / FWD dessous.
- **Séance proposée** : sans séance du jour, la séance d'hier ou d'avant-hier si elle n'a pas été démarrée sur ce téléphone (`sportSessionStarted`, ids notés au Démarrer), avec le message « PAVEL du 25/11/26 pas encore faite : la voici. » ; sinon la prochaine. Un choix manuel reste valable la journée.
- **Contraste des boutons orange** : texte blanc sur `#ff6b00` ≈ 2,9:1 → fond `#cc4e00` → `#b93d0a` (≥ 4,5:1, WCAG AA). L'orange vif reste l'accent (icônes, bordures).
- Accents : « Prêt », « Démarrer », « Appuie sur Démarrer ».
- Logo rapatrié dans le repo (`img/logo-0to100.png`) : plus de dépendance au site gs-paths.fr.

### Supprimé
- Code mort de la version École de Trail (dépôt supprimé le 26/10) : `brands/ecole-de-trail/`, `tools/build-edt.cjs`, `ASSET_BASE` / `window.PLAYER_ASSET_BASE`, sections du README.

### Appli iPhone (player-ios)
- `overrides.js` : `nowMs()` = horloge native (`performance.now()`), l'appli tournant en arrière-plan ; garde la simulation `jsc-sim.cjs` déterministe. Les voix y sont natives : Démarrer n'attend rien. Le Reset de l'appli appelle toujours `resetTimer()` directement (pas de double appui côté SwiftUI).

## [1.36.0] - 2026-11-24

### Modifié
- **Sélecteur de séances en trois groupes** : « Aujourd'hui », « À venir » (par date, puis les séances pas encore datées), « Archives » (séances passées, la plus récente en premier). Idée de Charles.
- **La séance du jour est proposée d'office** à l'ouverture. Un choix manuel ne vaut que pour la journée (`sportSessionLibraryPickDay`) : le lendemain, le sélecteur repart sur la séance du jour. Sans séance ce jour-là : la prochaine séance datée.
- (1.35.0 reste réservée à la branche `zones-fc`.)

## [1.34.2] - 2026-11-15

### Ajouté
- **Vidéos de l'échauffement PAVEL**, tirées du doc vidéos de Céline : « Éducatif swing : hip hinge » (hip hinge), « Pont pelvien statique » (pont fessier iso), pont pelvien dynamique (pont dynamique explosif), préparation swing (dead swing, la règle couvre maintenant « swing » au singulier). Pas de vidéo dans le doc pour le bird dog, le soulevé de terre et le tirage.

## [1.34.1] - 2026-11-15

### Modifié
- **PAVEL : l'échauffement PAVEL de 9 min est systématique** (demande de Charles, contenu identique au doc de Céline du 11/11). L'option reste dans le menu (« Non » pour s'en passer). Tous les PAVEL datés font 21 min (12 min de travail) ou 27 min (18 min) : 11/11, 15/11, 20/11, 25/11, 28/11.
- Échauffement : précisions du doc ajoutées à la voix : « gainage à genoux, pieds décollés » pour les éducatifs pompes, rythme d'environ 15 s par soulevé de terre et par tirage, environ 20 s par dead swing.

## [1.34.0] - 2026-11-13

Plannings Nolio mis à jour jusqu'au 06/12.

- **C2S7 → C2S14 publiées** (préparées le 29/10 d'après le doc de Céline, voir plus bas) et datées d'après Nolio : C2S7 le 24/11, C2S8 le 27/11, C2S9 le 01/12, C2S10 le 05/12. C2S11 → C2S14 pas encore dans Nolio : en fin de sélecteur, sans date. Nolio écrit les circuits C2S7 et C2S9 en distances et répétitions ; on garde le découpage chronométré validé par Céline.
- **PAVEL avec échauffement 9 min** : nouvelle option (hip hinge, pont fessier iso, pont dynamique, bird dog, éducatifs pompes, soulevé de terre, tirage, dead swing), activée par défaut sur les PAVEL du 25/11 (21 min) et du 28/11 (27 min).
- **CORE : 20 s / 40 s ou 30 s / 30 s** selon le jour (nouvelle option) : 20/40 le 07/11 et le 06/12, 30/30 le 22/11. Nouvelle entrée CORE du 06/12 (3 tours).
- **Nouvelle séance `WOD-KB-FORCE` (03/12)** : échauffement 5 tours (air squats, good mornings, planche, superman), puis 3 séries de 6 squats bulgares par jambe, 6 deadlifts roumains par jambe, 6 squats gobelet, en tempo 3-0-1-0 ; récup entre séries réglable 2 min / 2 min 30 / 3 min. Répétitions à ton rythme (pas de décompte). ≈ 40 min.
- Voix : 608 phrases par voix.

## [1.33.1] - 2026-11-12

- **Circuit élastique (12/11)** : squat élastique et squat latéral s'enchaînent sans pause (remontée de Charles). La récup ajoutée après le squat élastique en v1.33.0 était une erreur d'interprétation du tableau Nolio. Séance : 43 min (4 tours de 7 min 30, 1 min entre les tours, 10 min de course I1).

## [1.33.0] - 2026-11-11

Remontée de Charles sur PAVEL + séances relues dans Nolio jusqu'au 22/11.

- **Décompte avant une récup** : à la fin de la 4e répétition de PAVEL, le décompte 5-4-3-2-1 laissait croire qu'une nouvelle répétition arrivait. Quand l'exercice débouche sur une récup, le player dit maintenant « Récup dans… 5, 4, 3, 2, 1 ». Vaut pour toutes les séances (CORE, circuits, récups entre les blocs), pas pour la corde à sauter (récup active).
- **Nouvelle séance `CIRCUIT-ELASTIQUE` (12/11)** : circuit élastique 30/30, 4 tours de 8 exercices avec récup ou corde à sauter en alternance, 1 min entre les tours, puis 10 min de course I1. 45 min, la durée annoncée dans Nolio.
- **PAVEL et CORE à chaque date de Nolio** : ils n'apparaissaient qu'une fois (04/11, 07/11). Nouvelles entrées PAVEL du 11/11 (12 min), du 15/11 et du 20/11 (18 min), CORE du 22/11 (4 tours, 12 min), avec la bonne durée par défaut (`LIBRARY_REPEATS` dans `sessions-library.js`, mêmes vidéos que la séance d'origine).
- **CORE en 30 s / 30 s** : Nolio a été corrigé (titre et détail disent désormais 30/30). Durées inchangées : 9 ou 12 min.
- C2S4, C2S5, C2S6 et PAVEL relus dans Nolio : rien à changer (C2S5 : Nolio dit encore 3 blocs, le player garde les 4 blocs confirmés par Céline le 16/10).
- Outil `tools/collect-phrases.cjs` réparé (DOM simulé incomplet), voix régénérée.

## [1.32.0] - 2026-11-04

Demande de l'équipe : pouvoir revenir en arrière dans les exercices.

- **Bouton « ⏪ RWD »** à gauche de FWD, comme sur un lecteur de musique : après plus de 3 s d'exercice, il reprend l'exercice en cours au début ; sinon (début d'exercice, récup, transition, pause) il revient à l'exercice précédent, annoncé à la voix comme avec FWD.
- Le timer garde son état (en cours ou en pause). Une fois la séance terminée, RWD revient au dernier exercice, en pause : Démarrer pour le refaire.
- **Boutons du player fixes** (remontée de l'équipe : selon la longueur du titre de l'exercice, sur 1, 2 ou plus de lignes, les boutons bougeaient et on tapait Pause en visant FWD). Titre de l'exercice en hauteur fixe (3 lignes, police réduite automatiquement si le texte est plus long, ex. consigne du tabata en musique), « Ensuite » sur 2 lignes maxi, compte à rebours en hauteur fixe. Les boutons qui apparaissent selon l'étape (« ▶ Voir l'exo », morceau du tabata en musique) passent **sous** Démarrer / Pause / Reset / RWD / FWD. Vérifié sur toutes les étapes de C2S1, PAVEL et CORE : FWD ne bouge plus d'un pixel.

## [1.31.1] - 2026-11-03

Remontée de l'équipe : avec « Écouter sur », on ne trouvait aucun lien vers les morceaux des tabatas en musique (le bouton n'apparaissait que dans le Player, au moment de la pause, et seulement avec l'option « En musique »).

- **Morceaux listés en haut du Plan** quand l'option Tabata est sur « En musique » : un bouton par bloc (« ▶ Bloc 1 · Cake by the Ocean (Tabata) »…) vers la plateforme choisie dans « Écouter sur », avec le conseil de les télécharger avant de sortir. Les liens suivent le changement de plateforme.
- Quand la séance propose l'option mais qu'elle est sur « Guidé par le player », le Plan l'indique (« Tabatas en musique possibles : choisis « En musique » dans l'option Tabata »).
- Sous « Écouter sur » : précise que ça concerne l'option Tabata de la C2S1, morceaux listés dans le Plan.
- Le bouton dans le Player, à la pause tabata, reste.

## [1.31.0] - 2026-11-03

Export Apple Watch, demandé par Jonathan (testé et validé sur Apple Watch Ultra 3, watchOS 26.6, avec la C2S1).

- **Bouton « ⌚ Exporter pour Apple Watch »** en bas du premier bloc, sous les Réglages (discret pour ceux qui n’ont pas de montre) : télécharge la séance chargée en fichier `.workout`, à ouvrir sur l'iPhone pour l'ajouter à l'app Exercice de la montre (course extérieure, séance personnalisée).
- **Une seule séance, préparation à la maison comprise** : le checkpoint « Sortie » devient une étape sans durée (« Sors ! Étape suivante une fois dehors ») qu'on passe à la main sur la montre.
- Les répétitions sont regroupées (tabata ×2, EPIC 20-20 ×9…), noms des étapes sans compteur (« Chaise » au lieu de « Chaise (1/8) »). Les options de séance (mode hiver, tabata en musique) sont prises en compte.
- Seulement les séances avec de la course : pas de bouton pour PAVEL, CORE ni les séances renfo collées depuis Nolio.
- Format `.workout` sans spec publique : encodage par `@bibixx/workoutkit` 0.2.0 (MIT, rétro-ingénierie), copié dans `vendor/workoutkit/` et chargé seulement au clic. Traduction timeline → plan dans `watch-export.js`.
### Préparé le 29/10, gardé de côté, publié en 1.34.0

Fin du cycle 2 : 8 nouvelles séances écrites par Céline, et plus de vidéos.

- **C2S7 → C2S14** (Google Doc de Céline du 28/10, réponses du 29/10) : circuit capacité aérobie en côte, run et renfo plio, circuit en côte (séance livre), run et renfo équilibres, PMA en côte, pyramide avec équilibres, technique de descente, simulation trail (84 min). Pas encore de date dans Nolio : elles se rangent en fin de sélecteur.
- Échauffement du cycle 2 : peut prendre un équilibre skieur (C2S13) et des gammes en côte (C2S11) ou en descente (C2S13).
- **Vidéos** : catalogue passé de 39 à 62 vidéos, avec les liens des nouvelles séances et le Google Doc « vidéos exos » de Céline : talons-fesses, montées de genoux, schtroumpf, jambes tendues, stepper, bascule du pied, descentes (cadence, engagement, double appui), jumping jacks, balistique, squats jumps, skater croisé, swings et pompes de la séance PAVEL.
- Voix : 118 nouvelles phrases enregistrées. `tools/collect-phrases.cjs` charge `videos.js` et simule `window.addEventListener` (cassé depuis la 1.30.0, le site n'était pas touché).

## [1.30.0] - 2026-10-28

Vidéos de démonstration des exercices, demandées par la team.

- **36 vidéos** relevées dans les séances Nolio (section « Liens vidéos » du coach, septembre → novembre) : 35 YouTube, 1 Vimeo, 3 reels Instagram (séance CORE). Catalogue dans `videos.js`.
- **Bloc « Vidéos des exercices »** (à la place du bloc Musique) : choix « Voir les exercices de cette séance » (par défaut, dans l'ordre de la séance) ou « Voir tous les exercices » (catalogue complet, par ordre alphabétique).
- **Player** : bouton « ▶ Voir l'exo » sur l'exercice en cours, « ▶ Voir le prochain exo » pendant une récup, une transition ou le décompte de départ.
- La vidéo s'ouvre par-dessus le player (pas de nouvel onglet) : le chrono se met en pause et repart à la fermeture ; fermer coupe le son de la vidéo. Plusieurs vidéos pour un exercice → onglets. Lien « Ouvrir ailleurs » en secours.
- **Bloc « Musique » supprimé** (suggestions de morceaux par genre, plus utilisé) avec `music-library.js`. Le choix « Écouter sur » (Spotify / Apple Music / YouTube / Deezer) passe dans les **Réglages** : il sert aux pauses « tabata en musique » de la C2S1. Le choix déjà enregistré est conservé.
- Association exercice → vidéo par le nom du step ; si plusieurs vidéos collent, on garde celles que le coach a mises dans la séance.

## [1.29.1] - 2026-10-26

- Dates des séances **C2S5** (18/11/26) et **C2S6** (21/11/26) : elles prennent leur place dans le sélecteur, après la C2S4 (14/11).

## [1.29.0] - 2026-10-16

Cycle 2 d'après le Google Doc de Céline (« seances EDT dans le player », mis à jour jusqu'à la C2S6) et ses corrections du 16/10.

- **C2S3** finalisée : 7 tours chronométrés de 5 min (fin des durées estimées et de l'option Rythme), gammes en double appui (mini saut).
- **C2S2** alignée sur le doc : mobilité de base détaillée, deux portions I2 au début, pas de renfo après la minute I5 (48 min).
- Nouvelles séances **C2S4** (run et renfo, équilibres skieur / skater), **C2S5** (4 blocs tabata 3 min + EPIC 15-15, option Mode hiver) et **C2S6** (run et core). C2S4 le 14/11 ; C2S5 et C2S6 pas encore datées (en fin de liste).
- Moteur : `edtC2Mobility()`, `EDT_SORTIE`, gammes de `edtC2Warmup()` en paramètre, `edtC2S5Block()` ; une portion de `edtRunRenfoSteps` peut sauter son renfo.
- Sélecteur : les séances sans date passent en fin de liste.

## [1.28.1] - 2026-10-16

Réponses de Céline du 16/10.

- C2S2 : planche de face, main qui tape l'épaule, confirmée (« latérale » était une erreur du titre Nolio).
- C1S11 : 8e boucle en « cadence » validée.
- Mode hiver validé, seulement par temps froid : libellé « Oui, il fait froid (moins de 10 °C) ».
- C2S3 toujours provisoire (Céline vérifie) ; les incohérences de titres Nolio (circuit élastique 5x / 4 tours, CORE 30/30 / 20/40) sont remontées à Seb.

## [1.28.0] - 2026-10-15

Cycle 2 (planning Nolio jusqu'au 13/11, lu le 14/10) et retours de Céline du 15/10.

- **C1S11** : descente ramenée de 60 à 40 s (Céline avait compté large), boucle de 2 min 40, **8 boucles** au lieu de 7 (la 8e reprend « cadence »).
- **C2S1** écrite d'après le Google Doc détaillé de Céline : nouvel échauffement du cycle 2 (`edtC2Warmup()`), gammes contrôle « arrêt bref tous les 5 appuis », 3 blocs tabata + EPIC 20-20 (`edtEpicBlock()`), 1 min de récup après chaque bloc.
- **Option « Tabata en musique »** (C2S1) : chaque tabata devient une pause ; le player affiche un bouton vers un morceau « Tabata Songs » de 4 min 02 (Cake by the Ocean, Eye of the Tiger, Final Countdown) sur la plateforme choisie dans Musique, on revient sur Démarrer. 10 s « prépare-toi à courir » à la reprise.
- **Option « Mode hiver »** (C2S1, C2S2, C2S3, note ADAPTATION HIVER des coachs) : chaise → squats, planche → climbers.
- Nouvelles séances : **C2S2** (planche de face provisoire), **C2S3** (provisoire, circuit converti en tours estimés), **PAVEL** 12/18 min, **CORE** 3/4 tours.
- Moteur : variantes par option génériques (`on: { <clé d'option>: {…} }` sur un step ou un bloc) ; `music` transmis aux checkpoints ; `sayDuration` respecté hors tours.

## [1.27.0] - 2026-10-10

- **Version École de Trail** du player (demande de Céline, pour ses élèves) : même player, page d'accueil aux couleurs EDT, sans la barre du hub 0 to 100 → https://cds-fleurier.github.io/ecole-de-trail-session-player/ . Générée par `tools/build-edt.cjs`, habillage dans `brands/ecole-de-trail/`.
- `script.js` : `window.PLAYER_ASSET_BASE` (optionnel) préfixe le chemin des voix, pour une page servie depuis un autre dossier.

## [1.26.1] - 2026-10-10

Réponses de Céline (coach École de trail) du 10/10 appliquées.

### Modifié
- **C1S9** : les 2 min entre les blocs deviennent une **récup active** (marche ou trot), plus une pause. « Vers I4 » sur les 2 derniers tours au bloc 1, sur les **3 derniers** au bloc 2.
- **Gammes EDT** (C1S9, C1S11) : 6 × (30 s de trot + 20 s de gamme) = 5 min — 2 talons-fesses, 2 montées de genoux, schtroumpf facile puis genou un peu plus haut.
- **C1S11 validée** : boucle convertie en temps, 3 min (40 s climbers, 30 s de montée — 20 s « pars en I2, accélère progressivement » + la consigne technique, puis 10 s « tu dois être en I3, finis en I3 » —, 40 s fentes arrière + montée de genou, 1 min descente, 10 s mise en place), 7 boucles, une consigne par montée. Plus d'estimation ni d'option Rythme.
- **C1S12** : pas de renfo après les 5 dernières minutes en I1 → corps de séance 41 min, 50 min avec la préparation.
- Voix enregistrée régénérée.

## [1.26.0] - 2026-10-10

Séances lues directement dans Nolio (Claude in Chrome sur le compte de l'utilisateur), lecture validée question par question avec l'utilisateur.

### Ajouté
- **C1S9** (13/10) — aller progressivement vers I3-I4 : préparation maison 14 min, 10 min I1, gammes chronométrées (6 × 50 s), 2 blocs de 6/7 tours (squats 2-0-1-0 puis climbers + 30 s I3 + 20 s I2), « vers I4 » sur les 2 derniers tours, 2 min de pause entre les blocs, 5 min I1.
- **C1S10** (17/10) — 9 portions de course I1 à I4, 1 min de renfo squats/climbers après chacune, 5 min de retour au calme.
- **C1S12** (20/10, planifiée avant la C1S11) — pyramide I1 → I5 → I1 en 11 portions, 1 min de fente + montée de genou après chacune ; fin après le dernier renfo.
- Moteur : `lastRounds: { count, name, spoken }` sur un step de tour = variante sur les N derniers tours, comptés depuis la fin (juste quel que soit le nombre de tours choisi).
- Helpers `edtHomePrep()`, `EDT_GAMMES`, `edtRunRenfoSteps()` pour les séances « EDT ».
- Voix enregistrée régénérée (237 phrases par voix).

- **C1S11** (30/10) — technique de course en côte, **version provisoire** : 7 passages (20 climbers, montée avec une consigne technique dans l'ordre de la liste du coach, 6 paires de fentes arrière + montée de genou, descente relâchée), I2 sur les 3 premiers passages puis I3, durées estimées + option Rythme.

### En attente
- C1S11 : nombre de passages et gestion de l'intensité I2 → I3 à confirmer par Céline (coach EDT), message envoyé le 10/10 avec les autres points à valider (C1S9 pause / tours / vers I4 / gammes, C1S12 fin sur le renfo).

## [1.25.2] - 2026-10-06

### Corrigé
- C1S7, consigne de l'équilibre sur un pied : la voix ne dit plus « Pas de course sur place » (évident sur un pied), seulement « Tu peux faire les bras en cadence ». Voix régénérée.

## [1.25.1] - 2026-10-06

Retour d'utilisateurs Android : « Écran actif : on » affiché, mais le téléphone se met quand même en veille.

### Corrigé
- **Le bouton Écran actif affiche l'état réel**, plus l'intention : `on` (écran tenu), `off`, `au démarrage` (tenu dès Démarrer), `en attente` (relâché en quittant l'onglet, redemandé au retour), `refusé`, `non supporté`. Avant, un refus du téléphone était avalé sans message et le bouton restait sur « on ».
- **Explication sous le bouton** quand le téléphone refuse : mode économie d'énergie (Chrome Android refuse alors le verrou d'écran) → le couper pour la séance, ou régler la mise en veille sur 10 min ; navigateur intégré d'une appli sans l'API → ouvrir la page dans Chrome/Safari. Le message d'erreur s'affichait auparavant dans la carte de saisie, invisible pendant la séance.
- Un appui sur « refusé » réessaie au lieu d'éteindre (après avoir coupé l'économie d'énergie).

## [1.25.0] - 2026-10-05

Réponses du coach sur la séance C1S7 du 06/10.

### Modifié
- **C1S7 corrigée selon le coach** :
  - mollets en **tempo 1-0-1-0** (le « 1-0-10 » était une coquille) ;
  - bloc = 3 min de renfo + 4 min d'EPIC 15-15, 4 blocs par défaut, 1 min de récup entre les blocs. La progression EPIC se fait dans le bloc ;
  - mobilité = **un seul step de 3 min « Mobilité de hanches »** (plus de découpage hanches / tronc / balistiques), puis **étirements balistiques 15 de chaque côté**, en durée estimée (~20 s par côté) ;
  - mobilité pied-cheville 1 min 30 par pied, confirmée ;
  - équilibre 30 s par côté × 3 en alternance, sans course sur place, bras en cadence possibles (le métronome tourne si « Passages cadence » est activé) ;
  - **course libre raccourcie à 7 min 20, sans option** : l'échauffement (préparation 17 min 40 + course libre) fait 25 min, comme le veut le coach.
- La séance passe de ≈ 70 à ≈ 66 min. Voix régénérée (9 nouvelles phrases par voix).

### Corrigé
- **Cache navigateur** : `index.html` charge styles et scripts avec `?v=<version>`. Avant, un iPhone pouvait garder l'ancien `sessions-library.js` jusqu'à 10 min après une mise en ligne, et ajouter `?v=` à l'adresse de la page n'y changeait rien.

## [1.24.0] - 2026-09-29

Test `diag.html` sur iPhone : la synthèse vocale du navigateur coupe Apple Music définitivement, quelle que soit la session audio ; les bips Web Audio se mélangent sans la baisser.

### Ajouté
- **Voix enregistrée pour les séances intégrées** : 183 phrases (toutes séances, toutes options) enregistrées sur Mac avec Audrey (Premium) et Daniel (Enhanced), jouées en Web Audio. La musique d'une autre app n'est plus coupée. Chargement des seules phrases de la séance choisie, décodage hors ligne (pas de contexte audio avant Démarrer).
- `tools/collect-phrases.cjs` : joue chaque séance dans un faux navigateur (Node) et relève tout ce que le player prononce → `tools/phrases.json`.
- `tools/generate-voice.cjs` : enregistre les phrases (`say` + `afconvert`), incrémental → `voice/<voix>/<hash>.m4a` + `voice/manifest.js`.
- `diag.html` : page de test son (bip / voix × session audio).

### Modifié
- Décomptes : avec la voix enregistrée, chaque chiffre interrompt la phrase en cours (fiable en Web Audio, le chiffre tombe à l'heure) ; en synthèse vocale, ils restent en file (v1.23.0).
- `INTRO_LEAD` 26 → 28 s : l'intro enregistrée la plus longue (C1S7) dure 16 s.
- Plus d'énoncé d'amorçage `speechSynthesis` quand la voix enregistrée est prête.

## [1.23.0] - 2026-09-29

Retour terrain iPhone (Safari, son activé) : démarrage avec « Cinq » puis des bips seuls, bips 4 et 3 collés, nom du bloc annoncé ~5 s en retard, métronome muet sur la C1S4, Apple Music coupée au retour sur le navigateur, message « Impossible d'activer l'écran actif » à répétition.

### Corrigé
- **Voix** : le player suit lui-même ce qui parle (utterances gardées en vie jusqu'à `onend`) au lieu de se fier à `speechSynthesis.speaking`, qui reste vrai sur iOS. `cancel()` seulement si quelque chose parle vraiment, puis reprise 150 ms plus tard (un `speak()` juste après `cancel()` est avalé par WebKit). Les chiffres des décomptes passent en file, jamais en interruption.
- **Horloge** : tick calé sur l'heure réelle (sondage 200 ms, au moins 700 ms entre deux ticks) au lieu de `setInterval(tick, 1000)`, qui collait deux ticks après un retard. Un bip qui arrive en retard de plus de 250 ms (contexte audio lent à repartir) est sauté plutôt que joué sur le chiffre suivant.
- **Musique** : par défaut la page se mélange à la musique des autres apps (session audio `ambient`, plus de `<audio>` keep-alive). Nouvelle case **« Sonner en mode silencieux »** pour retrouver le comportement v1.13 (bips malgré l'interrupteur, musique coupée).
- **Écran actif** : un refus d'iOS ne désactive plus l'option pour la séance ; nouvelle demande 600 ms après le retour sur la page et au prochain toucher. Message d'erreur seulement si on a appuyé soi-même sur le bouton.

### Modifié
- **Métronome** : réglage à trois positions — Off / Passages cadence / Toute la course (steps « Course… », « EPIC… », « Retour … en trottant »). Mention sous le réglage quand la séance n'a aucun passage concerné (C1S4 en mode cadence). Clic plus fort (gain 0,05 → 0,12). L'ancien réglage « coché » devient « Passages cadence ».

## [1.22.0] - 2026-09-21

### Ajouté
- Barre d'onglets partagée de la team (hub `0to100-hub/nav.js`) : Calendrier · Carte · Qui court où · Séances, en bas d'écran. Masquée en mode focus.

## [1.21.0] - 2026-09-15

### Ajouté
- **Séance intégrée C1S8 du 09/10/26 — Course I2/I3, fentes arrière et climbers.** Sans échauffement à la maison : 5 min I1, puis **6 / 7 tours** (option) de 1 min renfo (30 s fentes arrière gauche-droite 1-0-1-0 + 30 s climbers) → 3 min I2 → 1 min renfo → 3 min I3, puis 5 min I1. 58 ou 66 min.

## [1.20.0] - 2026-09-15

### Ajouté
- **Séance intégrée C1S7 du 06/10/26 — Renfo + EPIC 15-15 (≈ 70 min).** Préparation à la maison 17 min (cadence, étirements actifs, équilibre 30 s par côté, mobilité hanches / tronc / balistiques, **mobilité pied-cheville**), course libre 10/12/15 min, gammes simples, puis **2 / 3 / 4 blocs** (option, défaut 4 = 31 min) de renfo à ton rythme en 2 séries (15 squats 1-0-1-0, 30 mountain climbers, 10 paires de mollets) + 4 min de course EPIC 15-15 (8 × 15 s lent / 15 s plus rapide, progressif jusqu'au-dessus de I3), 1 min de récup entre les blocs. Retour au calme 5 min.
- Moteur : `restBetweenRounds` (récup entre les tours d'un bloc) et `sayDuration: false` (la voix n'énonce pas « 15 secondes » à chaque intervalle court).

## [1.19.0] - 2026-09-15

### Ajouté
- **Séance intégrée C1S6 du 03/10/26 — Course I2/I3, fentes arrière et équilibre.** Sans échauffement : 5 min I1, puis **4 / 5 / 6 tours** (option, défaut 5 = 45 min) de 3 min I2 → 30 s fente arrière gauche + 30 s droite (tempo 1-0-1-0) → 3 min I3 → 30 s équilibre pied gauche + 30 s pied droit, genou levé.
- Moteur : `rounds: { option }` — nombre de tours choisi par l'utilisateur.

## [1.18.0] - 2026-09-15

### Ajouté
- **Séance intégrée C1S5 du 30/09/26 — Gammes, fentes marchées et cadence (≈ 60 min).** Préparation à la maison 14 min (équilibre genou levé + cadence des bras, mobilité hanches / tronc et rotations), course libre 10/12/15 min, **gammes simples** (3 passages talons-fesses / montées de genoux / course arrière, 30 m + retour trotté), puis **2 blocs de ~12 min** séparés de 2 min de récup : boucles de 30 s chaise → 30 m de gammes (genoux / talons-fesses / schtroumpf en rotation) → 30 fentes marchées → 30 m course en cadence I2 → retour trotté au départ. Retour au calme 5 / 7 / 10 min.
- **Steps « à ton rythme » (`estimated`).** Les éléments définis en distance ou en répétitions (30 m, 30 fentes) ne sont pas chronométrables pour tout le monde, et un décompte qui tombe trop tôt met en stress. Sur ces steps : pas de décompte final, annonce sans durée, chrono affiché avec `~` et pastille « À ton rythme », et le step suivant s'introduit par « Quand tu as fini » (ou une formule dédiée : « Quand tu es revenu au départ »). Le retour trotté, libre par nature, absorbe l'écart entre coureurs.
- **Option « Rythme » par séance** (Tranquille ×1,25 / Normal / Rapide ×0,8), mémorisée : multiplie les durées estimées. Le nombre de boucles d'un bloc défini par une durée (`rounds: { target }`) se recalcule pour rester proche de la durée du coach : 3 boucles en tranquille et normal, 4 en rapide.
- Moteur : step `kind: "rest"` (récup passive entre deux blocs, avec « Prépare-toi » avant la reprise).

## [1.17.0] - 2026-09-15

### Ajouté
- **Séance intégrée C1S4 du 27/09/26 — Course I2/I3 + renfo isométrique (42 min).** Sans échauffement. 3 blocs de 14 min : 4 min 15 course I2 → 45 s chaise → 4 min 15 course I2 → 45 s planche → 3 min 15 course I3 → 45 s fentes statiques (20 s G, 5 s changement, 20 s D).
- Moteur : **mini-transition dans un groupe** (`transition: true`, ex. « Changement de jambe » 5 s : consigne courte, 3-2-1, « Go ! » sur le step suivant) et **`roundLabel`** pour annoncer « Bloc 2 » plutôt que « Tour 2 » quand le coach parle de blocs.

## [1.16.0] - 2026-09-15

### Ajouté
- **Séance intégrée C1S3 du 23/09/26 — Run + renfo isométrique, modération d'impact.** Préparation à la maison 14 min (cadence 3 min, étirements actifs 3 × 1 min 40, équilibre 3 min avec cadence des bras, **mobilité hanches / tronc 2 × 1 min 30**), course libre 10/12/15 min, puis **12 tours** (31 min 20) de renfo en rotation — fentes statiques 20 s D + 20 s G → planche 30 s → mollets statiques 20 s G + 20 s D — suivi de 2 min de course en I2 découpée en 30 s cadence → 30 s libre → 30 s le moins de bruit possible → 30 s libre. Retour au calme 5 min.
- Compilateur : un item de tour peut être un **groupe** (`steps`, fixe) ou des **variantes par tour** (`variants`, modulo) — nécessaire quand le renfo n'a pas la même durée selon le tour.
- Le sélecteur trie les séances par date.

## [1.15.4] - 2026-09-15

### Modifié
- Le sélecteur affiche la date de chaque séance du plan : « C1S1 du 15/09/26 — … », « C1S2 du 19/09/26 — … » (champ `date` dans la bibliothèque).

## [1.15.3] - 2026-09-15

### Corrigé
- **L'intro du corps de séance mangeait la moitié de la première chaise.** Le rappel d'allure (~9 s de parole) était dit avant « Tour 1. Chaise à 90 degrés » sur un step de 20 s. Désormais l'intro d'un bloc est énoncée **en avance, pendant la fin du step précédent** quand il est assez long (à T-26, avant le « Prépare-toi » de T-11 et le décompte). Si le step précédent est trop court, on annonce d'abord l'action, l'intro vient après.
- Intros C1S1 / C1S2 raccourcies.

## [1.15.2] - 2026-09-15

### Modifié
- Bloc **Musique** aligné sur la carte principale : les sélecteurs Genre et « Écouter sur » passent en champs pleine largeur empilés (le second débordait de la carte sur desktop).

## [1.15.1] - 2026-09-15

### Corrigé
- **« Étirements actifs : mollets » était annoncé « É, 1 minute 40 ».** La voix ne garde que le bloc en majuscules d'un nom d'exercice (« CRUNCH Pieds au sol » → « CRUNCH ») ; sans le flag `u`, `\b` ne considère pas « É » comme une lettre et coupait après la majuscule accentuée. Le bloc doit désormais être suivi d'une espace, d'une ponctuation ou de la fin du nom. Par sécurité, tous les steps des séances intégrées portent leur libellé parlé explicite (`spoken` = nom par défaut) et ne passent plus par ce découpage.

## [1.15.0] - 2026-09-15

### Ajouté
- **Séance intégrée C1S2 — Course + renfo isométrique (45 min).** Séance complète telle que fournie, sans échauffement : 9 tours de 4 min de course + 30 s + 30 s de renfo. Tours impairs en I1 (demi-squat statique puis planche ventrale), tours pairs en I2 (planche puis demi-squat). Un tour = 5 min, 9 tours = 45 min pile. « Prépare-toi. Ensuite : … » à T-11 de chaque course.
- Champ `label` sur les items d'un tour dont le nom tourne : le plan affiche « course (I1 tours impairs / I2 tours pairs) » plutôt qu'un « renfo (…) » générique.

## [1.14.1] - 2026-09-15

### Modifié
- **Carte « Session Player » remise à plat.** Sur desktop la carte ne fait que ~350 px et le rang « boutons à gauche, réglages à droite » ne tenait pas (select « Séance » qui débordait, libellés sur trois lignes). Tout est désormais vertical et pleine largeur : champ « Séance » (et ses options) avec libellé en petites capitales, textarea puis deux boutons empilés en mode Nolio, et un bloc **Réglages** en liste (libellé à gauche, contrôle à droite : alertes vocales, voix, métronome). Même rendu mobile et desktop. Aucun changement de logique.

## [1.14.0] - 2026-09-15

### Ajouté
- **Séances intégrées.** Nouveau sélecteur « Séance » au-dessus du collage Nolio : les séances décrites dans `sessions-library.js` sont disponibles pour tous, sans rien coller. Le choix est mémorisé. Première séance : **C1S1 — Run + renfo isométrique** (préparation à la maison : cadence 3 min par slots de 20 s, étirements actifs 3 × 1 min 40, équilibre 3 min ; course libre ; 13 tours de 20 s renfo en rotation chaise → planche → équilibre G → équilibre D + 30 s course en cadence + 1 min 30 libre ; retour au calme 5 min).
  - Ces séances ne passent pas par le parser : leur structure (cycles imbriqués, tours définis par une durée totale, pause pour sortir) est décrite en déclaratif et compilée en timeline. Ajouter une séance = ajouter un objet dans `SESSION_LIBRARY`.
  - **Options de séance** : C1S1 propose la durée de la course libre (10 / 12 / 15 min), choix mémorisé.
  - **Checkpoint** : nouveau type de step qui met le player en pause avec une consigne (« Sors, et appuie sur Démarrer dès que tu es dehors ») ; la reprise se fait sur Démarrer.
  - **Intro de bloc** dite une seule fois (rappel d'allure I1 → I2 à l'entrée du corps de séance) ; « Tour N » n'est annoncé qu'au premier step de chaque tour, pas à chaque sous-step.
  - Un step de course long prévient à T-11 de ce qui suit (« Prépare-toi. Ensuite : planche ventrale »), pour savoir où s'arrêter.
- **Métronome de cadence** (case à cocher, 180 BPM, désactivé par défaut) : clics WebAudio pendant les steps « en cadence » des séances intégrées. Planifié 1,5 s en avance sur l'horloge audio pour survivre au ralentissement des timers en arrière-plan ; s'arrête en pause / reset / step non cadencé.

### Modifié
- Les durées du plan s'affichent en « 58 min 20 » plutôt qu'en secondes au-delà d'une minute ; la durée totale de la séance figure dans l'en-tête du plan pour les séances en blocs.

## [1.13.0] - 2026-09-09

### Corrigé
- **Plus aucun son sur iPhone en mode silencieux.** Le player joue ses bips en WebAudio, que WebKit range dans la catégorie audio « ambient » — celle que l'interrupteur Sonnerie/Silencieux coupe. Le comportement a changé côté iOS : la même séance sonnait auparavant téléphone en mode silence. Constaté sur Safari **et** Chrome iOS, qui partagent le moteur WebKit.
  - La page se déclare désormais en session audio `playback` via l'**AudioSession API** (`navigator.audioSession.type`), la catégorie de YouTube/Spotify, qui ignore l'interrupteur. Seul Safari l'implémente à ce jour.
  - Fallback pour les versions d'iOS sans cette API : un `<audio>` quasi silencieux joué en boucle (WAV mono 8 kHz d'amplitude 1/32767, généré à la volée — aucun fichier ajouté au repo), qui force la sortie WebAudio sur le canal média. Amplitude non nulle volontairement : iOS relâche la session audio quand le flux ne porte rien.
  - ⚠️ Les deux leviers traitent les **bips**. La **voix** passe par le TTS système (`speechSynthesis`) et rien côté web ne permet de forcer sa catégorie : à vérifier à l'usage en mode silence.
- **Le son ne revenait jamais après une mise en veille de l'écran.** iOS suspend (voire « interrompt ») l'`AudioContext` dès que la page passe en arrière-plan et ne le relance pas seul ; `visibilitychange` ne rétablissait que le Wake Lock. Un simple verrouillage d'écran en pleine séance coupait donc le son jusqu'à la fin. L'audio est désormais repris au retour au premier plan, quand une séance tourne ou est en pause.
- **Bips muets sur contexte suspendu.** `ctx.resume()` est asynchrone : `beep()` montait son oscillateur sans attendre la reprise. Le resume est maintenant attendu avant de produire le bip.

## [1.12.1] - 2026-07-22

### Corrigé
- La récup du tout dernier exercice de la séance était systématiquement supprimée. C'est le comportement voulu pour une récup passive (inutile de se reposer une fois la séance finie), mais pas pour une récup **active** : la corde à sauter est du travail et fait partie de la séance. Elle est désormais conservée, avec sa transition d'entrée — sans transition de sortie puisque rien ne suit.
- Garde-fou associé : sur le dernier step, la transition de sortie visait `data.exercises[0]` du tour `rounds + 1`, qui n'existe pas.

### Modifié
- Consigne de transition rendue générique : « Pose ton matériel et attrape ta corde à sauter » / « Repose ta corde et reprends ton matériel ». La version 1.12.0 mentionnait l'élastique en le déduisant du nom de l'exercice — heuristique intenable : « BEAR TAPE MAIN » en demande un sans le dire, « MONTER SUR POINTE DE PIED SUR MARCHE » n'en demande pas. Le texte Nolio ne porte pas l'information matériel ; la formulation générique est toujours juste et ne demande aucun réglage.

## [1.12.0] - 2026-07-21

### Ajouté
- **Steps de transition autour des récups actives** (8 s) : changer de matériel entre un exercice à l'élastique et la corde à sauter prend du temps, il est désormais réservé au lieu d'être pris sur la récup. Pastille violette « Transition », écran `Transition → Corde à sauter`.
- Consigne parlée au début de la transition — « Enlève ton élastique et attrape ta corde à sauter. » à l'aller, « Repose ta corde et reprends ton élastique. » au retour — puis décompte 3-2-1 et « Go ! » au lancement du step suivant.
- L'élastique n'est mentionné que si les exercices de la séance en utilisent réellement (détecté sur les noms d'exercices) ; sinon la consigne se limite à la corde.
- Pas de transition de sortie quand une récup suit immédiatement (fin de tour) : la récup inter-tours laisse déjà le temps. C'est elle qui porte alors la consigne « Repose ta corde et reprends ton élastique ».
- Le plan indique « 8s de transition autour des récups actives ».

### Note
- Durée de transition fixée à 8 s et non 5 : la consigne parlée dure ~3 s et le décompte 3-2-1 la couperait (`speak()` interrompt l'énoncé en cours). Constante `TRANSITION_SECONDS`.

## [1.11.0] - 2026-07-21

### Corrigé
- `1'` (apostrophe droite du clavier, U+0027) était interprété comme 1 **seconde** au lieu de 1 minute : la normalisation des apostrophes couvrait les variantes typographiques mais pas l'ASCII. La récup inter-tours `1' ENTRE LES TOURS` durait donc 1 seconde.
- Le player annonçait et décomptait le prochain **exercice** pendant la récup précédant la récup inter-tours : `nextExerciseName()` sautait les steps de repos. Résultat : « Prépare-toi, prochain exercice… », phase orange et décompte 5-4-3-2-1, puis c'est une minute de repos qui démarrait. Le player lit désormais le step réellement suivant (`upcomingStep()`) ; le rituel de lancement ne se déclenche que si un exercice suit vraiment.
- Format tabulé (exercice + durée + récup sur une même ligne) : l'exercice en attente sans récup était écrasé au lieu d'être enregistré, et la position du 2e token était cherchée avec `indexOf` — donc fausse quand les deux durées sont identiques (`30s … 30s`).

### Ajouté
- Récups actives : `30s corde à sauté` est distingué de `30s récup`. Le step s'affiche « Corde à sauter » avec une pastille verte « Actif » (au lieu du bleu « Récup »), est annoncé par la voix sous son nom, et apparaît dans le plan de séance.
- L'écran « Ensuite » affiche le step réel avec sa durée, récup comprise (ex : « Ensuite: Récup inter-tours (1 min) »).
- La récup inter-tours s'affiche « Récup inter-tours — avant tour N+1 ».
- Durées annoncées en minutes quand c'est plus naturel (« une minute » au lieu de « 60 secondes »).

## [1.10.0] - 2026-06-07

### Ajouté
- Support du format Nolio "RÉCUP OU CORDE" : `30s récup` et `30s corde à sauté` reconnus comme durée de repos (et non comme nom d'exercice).
- Récupération inter-tours : `1' ENTRE LES TOURS` parsé et injecté comme step dédié dans la timeline entre chaque tour.
- Exercice sans repos explicite (ex : SQUAT ÉLASTIQUE enchaîné sur SQUAT LATÉRAL) géré correctement (rest=0).

## [1.9.0] - 2026-05-19

### Modifié
- Sélecteur de plateforme unique (Spotify / Apple Music / YouTube / Deezer) sauvegardé en localStorage.
- Un seul bouton par titre au lieu de 4 — UI plus lisible, même expérience.

## [1.8.0] - 2026-05-19

### Modifié
- Bibliothèque de 88 titres curatés (Motown/Soul, Hip-hop, Électro, Rock, Lo-fi) avec BPMs vérifiés et durées en secondes.
- Algorithme de sélection : filtre par genre + plage BPM adaptée au type de séance (Run & Renfo vs Renfo), puis remplit la durée totale de la séance.
- Affichage d'une playlist de titres spécifiques avec liens directs Spotify / Apple Music / YouTube / Deezer par titre.
- En-tête playlist : nombre de titres, durée totale vs durée de séance.
- Easter egg : option "🔥 Spécial Myriam" (180+ BPM) — pour ceux qui courent comme si leur vie en dépendait.

## [1.7.0] - 2026-05-19

### Ajouté
- Section Musique : sélecteur de genre (Motown/Soul, Hip-hop, Électro, Rock, Lo-fi, Sans musique).
- Suggestion musicale adaptée au type de séance (Run & Renfo vs Renfo classique) avec BPM calibré.
- 4 boutons de liens directs vers Spotify, Apple Music, YouTube Music et Deezer.
- Préférence de genre sauvegardée via `localStorage`.
- Section cachée en mode Focus.

## [1.6.0] - 2026-05-19

### Modifié
- Parser Run & Renfo réécrit : détection de la durée par scan arrière (`findDurationBefore`) jusqu'à 6 lignes, en sautant les lignes meta Nolio (Zone X, bpm, intensité X/10).
- Corrige l'échauffement mal détecté (7s au lieu de 10 min) quand Zone + bpm sont intercalés entre la durée et le label `Échauffement`.
- Corrige le cooldown non détecté quand `5'` est à plus de 2 lignes du label `Récupération` final.
- Détection de `Corps de séance` comme label du bloc travail (en plus de `Facile`).

## [1.5.1] - 2026-05-17

### Ajouté
- Badge de version visible dans le player (`v1.5.1`) pour valider rapidement la version testée.

### Modifié
- Champ de saisie vide par défaut avec placeholder `Colle ta session ici`.
- Voix: lecture simplifiée du nom d'exercice (sans précisions entre parenthèses / suffixes descriptifs).
- Règle de maintenance documentée: incrément obligatoire de `APP_VERSION` à chaque livraison.

## [0.3.0] - 2026-03-04

### Ajouté
- Bouton `Coller ma séance depuis Nolio` avec lecture automatique du presse-papiers.
- Bouton `Mode focus` pour passer en affichage grand écran du player.
- Bouton `Écran actif` (Wake Lock) pour limiter la mise en veille pendant la séance.
- Option de voix `Femme` / `Homme` sous les alertes vocales.

### Modifié
- `Écran actif` est désormais activé par défaut (état `on` au chargement).
- Persistance de la préférence de voix via `localStorage`.
- Pré-décompte de démarrage 5 secondes avant le premier exercice.
- Micro-latence "Top départ" pour éviter la coupure du `1` avant exercice 1.
- Alerte anticipée "Prépare-toi" à T-11 pendant la récupération.
- Countdown vocal des 5 dernières secondes en récupération.

### Modifié
- Refonte visuelle dans l'univers 0 to 100 (palette, cards, lisibilité chrono).
- Intégration du logo 0 to 100 en en-tête.
- Ajustement de la taille du logo pour desktop/mobile.

### Technique
- Correction parser: prise en charge des exercices Nolio sur plusieurs lignes (`nom`, puis `durée`, puis `récup`).
- Correction parser: support des minutes au format `10'` et extraction du nom au milieu d'une phrase.
- Correction parser: calcul automatique des tours quand la consigne est `X' ... en réalisant 30s / 30s`.
- Correction parser: prise en charge des séances `RUN & RENFO` avec alternance marche + renfo.
- Affichage du plan `RUN & RENFO` par blocs (échauffement, séries, récupération).
- Correctifs RUN & RENFO: échauffement/récup détectés même avec “Zone”/intensité, alternance renfo stable, tours correctement incrémentés.
- Ajout d’un countdown vocal de fin d’exercice (5,4,3,2,1) avec micro-pause avant la transition.
- Amélioration détection renfo: support d’exercices variés (planche, ponts, gainage, etc.).
- Ajout bouton `FWD bloc` pour sauter au bloc suivant (échauffement -> séries -> récup).
- Parsing: support des durées en format `30"` et des répétitions en format `4 rounds`.
- Voix: suppression des précisions d'exercice à l'oral (parenthèses/suffixes explicatifs).
- Fiabilisation audio mobile:
  - initialisation speech au geste utilisateur,
  - gestion `AudioContext` partagée et reprise (`resume()`),
  - fallback iOS/Android sur les transitions vocales.

## [0.1.0] - 2026-03-04

### Ajouté
- Version initiale du player de séance depuis texte brut.
- Parsing exercices/durée/récup/tours.
- Lecture auto effort/récup et alertes vocales/sonores.
