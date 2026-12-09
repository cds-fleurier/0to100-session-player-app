# 0 to 100 Session Player

Web app légère pour jouer une séance 0 to 100 en player automatique (effort/récup/tours), soit depuis une séance intégrée à l'app, soit en collant le texte brut d'une séance de renforcement.

## Objectif

Coller une séance fournie par un coach et lancer immédiatement une session guidée, cadencée, avec alertes vocales.

## Fonctionnalités

- **Séances intégrées** (sélecteur « Séance ») : des séances 0 to 100 décrites dans `sessions-library.js`, disponibles pour tous sans rien coller. Voir § Séances intégrées. Le sélecteur range les séances en « Aujourd'hui » / « À venir » / « Archives » et propose d'office la séance du jour (un choix manuel ne vaut que pour la journée).
- **Séance d'hier pas faite** (v1.37.0) : sans séance du jour, le sélecteur propose la séance d'hier ou d'avant-hier si elle n'a pas été démarrée sur ce téléphone (`sportSessionStarted`, liste d'ids notée au Démarrer), sinon la prochaine.
- **Reprise après rechargement** (v1.37.0) : la position (étape, temps restant, options) est notée à chaque étape et à chaque pause (`sportSessionProgress`) ; au rechargement, si une séance du jour était en cours depuis moins de 3 h, le player propose « Reprendre au bloc N ? ».
- **Sur téléphone**, dès qu'une séance est chargée, la carte Player passe en tête de page, avec le nom de la séance et un lien « Changer de séance ».
- **Export Apple Watch** : bouton qui télécharge la séance en `.workout` pour l'app Exercice. Voir § Export Apple Watch.
- Collage d'une séance en texte libre
- Bouton `Coller ma séance depuis Nolio` (lecture du presse-papiers)
- Parsing automatique des exercices, durées, récupérations et nombre de tours
  - y compris les formats Nolio avec durées sur lignes séparées
  - prise en charge des minutes avec apostrophe (ex: `10'`)
  - prise en charge des consignes du type: `10' ... en réalisant 30s / 30s` (calcul auto des tours)
  - prise en charge des blocs `RUN & RENFO` (échauffement, séries, récupération)
  - affichage du plan RUN & RENFO en blocs (Bloc 1 / Bloc 2 / Bloc 3)
  - détection RUN & RENFO même sans le libellé explicite (course + renfo)
  - renfo détecté sur d'autres exercices (planche, ponts, gainage, etc.)
  - bouton `FWD bloc` pour sauter directement au bloc suivant
  - bouton `RWD` (v1.32.0) : reprend l'exercice en cours s'il a démarré depuis plus de 3 s, sinon revient à l'exercice précédent
  - formats secondes avec guillemets acceptés (ex: `30"`)
  - `rounds` en anglais accepté (ex: `4 rounds`)
  - la voix annonce uniquement le nom d'exercice (sans précisions techniques)
- Player automatique:
  - enchaînement `exercice -> récupération -> exercice suivant`
  - pré-décompte de démarrage (5 secondes)
  - micro-latence "Top départ" avant le 1er exercice
  - annonce "prépare-toi" + nom du prochain exercice (à T-11)
  - countdown vocal sur les 5 dernières secondes (`5,4,3,2,1`)
  - séance de la bibliothèque : **Démarrer attend les voix enregistrées** (« Voix… 60 % », 15 s au plus), 2 nouvelles tentatives par clip ; un clip manquant ne passe en synthèse vocale que pour sa phrase
  - **chrono sur l'heure réelle** : après une mise en veille, le temps écoulé est rattrapé en silence (étapes écoulées sautées, seule l'étape en cours est annoncée) et une ligne discrète l'indique sous les boutons
  - **Reset protégé** : premier appui = « Recommencer ? » pendant 3 s, second appui = reset
- Alertes sonores + vocales
- **Métronome** (180 BPM) : Off / Passages cadence (steps « en cadence » des séances intégrées) / Toute la course (tous les steps de course)
- Option de voix `Femme` / `Homme` (préférence sauvegardée)
- Mode `Focus` (affichage grand écran centré sur le player)
- Option `Écran actif` (Wake Lock) activée par défaut pour éviter la mise en veille pendant la séance ; si l'iPhone la refuse, elle est redemandée au retour sur la page et au prochain toucher, sans message d'erreur
- **Vidéos des exercices** : bloc avec les vidéos de la séance (ou de tous les exercices) et bouton « ▶ Voir l'exo » dans le player — voir § Vidéos des exercices
- Réglage « Écouter sur » (Spotify / Apple Music / YouTube / Deezer) pour les morceaux des tabatas en musique
- Se mélange à la musique d'une autre app (Apple Music, Spotify…) par défaut ; option « Sonner en mode silencieux » pour l'usage sans musique
- Compatibilités mobile renforcées (iOS Safari / Android Chrome)
- Interface customisée dans l'univers du challenge 0 to 100

