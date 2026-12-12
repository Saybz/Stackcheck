# Périmètres public et privé

| Capacité | Privé MVP | Public one-shot (v1 amendé) | Futur |
|---|---:|---:|---:|
| Coller une offre | Oui | Oui | Oui |
| Import CV | Oui (profil + versions) | **Optionnel — C** (coller et/ou fichier PDF/DOCX → texte) ; **UI A** (zone texte + Importer secondaire) ; **erreur import A** (message local ; texte conservé) ; **écrasement A + import prioritaire** (2026-12-11) | Oui |
| CTA analyse si offre vide | — | **B** — désactivé + hint anticipé ; CV optionnel (2026-12-11) | — |
| Hiérarchie visuelle offre / CV | — | **A** — offre primaire, CV secondaire ; même ordre empty/Modifier (2026-12-12) | — |
| Placement CTA analyse | — | **A** — après les deux champs (offre → CV → CTA) ; empty/Modifier (2026-12-12) | — |
| Disclosure CV optionnel | — | **B** — replié par défaut (« Ajouter un CV »), déplié si texte présent ; une fois déplié : offre → CV → CTA (2026-12-12) | — |
| Placement « Ajouter un CV » (replié) | — | **A** — entre offre et CTA (rangée compacte à l’emplacement CV) ; empty/Modifier (2026-12-12) | — |
| Analyse approfondie de l'offre | Oui | Conseils offre↔CV (si CV) / ciblés | Oui |
| Recherche externe | Oui, contrôlée | Non ou minimale selon budget | Oui |
| Diagnostic de préparation | Oui | Conseils ciblés (offre↔CV, CV) | Oui |
| CV de base et versions par candidature | Oui | Non (pas de profil ni versions) | Oui |
| Simulation technique | Oui | Non | Oui |
| Prompt IDE / environnement d’exercices | Oui (mission) | Oui — **prompt multi-exercices** lié à l’offre | Oui |
| Import projet ZIP | Oui | Non | Oui |
| Sandbox / tests | Oui, isolé | Non | Oui |
| Rapport complet | Oui | Non | Oui |
| Profil de compétences | Oui | Non | Oui |
| Objectifs personnalisés | Oui | Non | Oui |
| Exercices ciblés (banque / post-sim) | Oui | Non — le public génère un **prompt** multi-exercices, pas une banque ni un catalogue | Oui |
| Compte utilisateur | Oui | Non | Oui |
| Conservation de données | Oui | Non durable ; **mémoire session navigateur (B)** pour CV optionnel (effacée onglet/reload) | Oui |
| BYOK | Non au MVP | Non | Oui |
| Contribution volontaire | Opt-in séparé | Opt-in séparé si proposé | Oui |

Le parcours public doit rester une expérience utile et autonome. L’amendement 2026-12-10 (CV optionnel + conseils CV + prompt multi-exercices) **ne réintroduit pas** le simulateur, le ZIP, le compte ni le stockage durable.

## Ordre de livraison (validé 2026-12-10)
Livrer d’abord le **public one-shot comme v1**, puis le **MVP privé**. Ce tableau de capacités reste la référence de périmètre ; seul l’ordre de construction change.

## Composition public v1 (validé 2026-12-10)
**A — une seule page outil à états** : saisie + analyse + résultats sur la même page à états. Ne pas introduire une landing ou un parcours multi-écrans comme exigence v1. Pas un layout dual permanent.

## Cohabitation saisie / succès (validé 2026-12-10)
**C — saisie cède la place aux résultats + chemin Modifier (immersif).** Après l’analyse, la saisie (CV optionnel + offre) laisse place aux résultats avec transition immersive ; l’utilisateur peut modifier après succès. **Pas A** (résumé replié toujours visible) **ni B** (champs complets toujours visibles).

## Chemin « Modifier » après succès (validé 2026-12-10)
**A — réafficher la saisie à la place des résultats (même page).** Après nouvelle analyse, les résultats reprennent la place. Pas de panneau/tiroir ni d’édition inline dans le succès.

