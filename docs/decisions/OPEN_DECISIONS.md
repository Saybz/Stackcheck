# Points ouverts — ne pas confondre avec les décisions acquises

## Séquençage, composition, vitrine et périmètre public v1 (validés — ne pas rouvrir)

**Livraison : public one-shot en v1, puis MVP privé.** Validé le 2026-12-10. Voir `WORKSHOP_DECISIONS.md`.

**Composition public v1 : A — une seule page outil à états.** Validé le 2026-12-10. Pas de parcours multi-écrans ni de landing obligatoire en v1.

**Vitrine simulateur privé sur public v1 : B — présence éditoriale légère.** Validé le 2026-12-10. Courte phrase + CTA secondaire discret ; pas de bloc marketing dédié.

**Placement vitrine B selon les états : B — pied discret dès empty, aussi sur succès.** Validé le 2026-12-10. Absent ou minimal pendant loading. Sur succès, CTA = **promesse** (« bientôt disponible »), pas un privé live. Voir `WORKSHOP_DECISIONS.md`.

**Premier viewport / état vide : marque + outil.** Validé le 2026-12-10 (reco B antérieure confirmée).

**Amendement de périmètre public v1 (direction utilisateur, 2026-12-10) :** CV **optionnel** + offre ; analyse ; résultats = conseils offre↔CV + conseils CV + prompt d’environnement multi-exercices lié à l’offre. **Tension :** amende les ateliers 21/26 (« pas de CV »). Conservé : pas de compte, pas de stockage durable (sauf nouvelle direction), pas de ZIP, pas de simulation. Voir `WORKSHOP_DECISIONS.md` et §3.2 de `00_MASTER_CONTEXT.md`.

**Hiérarchie succès public v1 : A — prompt multi-exercices d’abord, conseils ensuite (conditionnés au CV).** Validé le 2026-12-10. Sans CV : conseils offre seule ; pas de blocs CV vides. Voir `WORKSHOP_DECISIONS.md`.

**Artefact IDE succès public v1 : B — prompt env/setup (une copie) + index scannable (titres/objectifs, non copié).** Validé le 2026-12-10. Voir `WORKSHOP_DECISIONS.md`.

**Ordre des conseils (si CV) sous l’artefact IDE : A — offre↔CV d’abord, puis conseils CV.** Validé le 2026-12-10. Sans CV : conseils offre seule. Voir `WORKSHOP_DECISIONS.md`.

**Contenu du prompt env/setup copié : C — setup + briefs complets** (consignes, contraintes, critères). Validé le 2026-12-10. Voir `WORKSHOP_DECISIONS.md`.

**Barre qualité exercices public v1 (non optionnelle) :** exercices **utiles, cohérents et pertinents** à l’offre et aux stacks demandés. Validé le 2026-12-10. Voir `WORKSHOP_DECISIONS.md`.

**Mémoire du CV optionnel pendant la session publique : B — mémoire de session navigateur.** Validé le 2026-12-10. CV disponible pour les ajustements jusqu’à fermeture d’onglet / rechargement ; **pas de stockage durable**. Voir `WORKSHOP_DECISIONS.md`.

**Interaction du CTA « bientôt disponible » : B — feedback local au clic** (toast / inline). Validé le 2026-12-10. Aucune collecte email/waitlist, aucune navigation hors page. Voir `WORKSHOP_DECISIONS.md`.

**Placement des contrôles d’ajustement (niveau / langue / complexité) : A — uniquement sur succès, visibles près des résultats.** Validé le 2026-12-10. Max deux après génération ; pas de pré-réglages sur empty. Voir `WORKSHOP_DECISIONS.md`.

**Cohabitation saisie / succès public v1 : C — saisie cède la place aux résultats + chemin Modifier (immersif).** Validé le 2026-12-10 (direction utilisateur). Évolution visuelle saisie → résultats ; modifier après succès possible ; **pas A** (résumé replié toujours visible) **ni B** (champs toujours visibles). Voir `WORKSHOP_DECISIONS.md`.

