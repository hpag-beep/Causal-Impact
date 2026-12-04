# DESIGN.md · Outil Causal Impact (version publique, style Kinetic Orange)

Règles visuelles et d'interface de `index.html` depuis le 01/12/2026 (mise en page de l'outil revue le 04/12/2026 : barre latérale, bandeau de contexte, colonne de contrôles, tableau de bord d'analyse, définitions « ? »). Toute évolution les suit ; un besoin nouveau (une couleur, un espacement, un composant) s'ajoute ici une fois, puis s'utilise par son nom. Le moteur `ci-engine.js` n'est pas concerné.

Source du style : prompt « Kinetic Orange Style » de la bibliothèque Superdesign, adapté à un outil d'analyse. Version précédente (bleu sur noir) conservée : branche `design-bleu-sombre` et page `classic/` (avec son propre `classic/DESIGN.md`).

## 1. Intention
* **Deux visages** : une page d'accueil bruyante et sûre d'elle (fond orange, typographie géante, mouvement), puis un outil sobre et lisible (fond noir, orange pour le modèle et l'action suivante).
* **Image** : un classeur de protocole de laboratoire. Des étapes numérotées, chacune validée avant la suivante.
* **Figure centrale** : le graphique observé contre contrefactuel (courbe blanche, prédiction orange en tirets, bande orange).
* **Principe de lecture** : l'outil montre la confiance et l'intervalle sans trancher. La grille 95 / 90 / 70 est une légende, pas un verdict.

## 2. Couleurs
Trois couleurs de base : orange `#FF4D00`, noir, blanc. Le reste en dérive.

| Variable | Valeur | Usage |
|---|---|---|
| `--accent` | `#FF4D00` | Fond de la page d'accueil ; dans l'outil : le modèle (contrefactuel, bande), action primaire, liens, focus, étape active, résultat principal |
| `--accent-hover` | `#FF6A2B` | Réservé aux survols orangés |
| `--on-accent` | `#000000` | Texte posé sur l'orange |
| `--bg` | `#000000` | Fond de l'outil, champs, sections noires de l'accueil |
| `--panel` | `#0D0D0D` | Tuiles, légendes, notifications, menus, infobulles, états vides |
| `--panel-2` | `#161616` | Fonds secondaires (code, barres d'inclusion) |
| `--ink` | `#FFFFFF` | Texte principal, courbe observée, bouton primaire survolé |
| `--muted` | `#A3A3A3` | Texte secondaire, libellés, en-têtes de tableau |
| `--line` | `#2A2A2A` | Bordures et filets ordinaires |
| `--line-strong` | `#3D3D3D` | Bordures des boutons, champs survolés, en-têtes de tableau |
| `--line-hover` | `#FFFFFF` | Bordure d'un bouton survolé |
| `--band` | `rgba(255,77,0,.24)` | Bande d'intervalle à 95 % |
| `--shade` | `rgba(255,255,255,.06)` | Fond de la pré-période sur les graphiques |
| `--grid` | `#1C1C1C` | Grille des graphiques |
| `--flag` | `#FF5C74` | Texte d'alerte (état « À régler » du stepper, bouton Supprimer) |
| `--flag-bg` | `#CF1B30` | Pastilles et badges d'alerte, texte blanc dessus |
| `--ok` | `#6FCF97` | Contrôle passé, étape faite |

Règles :
* **Orange = le modèle ou l'action à faire.** Jamais pour une alerte.
* **Alerte = badge blanc sur rouge `--flag-bg`** (puces, « À relancer », erreur d'import, ratio hors norme), ou carré rouge devant une ligne de contrôle. Le rouge reste rosé (`--flag`) quand il est en texte, pour se distinguer de l'orange.
* **Vert = contrôle passé.** Jamais décoratif.
* Le sens ne passe jamais par la couleur seule : chaque badge ou puce porte son texte.
* Pas de dégradé, pas de pastel.

Contrastes mesurés (WCAG) :

| Texte | Fond | Rapport |
|---|---|---|
| `--ink` | `--bg` | 21,0:1 |
| `--muted` | `--bg` / `--panel` | 8,3:1 / 7,7:1 |
| `--accent` | `--bg` / `--panel` | 6,3:1 / 5,8:1 |
| Noir | `--accent` (accueil, bouton primaire) | 6,3:1 |
| `--flag` | `--bg` | 7,0:1 |
| Blanc | `--flag-bg` | 5,5:1 |
| `--ok` | `--bg` | 11,0:1 |

## 3. Typographie
Trois familles, chargées depuis Google Fonts : Archivo Black, Space Mono (400, 700), Inter (400, 500, 600).

| Rôle | Police | Réglages |
|---|---|---|
| Titres (`h1`, `h2`, `h3`), titre géant de l'accueil, résultat principal, valeurs des tuiles | Archivo Black (repli Arial Black) | **Majuscules uniquement**, interlettrage −0,04 em (−0,05 em au-delà de 60 px), interlignage 0,85 à 0,9 |
| Libellés, métadonnées, boutons, stepper, en-têtes de tableau, chiffres des tableaux, puces, axes et infobulles des graphiques | Space Mono | Interlettrage −0,02 em ; majuscules pour les libellés et boutons ; 700 pour boutons et stepper |
| Texte courant, valeurs saisies, contenus des tableaux | Inter | 15 px, interlignage 1,5 |

Tailles : `h2` `clamp(28px, 4vw, 40px)` ; `h3` 17 px ; titre de l'accueil `clamp(64px, 15.5vw, 250px)` ; résultat principal `clamp(48px, 8vw, 88px)` en orange ; libellés 12 px ; rien sous 12 px, sauf les graduations des graphiques (11 px) et les petits liens du menu mobile (11,5 px).

Jamais de police sans empattement standard pour un titre.

## 4. Formes, espacements, grilles
* **Angles droits partout.** Seules exceptions : boutons, menu de l'accueil, sélecteur de langue et puces, en forme de pilule (rayon 999 px), et la pastille tournante (cercle).
* **Bordures de 2 px** pour les éléments structurants (boutons, champs, tuiles, légendes, notes, sections, barre latérale, bandeau de contexte, panneaux, notifications, menus). 1 px pour les lignes de tableau et les sélecteurs en tableau. En-tête de tableau souligné de 2 px.
* **Ombres** : uniquement sous le menu flottant de l'accueil et sous la bulle de définition « ? ».
* **Grille de l'outil** : barre latérale de 252 px, zone de travail, colonne de contrôles de 300 px (Données, Design, Covariables, Validation uniquement). Contenu limité à 1 180 px ; textes d'introduction et notes : 760 px ; Mode d'emploi et Lexique : 820 px. L'accueil est pleine largeur.
* **Marges latérales** : `max(2.5vw, 18px)` dans la zone de travail, `max(3vw, 16px)` sur mobile, `max(4vw, 18px)` sur l'accueil.
* **Grille de formulaire** : colonnes de 230 px minimum, écarts 14 × 18 px, champs alignés en bas.
* **Tuiles** : colonnes de 170 px minimum ; 2 colonnes sous 720 px.
* **Hauteur minimale des contrôles** : 42 px (38 px dans la barre latérale, 40 px dans le bandeau de contexte, 48 px sur l'accueil). Exceptions en tableau : boutons 30 px, sélecteurs 36 px.

## 5. Page d'accueil (`#home`, adresse sans `#`)
Cinq sections, dans l'ordre :
1. **Menu flottant** : pilule noire centrée, collante en haut. Logo « Causal Impact » (Archivo Black), liens Outil, Mode d'emploi, Lexique, Historique (Space Mono), sélecteur EN | FR (langue active en orange), bouton orange « Démo ». Sur mobile : logo, langue et Démo seulement.
2. **Héros typographique** : ligne de métadonnées en Space Mono entre deux filets noirs de 2 px (version du moteur à gauche, « 100 % dans le navigateur · aucune donnée envoyée » à droite) ; « CAUSAL / IMPACT » géant ; phrase d'accroche en Inter ; boutons « Lancer la démo » (pilule noire, texte orange) et « Importer mes données » (pilule contour noir). Pastille noire de 144 px avec « Les 7 étapes • » qui tourne en 12 s et une flèche orange ; elle mène à la liste des étapes. Masquée sous 720 px.
3. **Bandeau incliné** : bande noire inclinée de −2,2°, mots du protocole en orange (Archivo Black) séparés par des points blancs, qui défilent en continu (38 s par boucle).
4. **Liste des 7 étapes** (fond noir) : surtitre orange en Space Mono, titre « 7 étapes » ; une ligne par étape : index orange en Space Mono, nom en Archivo Black blanc, mots-clés gris en Space Mono, flèche orange cachée. Au survol : fond blanc à 5 %, le nom glisse de 16 px, la flèche apparaît. Chaque ligne mène à son étape.
5. **Appel final et pied de page** : « Prêt ? Lancez la démo. » géant, boutons « Lancer la démo » et « Mode d'emploi », pied de page en Space Mono (moteur, Mode d'emploi, Lexique, Historique, Ancien design).

Sélection de texte sur l'accueil : fond noir, texte orange. Dans l'outil : fond orange, texte noir.

## 6. Composants de l'outil
* **Barre latérale** (gauche, collante, hauteur d'écran) : nom de l'outil (Archivo Black, lien vers l'accueil), version du moteur ; « Avancement n / 7 » et barre orange de 4 px (étapes faites) ; les 7 étapes en liste verticale ; en bas, outils sur 2 colonnes (Nouveau test, Démo, Historique, Réglages, Mode d'emploi, Lexique) puis sélecteur EN | FR. Bouton de la page ouverte : bordure et texte orange. Le menu Réglages s'ouvre à droite de la barre.
* **Stepper** : numéro « 01 » à « 07 » en Archivo Black (gris `--line-strong`, orange pour l'étape active) ; nom en Space Mono majuscules 13 px gras, état 12 px dessous (vert = fait, rose = à régler ou « À relancer », gris = à faire) ; marqueur orange vertical de 3 px qui glisse d'une étape à l'autre.
* **Bandeau de contexte** (haut de la zone de travail, collant, dès qu'un jeu de données est chargé) : KPI, pré-période et post-période (dates et nombre de jours), nombre de covariables, état de la fiche (Brouillon / Figée, · Démo) en Space Mono ; à droite, **l'action principale de l'étape**, seul bouton orange de l'écran : « Suivant : … » (Données, Design, Covariables, et toute étape déjà faite), « Lancer hold-out et placebos », « Figer et lancer l'analyse », « Lancer l'analyse », « Lancer la sensibilité », puis « Slides (PowerPoint) ». Les boutons primaires de la page repassent en secondaire.
* **Numéro d'étape** : « 02 / 07 » en Space Mono orange 12 px au-dessus du titre de chaque étape.
* **Colonne de contrôles** (droite, collante sous le bandeau) : titre « Contrôles du protocole », puces « n OK » (verte) et « n alerte(s) » (blanc sur rouge s'il y en a), liste des contrôles en direct. Absente des étapes Fiche, Analyse et Sensibilité (la fiche garde ses contrôles figés ; les résultats prennent toute la largeur).
* **Définition « ? »** : rond de 17 px, bordure 1,5 px `--line-strong`, « ? » Space Mono gras 10,5 px, posé après le libellé d'une notion du Lexique (champs, cases, en-têtes de tableau, tuiles, titres de section, libellés de tableau). Une seule fois par notion et par écran. Au clic : bulle `--panel` bordée d'orange (2 px), terme en Archivo Black, définition du Lexique dans la langue du site, lien « Voir dans le lexique → » qui ouvre le Lexique sur ce terme (surligné d'un bord orange). Se ferme au clic ailleurs, sur Échap ou en changeant d'écran.
* **Boutons** : pilules, bordure 2 px `--line-strong`, Space Mono gras en majuscules, 13 px (11,5 px dans la barre latérale). Survol : bordure blanche ; appui : descend de 1 px.
  * **Primaire** (`.primary`) : fond orange, texte noir ; survol : fond blanc. **Un seul par écran**, pour l'action qui fait avancer.
  * **Destructif** (`.danger`) : texte et bordure roses ; toujours confirmé par un second clic.
  * **Désactivé** : opacité 40 %.
* **Champs** : angles droits, bordure 2 px `--line`, survol `--line-strong`, focus orange. Libellé au-dessus en Space Mono majuscules 12 px.
* **Cases à cocher** : orange.
* **Puce** (`.chip`) : pilule Space Mono 12 px en majuscules ; `.flag` blanc sur rouge ; `.ok` vert.
* **Tuile** : fond `--panel`, bordure 2 px ; libellé Space Mono, valeur Archivo Black 24 px.
* **Note** : bordure 2 px, bord gauche de 4 px ; rouge pour un avertissement, orange (`.info`) pour une information (mode démo, écran verrouillé, première visite). Une note propose toujours la suite.
* **Liste de contrôles** : carré de couleur devant chaque ligne (vert passé, rouge alerte avec texte blanc, gris information).
* **Tableaux** : filets horizontaux ; en-têtes Space Mono majuscules ; nombres à droite en Space Mono 13 px ; libellés des tableaux libellé / valeur en Space Mono majuscules.
* **Tableau de bord d'analyse** : 4 tuiles en tête (Effet relatif, grande tuile bordée d'orange avec le chiffre orange `clamp(44px, 5vw, 68px)` ; Intervalle à 95 % avec la phrase de seuil ; Confiance avec son niveau de grille ; Effet cumulé avec son intervalle) ; grille de confiance en 4 cases (case courante bordée d'orange) ; graphique principal dans un panneau à bordure 2 px ; effets ponctuel et cumulé côte à côte ; exports regroupés en une barre (Graphiques, Résultats, R, Présentation) ; Synthèse et Covariables côte à côte ; Détails du modèle.
* **Notification** : en bas à droite, fond `--panel`, bordure 2 px, angles droits.
* **Zone de dépôt** : tirets de 2 px ; orange au survol d'un fichier ; rouge en cas d'erreur, message en badge blanc sur rouge juste dessous.
* **« À relancer »** : badge blanc sur rouge en Space Mono.

## 7. Graphiques
* SVG dessinés à la main, couleurs lues dans les variables CSS, axes et infobulles en Space Mono.
* **Observé** : blanc, trait plein. **Contrefactuel** : orange, tirets. **Intervalle** : `--band`. **Pré-période** : `--shade`. **Intervention** : trait vertical pointillé. **Grille** : `--grid`.
* Panneau principal 300 px ; panneaux secondaires 170 px. Mini-courbes 150 × 28 px avec un trait orange à l'intervention.
* Export PNG : fond noir, échelle × 2, titre en tête.

## 8. Mouvement
| Élément | Animation | Durée |
|---|---|---|
| Bandeau de l'accueil | défilement linéaire continu | 38 s par boucle |
| Pastille de l'accueil | rotation continue | 12 s par tour |
| Lignes d'étapes de l'accueil | nom décalé de 16 px, flèche qui apparaît | 0,2 s |
| Boutons de l'accueil | décalage de 4 px vers la droite au survol | 0,12 s |
| Marqueur du stepper | glisse vers l'étape active (vertical ; horizontal sous 900 px) | 0,32 s |
| Barre d'avancement | s'allonge | 0,32 s |
| Bulle de définition « ? » | fondu d'ouverture | 0,16 s |
| Changement d'écran | fondu + montée de 8 px | 0,26 s |
| Notification | entrée en glissant / sortie en fondu | 0,22 s / 0,18 s |
| Menu Réglages | fondu d'ouverture | 0,16 s |
| Boutons de l'outil | couleur au survol, appui de 1 px | 0,15 s / 0,12 s |
| Flèches Précédent / Suivant | avancent de 4 px au survol | 0,2 s |

* Pas d'animation des données, des graphiques ni des chiffres.
* `prefers-reduced-motion: reduce` coupe tout, y compris le bandeau et la pastille (le texte reste lisible, à l'arrêt).

## 9. Contenu et langue
* Deux langues complètes, anglais et français. Toute nouvelle chaîne s'écrit dans les deux (`L('…', '…')`).
* Un bouton dit ce qui se passe (« Figer et lancer l'analyse », « Graphiques (PNG) »).
* Français : espace insécable avant `%` et `:` ; virgule décimale (`+20,1 %`) ; dates `1 sept. 2026` à l'écran, `01/09/2026` dans les slides. Anglais : `+20.1%`, `1 Sep 2026`.
* Restent en anglais : en-têtes des CSV, script R, valeurs enregistrées.
* Aucune promesse invérifiable sur l'accueil : seuls des faits sur l'outil (méthode, calcul dans le navigateur, étapes).

## 10. États
Vide (explication et lien qui débloque), calcul (« Calcul en cours… » en orange à l'endroit du résultat), erreur (badge près de sa cause), périmé (« À relancer »), verrouillé (note orange avec « Amender la fiche »), mode démo (note orange en tête de chaque étape, lien de sortie).

## 11. Accessibilité
* Focus : bordure orange sur les champs ; contour orange de 2 px décalé de 3 px sur boutons et liens.
* Étape active en `aria-current="step"` ; sélecteurs de langue en `aria-pressed` ; erreurs d'import en `role="alert"`.
* Boutons « ? » : vrais boutons au clavier, libellé « Définition : terme », `aria-expanded` ; la bulle est un `role="dialog"` ; Échap la ferme et rend le focus au « ? ». Un « ? » dans un libellé de case ne coche pas la case.
* Bandeau et pastille de l'accueil masqués aux lecteurs d'écran (`aria-hidden`), la pastille a un libellé « Aller aux 7 étapes ».
* Textes longs coupés proprement, jamais de défilement horizontal de la page ; noms de colonnes importés toujours échappés.

## 12. Responsive
* **Sous 1 280 px** : la colonne de contrôles passe sous le contenu ; tuiles de l'analyse sur 2 colonnes (la grande en pleine largeur).
* **Sous 900 px** : la barre latérale devient un bloc en tête (nom, outils en ligne, avancement, stepper horizontal défilant avec dégradé, étape active centrée, marqueur horizontal) ; le bandeau de contexte n'est plus collant et ne garde que KPI, état de la fiche et action principale.
* **Sous 720 px** : boutons compacts, tuiles sur 2 colonnes, notification pleine largeur ; accueil avec menu réduit, pastille masquée, boutons empilés, lignes d'étapes sans flèche.

## 13. Slides PowerPoint
Palette propre : fond `#121417`, panneau `#1B1E22`, texte `#E8EAED`, secondaire `#9AA1AA`, filets `#2C3137`, **accent orange `#FF4D00`** (contrefactuel, bande, mise en valeur des titres), alerte `#FF5C74` sur fond `#3A1820`, contrôle passé `#6FCF97`. Polices Baikal Condensed (titres) et Calibri (texte), inchangées. Textes longs coupés avec « … », graphique de toutes les covariables limité aux 10 plus incluses.

## 14. À ne pas faire
* Pas d'orange pour une alerte, pas de rouge pour orner.
* Pas de titre en minuscules ni en police sans empattement standard.
* Pas d'angle arrondi hors pilules et cercle.
* Pas de dégradé, d'effet verre, de pastel ; pas d'ombre hors menu flottant de l'accueil et bulle de définition.
* Pas d'emoji ni d'icône décorative.
* Pas de bibliothèque ajoutée : tout tient dans `index.html` (seule exception, PptxGenJS chargée à la demande pour les slides).
* Pas de verdict automatique : l'outil affiche, l'analyste conclut.
