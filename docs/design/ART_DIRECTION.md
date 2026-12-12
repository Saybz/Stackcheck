# Direction artistique

## Intention
Une expérience humaine, douce, éditoriale, organique et minimaliste. Le candidat doit se sentir dans un espace professionnel confortable et stimulant, pas dans un produit IA spectaculaire.

## Territoire
- Éditorial + organique.
- Tons crème, sauge, vert forêt, terracotta/bordeaux, neutres naturels.
- Typographie serif expressive pour certains titres, sans lisible pour UI, monospace pour code.
- Formes abstraites et organiques, textures subtiles, annotations et symboles.
- Illustrations humaines seulement si elles servent une narration précise.

## Contrastes d'expression
- Public : éditorial, expressif, narratif.
- Privé : concentré, fonctionnel, calme.
- ADN commun, intensité différente.

## Barre différenciation public v1 (validé 2026-12-10, non optionnelle)
Le parcours public v1 doit se démarquer par la **qualité d’animation** et la **direction artistique** : une **expérience immersive**, pas une UI d’outil générique. Aligné ateliers 85/100 (expressif aux transitions, discret pendant le travail, reduced motion). Ne justifie ni glow, ni glassmorphism, ni spectaculaire « IA ».

## Barre ton erreur / budget public v1 (validé 2026-12-10, non optionnelle)
Sur les états erreur d’analyse et budget épuisé (composition **A — plein plan immersif**) : **rassurer** ; **inviter à réessayer plus tard** ; voix **humaine** avec humour **léger et subtil** — maximiser l’humanisation, éviter le froid corporate. Ne justifie ni ironie mordante, ni humour qui minimise le problème, ni ton support automatisé.

## Secours utile budget + template (validé 2026-12-10)
Quand un template est disponible : même plan immersif **A « secours utile »** — marque + message rassurant + prompt template copiable. **Présentation = A — prompt seul** (pas d’index scannable titres/objectifs). Le ton reste rassurant ; les templates doivent couvrir un **large éventail de notions front-end**. Ne pas faire passer le secours pour un succès personnalisé ni lui donner la même densité visuelle que le succès génératif.

## Pause rassurante budget sans template (validé 2026-12-10)
Quand aucun template n’est disponible : plan immersif **A « pause rassurante »** — marque + message rassurant + CTA « réessayer plus tard » / revenir à la saisie — **sans** artefact copiable. Même barre ton (rassurer, voix humaine légère) ; pas de second canal « utile immédiatement ».

## Matching déterministe = A — secours utile seulement (validé 2026-12-10)
Le matching non-IA (mots-clés / règles vs lib FE) s’applique **uniquement** au fallback budget « secours utile ». Le succès reste une expérience **générative** ; ne pas densifier le succès avec un ancrage template déterministe en v1.

## Multi-match = A — meilleur match auto (validé 2026-12-10)
Si plusieurs templates matchent : **un seul** prompt copiable (choix silencieux du plus proche). Pas de liste de choix ni de copies multiples — le plan secours reste calme et non catalogue.

## Seuil aucun match = A — pause rassurante (validé 2026-12-10)
Si aucun template n’atteint le seuil de pertinence : **même plan** que « aucun template » — marque + message rassurant + CTA réessayer / saisie, **sans** artefact. Pas de prompt générique ni de nuance « match faible » qui densifie le message.

## Pack succès = B — 3 à 5 exercices (validé 2026-12-10)
L’index scannable du succès doit **respirer** avec une longueur variable (3 à 5 lignes titres/objectifs) selon l’offre / les stacks — composition adaptative, pas une grille figée à 3 cases ni un mur à 2. Le prompt copié reste un seul bloc ; l’index n’est pas un catalogue.

## Ajustement en cours = B — indicateur local (validé 2026-12-10)
Pendant un recalcul d’ajustement, le **succès reste le plan principal** ; un indicateur **local** près des contrôles (pas un plein plan, pas un overlay) signale l’affinage. La transition doit rester discrète et lisible (reduced motion) — sentir un raffinement, pas un redémarrage.

## Échec d’ajustement = B — erreur locale (validé 2026-12-10)
Si l’affinage échoue, le **succès reste le plan principal** ; un message d’erreur **local** près des contrôles (même zone que l’indicateur) explique l’échec et propose de réessayer. **Pas** de bascule vers l’erreur plein plan A (réservée à la première analyse / budget) ni de toast trop furtif. Ton aligné barre erreur/budget (rassurer, voix humaine légère) sans quitter le contexte des résultats.

## Quota d’ajustements épuisé = B — contrôles désactivés + message local (validé 2026-12-10)
Quand les deux ajustements sont utilisés : les contrôles **restent visibles** mais **désactivés** ; un message **local** (même zone) explique la limite et oriente vers **Modifier**. **Pas** de disparition soudaine des contrôles ni d’affordance active trompeuse. Ton calme, lisible (reduced motion) — la limite se lit sans quitter le succès.