**Chemin « Modifier » après succès : A — réafficher la saisie à la place des résultats (même page).** Validé le 2026-12-10. Après nouvelle analyse, les résultats reprennent la place. Pas de panneau/tiroir ni d’édition inline dans le succès. Voir `WORKSHOP_DECISIONS.md`.

**État loading public v1 : A — remplacement immersif.** Validé le 2026-12-10. Saisie cède la place à un loading dédié (marque + progression / statut), puis au succès. Pas de saisie figée ni d’overlay. Voir `WORKSHOP_DECISIONS.md`.

**Barre différenciation expérience public v1 (non optionnelle) :** se démarquer par la **qualité d’animation** et la **direction artistique** (expérience immersive, pas une UI d’outil générique). Validé le 2026-12-10. Voir `WORKSHOP_DECISIONS.md` et `docs/design/ART_DIRECTION.md`.

**États erreur d’analyse et budget épuisé public v1 : A — remplacement immersif dédié (plein plan).** Validé le 2026-12-10. Comme loading / succès (marque + message + action) ; pas de retour saisie + bandeau ni d’overlay. Budget : template (« secours utile ») ou pause rassurante (atelier 36). Voir `WORKSHOP_DECISIONS.md`.

**Barre ton erreur / budget public v1 (non optionnelle) :** rassurer ; inviter à réessayer plus tard ; voix humaine avec humour léger et subtil — maximiser l’humanisation, pas le froid corporate. Validé le 2026-12-10. Voir `WORKSHOP_DECISIONS.md`.

**Contenu budget épuisé (template disponible) public v1 : A — plan immersif « secours utile ».** Validé le 2026-12-10. Marque + message rassurant + prompt template copiable. Voir `WORKSHOP_DECISIONS.md`.

**Barre préparation templates budget (non optionnelle) :** templates couvrant un **large éventail de notions front-end** ; continuer à **rassurer**. Validé le 2026-12-10. Voir `WORKSHOP_DECISIONS.md`.

**Contenu budget épuisé (aucun template) public v1 : A — plan immersif « pause rassurante ».** Validé le 2026-12-10. Marque + message rassurant + CTA réessayer plus tard / revenir à la saisie ; **pas** d’artefact copiable. Voir `WORKSHOP_DECISIONS.md`.

**Intention validée — matching non-IA (fallback public v1) :** quand une offre est collée, **préférer un matching déterministe** (mots-clés / règles vs bibliothèque de templates FE) **sans LLM** pour ce matching ; limites vs matching génératif ; barre ton humaine conservée. Voir `WORKSHOP_DECISIONS.md`.

**Portée du matching déterministe offre → templates : A — uniquement sur le fallback budget (« secours utile »).** Validé le 2026-12-10. Succès reste génératif (IA). Pas d’enrichissement succès via matching déterministe en v1. Voir `WORKSHOP_DECISIONS.md`.

**Présentation du secours utile (budget + template) : A — prompt template seul (pas d’index scannable).** Validé le 2026-12-10. Marque + message rassurant + une copie du prompt ; l’index reste au succès génératif. Voir `WORKSHOP_DECISIONS.md`.

**Comportement multi-match du matching déterministe (secours utile) : A — meilleur match auto (un seul prompt).** Validé le 2026-12-10. Si plusieurs templates matchent, choix silencieux du plus proche ; une seule copie ; pas de liste de choix. Voir `WORKSHOP_DECISIONS.md`.

**Aucun match sous le seuil de pertinence : A — pause rassurante (comme « aucun template »).** Validé le 2026-12-10. Lib présente mais aucun template au-dessus du seuil → même plan pause (sans artefact) ; pas de template générique forcé ni de secours « match faible ». Voir `WORKSHOP_DECISIONS.md`.

