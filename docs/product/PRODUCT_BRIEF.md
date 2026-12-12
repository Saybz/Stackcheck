# Product Brief — Stackcheck

Noms de travail antérieurs : Frontend Readiness Lab, Dryrun, Devly.

## Problème
Les développeurs Front-End qui préparent une candidature ont besoin de savoir s'ils sont réellement capables d'assumer les situations professionnelles décrites dans une offre, pas seulement de mémoriser des réponses d'entretien.

## Proposition
Un laboratoire de préparation professionnelle qui met le candidat en situation, lui fait réaliser une tâche dans son IDE, lui demande de défendre ses décisions et produit une évaluation argumentée par preuves.

## Cible initiale
Développeurs React / Next.js, junior avancé à intermédiaire.

## Promesse
Devenir opérationnel. Démontrer ses compétences. Gagner en confiance.

## Différenciation
- Offre d'emploi comme contexte concret.
- Interlocuteur virtuel cohérent et adaptatif.
- Situation de travail et tâche réaliste.
- IDE externe du candidat.
- Import ZIP du travail terminé dans l'espace privé.
- Analyse hybride automatisée + IA.
- Défense orale remplacée au lancement par échange textuel.
- Rapport avec preuves, confiance et plan d'action.
- Profil de compétences évolutif mais secondaire.

## Ordre de livraison (validé)
1. **v1 — public one-shot** (périmètre amendé 2026-12-10) : marque + outil ; CV **optionnel** + offre → analyse → conseils offre↔CV, conseils CV, prompt d’environnement multi-exercices (**B — 3 à 5** selon offre / stacks) ; pas de compte, pas de stockage durable, pas de ZIP.
2. **Ensuite — MVP privé** : simulateur technique, import ZIP, rapport, profil.

Séquençage / priorité : le simulateur reste le cœur produit, livré en second. L’amendement public v1 élargit le one-shot (CV optionnel + sorties enrichies) **sans** le confondre avec le privé.

## Composition public v1 (validé)
**A — une seule page outil à états** : saisie et résultat sur la même page à états (vide → chargement → succès / erreur / budget). Pas de multi-écrans ni de landing obligatoire en v1. Pas un layout dual permanent.

## Cohabitation saisie / succès public v1 (validé)
**C — saisie cède la place aux résultats + chemin Modifier (immersif).** Après analyse : évolution visuelle saisie → résultats ; modifier après succès possible. **Pas A** (résumé replié toujours visible) **ni B** (champs complets toujours visibles).

## Chemin « Modifier » après succès (validé)
**A — réafficher la saisie à la place des résultats (même page).** Après nouvelle analyse, les résultats reprennent la place. Pas de panneau/tiroir ni d’édition inline dans le succès.

## État loading public v1 (validé)
**A — remplacement immersif :** saisie cède la place à un loading dédié (marque + progression / statut), puis au succès. Pas de saisie figée ni d’overlay.

## Interruption pendant le loading immersif (validé)
**B — Geste secondaire « Annuler ».** Abandonne l’analyse ; **retour saisie (empty)** si première analyse ; **retour succès précédent** si depuis Modifier ; pas de dialog. Pas A (pas d’interruption) ni C (Annuler seulement après délai).

## États erreur / budget public v1 (validé)
**A — remplacement immersif dédié (plein plan) :** comme loading / succès (marque + message + action) ; erreur → réessayer / revenir à la saisie ; budget → « secours utile » (template) ou « pause rassurante » (sans template). Pas de retour saisie + bandeau ni d’overlay.

## Barre ton erreur / budget public v1 (validé, non optionnelle)
Rassurer ; inviter à réessayer plus tard ; voix humaine avec humour léger et subtil — maximiser l’humanisation, pas le froid corporate.

## Budget épuisé + template disponible (validé)
**A — plan immersif « secours utile » :** marque + message rassurant + **prompt template copiable**. Pas un message seul, pas un succès dégradé.

## Présentation du secours utile (validé)
**A — prompt template seul (pas d’index scannable).** L’index reste au succès génératif.

## Budget épuisé sans template (validé)
**A — plan immersif « pause rassurante » :** marque + message rassurant + CTA « réessayer plus tard » / revenir à la saisie — **sans** artefact copiable.

## Barre préparation templates budget (validé, non optionnelle)
Préparer des templates couvrant un **large éventail de notions front-end** ; continuer à **rassurer** l’utilisateur.

## Intention validée — matching non-IA (fallback public v1)
Quand une offre est collée : **préférer un matching déterministe** (mots-clés / règles vs bibliothèque templates FE) **sans LLM** pour ce matching ; limites vs matching génératif ; ton humain.

## Portée du matching déterministe (validé)
**A — uniquement sur le fallback budget (« secours utile »).** Succès reste génératif (IA). Pas d’enrichissement succès via matching déterministe en v1.