## Remise du quota après Modifier = C — seulement si offre / CV changés (validé 2026-12-10)
Après Modifier → nouvelle analyse réussie : le quota repasse à deux **seulement** si l’offre et/ou le CV ont changé ; **mêmes entrées → compteur inchangé** (contrôles peuvent rester désactivés). Pas de « nouveau cycle » magique sans vrai changement d’entrées. Ton cohérent avec le message quota B — la limite reste lisible sans quitter le succès.

## Égalité offre / CV = B — normalisation légère (validé 2026-12-10)
La règle « changé » est **déterministe et invisible** (trim + collapse whitespace) : pas de badge UI, pas de score de similarité affiché. Si un message explique pourquoi le quota n’est pas remis, rester dans la **zone locale** déjà validée (calme, lisible) — pas de panneau technique ni de jargon « hash / fingerprint ».

## Mêmes entrées après Modifier = B — bloquer ; succès + message local (validé 2026-12-10)
Pas de loading ni de re-génération : le **succès précédent** reste ; un **message local** (même esprit que quota / erreur locale) dit calmement que rien n’a changé. Pas de dialog de confirmation ni de second tirage à entrées égales. Ton lisible, reduced motion — la limite se lit sans quitter le succès.

## Affordance CTA analyse sur Modifier (inchangé) = B — désactivé + hint anticipé (validé 2026-12-10)
Sur l’écran Modifier : tant que l’offre et le CV sont **inchangés** (égalité B), le CTA d’analyse est **visiblement désactivé** avec un **hint local anticipé** près du bouton (calme, lisible). Dès qu’une entrée change, le CTA se réactive sans spectacle. Cohérent avec quota épuisé B (contrôles désactivés) ; pas de « clic mort » ni de dialog de confirmation. Reduced motion.

## Quitter Modifier sans analyse = A — Annuler / Retour → succès (validé 2026-12-11)
Contrôle **secondaire** « Annuler / Retour » sur Modifier : **transition immersive inverse** vers le pack succès précédent (même page). Les éditions non analysées sont abandonnées — pas de magie temporelle ni d’auto-retour. Ton calme, reduced motion ; complète Modifier A sans second écran.

## Annuler / Retour dirty = A — abandon immédiat (validé 2026-12-11)
Même si l’offre et/ou le CV ont changé (égalité B) : **un geste, zéro modal** — retour immersif inverse ; brouillons perdus sans dialog ni toast « Reprendre ». Pas de friction de confirmation ; le pack succès précédent reste l’ancre. Reduced motion.

## Placement Modifier sur succès = A — tête / chrome (validé 2026-12-11)
Geste « Modifier » ancré **en tête des résultats / chrome du succès** — escape hatch **toujours visible sans scroll**. Pas de regroupement avec les contrôles d’ajustement ni d’enterrement en bas après les conseils. Distingue sortie d’état et affinage local ; chrome calme, reduced motion.

## Feedback copie réussie = A — état du bouton seul (validé 2026-12-11)
Après une copie réussie du prompt (succès génératif **et** secours utile) : le contrôle « Copier » bascule temporairement en « Copié » / check — **sur le bouton seul**. Pas de toast / inline ni de double confirmation. Calme, collé à l’action primaire ; distinct du feedback vitrine B ; reduced motion.

## Feedback échec copie = A — état d’échec sur le bouton seul (validé 2026-12-11)
Si la copie échoue (succès génératif **et** secours utile) : le même contrôle bascule temporairement en « Impossible de copier » — **sur le bouton seul** ; le clic suivant réessaie. Pas de toast / inline ni de double signal. Symétrie avec le succès copie A ; calme ; reduced motion.

## Apport CV optionnel = C — coller et/ou fichier (validé 2026-12-11)
Sur empty et Modifier : collage **et/ou** import PDF/DOCX (texte extrait) — **une** source de vérité texte. Chrome calme, pas de second modèle fichier ; pas de densification ZIP-like. Reduced motion.

## Présentation canaux CV = A — zone texte + Importer secondaire (validé 2026-12-11)
Textarea primaire ; geste secondaire « Importer un fichier » ; le fichier remplit le **même** texte. Empty / Modifier restent calmes — pas deux zones (B) ni surface dropzone unifiée (C). Hiérarchie claire pour un CV optionnel ; reduced motion.

## Erreur import CV = A — message local près du geste (validé 2026-12-11)
Refus type/taille et échec d’extraction : **message local** près de « Importer un fichier » ; **texte déjà présent conservé** ; réessai possible. Pas de toast/bandeau ni de faux plein plan sur la zone CV. Cluster local calme ; reduced motion.