**Nombre d’exercices du pack succès génératif public v1 : B — 3 à 5 selon l’offre / les stacks.** Validé le 2026-12-10. Index + prompt C suivent ce nombre. Voir `WORKSHOP_DECISIONS.md`.

**État UI pendant un ajustement sur le succès : B — succès reste visible + indicateur local.** Validé le 2026-12-10. Pas de loading immersif plein plan ni d’overlay. Voir `WORKSHOP_DECISIONS.md`.

**Échec d’un ajustement sur le succès : B — succès reste visible + erreur locale près des contrôles.** Validé le 2026-12-10. Pack précédent conservé ; message local + réessai d’ajustement. Pas d’erreur plein plan ni de toast seul. Voir `WORKSHOP_DECISIONS.md`.

**Quota d’ajustements épuisé (max deux) : B — contrôles visibles mais désactivés + message local.** Validé le 2026-12-10. Message local (même zone) ; pointe vers **Modifier** pour une nouvelle analyse. Pas de masquage ni de toast au clic sur contrôles encore actifs. Voir `WORKSHOP_DECISIONS.md`.

**Remise du quota d’ajustements après Modifier → nouvelle analyse réussie : C — seulement si offre et/ou CV ont changé.** Validé le 2026-12-10 (correction utilisateur après A). Mêmes entrées → ne pas remettre ; offre et/ou CV modifiés → quota remis à deux. Pas A (remettre toujours) ni B (quota session figé). Voir `WORKSHOP_DECISIONS.md`.

**Critère d’égalité offre / CV pour la remise du quota C : B — comparaison normalisée légère.** Validé le 2026-12-10. Trim + collapse whitespace avant comparaison ; pas de comparaison stricte ni de sémantique / empreinte. Voir `WORKSHOP_DECISIONS.md`.

**Modifier → analyse avec offre/CV inchangés (après égalité B) : B — bloquer ; garder le succès précédent + message local.** Validé le 2026-12-10. Pas de nouvelle analyse ; succès précédent conservé ; message local (esprit quota/erreur locale). Pas A (re-tirage autorisé) ni C (confirmation avant appel). Voir `WORKSHOP_DECISIONS.md`.

**Affordance du CTA d’analyse sur Modifier (entrées inchangées) : B — CTA désactivé + hint local anticipé.** Validé le 2026-12-10. Tant que l’égalité B dit « inchangé », CTA désactivé + hint près du bouton ; réactivation dès qu’offre et/ou CV changent. Pas A (cliquable puis blocage) ni C (confirmation). Voir `WORKSHOP_DECISIONS.md`.

**Quitter Modifier sans nouvelle analyse : A — geste « Annuler / Retour » qui réaffiche le succès précédent.** Validé le 2026-12-11. Contrôle secondaire ; transition immersive inverse ; éditions non analysées abandonnées. Pas B (pas de geste dédié) ni C (auto-retour). Voir `WORKSHOP_DECISIONS.md`.

**Annuler / Retour dirty : A — abandon immédiat sans confirmation.** Validé le 2026-12-11. Même si dirty (égalité B = changé) : retour immersif inverse au succès précédent ; brouillons perdus sans dialog. Pas B (confirmation locale si dirty) ni C (soft undo / toast Reprendre). Voir `WORKSHOP_DECISIONS.md`.

**Placement du geste « Modifier » sur le succès : A — en tête des résultats / chrome du succès.** Validé le 2026-12-11. Escape hatch toujours visible sans scroll. Pas B (groupé avec ajustements) ni C (en bas après conseils). Voir `WORKSHOP_DECISIONS.md`.

**Feedback après copie réussie du prompt : A — état du bouton seul.** Validé le 2026-12-11. « Copier » → « Copié » / check temporaire ; succès génératif et secours utile. Pas B (toast/inline) ni C (bouton + toast). Voir `WORKSHOP_DECISIONS.md`.