## État loading pendant l’analyse (validé 2026-12-10)
**A — remplacement immersif.** La saisie cède la place à un loading dédié (**marque + progression / statut**), puis au succès. Pas de saisie figée ni d’overlay.

## États erreur d’analyse et budget épuisé (validé 2026-12-10)
**A — remplacement immersif dédié (plein plan).** Comme loading / succès : marque + message + action. Erreur → réessayer / revenir à la saisie ; budget → « secours utile » (template) ou « pause rassurante » (sans template) selon atelier 36. Pas de retour immédiat à la saisie + bandeau, ni d’overlay / modal.

## Barre ton erreur / budget (validé 2026-12-10, non optionnelle)
Rassurer ; inviter à réessayer plus tard ; voix humaine avec humour léger et subtil — maximiser l’humanisation, pas le froid corporate.

## Budget épuisé + template disponible (validé 2026-12-10)
**A — plan immersif « secours utile ».** Marque + message rassurant + **prompt template copiable**. Pas B (message seul) ni C (succès dégradé).

## Présentation du secours utile (validé 2026-12-10)
**A — prompt template seul (pas d’index scannable).** Une copie du prompt ; pas d’index titres/objectifs à côté. L’index scannable reste au succès génératif B.

## Budget épuisé sans template (validé 2026-12-10)
**A — plan immersif « pause rassurante ».** Marque + message rassurant + CTA « réessayer plus tard » / revenir à la saisie — **sans** artefact copiable. Pas B (ressource légère hors prompt) ni C (retour forcé saisie + bandeau).

## Barre préparation templates budget (validé 2026-12-10, non optionnelle)
Templates couvrant un **large éventail de notions front-end** ; continuer à **rassurer** sur cet état.

## Intention validée — matching non-IA (fallback public v1) (2026-12-10)
Quand une offre est collée : **préférer un matching déterministe** (mots-clés / règles contre une bibliothèque de templates FE) **sans LLM** pour ce matching. Limites vs matching génératif à assumer ; barre ton humaine conservée.

## Portée du matching déterministe (validé 2026-12-10)
**A — uniquement sur le fallback budget (« secours utile »).** Sert à choisir / proposer le(s) template(s) le(s) plus proche(s) quand le budget est épuisé et qu’un template est disponible. Le chemin **succès reste génératif (IA)**. Pas B (aussi enrichir le succès) ni C (matching déterministe seul même en succès).

## Multi-match déterministe sur le secours utile (validé 2026-12-10)
**A — meilleur match auto (un seul prompt).** Si plusieurs templates matchent l’offre, choix silencieux du plus proche ; marque + message + **une** copie. Pas B (liste courte de choix) ni C (plusieurs prompts copiables en parallèle).

## Aucun match sous le seuil de pertinence (validé 2026-12-10)
**A — pause rassurante (comme « aucun template »).** Si la lib existe mais qu’aucun template n’atteint le seuil pour l’offre : marque + message rassurant + CTA réessayer / saisie — **sans** artefact. Pas B (template générique FE forcé) ni C (secours « match faible » explicite).

## Barre différenciation expérience public v1 (validé 2026-12-10, non optionnelle)
Se démarquer par la **qualité d’animation** et la **direction artistique** : expérience immersive, pas une UI d’outil générique (reduced motion respecté).

## Contrôles d’ajustement (validé 2026-12-10)
**A — uniquement sur succès, visibles près des résultats** (niveau / langue / complexité ; max deux après génération). Pas de pré-réglages sur l’état vide.

## État UI pendant un ajustement sur le succès (validé 2026-12-10)
**B — succès reste visible + indicateur local** près des contrôles pendant le recalcul. Pas de loading immersif plein plan (réservé à la première analyse) ni d’overlay / voile.