## Multi-match déterministe sur le secours utile (validé)
**A — meilleur match auto (un seul prompt).** Choix silencieux du template le plus proche ; une seule copie ; pas de liste de choix ni de copies multiples.

## Aucun match sous le seuil de pertinence (validé)
**A — pause rassurante (comme « aucun template »).** Sans artefact copiable ; pas de template générique forcé ni de secours « match faible ».

## Barre différenciation expérience public v1 (validé, non optionnelle)
Se démarquer par la **qualité d’animation** et la **direction artistique** : expérience immersive, pas une UI d’outil générique.

## Contrôles d’ajustement public v1 (validé)
**A — uniquement sur succès, visibles près des résultats** (niveau / langue / complexité ; max deux après génération). Pas de pré-réglages sur empty.

## État UI pendant un ajustement sur le succès (validé)
**B — succès reste visible + indicateur local** près des contrôles. Pas de loading immersif plein plan ni d’overlay.

## Échec d’un ajustement sur le succès (validé)
**B — succès reste visible + erreur locale près des contrôles.** Pack précédent conservé ; message local + réessai. Pas d’erreur plein plan ni de toast seul.

## Quota d’ajustements épuisé (validé)
**B — contrôles visibles mais désactivés + message local.** Message local ; pointe vers Modifier pour une nouvelle analyse. Pas de masquage ni de toast au clic.

## Remise du quota après Modifier → nouvelle analyse réussie (validé)
**C — seulement si offre et/ou CV ont changé.** Remettre à deux uniquement si les entrées ont changé ; mêmes entrées → ne pas remettre. Pas A (toujours remettre) ni B (quota session figé).

## Critère d’égalité offre / CV pour la remise du quota C (validé)
**B — comparaison normalisée légère** (trim + collapse whitespace). Pas A (stricte) ni C (sémantique / empreinte).

## Modifier → analyse avec offre/CV inchangés (validé)
**B — bloquer ; garder le succès précédent + message local.** Pas de nouvelle analyse ; succès précédent conservé ; message local (esprit quota/erreur locale). Pas A (re-tirage) ni C (confirmation).

## Affordance CTA analyse sur Modifier (entrées inchangées) (validé)
**B — CTA désactivé + hint local anticipé.** Tant que l’égalité B dit « inchangé », CTA désactivé + hint près du bouton ; réactivation dès qu’offre et/ou CV changent. Pas A (cliquable puis blocage) ni C (confirmation).

## Quitter Modifier sans nouvelle analyse (validé)
**A — geste « Annuler / Retour » qui réaffiche le succès précédent.** Contrôle secondaire ; transition immersive inverse ; éditions non analysées abandonnées. Pas B (pas de geste dédié) ni C (auto-retour).

## Annuler / Retour dirty (validé)
**A — abandon immédiat sans confirmation.** Même si dirty (égalité B = changé) : retour immersif inverse au succès précédent ; brouillons perdus sans dialog. Pas B (confirmation locale si dirty) ni C (soft undo / toast Reprendre).

## Placement du geste « Modifier » sur le succès (validé)
**A — en tête des résultats / chrome du succès.** Escape hatch toujours visible sans scroll. Pas B (groupé avec ajustements) ni C (en bas après conseils).

## Feedback après copie réussie du prompt (validé)
**A — état du bouton seul.** « Copier » → « Copié » / check temporaire ; succès génératif et secours utile. Pas B (toast/inline) ni C (bouton + toast).

## Feedback après échec de copie du prompt (validé)
**A — état d’échec sur le bouton seul.** « Impossible de copier » temporaire ; clic suivant = réessai ; succès génératif et secours utile. Pas B (toast/inline) ni C (bouton + toast).

## Apport du CV optionnel (validé)
**C — coller et/ou fichier** (PDF/DOCX → texte) ; une seule source de vérité texte pour mémoire B / égalité B ; empty et Modifier. Pas A (texte seul) ni B (fichier seul).

## Présentation UI des deux canaux CV (validé)
**A — zone texte + geste secondaire « Importer un fichier »** ; fichier remplit la même source de vérité texte ; empty et Modifier. Pas B (deux zones) ni C (surface unifiée).

## Erreur import CV — refus type/taille + échec extraction (validé)
**A — message local près du geste d’import** ; texte déjà présent conservé ; réessai possible ; empty et Modifier. Pas B (toast/bandeau) ni C (état d’erreur dédié / faux plein plan).

## État UI pendant l’extraction d’un fichier CV (validé)
**A — indicateur local près du geste d’import** ; empty / Modifier visibles ; import désactivé pendant l’extraction ; texte inchangé jusqu’au succès ou erreur A ; transition **immersive DA-cohérente** (pas spinner plat ; ne rouvre pas le loading plein plan). Pas B (figer zone CV) ni C (extraction silencieuse).

## Import CV réussi si texte déjà présent (validé)
**A — remplace systématiquement** sans confirmation ; **import prioritaire** — un import fichier explicite gagne toujours sur collage/édition déjà présents ; empty et Modifier. Pas B (confirmation si non vide) ni C (ne jamais écraser).