**Feedback après échec de copie du prompt : A — état d’échec sur le bouton seul.** Validé le 2026-12-11. « Impossible de copier » temporaire ; clic suivant = réessai ; succès génératif et secours utile. Pas B (toast/inline) ni C (bouton + toast). Voir `WORKSHOP_DECISIONS.md`.

**Apport du CV optionnel (empty / Modifier) : C — coller et/ou fichier.** Validé le 2026-12-11. PDF/DOCX → texte extrait ; une seule source de vérité texte pour mémoire session B / égalité B. Pas A (texte seul) ni B (fichier seul). Voir `WORKSHOP_DECISIONS.md`.

**Présentation UI des deux canaux CV (empty / Modifier) : A — zone texte + geste secondaire « Importer un fichier ».** Validé le 2026-12-11. Fichier remplit la même source de vérité texte. Pas B (deux zones) ni C (surface unifiée). Voir `WORKSHOP_DECISIONS.md`.

**Erreur import CV (refus type/taille + échec extraction) : A — message local près du geste d’import.** Validé le 2026-12-11. Texte déjà présent conservé ; réessai possible. Pas B (toast/bandeau) ni C (état d’erreur dédié / faux plein plan). Voir `WORKSHOP_DECISIONS.md`.

**État UI pendant l’extraction d’un fichier CV (empty / Modifier) : A — indicateur local près du geste d’import.** Validé le 2026-12-11. Empty / Modifier visibles ; import désactivé pendant l’extraction ; texte inchangé jusqu’au succès ou erreur A. Transition **immersive DA-cohérente** sur l’indicateur local (pas spinner plat) — **ne rouvre pas** le loading plein plan A. Pas B (figer zone CV) ni C (extraction silencieuse). Voir `WORKSHOP_DECISIONS.md`.

**Import CV réussi si texte déjà présent (empty / Modifier) : A — remplace systématiquement.** Validé le 2026-12-11. Texte extrait écrase sans confirmation. **Import prioritaire** : un import fichier explicite gagne toujours sur collage/édition déjà présents. Pas B (confirmation si non vide) ni C (ne jamais écraser). Voir `WORKSHOP_DECISIONS.md`.

**CTA d’analyse tant que l’offre est vide (empty / Modifier) : B — CTA désactivé + hint local anticipé.** Validé le 2026-12-11. Tant que l’offre est vide après égalité B : CTA désactivé + hint près du bouton ; réactivation dès qu’offre non vide ; **CV reste optionnel**. Pas A (cliquable puis message) ni C (erreur plein plan). Voir `WORKSHOP_DECISIONS.md`.

**Hiérarchie visuelle offre / CV (empty / Modifier) : A — Offre d’abord (primaire), CV ensuite (secondaire).** Validé le 2026-12-12. Même ordre empty / Modifier. Pas B (CV d’abord) ni C (côte à côte, poids égal). Voir `WORKSHOP_DECISIONS.md`.

**Placement du CTA d’analyse (empty / Modifier) : A — Après les deux champs** (offre → CV → CTA). Validé le 2026-12-12. Pas B (après offre avant CV) ni C (sticky). Voir `WORKSHOP_DECISIONS.md`.

**Présence / disclosure du CV optionnel (empty / Modifier) : B — Replié par défaut (« Ajouter un CV »), déplié si texte présent.** Validé le 2026-12-12. Une fois déplié : offre → CV → CTA. Pas A (toujours visible) ni C (ligne compacte). Voir `WORKSHOP_DECISIONS.md`.

**Placement du geste « Ajouter un CV » (replié) (empty / Modifier) : A — Entre offre et CTA (rangée compacte à l’emplacement CV).** Validé le 2026-12-12. Empty sans CV : offre → « Ajouter un CV » → CTA ; déplier → offre → CV → CTA. Pas B (sous le CTA) ni C (chrome offre). Voir `WORKSHOP_DECISIONS.md`.