## Échec d’un ajustement sur le succès (validé 2026-12-10)
**B — succès reste visible + erreur locale près des contrôles.** Le pack précédent reste ; message d’erreur local (près des contrôles / de l’indicateur) + réessai d’ajustement. Pas d’erreur immersif plein plan (réservée à la première analyse / budget) ni de toast éphémère seul.

## Quota d’ajustements épuisé (validé 2026-12-10)
**B — contrôles visibles mais désactivés + message local.** Une fois les deux ajustements utilisés : contrôles restent visibles, désactivés ; message local (même zone) ; pointe vers **Modifier** pour une nouvelle analyse. Pas A (masquer) ni C (encore cliquables + toast au clic).

## Remise du quota après Modifier → nouvelle analyse réussie (validé 2026-12-10)
**C — seulement si offre et/ou CV ont changé.** Après Modifier puis une nouvelle analyse réussie : remettre le quota à deux **uniquement** si l’offre et/ou le CV ont changé ; **mêmes entrées → ne pas remettre**. Pas A (remettre toujours à deux) ni B (quota figé pour toute la session d’onglet).

## Critère d’égalité offre / CV pour la remise du quota C (validé 2026-12-10)
**B — comparaison normalisée légère.** Avant de juger « changé » : **trim** + **collapse** des espaces / sauts de ligne redondants sur l’offre et le texte CV. Identique après normalisation = mêmes entrées → pas de remise. Pas A (stricte) ni C (sémantique / empreinte).

## Modifier → analyse avec offre/CV inchangés (validé 2026-12-10)
**B — bloquer ; garder le succès précédent + message local.** Après Modifier, si offre et CV sont inchangés après normalisation B : pas de nouvelle analyse (pas d’appel IA) ; garder le succès précédent ; message local (esprit quota/erreur locale) — rien n’a changé. Pas A (re-tirage) ni C (confirmation).

## Affordance du CTA d’analyse sur Modifier (entrées inchangées) (validé 2026-12-10)
**B — CTA désactivé + hint local anticipé.** Tant que l’égalité B dit « inchangé », le CTA d’analyse est désactivé avec un hint local anticipé près du bouton ; il se réactive dès qu’offre et/ou CV changent. Pas A (cliquable puis blocage au clic) ni C (confirmation).

## Quitter Modifier sans nouvelle analyse (validé 2026-12-11)
**A — geste « Annuler / Retour » qui réaffiche le succès précédent.** Contrôle secondaire sur Modifier ; transition immersive inverse ; éditions non analysées abandonnées. Pas B (pas de geste dédié) ni C (auto-retour).

## Annuler / Retour dirty (validé 2026-12-11)
**A — abandon immédiat sans confirmation.** Même si dirty (égalité B = changé) : retour immersif inverse au succès précédent ; brouillons perdus sans dialog. Pas B (confirmation locale si dirty) ni C (soft undo / toast Reprendre).

## Placement du geste « Modifier » sur le succès (validé 2026-12-11)
**A — en tête des résultats / chrome du succès.** Escape hatch toujours visible sans scroll. Pas B (groupé avec les contrôles d’ajustement) ni C (en bas après les conseils).

## Feedback après copie réussie du prompt (validé 2026-12-11)
**A — état du bouton seul.** « Copier » → « Copié » / check temporaire ; s’applique au succès génératif et au secours utile. Pas B (toast/inline) ni C (bouton + toast).

## Feedback après échec de copie du prompt (validé 2026-12-11)
**A — état d’échec sur le bouton seul.** « Impossible de copier » temporaire ; clic suivant = réessai ; s’applique au succès génératif et au secours utile. Pas B (toast/inline) ni C (bouton + toast).

## Apport du CV optionnel (validé 2026-12-11)
**C — coller et/ou fichier** (PDF/DOCX → texte extrait) sur empty et Modifier ; **une seule source de vérité texte** pour mémoire session B / égalité B. Pas A (texte seul) ni B (fichier seul). Pas de ZIP ni de stockage durable.

