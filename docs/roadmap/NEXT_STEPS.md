# Prochaines étapes de travail

## Ordre de livraison validé
1. **v1 — parcours public one-shot** (amendé 2026-12-10) : marque + outil ; CV optionnel + offre → analyse → conseils offre↔CV, conseils CV, prompt multi-exercices ; pas de compte, pas de stockage durable, pas de ZIP.
2. **Ensuite — MVP privé** : simulateur, import ZIP, rapport, profil (après v1 public).

Ne pas confondre séquençage et périmètre : le simulateur reste le cœur produit ; il est seulement livré en second. L’amendement public (CV optionnel) n’ouvre pas le privé.

## Composition / vitrine / viewport public v1 validés
- **A — une seule page outil à états** : vide → chargement → succès / erreur / budget (pas de layout dual permanent).
- **Cohabitation saisie / succès = C immersif** : saisie cède la place aux résultats + chemin Modifier ; pas A (résumé replié) ni B (champs toujours visibles).
- **Chemin « Modifier » = A** : réafficher la saisie à la place des résultats (même page) ; après nouvelle analyse, les résultats reprennent la place.
- **Loading = A** : remplacement immersif (marque + progression / statut), puis succès.
- **Erreur / budget = A** : remplacement immersif dédié (plein plan, comme loading / succès) ; budget = « secours utile » (template) ou « pause rassurante » (sans template).
- **Budget + template = A « secours utile »** : marque + message rassurant + prompt template copiable.
- **Présentation secours utile = A** : prompt template seul (pas d’index scannable).
- **Budget sans template = A « pause rassurante »** : marque + message rassurant + CTA réessayer / saisie — sans artefact copiable.
- **Intention matching non-IA (fallback)** : matching déterministe (mots-clés / règles vs lib FE) sans LLM.
- **Portée matching = A** : uniquement sur le secours utile budget ; succès génératif IA.
- **Multi-match = A** : meilleur match auto ; un seul prompt copiable ; pas de liste de choix.
- **Seuil aucun match = A** : pause rassurante (comme « aucun template ») ; pas d’artefact.
- **Barre templates budget (non optionnelle)** : large éventail de notions front-end ; continuer à rassurer.
- **Barre ton erreur / budget (non optionnelle)** : rassurer ; réessayer plus tard ; voix humaine, humour léger — pas corporate froid.
- **Barre différenciation expérience (non optionnelle)** : qualité d’animation + direction artistique ; expérience immersive, pas UI outil générique.
- **Contrôles d’ajustement = A** : uniquement sur succès, près des résultats (niveau / langue / complexité ; max deux) ; pas de pré-réglages sur empty.
- **État UI pendant ajustement = B** : succès reste visible + indicateur local près des contrôles ; pas de loading plein plan ni d’overlay.
- **Échec d’ajustement = B** : succès reste visible + erreur locale près des contrôles ; pack précédent conservé ; pas d’erreur plein plan ni de toast seul.
- **Quota d’ajustements épuisé = B** : contrôles visibles mais désactivés + message local (pointe vers Modifier) ; pas de masquage ni de toast au clic.
- **Remise du quota après Modifier = C** : remettre à deux seulement si offre et/ou CV ont changé ; mêmes entrées → ne pas remettre.
- **Égalité offre / CV (remise C) = B** : comparaison normalisée légère (trim + collapse whitespace) ; pas stricte ni sémantique.
- **Mêmes entrées après Modifier = B** : bloquer la ré-analyse ; garder le succès précédent + message local ; pas de re-tirage ni de confirmation.
- **Affordance CTA Modifier inchangé = B** : CTA désactivé + hint local anticipé ; réactivation dès qu’offre et/ou CV changent.
- **Quitter Modifier sans analyse = A** : geste « Annuler / Retour » → succès précédent ; transition immersive inverse ; éditions abandonnées.
- **Annuler / Retour dirty = A** : abandon immédiat sans confirmation ; brouillons perdus sans dialog ; pas de confirm si dirty ni soft undo.
- **Placement Modifier sur succès = A** : en tête des résultats / chrome du succès ; escape hatch toujours visible sans scroll ; pas groupé avec ajustements ni en bas après conseils.
- **Feedback copie réussie = A** : état du bouton seul (« Copier » → « Copié » / check temporaire) ; succès génératif et secours utile ; pas toast/inline ni bouton+toast.
- **Feedback échec copie = A** : état d’échec sur le bouton seul (« Impossible de copier » temporaire ; clic suivant = réessai) ; succès génératif et secours utile ; pas toast/inline ni bouton+toast.
- **Apport CV optionnel = C** : coller et/ou fichier (PDF/DOCX → texte) ; une source de vérité texte pour mémoire B / égalité B ; empty et Modifier.
- **Présentation canaux CV = A** : zone texte + geste secondaire « Importer un fichier » ; fichier → même texte ; empty et Modifier.
- **Erreur import CV = A** : message local près du geste ; texte conservé ; réessai ; refus type/taille + échec extraction.
- **État UI pendant extraction CV = A** : indicateur local près du geste ; empty/Modifier visibles ; import désactivé ; texte inchangé jusqu’au résultat ; transition immersive DA-cohérente (pas spinner plat ; pas plein plan).
- **Import CV réussi si texte présent = A** : remplace systématiquement sans confirmation ; **import prioritaire** (fichier explicite gagne sur collage/édition) ; empty et Modifier.
- **CTA analyse si offre vide = B** : CTA désactivé + hint local anticipé ; réactivation dès qu’offre non vide ; **CV reste optionnel** ; empty et Modifier.
- **Hiérarchie visuelle offre / CV = A** : offre d’abord (primaire), CV ensuite (secondaire) ; même ordre empty / Modifier ; pas CV d’abord ni côte à côte égal.
- **Placement CTA analyse = A** : après les deux champs (offre → CV → CTA) ; empty et Modifier ; pas après offre avant CV ni sticky.
- **Disclosure CV optionnel = B** : replié par défaut (« Ajouter un CV »), déplié si texte présent (mémoire session B / Modifier) ; une fois déplié : offre → CV → CTA ; pas toujours visible ni ligne compacte.
- **Placement « Ajouter un CV » (replié) = A** : entre offre et CTA (rangée compacte à l’emplacement CV) ; empty sans CV : offre → « Ajouter un CV » → CTA ; pas sous CTA ni chrome offre.
- **Re-collapse / clear CV = A** : auto-repli si texte vidé (égalité B) + « Retirer » si texte présent (efface + replie) ; empty et Modifier.
- **Disposition Annuler / CTA Modifier = A** : rangée bas de pile — Annuler (secondaire) + CTA (primaire) côte à côte ; empty = CTA seul ; pas empilés ni Annuler en tête.
- **B — vitrine éditoriale légère** : courte phrase + CTA secondaire discret.
- **Placement vitrine B = B** : pied discret dès empty, aussi sur succès ; absent/minimal pendant loading. Sur succès, CTA = promesse « bientôt disponible ».
- **Premier viewport = marque + outil** (reco B confirmée).