**Re-collapse / clear CV déplié (empty / Modifier) : A — Auto-repli si texte vidé (égalité B) + « Retirer » si texte présent** (efface + replie). Validé le 2026-12-12. Pas B (Retirer seul ; zone vide reste ouverte) ni C (reste déplié pour la visite). Voir `WORKSHOP_DECISIONS.md`.

**Disposition Annuler / CTA sur Modifier : A — Rangée bas de pile** (Annuler secondaire + CTA primaire côte à côte ; empty = CTA seul). Validé le 2026-12-12. Pas B (empilés) ni C (Annuler en tête). Voir `WORKSHOP_DECISIONS.md`.

**Interruption pendant le loading immersif : B — Geste secondaire « Annuler ».** Validé le 2026-12-12. Abandonne l’analyse ; **retour saisie (empty)** si première analyse ; **retour succès précédent** si depuis Modifier ; pas de dialog. Pas A (pas d’interruption) ni C (Annuler seulement après délai). Voir `WORKSHOP_DECISIONS.md`.

## Arbitrage UX immédiat (public v1)

Prochain sujet de cadrage : **disposition dual-actions erreur / pause** (Réessayer + Retour saisie) — chrome d’actions des plans immersifs avant Figma. Voir `docs/next-framing-question.md` dans le Project store et `docs/roadmap/NEXT_STEPS.md`.

Reportés (non le prochain arbitrage unique) : placement exact Annuler sur le plan loading (geste B clos ; peut suivre secondaire bas / maquette) ; hauteurs / poids exacts / breakpoints / wrap mobile (maquette) ; plafond Mo exact (implémentation) ; seuil « offre trop courte » au-delà du vide (algo / impl) ; détails techniques d’algo / pondérations / règle exacte 3 vs 4 vs 5 (seuil UX et fourchette B clos) ; tokens / provider / sandbox / Figma privé / marque-domaines restent hors de ce tour.

L’itération Figma du workspace d’entretien privé (base visuelle variante 1 / 2 / recomposition ; reco historique A) reste **reportée** : les écrans publics v1 sont distincts.

Acquis privés à conserver sans les rouvrir (pour plus tard) :
- Organisation écran = **C — espace adaptatif**
- Support technique = **C — présence contextuelle adaptative**
- États de référence = **B — conversation (support discret) + mission (support élargi)**

## Autres éléments à ne pas surinterpréter
- Nom produit/dépôt actuel : **Stackcheck**. Disponibilité juridique / marque / domaines : à vérifier si besoin ; les anciens noms (Frontend Readiness Lab, Dryrun, Devly) restent historiques.
- Palette avec valeurs hexadécimales, polices exactes et tokens finaux : pas encore figés (volontairement après maquettes validées).
- Les deux captures Figma privées ont été vues dans la conversation d'origine, mais ne sont pas incluses automatiquement dans ce pack. Les réimporter si/quand on reprend le workspace privé. La base visuelle de la paire B reste à trancher plus tard (variante 1 / 2 / recomposition).
- Viewport exact de référence proposé à 1440 px, à confirmer si utile.
- Architecture et stack technique finales : à confronter au dépôt réel et aux besoins avant implémentation (priorité : besoins du public v1).
- Choix final du fournisseur/modèle IA : non verrouillé ; benchmark qualité/coût requis (pertinent dès la génération publique).
- Modalités techniques exactes de sandbox : à concevoir et valider avant exécution de code importé (**après** le public v1 ; pas de ZIP public).
- Consentement de contribution et politique de retrait : à spécifier juridiquement et techniquement avant toute collecte.
- L'expérience mobile de codage n'est pas prioritaire ; elle doit néanmoins rester accessible pour consultation/reprise/conversation (privé). Le public one-shot doit rester utilisable sur mobile.

## Règle
Ne pas transformer la liste en questionnaire global. Traiter un seul arbitrage à la fois, au moment où il devient nécessaire.