## Présentation UI des deux canaux CV (validé 2026-12-11)
**A — zone texte + geste secondaire « Importer un fichier »** sur empty et Modifier ; le fichier remplit la **même** source de vérité texte. Pas B (deux zones) ni C (surface unifiée).

## Erreur import CV — refus type/taille + échec extraction (validé 2026-12-11)
**A — message local près du geste d’import** sur empty et Modifier ; **texte déjà présent conservé** ; réessai possible. Pas B (toast/bandeau) ni C (état d’erreur dédié / faux plein plan).

## État UI pendant l’extraction d’un fichier CV (validé 2026-12-11)
**A — indicateur local près du geste d’import** sur empty et Modifier ; empty / Modifier restent visibles ; import désactivé pendant l’extraction ; texte déjà présent inchangé jusqu’au succès ou erreur A. Transition **immersive DA-cohérente** sur l’indicateur local (pas spinner plat) — **ne rouvre pas** le loading immersif plein plan A. Pas B (figer zone CV) ni C (extraction silencieuse).

## Import CV réussi si texte déjà présent (validé 2026-12-11)
**A — remplace systématiquement** sans confirmation ; **import prioritaire** — un import fichier explicite gagne toujours sur collage/édition déjà présents ; empty et Modifier. Pas B (confirmation si non vide) ni C (ne jamais écraser).

## CTA d’analyse tant que l’offre est vide (validé 2026-12-11)
**B — CTA désactivé + hint local anticipé.** Tant que l’offre est vide après égalité B (trim + collapse whitespace) : CTA désactivé + hint près du bouton ; réactivation dès qu’offre non vide ; **CV reste optionnel**. Empty et Modifier. Pas A (cliquable puis message) ni C (erreur plein plan).

## Hiérarchie visuelle offre / CV (validé 2026-12-12)
**A — Offre d’abord (primaire), CV ensuite (secondaire).** Même ordre empty / Modifier. Pas B (CV d’abord) ni C (côte à côte, poids égal).

## Placement du CTA d’analyse (validé 2026-12-12)
**A — Après les deux champs** (offre → CV → CTA) sur empty et Modifier. Pas B (après offre avant CV) ni C (sticky).

## Présence / disclosure du CV optionnel (validé 2026-12-12)
**B — Replié par défaut (« Ajouter un CV »), déplié si texte présent** (mémoire session B / Modifier). Une fois déplié : offre → CV → CTA (canaux A). Empty et Modifier. Pas A (toujours visible) ni C (ligne compacte).

## Placement du geste « Ajouter un CV » (replié) (validé 2026-12-12)
**A — Entre offre et CTA (rangée compacte à l’emplacement CV).** Empty sans CV : offre → « Ajouter un CV » → CTA ; déplier → offre → CV → CTA. Empty et Modifier. Pas B (sous le CTA) ni C (chrome offre).

## Re-collapse / clear CV déplié (validé 2026-12-12)
**A — Auto-repli si texte vidé (égalité B) + « Retirer » si texte présent** (efface + replie). Empty et Modifier. Pas B (Retirer seul ; zone vide reste ouverte) ni C (reste déplié pour la visite).

## Disposition Annuler / CTA sur Modifier (validé 2026-12-12)
**A — Rangée bas de pile.** Annuler (secondaire) + CTA (primaire) côte à côte sous offre → CV. Empty = CTA seul. Pas B (empilés) ni C (Annuler en tête).

## Interruption pendant le loading immersif (validé 2026-12-12)
**B — Geste secondaire « Annuler ».** Abandonne l’analyse en cours ; **retour saisie (empty)** si première analyse ; **retour succès précédent** si depuis Modifier ; **pas de dialog**. Pas A (pas d’interruption) ni C (Annuler seulement après délai).