## Hiérarchie succès public v1 validée
**A — prompt multi-exercices d’abord, conseils ensuite (conditionnés au CV)** (2026-12-10). Sans CV : conseils offre seule.

## Artefact IDE succès public v1 validé
**B — prompt env/setup (une copie) + index scannable (titres/objectifs, non copié)** (2026-12-10).

## Ordre des conseils (si CV) validé
**A — offre↔CV d’abord, puis conseils CV** (2026-12-10). Sans CV : conseils offre seule.

## Contenu du prompt env/setup copié validé
**C — setup + briefs complets** (consignes, contraintes, critères) (2026-12-10). Index scannable hors copie.

## Barre qualité exercices public v1 validée (non optionnelle)
Exercices **utiles, cohérents et pertinents** à l’offre et aux stacks demandés (2026-12-10).

## Placement vitrine B validé
**B — pied discret dès empty, aussi sur succès** (2026-12-10). Sur succès : CTA promesse « bientôt disponible ».

## Mémoire du CV optionnel validée
**B — mémoire de session navigateur** (2026-12-10). Disponible pour les ajustements ; effacée à la fermeture d’onglet / au rechargement ; pas de stockage durable.

## Interaction CTA « bientôt disponible » validée
**B — feedback local au clic** (toast / inline) (2026-12-10). Aucune collecte email/waitlist, aucune navigation hors page.