## CTA d’analyse tant que l’offre est vide (validé)
**B — CTA désactivé + hint local anticipé.** Tant que l’offre est vide après égalité B : CTA désactivé + hint près du bouton ; réactivation dès qu’offre non vide ; **CV reste optionnel** ; empty et Modifier. Pas A (cliquable puis message) ni C (erreur plein plan).

## Hiérarchie visuelle offre / CV (validé)
**A — Offre d’abord (primaire), CV ensuite (secondaire).** Même ordre empty / Modifier. Pas B (CV d’abord) ni C (côte à côte, poids égal).

## Placement du CTA d’analyse (validé)
**A — Après les deux champs** (offre → CV → CTA) sur empty et Modifier. Pas B (après offre avant CV) ni C (sticky).

## Présence / disclosure du CV optionnel (validé)
**B — Replié par défaut (« Ajouter un CV »), déplié si texte présent** (mémoire session B / Modifier). Une fois déplié : offre → CV → CTA. Empty et Modifier. Pas A (toujours visible) ni C (ligne compacte).

## Placement du geste « Ajouter un CV » (replié) (validé)
**A — Entre offre et CTA (rangée compacte à l’emplacement CV).** Empty sans CV : offre → « Ajouter un CV » → CTA ; déplier → offre → CV → CTA. Empty et Modifier. Pas B (sous le CTA) ni C (chrome offre).

## Re-collapse / clear CV déplié (validé)
**A — Auto-repli si texte vidé (égalité B) + « Retirer » si texte présent** (efface + replie). Empty et Modifier. Pas B (Retirer seul ; zone vide reste ouverte) ni C (reste déplié pour la visite).

## Disposition Annuler / CTA sur Modifier (validé)
**A — Rangée bas de pile.** Annuler (secondaire) + CTA (primaire) côte à côte ; empty = CTA seul. Pas B (empilés) ni C (Annuler en tête).

## Vitrine public v1 (validé)
**B — présence éditoriale légère** : courte phrase + CTA secondaire discret vers le simulateur privé ; pas de section marketing dédiée sur la page outil.

## Placement vitrine B (validé)
**B — pied discret dès empty, aussi sur succès** ; absent ou minimal pendant loading. Sur succès, CTA = promesse « bientôt disponible » (pas de privé live).

## Premier viewport public v1 (validé)
**Marque + outil** immédiatement à l’état vide.

## Hiérarchie succès public v1 (validé)
**A — prompt multi-exercices d’abord, conseils ensuite (conditionnés au CV).** Sans CV : conseils offre seule ; pas de blocs CV vides.

## Artefact IDE succès public v1 (validé)
**B — prompt env/setup (une copie) + index scannable (titres/objectifs, non copié).** Pas de pack unique opaque ni de copie par exercice.

## Ordre des conseils (si CV) sous l’artefact IDE (validé)
**A — offre↔CV d’abord, puis conseils CV.** Sans CV : conseils offre seule.

## Contenu du prompt env/setup copié (validé)
**C — setup + briefs complets** (consignes, contraintes, critères). Index scannable hors copie.

## Barre qualité exercices public v1 (validé, non optionnelle)
Exercices **utiles, cohérents et pertinents** à l’offre et aux stacks demandés.

## Nombre d’exercices du pack succès génératif (validé)
**B — 3 à 5 selon l’offre / les stacks.** Index + prompt C suivent ce nombre. Pas A (3 fixes) ni C (2 légers).

## Mémoire du CV optionnel (validé)
**B — mémoire de session navigateur** : disponible pour les ajustements jusqu’à fermeture d’onglet / rechargement ; **pas de stockage durable**.

## Interaction CTA « bientôt disponible » (validé)
**B — feedback local au clic** (toast / inline) ; pas d’email, waitlist ni navigation hors page.

## Non-objectifs MVP
- Certification officielle.
- Garantie d'embauche.
- Catalogue libre d'exercices (le public v1 génère un **prompt** multi-exercices, pas une banque navigable).
- Éditeur de code intégré complet.
- CRM de recrutement.
- Application mobile de codage.
- SaaS communautaire complet.
- BYOK dès le premier MVP.
- Analyse de ZIP dans le parcours public.
- Voix au lancement.
- Élargir le public v1 vers simulation, compte ou **stockage durable** (le CV optionnel est **dans** le périmètre amendé ; pas de profil permanent ni de versions de candidature).

## Indicateur de réussite produit
**Public v1 :** face à une offre (et un CV optionnel), le candidat obtient rapidement des conseils actionnables (offre↔CV, CV) et un prompt d’environnement multi-exercices, sans friction de compte ni conservation durable.
**MVP privé (plus tard) :** le candidat comprend mieux ses capacités réelles face à une offre, sait ce qu'il doit améliorer, et peut justifier ses choix techniques avec des preuves concrètes.