## Utilisation

### Option 1: ouverture directe

Ouvrir le fichier `index.html` dans le navigateur.

### Option 2: serveur local

```bash
cd /Users/cds/Projets/0to100/session-player
python3 -m http.server 8000
```

Puis ouvrir: `http://localhost:8000`

## Version live (participants)

App publique:

- https://cds-fleurier.github.io/0to100-session-player-app/

## Séances intégrées

Certaines séances (course + renfo en enchaînements imbriqués) ne se laissent pas deviner depuis du texte : un cycle de 20 s à l'intérieur d'un bloc de 3 min, des tours définis par une durée totale, une pause pour sortir de la maison… Elles sont décrites en déclaratif dans `sessions-library.js` et compilées en timeline par `compileLibrarySession()`. Le player (voix, bips, FWD, pause) est le même que pour les séances collées.

Séances disponibles :

| Id | Date | Séance | Durée |
|----|------|--------|-------|
| `C1S1` | 15/09/26 | Run + renfo isométrique — préparation à la maison (cadence, étirements actifs, équilibre), course libre 10/12/15 min, 13 tours de 20 s renfo + 30 s course en cadence + 1 min 30 libre, retour au calme 5 min | ≈ 58-61 min |
| `C1S3` | 23/09/26 | Run + renfo isométrique, modération d'impact — préparation 14 min (+ mobilité hanches/tronc), course libre 10/12/15 min, 12 tours de renfo en rotation (fentes D+G 40 s / planche 30 s / mollets G+D 40 s) + 2 min course I2 (cadence → libre → sans bruit → libre), retour au calme 5 min | ≈ 60-63 min |
| `C1S4` | 27/09/26 | Course I2/I3 + renfo isométrique — 3 blocs de 14 min (4'15 I2 → 45 s chaise → 4'15 I2 → 45 s planche → 3'15 I3 → 45 s fentes statiques G/D). Pas d'échauffement. | 42 min |
| `C1S5` | 30/09/26 | Gammes, fentes marchées et cadence — préparation 14 min, course libre 10/12/15 min, gammes simples (3 passages), 2 blocs de ~12 min de boucles (chaise, 30 m gammes, 30 fentes marchées, 30 m cadence, retour trotté) avec 2 min de récup, retour au calme 5/7/10 min. Option Rythme. | ≈ 60 min |
| `C1S6` | 03/10/26 | Course I2/I3, fentes arrière et équilibre — 5 min I1 puis 4/5/6 tours (option) de 3 min I2 → fentes arrière G/D → 3 min I3 → équilibre G/D. Pas d'échauffement. | 37-53 min |
| `C1S7` | 06/10/26 | Renfo + EPIC 15-15 — échauffement 25 min (préparation 17 min 40 avec mobilité de hanches 3 min, balistiques 15 par côté, équilibre 3 × 30 s par côté (bras en cadence possibles), mobilité pied-cheville, puis course libre 7 min 20), gammes simples, 2/3/4 blocs de 3 min de renfo à ton rythme (squats et mollets 1-0-1-0, mountain climbers, × 2) + 4 min EPIC 15-15, 1 min de récup entre, retour au calme 5 min. Options Rythme et nombre de blocs. Validée par le coach le 05/10. | ≈ 50-66 min |
| `C1S8` | 09/10/26 | Course I2/I3, fentes arrière et climbers — 5 min I1, 6/7 tours (option) de renfo 1 min → 3 min I2 → renfo 1 min → 3 min I3, 5 min I1. Pas d'échauffement. | 58-66 min |
| `C1S9` | 13/10/26 | Aller progressivement vers I3-I4 — préparation maison 14 min (étirements actifs, rotations, pied-cheville, équilibre 5 min en changeant de pied toutes les 15 s), 10 min I1, gammes 5 min (6 × 30 s trot + 20 s gamme : 2 talons-fesses, 2 montées de genoux, 2 schtroumpfs), 2 blocs de 6/7 tours (défaut 7) : 10 squats 2-0-1-0 (bloc 1) ou 30 climbers (bloc 2) + 30 s I3 + 20 s récup I2, « vers I4 » sur les 2 derniers tours (bloc 1) / 3 derniers (bloc 2) ; 2 min de récup active ; 5 min I1. Validée par Céline (coach EDT) le 10/10. | 52-55 min |
| `C1S10` | 17/10/26 | Variations d'allures + renfo — préparation maison 9 min, 9 portions (5' I1, 3' I2, 3' I3, 2' vers I4, ×2, puis 5' I1) chacune suivie d'1 min de renfo (30 s squats 1-0-1-0 + 30 s climbers), 5 min I1. | 54 min |
| `C1S12` | 20/10/26 | Pyramide jusqu'à I5 — préparation maison 9 min, 11 portions (5' I1, 4' I2, 3' I3, 2' vers I4, 1' vers I5, 1' I2, 1' vers I5, 2' I4, 3' I3, 4' I2, 5' I1) avec 1 min de fente + montée de genou (30 s G, 30 s D) entre chaque ; pas de renfo après le dernier 5' I1 (Céline, 10/10). | 50 min |
| `C1S11` | 30/10/26 | Technique de course en côte — préparation maison 14 min, 10 min I1, gammes 5 min, 8 boucles de 2 min 40 (40 s climbers, 20 s montée « pars en I2, accélère » + 10 s « en I3 » avec une consigne technique par boucle dans l'ordre du coach — la 8e reprend « cadence », 40 s fentes arrière + montée de genou, 40 s descente relâchée, 10 s mise en place), 5 min I1. Validée par Céline le 10/10, descente 60 → 40 s et 8e boucle le 15/10. | 55 min |
| `C2S1` | 03/11/26 | Endurance de force et EPIC 20-20 — écrite par Céline (Google Doc du 15/10) : préparation maison 12 min (pied-cheville, rotations, étirements actifs, équilibre 3 min), 10 min I1, gammes contrôle 5 min (20 s course en cadence / 20 s gamme, arrêt bref tous les 5 appuis), 3 blocs = tabata 4 min (chaise, squats, pont pelvien, climbers × 2, 20 s / 10 s) + EPIC 20-20 6 min (rapide en I3, puis vers I4, puis vers I5) + 1 min récup ; retour au calme 5 min. Options **Tabata en musique** et **Mode hiver**. | 65 min (53 + 3 morceaux en musique) |
| `PAVEL` | 04/11/26 | Swings et pompes (kettlebell) — toutes les 30 s : 5 swings × 4, 1 min récup, 5 pompes dynamiques × 4, 1 min récup. Option 12 / 18 min. Échauffement PAVEL 9 min inclus par défaut (option, depuis 1.34.1). Répété le 11/11 et le 25/11 (21 min), les 15/11, 20/11 et 28/11 (27 min) : `PAVEL-jj-mm` via `LIBRARY_REPEATS`. | 21-27 min |
| `C2S2` | 06/11/26 | Variations d'allures — doc de Céline (16/10) : mobilité de base 9 min (pied-cheville, rotations, étirements actifs), 11 portions (3' I1, I2, I2, I3, I3, I4, 1' I5, 3' I4, I3, I2, 2' I1) avec 1 min de renfo entre chaque (30 s planche main → épaule opposée, 30 s équilibre bras en cadence) ; pas de renfo après la minute I5 ni après la dernière. Option Mode hiver. | 48 min |
| `CORE` | 07/11/26 | Gainage — mountain climbers lents, superman, crunch. Options 3 / 4 tours et 20 s / 40 s ou 30 s / 30 s (selon le jour dans Nolio). Répété le 22/11 (4 tours, 30/30) et le 06/12 (3 tours, 20/40). | 9-12 min |
| `C2S3` | 10/11/26 | Circuit montée-descente (séance livre) — doc de Céline (16/10) : échauffement de la C2S1 avec gammes en double appui (mini saut), 7 tours de 5 min en partant du haut d'une côte (30 s chaise, 30 s squats 1 s / 1 s, 30 s descente rapide en hypercadence, 1 min 10 remontée facile, 40 s squats en haut, 30 s descente rapide en double appui, 1 min 10 remontée facile), retour au calme 5 min. Option Mode hiver. | 67 min |
| `CIRCUIT-ELASTIQUE` | 12/11/26 | Circuit élastique 30/30 (élastique rouge) — Nolio : 4 tours (le titre dit 5x) de 8 exercices de 30 s (squat élastique enchaîné sans pause avec le squat latéral, bear tape main, montée sur pointe de pied sur marche D/G, planche avec élastique, montée de genou élastique D/G), chacun suivi de 30 s de récup ou de corde à sauter en alternance, 1 min entre les tours, puis 10 min de course I1. Option Mode hiver (planche → climbers). | 43 min |
| `WOD-KB-FORCE` | 03/12/26 | Force kettlebell — échauffement 5 tours (10 air squats, 20 good mornings, 30 s planche, 30 s superman), pause « mise en place » (reprise sur Démarrer), 3 × 6 squats bulgares par jambe, 3 × 6 deadlifts roumains par jambe, 3 × 6 squats gobelet, tempo 3-0-1-0, récup 2 / 2,5 / 3 min (option). Répétitions estimées, sans décompte. | ≈ 40 min |
| `VEILLE-COURSE` | 18/12/26 | Protocole veille de course (Nolio de Charles, veille du Trail du 19/12) — course facile 20 / 25 / 30 min (option, défaut 20), puis 6 × (15 s assez vite et relâché, pas de sprint ; 45 s de retour en marchant au point de départ, durée estimée). | ≈ 26 min |
| `C2S4` | 14/11/26 | Run et renfo, équilibres — doc de Céline (16/10) : mobilité de base 9 min, 5 min I1 + équilibre montée de genou G/D, 5 × (4 min I2 + équilibre skieur G/D 30 s, 2 min I4 + équilibre skater G/D 30 s), retour au calme 5 min. | 60 min |
| `C2S5` | 18/11/26 | Tabata et EPIC 15-15 — doc de Céline (16/10, corrigé le 16/10 : 4 blocs, 10 × 15-15) : échauffement de la C2S1 avec gammes sans arrêt (talons-fesses, montées de genoux, schtroumpfs, gammes libres), 4 blocs = tabata 3 min (2 exercices × 3, 20 s / 10 s : planche ventrale + bear tape, fentes avant G/D, pont pelvien + superman, équilibre montée de genou G/D) + EPIC 15-15 5 min (lent I2 / rapide I3, I3, I4, I5) + 1 min récup ; retour au calme 5 min. Option Mode hiver (pas d'option musique : tabatas de 3 min). | 68 min |
| `C2S6` | 21/11/26 | Run et core — doc de Céline (16/10) : mobilité de base 9 min, 5 min I1 + équilibre montée de genou G/D, 4 × (4 min 30 I2 + 30 s climbers, 4 min 30 I3 + 30 s bear tape), retour au calme 5 min. | 60 min |
| `C2S7` | 24/11/26 | Circuit capacité aérobie en côte — doc de Céline (28/10) : échauffement de la C2S1 avec gammes double appui, 7 tours de 4 min (20 s montées de genoux sur place, 10 s cadence I3 en montée, 50 s fentes avant tempo 2-0-1-0, 20 s marche en amplitude I3, 20 s squats tempo, 30 s I4 en montée, 1 min 30 descente technique), retour au calme 5 min. | 60 min |
| `C2S8` | 27/11/26 | Run et renfo plio — mobilité 9 min, 3 min I1 + 1 min rotations de hanches, 3 × (5 min I1 + 30 s hanches + 30 s jumping jacks, 5 min I2 + 30 s balistique + 30 s montées de genoux sur place), retour au calme 5 min I1 (ajouté le 29/10, oubli du doc). | 54 min |
| `C2S9` | 01/12/26 | Circuit en côte (séance livre) — échauffement de la C2S7, 7 tours de 3 min 30 (30 s climbers, 10 s cadence I3, 20 s fentes marchées, 10 s cadence I3, 20 s squats jumps, 30 s I5 en côte, 1 min 30 descente en cadence), retour au calme 5 min. | 57 min |
| `C2S10` | 05/12/26 | Run et renfo — mobilité 9 min, 3 min I1 + 1 min épaules-tronc, 3 min I1 + 1 min stepper, 4 × (3 min I2 + 1 min équilibre fente arrière + montée de genou, 3 min I3 + équilibre montée de genou G/D), retour au calme 5 min. | 54 min |
| `C2S11` | 09/12/26 | PMA en côte — mobilité 9 min + équilibre 7 min (7 × : 20 s pied gauche genou levé, 10 s stepper, 20 s pied droit, 10 s stepper ; Céline 08/12), 10 min I1, gammes en côte 10 × (15 s en montée, 45 s de récup en descente : MG gauche, MG droite, MG, TF gauche, TF droite, TF, MG avec arrêt bref tous les 5 appuis, TF idem, schtroumpf × 2 ; Céline 08/12), 30 s de battement, 35 s I4-I5 pour poser le cône + 1 min, bloc 1 = 6 × (45 s fentes avant, 35 s jusqu'au cône, 1 min descente engagée), 2 min, bloc 2 idem avec 35 s de climbers, retour au calme 5 min. | 72 min |
| `C2S12` | — | Run et renfo, équilibres (pyramide) — mobilité 9 min, 5-4-4-4-4-3-1-3-4-4-5 min de I1 → I5 → I1 avec 1 min d'équilibre (montée de genou, skieur, skater, en boucle) après chaque portion sauf la dernière, y compris après l'I5 (Céline, 29/10). | 60 min |
| `C2S13` | — | Technique de descente — échauffement avec équilibre skieur et gammes contrôle en descente 10 min, 10 tours de 2 min 30 (30 s climbers, 40 s I2 en côte, 40 s d'équilibre, 20 s de descente avec consigne, 20 s de bouclage) : skieur/hypercadence, skater/engagement, skater croisé/double appui × 3, puis tour libre ; retour au calme 5 min. | 62 min |
| `C2S14` | — | Simulation trail — mobilité 9 min, 7 × (9 min de rando-course I1-I2 + 35 s climbers + 25 s squats tempo 1-0-1-0), retour au calme 5 min I1. | 84 min |
| `C1S2` | 19/09/26 | Course + renfo isométrique — 9 tours de 4 min course + 30 s + 30 s renfo (demi-squat statique / planche ventrale), I1 sur les tours impairs, I2 sur les pairs. Pas d'échauffement. | 45 min |

Séances qui reviennent dans Nolio (`LIBRARY_REPEATS`, fin de `sessions-library.js`) : une entrée par date dans le sélecteur, même contenu, durée du jour par défaut. PAVEL : 11/11, 25/11, 07/12 (12', soit 21 min avec échauffement) ; 15/11, 20/11, 28/11 (18', soit 27 min). CORE : 22/11 et 10/12 (4 tours en 30 s / 30 s), 06/12 (3 tours en 20 s / 40 s), 16/12 (3 tours en 30 s / 30 s). Une nouvelle date dans Nolio = une ligne de plus.

Notions propres à ces séances :

- **Checkpoint** : step qui met le player en pause (ex. « Sors, et appuie sur Démarrer dès que tu es dehors »). La reprise se fait sur Démarrer.
- **Options** : une séance peut exposer un choix (ex. durée de la course libre). Il s'affiche sous le sélecteur et le choix est mémorisé.
- **Cadence** : les steps marqués `cadence: true` font tourner le métronome en mode « Passages cadence ». En mode « Toute la course », il tourne aussi sur tous les steps dont le nom commence par « Course », « EPIC » ou « Retour … en trottant ».
- **Intro** : phrase dite une seule fois à l'entrée d'un bloc (rappel d'allure, consigne), énoncée pendant la fin du step précédent quand il est long. « Tour N » (ou « Bloc N », « Boucle N » via `roundLabel`) n'est annoncé qu'au premier step de chaque tour.
- **Steps « à ton rythme »** (`estimated: true`) : éléments en distance ou en répétitions dont la durée n'est qu'une estimation. Pas de décompte final, annonce sans durée, `~` devant le chrono, et le step suivant s'introduit par « Quand tu as fini ». L'option **Rythme** (Tranquille / Normal / Rapide) multiplie ces durées ; un bloc défini par `rounds: { target }` recalcule son nombre de boucles en conséquence.
- **Transitions courtes** dans un groupe (`transition: true`, ex. « Changement de jambe » 5 s : consigne, 3-2-1, « Go ! »).

Ajouter une séance = ajouter un objet dans `SESSION_LIBRARY` (le vocabulaire — `step`, `cycle`, `sequence`, `checkpoint`, `rounds`/`round` — est documenté en tête du fichier), **regénérer la voix**, puis bumper la version :

```bash
node tools/collect-phrases.cjs   # joue chaque séance (toutes options) et relève les phrases → tools/phrases.json
node tools/generate-voice.cjs    # enregistre les phrases nouvelles (say, Audrey / Daniel) → voice/ + voice/manifest.js
```

Toute modification d'un texte parlé (`spoken`, `intro`, `instruction`, libellés de `script.js`) impose la même regénération ; sinon la phrase repasse par la synthèse vocale du navigateur (et coupe la musique sur iPhone). Le générateur est incrémental et supprime les fichiers orphelins.

### Mi-séance (v1.38.0)
Sur les séances de course, la voix annonce « Tu es à 50 % de ta séance » à la moitié de la **sortie** (préparation à la maison exclue : on compte à partir du dernier checkpoint « Sors… »), pour savoir où faire demi-tour en aller-retour. Les séances de renfo (PAVEL, CORE, WOD…) ne disent rien. Code : `outingPlan()` / `maybeAnnounceHalfway()` dans `script.js`.

En fin de séance, une félicitation est tirée au sort dans `END_PHRASES` (jamais deux fois la même d'affilée). Ajouter une phrase = une ligne dans `END_PHRASES`, puis régénérer la voix.

## Vidéos des exercices

`videos.js` (chargé après `sessions-library.js`) :

- `VIDEO_CATALOG` : une entrée par vidéo (`title`, `src` = `yt:<id>` / `vimeo:<id>/<hash>` / `ig:<id reel>`, `match` = regex sur le nom du step affiché). Renommer un step peut lui faire perdre sa vidéo : relancer le contrôle ci-dessous.
- `NOLIO_SESSION_VIDEOS` : les vidéos que le coach a mises dans chaque séance Nolio (section « Liens vidéos » en bas des explications). Sert à départager quand plusieurs vidéos collent à un même step (ex. deux vidéos « équilibre montée de genou »).
- `videosForStep(sessionId, step)` / `videosForSession(sessionId, steps)` : utilisées par le bloc « Vidéos des exercices » (choix « cette séance » / « tous les exercices ») et le Player (bouton « ▶ Voir l'exo »).
- Format : la plupart des vidéos sont des Shorts (portrait) ; les vidéos paysage sont listées dans `LANDSCAPE_VIDEOS`.

**Source des liens** : Céline tient un Google Doc « VIDEOS EXOS ECOLE DE TRAIL 0 to 100 » (id `1xUMP3Kkn4iLUQGoh2qJ75TZVqZyptj50m12XbKcau0Y`, ~100 vidéos rangées par famille : mobilité, équilibres, gammes, renfo, technique). Le connecteur Google Drive ne le voit pas : le lire dans Chrome (export texte du doc). Quand une séance et ce doc donnent deux vidéos différentes pour un même exercice, la séance l'emporte (`NOLIO_SESSION_VIDEOS`) et l'autre reste au catalogue comme « variante ».

**Ajouter les vidéos d'une nouvelle séance** : ouvrir la séance dans Nolio, relever les liens de « Liens vidéos », ajouter au catalogue celles qui manquent, puis la ligne de la séance dans `NOLIO_SESSION_VIDEOS`. Les séances collées depuis Nolio (hors bibliothèque) n'ont pas de vidéos.

## Export Apple Watch (v1.31.0)

Bouton « ⌚ Exporter pour Apple Watch » en bas du premier bloc (sous les Réglages), visible quand la séance chargée contient de la course.

- `watch-export.js` : timeline du player → plan « custom » WorkoutKit (JSON). Checkpoint = étape sans durée (on la passe à la main sur la montre), récups et transitions = « recovery », le reste = « work ». WorkoutKit n'imbrique pas les répétitions : on aplatit puis on regroupe les motifs répétés en blocs à N tours (`watchBlocks`).
- `vendor/workoutkit/encode.js` : encodeur du format binaire `.workout` (`@bibixx/workoutkit` 0.2.0, MIT, fichier `dist/encode.js` copié tel quel). Pas de spec Apple publique : une mise à jour de watchOS peut casser le format → mettre à jour ce fichier depuis npm.
- Côté coureur : télécharger le fichier, l'ouvrir sur l'iPhone (iOS 17+), « ajouter à la montre ». Testé : Apple Watch Ultra 3 / watchOS 26.6 / iOS 26.6.2 (03/11/2026).
- Garmin : prototype `.FIT` (SDK officiel Garmin) généré à part, pas encore testé ; import par câble USB dans `GARMIN/NewFiles` seulement.

## Format de séance attendu (exemple)

```text
Séance de renforcement à poids de corps.

Conseils: Faire cette séance en intérieur ou en extérieur après 5' de marche

EXERCICES  Durée  Récup
CHAISE 20s 40s
POMPE SUR CHAISE (OU BANC OU BOX) 20s 40s
PLANCHE en appuis sur les coudes 20s 40s
MONTER SUR POINTES DE PIEDS 20s 40s
3 TOURS
```

Le parser détecte pour chaque ligne d'exercice:
- nom de l'exercice
- durée d'effort
- durée de récupération

et détecte aussi le nombre de tours (`X TOURS`).

## Stack

- HTML
- CSS
- JavaScript vanilla (sans build)
- Web Speech API (voix navigateur)
- Web Audio API (bips)
- AudioSession API (catégorie audio `ambient` ou `playback` sur iOS)
- `localStorage` via un petit helper `store` (try/catch : navigation privée ou stockage bloqué ne cassent rien)
- `@bibixx/workoutkit` (encodeur `.workout`, copié dans `vendor/`, pour l'export Apple Watch)

## Son sur iPhone

**Musique ou mode silencieux, il faut choisir** (v1.23.0). Sur iPhone, une page
qui sonne malgré l'interrupteur Sonnerie/Silencieux se déclare lecteur audio
principal (catégorie `playback`) et **coupe la musique des autres apps** —
Apple Music s'arrêtait au Démarrer et à chaque retour sur le navigateur. Comme
les participants lancent leur musique dans leur player habituel :

- **par défaut** : catégorie `ambient`, le player se mélange à la musique. Il
  faut désactiver le mode silencieux pour entendre les bips ;
- **case « Sonner en mode silencieux »** : catégorie `playback` + `<audio>` quasi
  silencieux en boucle (comportement v1.13.0). Les bips sonnent en silencieux,
  mais la musique d'une autre app est coupée.

### Voix enregistrée (v1.24.0)

Test `diag.html` du 29/09/2026 sur iPhone : la synthèse vocale du navigateur
(`speechSynthesis`) **coupe Apple Music définitivement**, quelle que soit la
session audio (`ambient`, `transient`, non réglée), alors qu'un bip Web Audio
se mélange sans même la baisser. Les séances intégrées utilisent donc des
phrases **pré-enregistrées sur Mac** (voix Audrey Premium / Daniel Enhanced,
AAC mono 40 kb/s, ~5 Mo par voix), jouées en Web Audio comme les bips. Seules
les phrases de la séance choisie sont chargées (quelques centaines de Ko). Le
réglage Voix Femme / Homme choisit Audrey ou Daniel.

- Séances collées depuis Nolio : toujours `speechSynthesis` (et donc musique coupée sur iPhone).
- Avec la case « Sonner en mode silencieux », la voix enregistrée sonne aussi malgré l'interrupteur.
- Pas d'amorçage `speechSynthesis` quand la voix enregistrée est prête : cet énoncé vide suffisait à couper la musique.
- Décodage à 22 050 Hz (la fréquence des enregistrements) : deux fois moins de mémoire qu'à 44,1 kHz (v1.37.0).
- Changer de voix en pleine séance garde l'ancienne voix jusqu'à ce que la nouvelle soit chargée, puis bascule d'un coup (v1.37.0).

### Synthèse vocale sur iPhone (v1.23.0, séances collées)

WebKit a trois pièges avec `speechSynthesis`, à l'origine du « Cinq » suivi de
bips seuls au démarrage et du nom du bloc annoncé ~5 s en retard :
`speechSynthesis.speaking` reste vrai après la fin de l'énoncé, `speak()` juste
après `cancel()` est avalé (et `cancel()` bloque le fil principal), et une
utterance ramassée par le garbage collector est coupée. Le player suit donc
lui-même ce qui parle, n'annule que si quelque chose parle vraiment, relance
150 ms après un `cancel()`, et met les chiffres des décomptes en file au lieu
d'interrompre. L'horloge de séance se cale sur l'heure réelle (sondage 200 ms),
plus sur `setInterval(1000)` qui collait deux ticks après un retard.

Deux points à connaître :

- **La voix est muette en mode silence**, dans les deux réglages (constaté sur iPhone, v1.13.0,
  septembre 2026). Elle passe par le TTS système (`speechSynthesis`) qui a sa
  propre session audio, hors de portée du web. Les **bips**, eux, sonnent.
  État assumé pour l'instant — voir « Voix en mode silence : options » ci-dessous.
- Ces mécanismes exigent un geste utilisateur : ils sont armés au clic sur
  **Démarrer**, pas au chargement de la page.

Si le son disparaît en pleine séance après un passage en arrière-plan, c'est un
autre mécanisme : iOS interrompt l'`AudioContext` et ne le relance pas seul. Le
player le reprend sur `visibilitychange` depuis la v1.13.0.

### Voix en mode silence : options (non retenues à ce jour)

Décision du 11/09/2026 : on reste sur `speechSynthesis`. Si le besoin devient
pressant, trois pistes étudiées, du plus simple au plus complet :

| | Principe | Noms d'exercices en silence | Infra | Effort |
|---|---|---|---|---|
| **A. Phrases fixes pré-enregistrées** | ~25 fichiers audio générés sur Mac (`say -v Thomas`, même voix Apple que sur iPhone) : décomptes, « Prépare-toi », « Go », consignes matériel, « Séance terminée ». Joués en WebAudio → canal `playback`. Les noms d'exercices restent en `speechSynthesis`. | ❌ muets (on entend « Prépare-toi, prochain exercice… » puis rien) | aucune | ~1-2 h |
| **B. TTS dans le navigateur (Piper WASM)** | Synthèse neuronale hors-ligne, voix FR, rendue en WebAudio. | ✅ | aucune, mais ~60 Mo de modèle à télécharger la 1re fois, perf incertaine sur iPhone | ½ journée + risque |
| **C. TTS cloud via mini-backend** | Cloudflare Worker (~50 lignes) → Google Cloud TTS ou OpenAI TTS, cache KV par phrase. Au clic **Démarrer**, le player pré-synthétise toute la timeline (~30 phrases distinctes, quasi toutes en cache dès la 2e séance) puis joue en WebAudio. `speechSynthesis` reste en fallback sans réseau. | ✅ | compte Cloudflare (gratuit) + clé TTS (Google : 1 M car./mois gratuits) | ~2-3 h |

Reco si on y va : **C** — seule option qui garde l'intérêt réel de la voix
(savoir quel exercice arrive sans regarder l'écran) sans embarquer 60 Mo sur le
téléphone ; le Worker est aussi la brique backend envisagée pour le sync
multi-devices du calendrier. A est un socle réutilisable pour C (les phrases
fixes n'auraient plus besoin du réseau).

## Maintenance

- `README.md` est mis à jour à chaque changement fonctionnel visible utilisateur.
- Historique des changements dans `CHANGELOG.md`.
- À chaque modification livrée, incrémenter `APP_VERSION` dans `script.js` (SemVer: `major.minor.patch`).
- Et reporter le même numéro dans les `?v=` de `index.html` (styles + scripts) : sans ça, les navigateurs gardent jusqu’à 10 min l’ancien JS en cache (GitHub Pages sert `max-age=600`).
- L'appli iPhone (`../player-ios`, git local) exécute `script.js` dans JavaScriptCore sur un faux DOM : pas de `confirm()`, `sessionStorage`, `createTextNode` ni `innerHTML` porteur de texte. Après un changement, `cd ../player-ios && ./sync-web.sh && node tools/jsc-sim.cjs .` (0 phrase en synthèse attendue).

## Roadmap

- Ajouter les prochaines séances run + renfo (C1S2, …) dans `sessions-library.js`
- Parser plus tolérant sur des formats coach variés
- Sauvegarde locale de séances favorites
- Historique des séances réalisées (aujourd'hui seulement la liste des séances démarrées, pour proposer celle d'hier)
- Paramètres personnalisables (durée du pré-départ, timing d'annonce)

## Licence

Projet privé pour usage personnel (challenge 0 to 100).

## Appli iPhone (`../player-ios`)

L'appli télécharge depuis ce site `sessions-library.js`, `videos.js`, `script.js`, `voice/manifest.js` et les voix manquantes, à chaque ouverture : **une séance poussée ici arrive dans l'appli sans la reconstruire**. `ios.json` (`minAppBuild`) donne la version minimale de l'appli compatible : à monter (avec `WebContent.appBuild` côté appli) seulement si un changement du site exige un changement de `bridge.js` / `overrides.js` / Swift. Détail : `player-ios/README.md`.
