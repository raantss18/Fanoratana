# Journal

## [Non publié]

## [0.0.6] — 2026-11-29

- Aller à une page d'un long document : touche « 3 / 12 » en bas, puis le curseur, les flèches ou les vignettes des pages. / Jump to any page of a long document: tap “3 / 12” at the bottom, then use the slider, the arrows or the page thumbnails.

- Un long PDF n'use plus la mémoire : seules les pages visibles sont décodées et les plus anciennes sont libérées. / A long PDF no longer eats memory: only visible pages are decoded and the oldest are released.

### Message fr
Longs documents : va à la page voulue avec « 3 / 12 » en bas (curseur, flèches ou vignettes). Un gros PDF use beaucoup moins de mémoire.

### Message en
Long documents: jump to any page with “3 / 12” at the bottom (slider, arrows or thumbnails). A large PDF now uses far less memory.

## [0.0.5] — 2026-11-15

- Plus fluide : la mise en page des textes, formules, tableaux et repères n'est plus refaite à chaque image, et ce qui est hors de l'écran n'est plus dessiné.
- Plus solide : un fichier de leçon abîmé ne fait plus planter l'app, un enregistrement qui échoue est signalé et la leçon reste ouverte, une image ou un PDF démesuré est refusé ou réduit (`docs/securite.md`).
- « Ouvrir avec Fanoratana » et « Partager vers Fanoratana » sur Android pour un PDF ou une image ; sur Linux, glisser le fichier sur la fenêtre ou lancer `fanoratana fichier.pdf`.

### Message fr
Ouvre un PDF ou une image depuis une autre app (« Ouvrir avec » ou « Partager vers Fanoratana ») pour l'annoter.
L'app est plus fluide et plus solide : un fichier abîmé ne la fait plus planter, et un enregistrement qui échoue
est signalé sans rien perdre.

### Message en
Open a PDF or an image from another app ("Open with" or "Share to Fanoratana") to annotate it.
The app is smoother and sturdier: a damaged file no longer crashes it, and a failed save is reported
without losing anything.

## [0.0.4] — 2026-11-10

- Annoter un PDF ou une image : « Insérer › Annoter un PDF ou une image » en fait une leçon dont chaque page garde le document
  dessous ; on écrit, tape et dessine par-dessus sans jamais l'effacer, et l'export PDF ou PNG garde tout.
- Le titre de la leçon ne passe plus sous « Insérer » en portrait étroit ; un mot rayé de va-et-vient verticaux est effacé.

### Message fr
Annote un PDF ou une photo : « Insérer › Annoter un PDF ou une image » en fait une leçon ; écris, tape et dessine
par-dessus sans jamais effacer le document, puis exporte-le en PDF. Rayer un mot de haut en bas l'efface aussi.

### Message en
Annotate a PDF or a photo: "Insert › Annotate a PDF or an image" turns it into a lesson; write, type and draw
over it without ever erasing the document, then export it as PDF. Crossing a word out up and down erases it too.

## [0.0.3] — 2026-11-09

- Les mises à jour sont cherchées à chaque ouverture puis toutes les 6 h ; un téléchargement refusé par GitHub (504) est réessayé puis passe par l'API.

### Message fr
Les mises à jour arrivent d'elles-mêmes : Fanoratana les cherche à chaque ouverture, puis toutes les 6 heures,
et réessaie quand le serveur ne répond pas.

### Message en
Updates now arrive on their own: Fanoratana looks for them every time it opens, then every 6 hours,
and tries again when the server does not answer.

## [0.0.2] — 2026-11-09

- Texte ou formule tranché tout seul ; une formule écrite entre deux `$` à la main est toujours lue en formule ; « sur R » devient ℝ, une lettre seule devient une variable.

- Systèmes (accolade) et matrices lus et mis au propre ; page de cours lue par blocs (fractions, limites, matrices d'un seul tenant).
- Écran « À propos » : version, licence et coordonnées de l'autrice.
- La lecture Google (ML Kit) se télécharge enfin sur Android ; Réglages lisibles en fenêtre étroite.

- Formules lues à leur structure, signe par signe (modèle de Fikajiana) : fractions, racines, exposants, indices, `lim` et sa flèche, `Σ`, `∫` ; une formule douteuse reste à valider au lieu d'être inventée.

### Message fr
Première version en ligne : écris ton cours au doigt, au stylet ou au clavier, il se met au propre.
Les maths au propre : formules écrites à la main lues à leur structure (fractions, racines, limites, sommes, intégrales,
systèmes et matrices). Entoure une formule de deux `$` pour qu'elle soit toujours lue en formule ; « sur R » devient ℝ.
Nouvel écran « À propos ».

### Message en
First public release: write your lesson with your finger, a stylus or the keyboard, and it gets tidied up.
Maths tidied up: handwritten formulas are read by their structure (fractions, roots, limits, sums, integrals, systems
and matrices). Write two `$` around a formula to always have it read as a formula; "on R" becomes ℝ.
New "About" screen.

## [0.0.1] — 2026-11-08

- Coffre de cours niveau → chapitre → leçon, recherche, corbeille ; niveaux type 6e … M2.
- Écriture au doigt, au stylet, à la souris ; deux doigts pour déplacer et zoomer ; gomme, rature, annuler et rétablir.
- Mise au propre hors ligne (PP-OCRv5 latin par tract), écriture Caveat ; correction et saisie au clavier, formules `$…$`.
- Formes à main levée au trait fait main ; flèches ; titres et encadrés.
- Images PNG, JPEG, SVG ; présentation en diapos ; export PDF, PNG, Markdown.
- Mises à jour vérifiées et installées depuis l'app.
- Tableaux (cases remplies à la main ou au clavier), listes à puces et numérotées, alignement, souligné, surligné.
- Formules écrites à la main lues en LaTeX (modèle à télécharger), courbes et points façon GeoGebra (`f(x)=…`, `A=(1;2)`).
- Une signature ou un dessin libre ne deviennent jamais une forme ; rail allégé en listes et interrupteurs.
- L'écriture plus épaisse (stylo large, appui fort) est mise au propre en gras ; interrupteur Gras au clavier.
- Fin de page : « + Ajouter une page » sous la feuille ; page ajustée à la largeur, bloquée sur ses bords sauf zoom.

### Message fr
Première version : écris ton cours au doigt, au stylet ou au clavier ; après une pause, l'écriture se met au propre.
Range tes leçons par niveau et par chapitre ; tableaux, listes, formules LaTeX et courbes façon GeoGebra ; formes nettes, images,
diapos et export PDF.

### Message en
First release: write your lesson with your finger, a stylus or the keyboard; after a pause, your writing is tidied up.
Sort lessons by level and chapter; tables, lists, LaTeX formulas and GeoGebra-style graphs; clean shapes, images,
slides and PDF export.