## Contrôles d’ajustement public v1 validés
**A — uniquement sur succès, visibles près des résultats** (niveau / langue / complexité ; max deux après génération) (2026-12-10). Pas de pré-réglages sur empty.

## État UI pendant un ajustement sur le succès validé
**B — succès reste visible + indicateur local** près des contrôles (2026-12-10). Pas de loading immersif plein plan ni d’overlay.

## Échec d’un ajustement sur le succès validé
**B — succès reste visible + erreur locale près des contrôles** (2026-12-10). Pack précédent conservé ; message local + réessai. Pas d’erreur plein plan ni de toast seul.

## Quota d’ajustements épuisé validé
**B — contrôles visibles mais désactivés + message local** (2026-12-10). Message local (même zone) ; pointe vers Modifier pour une nouvelle analyse. Pas de masquage ni de toast au clic.

## Remise du quota après Modifier → nouvelle analyse réussie validée
**C — seulement si offre et/ou CV ont changé** (2026-12-10). Remettre à deux uniquement si les entrées ont changé ; mêmes entrées → ne pas remettre. Pas A (toujours remettre) ni B (quota session figé).

## Critère d’égalité offre / CV pour la remise du quota C validé
**B — comparaison normalisée légère** (2026-12-10). Trim + collapse whitespace avant comparaison. Pas A (stricte) ni C (sémantique / empreinte).

## Modifier → analyse avec offre/CV inchangés validé
**B — bloquer ; garder le succès précédent + message local** (2026-12-10). Pas de nouvelle analyse (pas d’appel IA) ; succès précédent conservé ; message local (esprit quota/erreur locale). Pas A (re-tirage) ni C (confirmation).

## Affordance CTA analyse sur Modifier (entrées inchangées) validée
**B — CTA désactivé + hint local anticipé** (2026-12-10). Tant que l’égalité B dit « inchangé », CTA désactivé + hint près du bouton ; réactivation dès qu’offre et/ou CV changent. Pas A (cliquable puis blocage) ni C (confirmation).

## Quitter Modifier sans nouvelle analyse validé
**A — geste « Annuler / Retour » qui réaffiche le succès précédent** (2026-12-11). Contrôle secondaire ; transition immersive inverse ; éditions non analysées abandonnées. Pas B (pas de geste dédié) ni C (auto-retour).

## Annuler / Retour dirty validé
**A — abandon immédiat sans confirmation** (2026-12-11). Même si dirty (égalité B = changé) : retour immersif inverse au succès précédent ; brouillons perdus sans dialog. Pas B (confirmation locale si dirty) ni C (soft undo / toast Reprendre).

## Placement du geste « Modifier » sur le succès validé
**A — en tête des résultats / chrome du succès** (2026-12-11). Escape hatch toujours visible sans scroll. Pas B (groupé avec ajustements) ni C (en bas après conseils).

## Cohabitation saisie / succès public v1 validée
**C — saisie cède la place aux résultats + chemin Modifier (immersif)** (2026-12-10). Évolution visuelle saisie → résultats ; modifier après succès possible ; **pas A** ni **B**.

## Chemin « Modifier » après succès validé
**A — réafficher la saisie à la place des résultats (même page)** (2026-12-10). Après nouvelle analyse, les résultats reprennent la place. Pas de panneau/tiroir ni d’édition inline.

## État loading public v1 validé
**A — remplacement immersif** (2026-12-10). Saisie cède la place à un loading dédié (marque + progression / statut), puis au succès. Pas de saisie figée ni d’overlay.

## États erreur / budget public v1 validés
**A — remplacement immersif dédié (plein plan)** (2026-12-10). Comme loading / succès ; erreur → réessayer / revenir à la saisie ; budget → « secours utile » (template) ou « pause rassurante » (sans template). Pas de bandeau inline ni d’overlay.

## Barre ton erreur / budget public v1 validée (non optionnelle)
Rassurer ; inviter à réessayer plus tard ; voix humaine avec humour léger et subtil — maximiser l’humanisation (2026-12-10).

