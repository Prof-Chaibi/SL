# Scout Saut en longueur

Application conçue et développée par **Prf : ADNANE CHAIBI**, professeur d'EPS.

Application d'observation et de projet de cycle pour le saut en longueur (1AC / 2AC / 3AC).
Un seul fichier HTML, sans serveur : `scout-saut-longueur.html`.

Prof : ADNANE CHAIBI (nom modifiable dans l'application).

## Utilisation

1. Ouvrir `scout-saut-longueur.html` dans un navigateur (téléphone ou ordinateur).
2. Créer une classe en écrivant le niveau au début du nom : `1AC-1`, `2AC-3`, `3AC-2`…
3. Ajouter les élèves : coller une liste « Nom ; M/F » (l'arabe est accepté).
4. Choisir le test : **Test d'observation (TO)** en séance 1, **Test bilan (TB)** en dernière séance.
5. Saisir les sauts, un élève à la fois, puis ouvrir l'écran d'analyse.

## Ce que l'on observe (2 essais par élève)

| # | Critère | Choix |
|---|---|---|
| 1 | Course d'élan | Sprint / Progressive |
| 2 | Piétinement | Oui / Non |
| 3 | Planche d'appel | Avant / Sur / Mordu |
| 4 | Ouverture / fermeture | Oui / Non |
| 5 | Mesure | en mètres, avec la virgule (ex. 2,85) |

- Si la planche est **Mordu**, l'essai est nul : la mesure est désactivée et vidée automatiquement.
- Un second appui sur le même choix l'efface.
- On retient le meilleur des 2 essais.
- **Saisie par essai pour toute la classe** : on fait l'essai 1 pour tous les élèves, puis l'application passe à l'essai 2 (retour au premier élève). L'essai 2 reste verrouillé tant que l'essai 1 n'est pas terminé pour la classe.
- **Passer** : un élève absent ou qui aide le professeur passe à la fin de la saisie (les listes imprimées gardent l'ordre d'origine).

### Problèmes calculés

| Code | Problème | Vu quand |
|---|---|---|
| SP | Course d'élan en sprint | Course d'élan = Sprint |
| PI | Piétinement avant la planche | Piétinement = Oui |
| AV | Appel avant la planche | Planche = Avant |
| MO | Essai mordu | Planche = Mordu |
| OF | Absence d'ouverture-fermeture | Ouverture / fermeture = Non |

Pourcentage = sauts où le problème a été vu / sauts observés.
40 % et plus : **priorité** (rouge). 20 à 40 % : **à travailler** (orange). Fiabilité suffisante à partir de 10 sauts.

Le choix « Sprint = problème » se change avec la constante `SPRINT_IS_PROBLEM` dans le code.

## Nombre de séances et de séquences
Le professeur choisit 8, 10 ou 12 séances (T.O. en séance 1, T.B. en dernière séance). Les deux séquences sont de taille égale (3+3, 4+4, 5+5). Pour 12 séances seulement, le nombre de séquences est **décidé automatiquement par les problèmes de la classe** : si les causes retenues touchent à la fois l'élan-appel et la suspension-réception, le site propose **3 séquences (4 + 3 + 3)** : élan et appel / impulsion (le lien entre les deux) / suspension et réception ; sinon 2 séquences de 5. Le professeur peut toujours forcer 2 ou 3 séquences.

## Corrections du 16/11/2026 (après audit)
- **Niveau manuel** : dans « Modifier la classe », on peut choisir 1AC / 2AC / 3AC si le nom ne commence pas par le niveau.
- **Zone d'appel** (option par niveau, dans « Modifier la classe ») : les choix deviennent « Avant la zone / Dans la zone / Mordu » (saisie, grille, légende) ; dans le rapport, le projet et les fiches (PDF et Word) de ce niveau, « planche » devient « zone » ; la mesure part de l'empreinte du pied d'appel.
- **Comportement moteur jugé sur les 2 essais** : bon choix aux 2 essais = tous les points du critère, à un seul = la moitié, à aucun = 0 (notes arrondies au quart de point).
- **Élève sans mémoire** (ou pied / distance non notés au TB) : 0 point pour ces critères, avec ⚠ dans le tableau. La séance de détermination est obligatoire : un élève absent la rattrape à un autre moment.
- **Tous les essais mordus** : Habileté = 0 (et non plus « — »).
- **Sexe non renseigné** : ⚠ « sexe » dans le tableau (pas de note de performance).
- **Note /20** (grille OP 2009) : pratique (Habileté /6 + Comportement moteur) + connaissances conceptuelles /3 + comportementales /3 (1AC), /4 (2AC), /5 (3AC), saisies avec le bouton « 📝 » au test bilan. Le CSV contient toutes ces colonnes.
- **Cycle de 8 séances** : pied d'appel et distance d'élan dans la même séance (séance 2).
- **Pied d'appel** : 1 saut sur chaque pied (classes de 30 à 40 élèves). **Distances d'élan** : 10, 15, 20, 25 m.
- La distance d'élan est fixée pendant la séance d'élan : si l'élève en change au test bilan, il perd le point.
- **Élève dispensé** (absent justifié aux séances de détermination) : bouton dans « Mémoire du cycle ». Pied et distance ne sont pas comptés et leurs points vont aux 4 autres critères. Sans dispense, pas de mémoire = 0 pour ces deux critères.
- **Lycée (OP 2007)** : niveaux TC, 1BAC et 2BAC (reconnus par le nom : TC…, 1BAC…, 2BAC…, ou choisis dans « Modifier la classe » ; reconnus aussi depuis Massar). Grille d'évaluation OP 2007 : habileté motrice (performance) /6, /7, /7 ; comportement moteur /6, /6, /7 ; conceptuelles /3 ; comportementales /5, /4, /3. Modules OP 2007 (TC : équilibre moteur et intégration / gestion de l'effort ; 1BAC : effort physique et performance / engagement moteur et efficience ; 2BAC : prise d'initiative / efficacité et créativité). OTI et OTC d'athlétisme repris des OP 2007. **Barème réglable** : le fichier OP 2007 ne contient pas l'annexe du barème ; au test bilan le professeur écrit, pour chaque niveau et chaque sexe, la distance qui donne 0 et celle qui donne le maximum (valeurs de départ : barème du bac libre, garçons 2,58 → 5,43 m, filles 1,10 → 3,76 m) ; la note monte régulièrement, par quart de point. Le projet de cycle, les fiches, le relevé de notes et le Word fonctionnent pour ces niveaux (situations de la banque du 3e niveau).
- **Statut de l'élève dans la saisie (3 boutons)** : « Aide le prof » = il passera plus tard (revient à la fin de la liste) ; « Motif médical » = malade ou blessé ce jour-là (pas un dispensé), ne passe pas ; « Absent » = ne passe pas. Motif médical et absent ne sont plus proposés dans la suite de la saisie ni comptés dans « x / effectif ». Le statut apparaît dans la liste de la classe, sur la grille imprimée (MOTIF MÉDICAL / ABSENT / PASSERA PLUS TARD) et dans le relevé final (M. méd. / ABS / À ratt.). Un second appui sur le même bouton annule le statut. Si les élèves qui restent sont tous absents ou en motif médical, la saisie passe directement à l’essai suivant.
- **Rapport court (3 pages pour 3 niveaux)** : I. Résultats — par niveau, un tableau (% par critère en rouge / orange + performances G/F), le graphique des difficultés classées et une ligne « Priorités » ; II. Causes retenues et intervention — tableau Difficulté / % / Cause retenue / Séances ; III. Conclusion — les problèmes travaillés par le projet de cycle, avec leurs séances.
- **Distance d'élan choisie une seule fois (séance 2)** : les situations qui servent à choisir la longueur d'élan (Trois élans différents, Le bon élan, Trois élans trois vitesses, Choisir son nombre de foulées, La prise d'élan) restent dans la Banque mais ne sont plus programmées dans les séances suivantes ; l'objectif « course accélérée » devient : partir de sa marque (fixée en séance 2) et accélérer jusqu'à la planche sans décélérer. Une même situation n'est plus reprise d'une séance à l'autre tant qu'il en reste d'autres.
- **Tâches = ce que fait l'élève, étape par étape** : pour chaque situation (25), 3 à 4 étapes numérotées écrites du point de vue de l'élève (où partir, comment courir, où prendre appel, comment retomber, comment revenir / changer de rôle), puis la consigne ; avant : l'organisation en une ligne ; après : sécurité et situation de référence. Quand le texte est long, la police de la case « Tâches » diminue un peu (PDF et Word) pour que la fiche reste sur une page.
- **Dernière séance = test bilan** : même déroulement que le test d'observation (2 essais par élève, le professeur observe les critères de la grille et la distance, avec l'aide des élèves : juge, mesureurs, ratisseur, secrétaire).
- **Séance 2 = pied d'appel + distance d'élan** (une seule séance, quel que soit le nombre de séances) : situation fondamentale « le bon pied », atelier sans fosse « l'étalonneur » ; la distance n'est plus redéterminée ensuite (le thème « étalonnage / marque » ne revient pas dans le projet).
- **Situations ciblées sur le problème observé** : chaque problème de la grille (SP sprint, PI piétinement, AV appel avant, MO mordu, OF ouverture / fermeture) a sa liste de situations qui le travaillent directement; une séance issue d'un problème prend d'abord ces situations.
- **Schémas des situations** : chaque situation de la banque (25) a son propre schéma, dessiné d'après sa description : couloirs et distances, zone d'appel ou planche, fosse, matériel (plots, cerceaux, lattes, haies, élastique, plinth, ballon, tapis, décamètre), bonds, rôles (O observateur, J juge, C chrono, M mesureur, S secrétaire, F foulard) et organisation. Grand schéma détaillé dans « Banque » ; version lisible et allégée dans la case « Dispositif » des fiches (S1 fondamentale, Atelier). Chaque schéma est en 2D : vue de dessus (dispositif) et, en dessous, vue de profil (ce que fait l'élève).
- **Impression sur iPhone / iPad** : le projet s'imprime un niveau à la fois (si « Tous les niveaux » est choisi, le site demande le niveau). Chaque plan / fiche est réduit pour tenir sur une page A4 paysage de Safari ; choisir « Paysage » dans les options.
- **Situation fondamentale + atelier** : chaque séance a une situation fondamentale (avec la fosse) et, à côté, un atelier sans fosse (gammes de course, détente, ouverture / fermeture ; matériel simple : cerceaux, mini-haies de 20 à 30 cm, lattes, cordes, ballons), avec un critère de réussite court. **3 groupes qui tournent** toutes les 12 à 15 min : G1 situation fondamentale, G2 observe et tient les rôles (juge, mesureurs, ratisseur, secrétaire), G3 atelier ; on change de rôle à chaque rotation. La mise en page de la fiche ne change pas : la case « Tâches » donne l'organisation, la situation fondamentale puis l'atelier ; la case « Dispositif » montre les deux schémas.
- **Essai incomplet** : les choix manquants (en orange) ne s'affichent qu'après un appui sur « Élève suivant » ; un second appui passe quand même à l'élève suivant.
- **Ordre de saisie au test bilan** (ordre du saut) : 1 distance d'élan utilisée, 2 course d'élan, 3 piétinement, 4 planche (ou zone) d'appel, 5 pied d'appel utilisé, 6 ouverture / fermeture, 7 mesure.
- **Liste Massar (.xlsx)** : bouton « 📥 Importer la liste Massar » (ou « Créer depuis la liste Massar » quand il n'y a pas encore de classe). Le site lit les noms (colonne « إسم التلميذ »), le nom de la classe et le niveau, puis reconnaît Garçon / Fille par le prénom (liste de prénoms marocains en arabe et en français, et règles : عبد…, …الدين, terminaisons ة / اء). Les élèves non reconnus sont en haut, en orange (⚠), pour que le professeur choisisse ; tout reste modifiable, maintenant ou plus tard (fiche de l'élève). Le collage d'une liste sans F / M utilise aussi cette reconnaissance. On peut créer une nouvelle classe ou ajouter à la classe ouverte ; un élève déjà présent n'est pas dupliqué.
- **Essai mordu** : le professeur (juge) écrit la mesure du saut moins les centimètres dont l'élève a dépassé la planche ; cette mesure compte dans la performance et le barème (affichée « 3,40 mordu »). Sans mesure, l'essai est nul.
- **Imprimer les notes finales** (test bilan) : « Relevé de notes final », même présentation que l'outil Course de durée, une page A4 par classe (jusqu'à 45 élèves) : performance, procédurale, conceptuelle, comportementale, note finale /20, effectif, moyenne et visa. L'établissement se saisit au-dessus du bouton.
- **Import du comportement (CSV)** : au test bilan, bouton « 📥 Importer les notes de comportement ». Format attendu : `Niveau;Classe;Nom;Note_Comportement;Bareme;…` (séparateur `;` ou `,`). Les noms sont reliés aux élèves de la classe (même nom, mots dans un autre ordre, petites différences d'écriture : hamza, ة/ه…). La note est ramenée sur le maximum du niveau (/3, /4, /5). Le site affiche les noms non trouvés et les élèves sans note. Si le fichier contient plusieurs classes, seules les lignes de la classe ouverte sont prises.
- **TO et TB séparés** : les boutons « Test d'observation » / « Test bilan » ouvrent le test de ce type (ou le créent). Un test qui contient déjà des sauts ne change plus de type par erreur : le site propose de créer le test bilan (nouveau, vide) ou, si le test a été mal étiqueté, de changer seulement son type.
- **Impression iPhone sans pages blanches** : chaque plan / fiche est un peu plus réduit pour l'impression Safari, pour qu'il ne déborde plus sur une page vide (Safari ajoute son en-tête et son pied de page).
- **Statut et appui par erreur** : quand un choix est touché, les boutons « Aide le prof / Motif médical / Absent » disparaissent ; si tous les choix sont effacés, ils reviennent avec le statut de l'élève. Un élève sans aucun choix passe sans message « essai incomplet ».
- **Élèves « Aide le prof » à la fin** : après la saisie de l'un d'eux, le site passe directement au suivant qui attend encore (ex. 7 → 27), sans repasser par les élèves déjà saisis.
- **Banque Prf ADNANE CHAIBI (40 situations ajoutées)** : les 37 situations sur les 4 problèmes (SP, PI, AV / MO, OF) et les 3 situations d’évaluation du document « Saut en longueur — Banque de situations ». Chaque situation est adaptée au site : départ depuis la marque de la mémoire, pas de nouveau choix de la distance d’élan, mordu = mesure moins le dépassement, 4 étapes « ce que fait l’élève », schéma, niveaux 1AC / 2AC / 3AC. Elles sont reliées à leurs problèmes et peuvent être choisies dans les fiches. « L’étalonnage à rebours » et « Étalonner sans sauter » restent dans la banque sans être programmées (la distance est fixée en séance 2). Les 3 évaluations sont dans une partie à part de la banque, sans être programmées : le test bilan garde la procédure du test d’observation.
- **Règles pour les grandes classes (toute la banque)** : aucun nombre d'élèves n'est écrit dans les situations (« par deux », « groupes de 6 »… remplacés par les rôles du groupe 2). Les situations où un camarade doit taper dans les mains, compter ou chronométrer pour chaque élève, et celles avec plinth, boîte ou tremplin, restent dans la banque (partie « Situations non programmées », avec la raison) mais ne sont plus choisies pour les fiches. Repères visibles préférés : plots, zones, ballons.
- **SP** : « Les vagues accélérées en 3 zones » passe en premier : zones lent → moyen → rapide (maximum contrôlé) sur des couloirs court / moyen / long dont le professeur fixe les mètres, puis appel et saut dans la fosse.
- **OF** : « Toucher le ballon suspendu » passe en premier dans la séquence 2.
- **Banque réduite à 25 situations (09/12/2026)** : seules les situations qui apportent un vrai apprentissage, sans répétition, restent dans le site (les anciennes sont retirées), plus « Le ballon puis le cerceau » (OF) et l'atelier « Sauts latéraux ». Chaque situation est reliée aux problèmes de la grille (SP, PI, AV, MO, OF) et adaptée à chaque niveau : réglages (zone, élan, hauteur…) et critère de réussite pour 1AC, 2AC et 3AC ; le lycée prend les réglages de 3AC. Dans le projet, une séance prend d'abord une situation du problème choisi dans l'analyse, puis de la cause cochée, sans reprendre une situation déjà utilisée tant qu'il en reste. La fiche affiche « Réglages 1AC / 2AC / 3AC » et le critère de réussite du niveau.

## Mémoire du cycle (pied d'appel et distance d'élan)

- **Séance 2 (fixe)** : déterminer le pied d'appel (5 sauts sur chaque pied). **Séance 3 (fixe)** : déterminer la distance d'élan (10, 15, 20 ou 25 m). Ces deux séances sont toujours en début de séquence 1 ; les autres séances sont réparties selon les problèmes observés.
- Le professeur inscrit, pour chaque élève, le pied et la distance dans **« Mémoire du cycle »** (bouton sous la liste des élèves). La saisie se fait **un élève à la fois**, comme l'observation : pied, distance, puis le site passe tout seul à l'élève suivant (◀ ▶ et la liste déroulante pour revenir). Tous les élèves de la classe sont proposés, même ceux absents au TO.
- Au **test bilan**, on note aussi le pied d'appel et la distance d'élan réellement utilisés. Même valeur que la mémoire = points (essai retenu pour la performance).
- **Notation du test bilan** (grille d'évaluation OP 2009) : **Habileté motrice /6** = la performance (barème OP 2009) ; **Comportement moteur /8 (1AC), /7 (2AC), /6 (3AC)** = les critères observés : course d'élan progressive, pas de piétinement, appel sur la planche, ouverture / fermeture, même distance d'élan et même pied d'appel que la mémoire. Le professeur règle les points de chaque critère (pas de 0,5 ; le total doit faire le maximum du niveau). Les critères sont évalués sur l'essai retenu pour la performance. Le tableau des résultats affiche Habileté, Comportement moteur et Total.
- Le CSV du test bilan contient la mémoire, les valeurs utilisées, le Comportement moteur et le total.

## Les écrans d'analyse

- **Analyse** : priorités classées et tableau par classe, avec les performances des garçons et des filles.
- **Grilles** : grille d'observation en paysage, une classe par page, ou grille vierge à remplir au stylo.
- **Rapport** « Analyse et interprétation des résultats » : analyse, causes possibles (hypothèses), conclusion.
- **Projet** : projet de cycle et une fiche par séance (une situation fondamentale avec la fosse et un atelier sans fosse, avec schémas). Export Word (.docx).
- **Banque** : 25 situations fondamentales (avec la fosse), classées par séquence et par cause, et 16 ateliers sans fosse. Pour chaque situation : les problèmes qu'elle travaille et les réglages + critère de réussite de 1AC, 2AC et 3AC. Impression ou export CSV.

Le test d'observation est un **diagnostic, pas une note**. Le professeur coche les causes qu'il a observées en classe, et le projet est construit à partir de ces cases.

## Du diagnostic au projet de cycle

- Pas de séance théorique : séance 1 = TO, dernière séance = TB.
- Deux séquences de même taille : 8 séances (3 + 3), 10 séances (4 + 4, par défaut), 12 séances (5 + 5).
- Séquence 1 : course d'élan et appel. Séquence 2 : impulsion, suspension, réception.
- Chaque problème est relié à ses causes possibles :

| Problème | Causes possibles (la plus fréquente d'abord) | Séquence |
|---|---|---|
| SP | acc, reg, vit | 1 |
| PI | marq, reg, peur, pied | 1 |
| AV | peur, marq, pied | 1 |
| MO | reg, marq, acc, peur | 1 |
| OF | susp, ram, rec, seg | 2 |

- Séances 2 et 3 : fixes (pied d'appel, distance d'élan). Les autres : chaque cause cochée reçoit une séance dans sa séquence, la plus lourde (plus fort pourcentage) en premier.
- Une cause « priorité » reçoit une deuxième séance s'il reste de la place.
- Les places libres sont remplies avec la progression par défaut du niveau.
- Par défaut, chaque problème prend sa propre cause : deux problèmes ne se disputent pas la même séance.
- Chaque séance compte une situation fondamentale (avec la fosse) et un atelier sans fosse (3 groupes qui tournent).
- Le module dépend de la date du TO : semestre 1 (septembre → 23 janvier) = Module 1, semestre 2 (31 janvier → juillet) = Module 2. Il peut être changé à la main.

## Barème

Le barème OP 2009 (saut en longueur, /6, 20 lignes de 0,30 point) est utilisé **seulement au TB**.

## Données

- Tout est enregistré dans le navigateur (`localStorage`, clé `sl-scout-db-v1`).
- Sauvegarde et restauration par fichier JSON (à faire avant de changer d'appareil).
- Thème clair ou sombre : `sl-theme`.

## Anciennes données

Les anciens tests (12 codes E1…R2) restent lisibles : les performances sont conservées. Seuls « mordu » (A0) et « appel loin de la planche » (A1) sont convertis en choix de la planche. Les autres anciens codes ne sont pas repris.

## Pour développer

- Fonctions principales : `statsOf`, `diagnose`, `projData`, `hypotheses`, `chosen`, `buildPlan`, `pickSits`, `projetHTML`, `ficheHTML`, `rapportHTML`, `gridPaper`, `DOCX`.
- `CRIT`, `AXES`, `ORDER`, `AXT` : critères observés, problèmes, et lien problème → causes.
- `window.__SL` est exposé pour les tests.
- À tester après chaque modification : erreurs JavaScript, impression PDF (une grille par classe), Word converti avec LibreOffice, affichage à 390 px.
- Tests actuels : 33 pages de projet pour 10 séances (3 niveaux), Word identique dans LibreOffice (pas encore testé dans Microsoft Word).

## En attente

- Message vocal d'un autre professeur sur l'observation (non transcrit).
- Colonne « Dispositif » étroite : les 3 schémas sont petits.
- Idées : version course de vitesse (CV), vidéos des séances 2 à 9.