## Vitrine du simulateur privé (validé 2026-12-10)
**B — présence éditoriale légère** sur la page outil publique : courte phrase + CTA secondaire discret. Pas de bloc marketing dédié ; le public reste utile seul (atelier 37) sans se transformer en landing du privé.

## Placement vitrine B selon les états (validé 2026-12-10)
**B — pied discret dès l’état vide, aussi sur succès** ; absent ou minimal pendant le chargement. **Sur succès :** le CTA simulateur privé est une **promesse** (« bientôt disponible »), pas un accès live au MVP privé.

## Premier viewport (validé 2026-12-10)
**Marque + outil** immédiatement à l’état vide ; CV optionnel + collage d’offre.

## Hiérarchie succès public v1 (validé 2026-12-10)
**A — prompt multi-exercices d’abord, conseils ensuite (conditionnés au CV).** Artefact IDE en tête ; puis conseils. Avec CV : offre↔CV + conseils CV. Sans CV : conseils offre seule — pas de blocs CV vides.

## Artefact IDE succès public v1 (validé 2026-12-10)
**B — prompt env/setup (une copie) + index scannable (titres/objectifs, non copié).** Une seule action « copier » sur le prompt d’environnement ; l’index rend le multi-exercices lisible sans être un catalogue ni un second artefact copiable.

## Ordre des conseils (si CV) sous l’artefact IDE (validé 2026-12-10)
**A — offre↔CV d’abord, puis conseils CV.** Sans CV : conseils offre seule.

## Contenu du prompt env/setup copié (validé 2026-12-10)
**C — setup + briefs complets** (consignes, contraintes, critères) pour chaque exercice. L’index scannable (titres + objectifs) n’est pas copié.

## Barre qualité exercices public v1 (validé 2026-12-10, non optionnelle)
Les exercices doivent être **utiles, cohérents et pertinents** à l’offre d’emploi et aux stacks demandés.

## Nombre d’exercices du pack succès génératif (validé 2026-12-10)
**B — 3 à 5 selon l’offre / les stacks.** L’index scannable et le prompt C (setup + briefs complets) suivent ce nombre. Pas A (3 fixes) ni C (2 légers).

## Mémoire du CV optionnel pendant la session (validé 2026-12-10)
**B — mémoire de session navigateur** : le CV reste disponible pour les ajustements sur place ; **effacé à la fermeture d’onglet / au rechargement**. Ce n’est **pas** un stockage durable (pas de profil, pas de localStorage persistant, pas de TTL serveur).

## Interaction du CTA « bientôt disponible » (validé 2026-12-10)
**B — feedback local au clic** (toast / inline) confirmant que le simulateur arrive bientôt. **Pas** de collecte email / waitlist, **pas** de navigation hors page, **pas** d’accès live au MVP privé.