## Budget + template disponible validé
**A — plan immersif « secours utile »** (2026-12-10). Marque + message rassurant + prompt template copiable. Pas message seul ni succès dégradé.

## Présentation du secours utile validée
**A — prompt template seul (pas d’index scannable)** (2026-12-10). L’index reste au succès génératif.

## Budget sans template validé
**A — plan immersif « pause rassurante »** (2026-12-10). Marque + message rassurant + CTA réessayer / saisie — **sans** artefact copiable.

## Barre préparation templates budget validée (non optionnelle)
Templates couvrant un **large éventail de notions front-end** ; continuer à **rassurer** (2026-12-10).

## Intention validée — matching non-IA (fallback public v1)
Quand une offre est collée : **préférer matching déterministe** (mots-clés / règles vs lib FE) **sans LLM** ; limites vs matching génératif ; ton humain (2026-12-10).

## Portée du matching déterministe validée
**A — uniquement sur le fallback budget (« secours utile »)** (2026-12-10). Succès reste génératif (IA). Pas d’enrichissement succès via matching déterministe en v1.

## Multi-match déterministe sur le secours utile validé
**A — meilleur match auto (un seul prompt)** (2026-12-10). Si plusieurs templates matchent : choix silencieux du plus proche ; une seule copie ; pas de liste de choix ni de copies multiples.

## Aucun match sous le seuil de pertinence validé
**A — pause rassurante (comme « aucun template »)** (2026-12-10). Lib présente mais aucun template au-dessus du seuil → même pause sans artefact ; pas de template générique forcé ni de secours « match faible ».

## Nombre d’exercices du pack succès génératif validé
**B — 3 à 5 selon l’offre / les stacks** (2026-12-10). Index scannable + prompt C (setup + briefs complets) suivent ce nombre. Pas A (3 fixes) ni C (2 légers).

## Feedback après copie réussie du prompt validé
**A — état du bouton seul** (2026-12-11). « Copier » → « Copié » / check temporaire ; succès génératif et secours utile. Pas B (toast/inline) ni C (bouton + toast).

## Feedback après échec de copie du prompt validé
**A — état d’échec sur le bouton seul** (2026-12-11). « Impossible de copier » temporaire ; clic suivant = réessai ; succès génératif et secours utile. Pas B (toast/inline) ni C (bouton + toast).

## Apport du CV optionnel validé
**C — coller et/ou fichier** (2026-12-11). PDF/DOCX → texte extrait ; une seule source de vérité texte pour mémoire session B / égalité B ; empty et Modifier. Pas A (texte seul) ni B (fichier seul).

## Présentation UI des deux canaux CV validée
**A — zone texte + geste secondaire « Importer un fichier »** (2026-12-11). Fichier remplit la même source de vérité texte ; empty et Modifier. Pas B (deux zones) ni C (surface unifiée).

## Erreur import CV (refus type/taille + échec extraction) validée
**A — message local près du geste d’import** (2026-12-11). Texte déjà présent conservé ; réessai possible ; empty et Modifier. Pas B (toast/bandeau) ni C (état d’erreur dédié / faux plein plan).

## État UI pendant l’extraction d’un fichier CV validé
**A — indicateur local près du geste d’import** (2026-12-11). Empty / Modifier visibles ; import désactivé pendant l’extraction ; texte inchangé jusqu’au succès ou erreur A ; transition **immersive DA-cohérente** (pas spinner plat ; ne rouvre pas le loading plein plan). Pas B (figer zone CV) ni C (extraction silencieuse).

## Import CV réussi si texte déjà présent validé
**A — remplace systématiquement** (2026-12-11). Sans confirmation ; **import prioritaire** — fichier explicite gagne toujours sur collage/édition ; empty et Modifier. Pas B (confirmation si non vide) ni C (ne jamais écraser).

## CTA d’analyse tant que l’offre est vide validé
**B — CTA désactivé + hint local anticipé** (2026-12-11). Tant que l’offre est vide après égalité B : CTA désactivé + hint près du bouton ; réactivation dès qu’offre non vide ; **CV reste optionnel** ; empty et Modifier. Pas A (cliquable puis message) ni C (erreur plein plan).