## Extraction fichier CV = A — indicateur local + transition DA (validé 2026-12-11)
Pendant l’extraction PDF/DOCX : **indicateur local** près du geste d’import ; empty / Modifier restent visibles ; import désactivé ; texte inchangé jusqu’au résultat. La transition de l’indicateur doit être **immersive et cohérente à la DA** (même barre qualité animation + DA) — **pas** un spinner statique plat. **Ne pas** rejouer le loading immersif plein plan (réservé analyse / budget). Reduced motion.

## Import CV réussi = A — remplace + import prioritaire (validé 2026-12-11)
Quand l’extraction réussit : le texte extrait **remplace** la source de vérité **sans confirmation** — **import prioritaire** (fichier explicite gagne sur collage/édition). Pas de modal ni de second canal de confirm. Transition calme vers le texte mis à jour ; reduced motion.

## CTA analyse si offre vide = B — désactivé + hint anticipé (validé 2026-12-11)
Sur empty et Modifier : tant que l’offre est **vide** (égalité B), le CTA d’analyse est **visiblement désactivé** avec un **hint local anticipé** près du bouton (calme, lisible — inviter à coller une offre). Dès que l’offre est non vide, le CTA se réactive. **CV optionnel** : un CV vide ne grise pas le CTA. Cohérent avec Modifier CTA B ; pas de clic mort ni d’emprunt de l’erreur plein plan. Reduced motion.

## Hiérarchie visuelle offre / CV = A — offre primaire, CV secondaire (validé 2026-12-12)
Sur empty et Modifier : **offre d’abord** (poids primaire), **CV ensuite** (secondaire / discret). Pas de CV en tête ni de colonnes à poids égal. Hiérarchie calme, anti-dashboard ; reduced motion. Hauteurs / breakpoints = maquette.

## Placement CTA analyse = A — après les deux champs (validé 2026-12-12)
Sur empty et Modifier : pile **offre → CV → CTA** ; pas de CTA entre offre et CV ni de barre sticky. Formulaire classique, cluster d’actions bas de pile sur Modifier ; calme / anti-sticky face à la vitrine pied B. Reduced motion. Hauteurs / fold = maquette.

## Disclosure CV optionnel = B — replié par défaut (validé 2026-12-12)
Sur empty et Modifier : CV **replié par défaut** (« Ajouter un CV ») ; **déplié** si texte déjà présent (mémoire session B / Modifier). Une fois déplié : pile offre → CV → CTA (canaux A). Pas de zone CV toujours ouverte ni de ligne compacte hybride. Fold calme, anti-dashboard ; reduced motion.

## Placement « Ajouter un CV » (replié) = A — entre offre et CTA (validé 2026-12-12)
Sur empty et Modifier : geste replié en **rangée compacte à l’emplacement CV** entre offre et CTA ; pas sous le CTA ni dans le chrome offre. À l’expansion, la pile reste stable (offre → CV → CTA). Fold calme ; reduced motion.

## Re-collapse / clear CV = A — auto-repli + Retirer (validé 2026-12-12)
Sur empty et Modifier : texte CV **vidé** (égalité B) → **repli** automatique sur « Ajouter un CV » ; si texte présent : geste **« Retirer »** près de la zone (efface + replie). Pas de zone vide ouverte ni de CV resté déplié. Fold calme ; reduced motion. Microcopie / icône = maquette.

## Disposition Annuler / CTA Modifier = A — rangée bas de pile (validé 2026-12-12)
Sur Modifier : **Annuler** (secondaire) + **CTA** (primaire) **côte à côte** en bas de pile ; empty = CTA seul. Pas d’empilement vertical ni d’Annuler en tête. Cluster d’actions calme, lisible près du hint CTA B ; reduced motion. Wrap mobile = maquette.

## Interruption loading immersif = B — Annuler secondaire (validé 2026-12-12)
Sur le plan loading immersif : geste secondaire **« Annuler »** — abandon immédiat **sans dialog** ; retour saisie (empty) ou succès précédent selon l’origine. Escape hatch calme sur le plein plan ; reduced motion. Placement exact = maquette.

## Anti-références
- Dégradés violets/bleus, halos, glow, glassmorphism.
- Robot, avatar artificiel, fausse présence émotionnelle.
- Dashboard générique, sidebar/card-grid par défaut.
- Bordures et cartes décoratives en excès.
- Illustration stock ou assets disparates.
- Icônes superflues.
- Apparence shadcn par défaut.

## Principes
1. Chaque élément doit avoir une fonction.
2. Le contenu et la hiérarchie priment sur la décoration.
3. La douceur ne doit jamais dégrader le contraste.
4. Les transitions expliquent un changement de contexte.
5. L'accessibilité fait partie de la direction artistique.
6. Les valeurs chromatiques et polices finales seront extraites après validation de maquettes réelles.