## Amendement public v1 — tension documentée
Les ateliers 21/26 (« pas de CV » sur le public) sont **amendés** pour le v1 par direction utilisateur. Ne pas réappliquer l’ancienne règle par inertie ; ne pas inventer de compte ni de conservation durable. Les briefs complets dans le prompt (C) ne font pas du public un catalogue d’exercices. La mémoire de session B ne crée pas non plus de conservation durable. L’apport CV C (coller et/ou fichier PDF/DOCX → texte ; une source de vérité) ne crée ni ZIP ni stockage durable. La présentation canaux A (zone texte + Importer secondaire) ne densifie ni empty ni Modifier. L’écrasement A + import prioritaire (fichier explicite gagne sur collage/édition) n’invente ni confirmation ni second canal. L’erreur import A (message local près du geste ; texte conservé ; réessai) n’emprunte ni toast global ni erreur plein plan. L’état UI pendant extraction A (indicateur local près du geste + transition immersive DA-cohérente ; empty/Modifier visibles ; import désactivé ; texte inchangé jusqu’au résultat) n’emprunte ni gel de zone ni loading plein plan. Le CTA analyse si offre vide B (désactivé + hint anticipé ; CV optionnel) évite le clic mort et n’emprunte pas l’erreur plein plan. La hiérarchie visuelle offre/CV A (offre primaire, CV secondaire ; même ordre empty/Modifier) n’égalise pas les poids ni n’inverse l’ordre. La disclosure CV B (replié par défaut « Ajouter un CV », déplié si texte présent ; une fois déplié : offre → CV → CTA) n’impose ni CV toujours ouvert ni ligne compacte hybride. Le placement « Ajouter un CV » A (entre offre et CTA, rangée compacte à l’emplacement CV) n’accroche pas le geste sous le CTA ni au chrome offre. Le re-collapse / clear A (auto-repli si texte vidé + « Retirer » si texte présent) n’impose ni zone vide ouverte ni CV resté déplié. La disposition Annuler/CTA A (rangée bas de pile ; empty = CTA seul) n’empile pas ni n’envoie Annuler en tête. L’interruption loading B (Annuler secondaire → empty ou succès précédent ; pas de dialog) complète l’escape hatch sans piéger l’utilisateur. Le feedback local B du CTA « bientôt disponible » ne crée ni waitlist ni navigation. Les contrôles d’ajustement A (succès seulement) ne densifient pas le premier viewport. L’état UI pendant ajustement B (succès visible + indicateur local) ne rejoue ni le loading plein plan ni un overlay. L’échec d’ajustement B (succès visible + erreur locale) conserve le pack précédent sans rejouer l’erreur plein plan A. Le quota épuisé B (contrôles désactivés + message local → Modifier) explique la limite sans masquer ni feindre l’interactivité. La remise quota C (remettre à deux seulement si offre et/ou CV changés) freine les boucles sans vrai changement d’entrées. L’égalité B (normalisation légère trim + collapse whitespace) évite qu’un re-collage / espace remette le quota sans inventer une sémantique opaque. Le blocage B (mêmes entrées après Modifier → pas de ré-analyse, succès + message local) ferme la boucle anti-coût sans confirmation ni re-tirage gratuit. L’affordance CTA B (désactivé + hint anticipé tant qu’inchangé) évite le clic mort et prolonge le cluster quota désactivé. Le quitter Modifier A (Annuler / Retour → succès précédent ; éditions abandonnées) complète la sortie sans auto-retour magique. L’Annuler dirty A (abandon immédiat sans confirmation) évite modal et soft undo tout en gardant le pack succès intact. La cohabitation C immersive (saisie cède la place) ne réintroduit ni multi-écrans ni layout dual dense. Le chemin Modifier A (réafficher saisie à la place des résultats) prolonge C sans panneau ni édition inline. Le loading A (remplacement immersif) prolonge la même logique empty → loading → succès. Les états erreur / budget A (plein plan immersif) prolongent le même modèle sans bandeau ni overlay. La barre ton erreur/budget humanise sans transformer le public en support corporate. Le secours utile A (budget + template) livre un prompt template sans prétendre à un succès personnalisé. La présentation secours A (prompt seul, pas d’index) évite la fausse parité avec le succès génératif. La pause rassurante A (budget sans template) rassure sans artefact copiable. La barre templates (large éventail FE) ne transforme pas le public en catalogue. Le matching déterministe A (secours utile budget uniquement) ne touche pas le succès génératif. Le multi-match A (meilleur match auto, un seul prompt) ne densifie pas le secours en catalogue. Le seuil aucun match A (pause = aucun template) n’invente ni prompt générique ni « match faible ». Le nombre d’exercices B (3 à 5 selon offre / stacks) n’ouvre pas un catalogue navigable ni un quota fixe. Le feedback copie réussie A (état du bouton seul) confirme l’action primaire sans toast ni double canal. Le feedback échec copie A (état d’échec sur le bouton seul) garde le même canal ; clic suivant = réessai. La barre animation + DA n’autorise pas pour autant le spectaculaire IA (anti-références DA ; reduced motion).