## Hiérarchie visuelle offre / CV validée
**A — Offre d’abord (primaire), CV ensuite (secondaire)** (2026-12-12). Même ordre empty / Modifier. Pas B (CV d’abord) ni C (côte à côte, poids égal).

## Placement du CTA d’analyse validé
**A — Après les deux champs** (offre → CV → CTA) (2026-12-12). Empty et Modifier. Pas B (après offre avant CV) ni C (sticky).

## Présence / disclosure du CV optionnel validée
**B — Replié par défaut (« Ajouter un CV »), déplié si texte présent** (2026-12-12). Mémoire session B / Modifier → déplié ; une fois déplié : offre → CV → CTA. Empty et Modifier. Pas A (toujours visible) ni C (ligne compacte).

## Placement du geste « Ajouter un CV » (replié) validé
**A — Entre offre et CTA (rangée compacte à l’emplacement CV)** (2026-12-12). Empty sans CV : offre → « Ajouter un CV » → CTA ; déplier → offre → CV → CTA. Empty et Modifier. Pas B (sous le CTA) ni C (chrome offre).

## Re-collapse / clear CV déplié validé
**A — Auto-repli si texte vidé (égalité B) + « Retirer » si texte présent** (2026-12-12). Efface + replie ; empty et Modifier. Pas B (Retirer seul ; zone vide reste ouverte) ni C (reste déplié pour la visite).

## Disposition Annuler / CTA sur Modifier validée
**A — Rangée bas de pile** (2026-12-12). Annuler (secondaire) + CTA (primaire) côte à côte ; empty = CTA seul. Pas B (empilés) ni C (Annuler en tête).

## Interruption pendant le loading immersif validée
**B — Geste secondaire « Annuler »** (2026-12-12). Abandonne l’analyse ; **retour saisie (empty)** si première analyse ; **retour succès précédent** si depuis Modifier ; pas de dialog. Pas A (pas d’interruption) ni C (Annuler seulement après délai).

## Barre différenciation expérience public v1 validée (non optionnelle)
**Qualité d’animation + direction artistique** (2026-12-10) : expérience immersive, pas une UI d’outil générique (reduced motion respecté). Appliquée aussi à l’indicateur local d’extraction CV (A).

## Étape immédiate — cadrer puis designer le public v1
1. Trancher le prochain arbitrage : **disposition dual-actions erreur / pause** (Réessayer + Retour saisie) — voir Project store `docs/next-framing-question.md`.
2. Prototyper en Figma **la page outil unique** (états empty / loading / success / error / budget) : CV optionnel **C** (coller et/ou fichier PDF/DOCX → texte) avec **présentation A** (zone texte + Importer secondaire) + **erreur import A** (message local près du geste ; texte conservé) + **extraction UI A** (indicateur local + transition immersive DA-cohérente ; pas plein plan) + **import réussi A** (remplace systématiquement ; import prioritaire) + **CTA offre vide B** (désactivé + hint anticipé ; CV optionnel) + **hiérarchie offre/CV A** (offre primaire, CV secondaire) + **placement CTA analyse A** (offre → CV → CTA) + **disclosure CV B** (replié par défaut « Ajouter un CV », déplié si texte) + **placement « Ajouter un CV » A** (entre offre et CTA) + **re-collapse / clear A** (auto-repli si texte vidé + « Retirer » si texte présent) + **disposition Annuler/CTA A** (rangée bas de pile ; empty = CTA seul) + collage offre ; **loading = A** (remplacement immersif marque + progression/statut) ; **interruption loading = B** (Annuler secondaire → empty ou succès précédent ; pas de dialog) ; **erreur / budget = A** (plein plan immersif ; ton humanisé) ; **budget + template = A « secours utile »** (message rassurant + **prompt seul, pas d’index** ; templates large éventail FE ; **matching déterministe A = budget seul** ; **multi-match A = meilleur match auto, un prompt** ; **seuil insuffisant = pause A**) ; **budget sans template / sans match = A « pause rassurante »** (rassurer + réessayer / saisie ; pas d’artefact) ; **succès immersif génératif** = saisie cède la place aux résultats (prompt env setup + briefs complets + index scannable **3–5 exercices (B)** en tête, puis si CV offre↔CV puis conseils CV) ; **copie réussie = A** (état du bouton seul : « Copié » / check) ; **échec copie = A** (état d’échec sur le bouton seul : « Impossible de copier » ; clic suivant = réessai) ; **modifier = A** (saisie à la place des résultats ; nouvelle analyse → résultats) ; **placement Modifier = A** (tête / chrome du succès ; escape hatch sans scroll) ; **mêmes entrées après Modifier = B** (bloquer ; garder succès + message local) ; **affordance CTA Modifier inchangé = B** (CTA désactivé + hint anticipé) ; **quitter Modifier = A** (Annuler / Retour → succès précédent ; éditions abandonnées) ; **Annuler dirty = A** (abandon immédiat sans confirmation) ; contrôles d’ajustement **uniquement sur succès près des résultats** ; **pendant ajustement = B** (succès visible + indicateur local) ; **échec d’ajustement = B** (succès visible + erreur locale) ; **quota épuisé = B** (contrôles désactivés + message local → Modifier) ; **remise quota = C** (remettre à deux seulement si offre et/ou CV changés) ; **égalité = B** (normalisation légère trim + collapse whitespace) ; CV en mémoire de session navigateur pour les ajustements ; vitrine B en pied dès empty + succès (CTA succès = « bientôt disponible » avec feedback local toast/inline) ; **DA + animation soignées** (expérience immersive, pas outil générique) ; exercices utiles / cohérents / pertinents offre + stacks.
3. Couvrir les deux ajustements max (niveau, langue, complexité) sur succès près des résultats (réutiliser le CV en session memory ; indicateur local B pendant le recalcul ; erreur locale B si échec ; quota épuisé B = contrôles désactivés + message → Modifier ; remise quota C = seulement si offre et/ou CV changés après égalité B ; mêmes entrées après Modifier = B bloquer sans appel IA ; affordance CTA B = désactivé + hint tant qu’inchangé ; Annuler / Retour A = retour succès sans analyse ; dirty = abandon immédiat A ; disposition Annuler/CTA A = rangée bas de pile ; interruption loading B = Annuler secondaire → empty ou succès précédent ; placement Modifier A = chrome tête ; copie réussie A = état bouton seul ; échec copie A = état bouton seul ; apport CV C = coller et/ou fichier → texte ; présentation canaux A = zone texte + Importer secondaire ; erreur import A = message local près du geste, texte conservé ; extraction UI A = indicateur local + transition DA ; import réussi A = remplace + import prioritaire ; CTA offre vide B = désactivé + hint anticipé, CV optionnel ; hiérarchie offre/CV A = offre primaire, CV secondaire ; placement CTA analyse A = offre → CV → CTA ; disclosure CV B = replié par défaut, déplié si texte ; placement « Ajouter un CV » A = entre offre et CTA ; re-collapse / clear A = auto-repli si texte vidé + Retirer si texte présent), et le matching déterministe **uniquement** sur le secours utile (meilleur match auto ; sous le seuil → pause).
4. Extraire tokens/composants réellement nécessaires depuis cette page publique.
5. Auditer le dépôt avant de figer stack/architecture pour la génération publique (provider, quotas, anti-abus). Traiter le CV comme donnée non fiable (prompt injection).

## Reporté jusqu’au MVP privé
- Itération Figma du workspace d’entretien à partir de l’espace adaptatif C + support C, sur les états de référence **B — conversation (support discret) + mission (support élargi)** ; base visuelle variante 1 / 2 / recomposition encore ouverte.
- Retirer audio, zone de réponse textuelle entretien, autosave session, transitions conversation → mission → défense → rapport.
- Sandbox, import ZIP, profil de compétences, banque d’exercices post-simulation.

## Ensuite (après public v1)
- Reprendre le design privé (C + C + B) puis transitions, rapport, parcours offre → diagnostic → préparation.
- Décomposer le MVP privé en slices verticales testables.

## Règle de progression
Ne pas élargir le public v1 vers le simulateur, le ZIP, le compte ou le stockage durable. Un arbitrage à la fois. Ne pas coder le produit sans demande explicite.
