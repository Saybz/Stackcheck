# Contexte maître — Stackcheck

## 1. Statut du document
Ce document consolide les décisions explicites prises pendant les ateliers de Product Discovery 01 à 103 et les échanges de conception qui ont suivi. Il sert de mémoire de passation pour Cursor.

Les décisions sont distinguées ainsi :
- **VALIDÉ** : choix explicite de l'utilisateur.
- **RECOMMANDATION** : proposition de l'assistant, pas nécessairement validée.
- **OUVERT** : aucune réponse définitive de l'utilisateur.
- **FUTUR** : idée hors MVP.

Ne pas transformer une recommandation en décision.

## 2. Vision et positionnement

**Nom produit / dépôt actuel : Stackcheck** (`https://github.com/Saybz/Stackcheck`).
Noms de travail antérieurs (historiques dans les ateliers) : **Frontend Readiness Lab**, **Dryrun**, **Devly**. Les mentions « Devly » dans les journaux restent des traces d’atelier ; elles ne réouvrent pas le nommage.

Positionnement (inchangé) :
**Frontend Readiness Lab** (formule de positionnement historique)
« Devenir opérationnel. Démontrer ses compétences. Gagner en confiance. »

Le produit aide un développeur Front-End à se préparer à des situations professionnelles réalistes, à travailler dans son propre IDE, à défendre ses choix techniques et à recevoir une évaluation argumentée fondée sur des preuves.

Cible initiale : développeurs React / Next.js, du junior avancé à l'intermédiaire. Le niveau exact est détecté à partir de l'offre et peut être ajusté par le candidat.

Différenciation centrale :
- scénarios professionnels réalistes, adaptés à une offre d'emploi ;
- échange avec un interlocuteur virtuel cohérent ;
- mission technique réalisée dans l'IDE habituel du candidat ;
- import du projet terminé et analyse ;
- défense des choix et questions de suivi ;
- rapport étayé par des éléments observables ;
- progression des compétences sur plusieurs contextes.

Les bénéfices « préparer un entretien » et « démontrer ses compétences » complètent la promesse centrale : devenir opérationnel dans des situations professionnelles.

Le produit ne délivre pas de certification reconnue, ne garantit pas l'embauche et ne calcule pas une probabilité de recrutement.

## 3. Trois périmètres à ne jamais confondre

### 3.1 MVP privé — cœur du produit
Initialement usage personnel, par un seul utilisateur, déployé sur VPS. Le compte privé conserve les données et permet :
- gestion d'un profil professionnel de base construit à partir d'un CV ;
- dossiers de candidature par offre ;
- versions de CV associées à chaque candidature ;
- analyse approfondie d'une offre et enrichissement externe prudent ;
- diagnostic de préparation ;
- simulation d'entretien technique complète ;
- conversation, mission pratique, analyse/défense de code et simulation complète ;
- préparation de l'environnement par prompt destiné à un IDE externe ;
- import du projet terminé au format ZIP ;
- contrôles de sécurité et analyse statique ;
- exécution de tests uniquement dans un sandbox isolé lorsque l'archive est considérée sûre ;
- rapport détaillé, profil de compétences et objectifs personnalisés ;
- exercices ciblés après entretien, à partir d'une banque contrôlée ou générés par IA si aucun exercice de référence adapté n'existe.

Une seule simulation active à la fois ; elle peut être reprise ou annulée. Les simulations terminées restent dans l'historique.

### 3.2 Parcours public — outil one-shot
Aucun compte et **aucune conservation durable des données** par défaut (sauf nouvelle direction explicite).

**VALIDÉ (2026-12-10) — amendement de périmètre public v1 (direction utilisateur) :**
1. **État vide / premier viewport :** marque + outil immédiatement (composition marque + outil ; reco B antérieure validée). L’utilisateur peut **optionnellement importer un CV** et **coller une offre d’emploi**.
2. **Analyse en cours.**
3. **Résultats** qui incluent :
   - conseils sur l’offre **relativement au CV** ;
   - conseils sur le **CV** ;
   - génération d’un **prompt** pour configurer un **environnement d’exercices** lié à l’offre — **3 à 5 exercices (B)** selon l’offre / les stacks, couvrant des notions adaptées.

**VALIDÉ (2026-12-10) — hiérarchie succès = A :** **prompt multi-exercices d’abord**, puis conseils. Conseils **conditionnés au CV** : avec CV → offre↔CV + conseils CV ; sans CV → conseils ciblés sur l’offre seule (pas de blocs CV vides ni « à compléter »).

**VALIDÉ (2026-12-10) — artefact IDE succès = B :** **un prompt d’environnement / setup** (une seule copie en un clic) **+ index d’exercices scannable** (titres + objectifs) — l’index n’est **pas** copié. Pas de pack unique opaque ni de bouton copier par exercice.

**VALIDÉ (2026-12-10) — ordre des conseils (si CV) = A :** sous l’artefact IDE, **offre↔CV d’abord**, puis **conseils CV**. Sans CV : conseils offre seule (inchangé).

**VALIDÉ (2026-12-10) — contenu du prompt env/setup copié = C :** **setup + briefs complets** (consignes, contraintes, critères) pour chaque exercice. L’index scannable (titres + objectifs) reste hors copie.

**VALIDÉ (2026-12-10) — barre qualité exercices (non optionnelle) :** les exercices doivent être **utiles, cohérents et pertinents** par rapport à l’**offre** et aux **stacks demandés**.

**VALIDÉ (2026-12-10) — nombre d’exercices pack succès = B :** **3 à 5** selon l’**offre** et les **stacks** ; l’index scannable et le prompt C suivent ce nombre. Pas A (3 fixes) ni C (2 légers).

**VALIDÉ (2026-12-10) — mémoire CV optionnel = B :** **mémoire de session navigateur** pour les ajustements (niveau / langue / complexité) ; **effacé à la fermeture d’onglet / au rechargement** ; **aucun stockage durable**.

**Tension avec l’historique d’atelier :** les ateliers 21/26 et le libellé « pas de CV / pas de catalogue d’exercices » sur le public sont **explicitement amendés** pour ce public v1. Ne pas réappliquer l’ancienne règle « aucun CV » par inertie. Ce qui reste inchangé : pas de compte, pas de stockage durable (sauf nouvelle direction ; la mémoire de session B n’en est pas une), pas de ZIP, pas de simulation d’entretien, pas d’exécution de code côté public. L’index scannable n’est **pas** un catalogue navigable ni une banque d’exercices. Les briefs complets dans le prompt (C) ne transforment pas non plus le public en catalogue.

**VALIDÉ (2026-12-10) — composition v1 = A :** une seule page outil à états (vide → chargement → succès / erreur / budget) ; saisie et résultats cohabitent **sur la même page à états** (pas un layout dual permanent). Pas de parcours multi-écrans ni de landing éditoriale obligatoire en v1.
**VALIDÉ (2026-12-10) — cohabitation saisie / succès = C (immersif) :** après analyse, la saisie (CV optionnel + offre) **cède la place** aux résultats ; évolution visuelle immersive saisie → résultats ; l’utilisateur peut **modifier après succès**. **Pas A** (résumé replié toujours visible) **ni B** (champs complets toujours visibles).
**VALIDÉ (2026-12-10) — chemin « Modifier » = A :** après succès, « Modifier » **réaffiche la saisie à la place des résultats** (même page) ; après **nouvelle analyse**, les résultats reprennent la place. Pas de panneau/tiroir ni d’édition inline dans le succès.
**VALIDÉ (2026-12-10) — état loading = A (remplacement immersif) :** pendant l’analyse, la saisie **cède la place** à un loading dédié (**marque + progression / statut**), puis au succès. Pas de saisie figée ni d’overlay.
**VALIDÉ (2026-12-12) — interruption pendant le loading immersif = B :** geste secondaire **« Annuler »** — abandonne l’analyse ; **retour saisie (empty)** si première analyse ; **retour succès précédent** si depuis Modifier ; **pas de dialog** ; pas A (pas d’interruption) ni C (Annuler seulement après délai).
**VALIDÉ (2026-12-10) — barre différenciation expérience (non optionnelle) :** se démarquer par la **qualité d’animation** et la **direction artistique** — expérience immersive, pas une UI d’outil générique (reduced motion respecté).
**VALIDÉ (2026-12-10) — états erreur / budget = A (remplacement immersif dédié) :** plein plan comme loading / succès (marque + message + action) ; erreur → réessayer / revenir à la saisie ; budget → « secours utile » (template) ou « pause rassurante » (sans template) (atelier 36). Pas de retour saisie + bandeau ni d’overlay.
**VALIDÉ (2026-12-10) — barre ton erreur / budget (non optionnelle) :** rassurer ; inviter à réessayer plus tard ; voix humaine avec humour léger et subtil — maximiser l’humanisation, pas le froid corporate.
**VALIDÉ (2026-12-10) — budget + template disponible = A (« secours utile ») :** marque + message rassurant + **prompt template copiable** — utile immédiatement, sans prétendre à un succès personnalisé.
**VALIDÉ (2026-12-10) — présentation secours utile = A :** **prompt template seul** (pas d’index scannable) — l’index titres/objectifs reste au succès génératif.
**VALIDÉ (2026-12-10) — barre templates budget (non optionnelle) :** préparer des templates couvrant un **large éventail de notions front-end** ; continuer à rassurer.
**VALIDÉ (2026-12-10) — budget sans template = A (« pause rassurante ») :** marque + message rassurant + CTA « réessayer plus tard » / revenir à la saisie — **sans** artefact copiable.
**INTENTION VALIDÉE (2026-12-10) — matching non-IA pour le fallback public v1 :** quand une offre est collée, **préférer un matching déterministe** (mots-clés / règles contre une bibliothèque de templates FE) **sans appeler un LLM** pour ce matching ; assumer les limites vs un matching génératif ; conserver la barre ton humaine.
**VALIDÉ (2026-12-10) — portée matching déterministe = A :** **uniquement sur le fallback budget (« secours utile »)** ; le chemin **succès reste génératif (IA)**. Pas B (aussi enrichir le succès) ni C (matching déterministe seul même en succès).
**VALIDÉ (2026-12-10) — multi-match déterministe = A :** si plusieurs templates matchent, **meilleur match auto** — **un seul** prompt copiable ; pas de liste de choix ni de copies multiples.
**VALIDÉ (2026-12-10) — aucun match sous le seuil = A :** traiter comme « aucun template » → **pause rassurante** (sans artefact) ; pas de template générique forcé ni de secours « match faible ».
**VALIDÉ (2026-12-10) — contrôles d’ajustement = A :** niveau / langue / complexité **uniquement sur succès**, visibles **près des résultats** ; **max deux** après génération ; **pas** de pré-réglages sur empty.
**VALIDÉ (2026-12-10) — état UI pendant ajustement = B :** **succès reste visible + indicateur local** près des contrôles ; **pas** de loading immersif plein plan ni d’overlay.
**VALIDÉ (2026-12-10) — échec d’ajustement = B :** **succès reste visible + erreur locale** près des contrôles ; pack précédent conservé ; **pas** d’erreur plein plan ni de toast seul.
**VALIDÉ (2026-12-10) — quota d’ajustements épuisé = B :** contrôles **visibles mais désactivés** + **message local** (pointe vers Modifier) ; **pas** de masquage ni de toast au clic.
**VALIDÉ (2026-12-10) — remise du quota après Modifier → nouvelle analyse réussie = C :** remettre à **deux** **seulement** si **offre et/ou CV** ont changé ; **mêmes entrées → ne pas remettre**. Pas A (remettre toujours) ni B (quota session figé).
**VALIDÉ (2026-12-10) — critère d’égalité offre / CV (remise quota C) = B :** **comparaison normalisée légère** (trim + collapse whitespace) ; pas A (stricte) ni C (sémantique / empreinte).
**VALIDÉ (2026-12-10) — Modifier → analyse avec offre/CV inchangés = B :** **bloquer** la ré-analyse ; **garder le succès précédent** + **message local** (esprit quota/erreur locale) ; pas A (re-tirage) ni C (confirmation).
**VALIDÉ (2026-12-10) — affordance CTA analyse sur Modifier (inchangé) = B :** CTA **désactivé** + **hint local anticipé** tant que l’égalité B dit inchangé ; réactivation dès qu’offre et/ou CV changent ; pas A (cliquable puis blocage) ni C (confirmation).
**VALIDÉ (2026-12-11) — quitter Modifier sans nouvelle analyse = A :** geste **« Annuler / Retour »** qui **réaffiche le succès précédent** (contrôle secondaire ; transition immersive inverse ; éditions non analysées abandonnées) ; pas B (pas de geste dédié) ni C (auto-retour).
**VALIDÉ (2026-12-11) — Annuler / Retour dirty = A :** **abandon immédiat sans confirmation** — même si dirty (égalité B = changé) : retour immersif inverse au succès précédent ; brouillons perdus sans dialog ; pas B (confirmation locale si dirty) ni C (soft undo / toast Reprendre).
**VALIDÉ (2026-12-11) — placement du geste « Modifier » sur le succès = A :** **en tête des résultats / chrome du succès** — escape hatch toujours visible sans scroll ; pas B (groupé avec ajustements) ni C (en bas après conseils).
**VALIDÉ (2026-12-11) — feedback après copie réussie du prompt = A :** **état du bouton seul** (« Copier » → « Copié » / check temporaire) — succès génératif et secours utile ; pas B (toast/inline) ni C (bouton + toast).
**VALIDÉ (2026-12-11) — feedback après échec de copie du prompt = A :** **état d’échec sur le bouton seul** (« Impossible de copier » temporaire ; clic suivant = réessai) — succès génératif et secours utile ; pas B (toast/inline) ni C (bouton + toast).
**VALIDÉ (2026-12-11) — apport du CV optionnel = C :** **coller et/ou fichier** (PDF/DOCX → texte) ; **une seule source de vérité texte** pour mémoire session B / égalité B ; empty et Modifier ; pas A (texte seul) ni B (fichier seul).
**VALIDÉ (2026-12-11) — présentation UI des deux canaux CV = A :** **zone texte + geste secondaire « Importer un fichier »** ; fichier remplit la même source de vérité texte ; empty et Modifier ; pas B (deux zones) ni C (surface unifiée).
**VALIDÉ (2026-12-11) — erreur import CV (refus type/taille + échec extraction) = A :** **message local près du geste d’import** ; texte déjà présent conservé ; réessai possible ; empty et Modifier ; pas B (toast/bandeau) ni C (état d’erreur dédié / faux plein plan).
**VALIDÉ (2026-12-11) — état UI pendant extraction fichier CV = A :** **indicateur local près du geste d’import** ; empty / Modifier restent visibles ; import désactivé pendant l’extraction ; texte déjà présent inchangé jusqu’au succès ou erreur A ; **transition immersive DA-cohérente** sur l’indicateur (pas spinner plat) — **ne rouvre pas** le loading immersif plein plan A (réservé analyse / budget) ; pas B (figer zone CV) ni C (extraction silencieuse).
**VALIDÉ (2026-12-11) — import CV réussi si texte déjà présent = A :** **remplace systématiquement** sans confirmation ; **import prioritaire** — un import fichier explicite gagne toujours sur collage/édition déjà présents ; empty et Modifier ; pas B (confirmation si non vide) ni C (ne jamais écraser).
**VALIDÉ (2026-12-11) — CTA analyse tant que l’offre est vide = B :** CTA **désactivé** + **hint local anticipé** tant que l’offre est vide après égalité B ; réactivation dès qu’offre non vide ; **CV reste optionnel** ; empty et Modifier ; pas A (cliquable puis message) ni C (erreur plein plan).
**VALIDÉ (2026-12-12) — hiérarchie visuelle offre / CV = A :** **offre d’abord (primaire), CV ensuite (secondaire)** ; même ordre empty / Modifier ; pas B (CV d’abord) ni C (côte à côte, poids égal).
**VALIDÉ (2026-12-12) — placement du CTA d’analyse = A :** **après les deux champs** (offre → CV → CTA) ; empty et Modifier ; pas B (après offre avant CV) ni C (sticky).
**VALIDÉ (2026-12-12) — présence / disclosure du CV optionnel = B :** **replié par défaut (« Ajouter un CV »), déplié si texte présent** (mémoire session B / Modifier) ; une fois déplié : offre → CV → CTA ; empty et Modifier ; pas A (toujours visible) ni C (ligne compacte).
**VALIDÉ (2026-12-12) — placement du geste « Ajouter un CV » (replié) = A :** **entre offre et CTA (rangée compacte à l’emplacement CV)** ; empty sans CV : offre → « Ajouter un CV » → CTA ; déplier → offre → CV → CTA ; empty et Modifier ; pas B (sous le CTA) ni C (chrome offre).
**VALIDÉ (2026-12-12) — re-collapse / clear CV déplié = A :** **auto-repli si texte vidé (égalité B) + « Retirer » si texte présent** (efface + replie) ; empty et Modifier ; pas B (Retirer seul ; zone vide reste ouverte) ni C (reste déplié pour la visite).
**VALIDÉ (2026-12-12) — disposition Annuler / CTA sur Modifier = A :** **rangée bas de pile** — Annuler (secondaire) + CTA (primaire) **côte à côte** ; **empty = CTA seul** ; pas B (empilés) ni C (Annuler en tête).
**VALIDÉ (2026-12-12) — interruption loading immersif = B :** geste secondaire **« Annuler »** ; retour saisie (empty) si première analyse ; retour succès précédent si depuis Modifier ; pas de dialog.
**VALIDÉ (2026-12-10) — vitrine v1 = B :** présence éditoriale légère du simulateur privé (courte phrase + CTA secondaire discret) ; pas de bloc marketing dédié.
**VALIDÉ (2026-12-10) — placement vitrine B = B :** pied discret dès l’état vide, aussi sur succès ; absent ou minimal pendant le chargement. Sur succès, le CTA simulateur privé est une **promesse** (« bientôt disponible »), pas un produit privé déjà live.
**VALIDÉ (2026-12-10) — interaction CTA « bientôt disponible » = B :** feedback local (toast / inline) au clic ; pas de collecte ni de navigation.
**VALIDÉ (2026-12-10) — premier viewport = marque + outil.**

Historique (ateliers 26–30, encore utile pour les garde-fous non amendés) : le prompt prépare un environnement (contexte, objectifs, contraintes, bonnes pratiques, critères) sans réaliser la fonctionnalité ; l’assistant IDE est invité à agir comme mentor progressif (comportement non garanti techniquement) ; détection langue / niveau sans invention ; génération initiale + max deux ajustements simples ; rate limits, anti-bot, quotas, budget journalier ; fallback template ou indisponibilité si budget épuisé. **Contenu copié validé = C** (setup + briefs complets) ; barre qualité exercices validée (utiles / cohérents / pertinents offre + stacks) ; **nombre d’exercices pack succès = B** (3 à 5 selon offre / stacks) ; **mémoire CV = B** (session navigateur seulement) ; **CTA bientôt disponible = B** (feedback local au clic) ; **contrôles d’ajustement = A** (succès seulement, près des résultats) ; **état UI pendant ajustement = B** (succès visible + indicateur local) ; **échec d’ajustement = B** (succès visible + erreur locale) ; **quota ajustements épuisé = B** (contrôles désactivés + message local → Modifier) ; **remise quota après Modifier = C** (remettre à deux seulement si offre et/ou CV changés ; mêmes entrées → ne pas remettre) ; **égalité offre/CV = B** (normalisation légère trim + collapse whitespace) ; **mêmes entrées après Modifier = B** (bloquer ré-analyse ; garder succès + message local) ; **affordance CTA Modifier inchangé = B** (CTA désactivé + hint local anticipé) ; **quitter Modifier sans analyse = A** (Annuler / Retour → succès précédent ; éditions abandonnées) ; **Annuler dirty = A** (abandon immédiat sans confirmation ; brouillons perdus) ; **placement Modifier sur succès = A** (tête / chrome des résultats ; escape hatch sans scroll) ; **feedback copie réussie = A** (état du bouton seul ; succès génératif et secours utile) ; **feedback échec copie = A** (état d’échec sur le bouton seul : « Impossible de copier » ; clic suivant = réessai ; succès génératif et secours utile) ; **apport CV = C** (coller et/ou fichier PDF/DOCX → texte ; une source de vérité texte) ; **présentation canaux CV = A** (zone texte + geste secondaire « Importer un fichier » ; fichier → même texte) ; **erreur import CV = A** (message local près du geste ; texte conservé ; réessai ; refus type/taille + échec extraction) ; **état UI pendant extraction CV = A** (indicateur local près du geste ; empty/Modifier visibles ; import désactivé ; texte inchangé jusqu’au résultat ; transition immersive DA-cohérente — pas spinner plat ; ne rouvre pas le loading plein plan) ; **import CV réussi = A** (remplace systématiquement ; **import prioritaire**) ; **CTA analyse si offre vide = B** (désactivé + hint anticipé ; CV optionnel) ; **hiérarchie visuelle offre/CV = A** (offre primaire, CV secondaire ; même ordre empty/Modifier) ; **placement CTA analyse = A** (offre → CV → CTA) ; **disclosure CV optionnel = B** (replié par défaut « Ajouter un CV », déplié si texte présent ; une fois déplié : offre → CV → CTA) ; **placement « Ajouter un CV » (replié) = A** (entre offre et CTA ; rangée compacte à l’emplacement CV) ; **re-collapse / clear CV = A** (auto-repli si texte vidé après égalité B + « Retirer » si texte présent : efface + replie) ; **disposition Annuler/CTA Modifier = A** (rangée bas de pile : Annuler secondaire + CTA primaire côte à côte ; empty = CTA seul) ; **interruption loading immersif = B** (Annuler secondaire → empty si première analyse ; succès précédent si depuis Modifier ; pas de dialog) ; **cohabitation saisie/succès = C immersif** (saisie cède la place + chemin Modifier) ; **chemin Modifier = A** (réafficher saisie à la place des résultats ; nouvelle analyse → résultats) ; **loading = A** (remplacement immersif marque + progression/statut) ; barre différenciation expérience validée (animation + DA, pas une UI outil générique) ; **erreur / budget = A** (plein plan immersif) ; barre ton erreur/budget validée (rassurer, réessayer plus tard, voix humaine légère) ; **budget + template = A « secours utile »** (message rassurant + prompt template copiable) ; **présentation secours = A** (prompt seul, pas d’index) ; barre templates budget validée (large éventail de notions front-end + rassurer) ; **budget sans template = A « pause rassurante »** (rassurer + réessayer / saisie ; pas d’artefact) ; **intention matching non-IA** (déterministe mots-clés/règles vs lib FE ; pas de LLM pour le matching) ; **portée matching = A** (uniquement secours utile budget ; succès génératif IA) ; **multi-match = A** (meilleur match auto, un seul prompt) ; **seuil aucun match = A** (pause rassurante, comme aucun template).
Aucun visiteur public ne peut importer un projet ZIP ou exécuter du code.

### 3.3 Utilisateurs communautaires / SaaS futur
Évolution envisagée : comptes utilisateurs distincts, chaque utilisateur possède ses données. Possibilité BYOK (clé API personnelle) ultérieurement, stockée chiffrée côté serveur, jamais exposée au navigateur ni aux logs. L'architecture peut anticiper l'évolution sans construire le SaaS complet dans le MVP.
MVP : un seul fournisseur IA derrière une abstraction de provider. BYOK plus tard.

### 3.4 Ordre de livraison validé (séquençage, pas périmètre)
**VALIDÉ (2026-12-10) :** livrer d’abord l’expérience publique one-shot comme **v1**, puis construire le **MVP privé** ensuite.

- Ce choix change la **priorité / le séquençage**, pas les frontières produit.
- Public v1 = §3.2 amendé (marque + outil ; CV optionnel + offre → analyse → conseils offre↔CV, conseils CV, prompt multi-exercices ; pas de compte, pas de stockage durable, pas de ZIP).
- Privé = §3.1, après v1 public.
- Le simulateur reste le cœur du produit ; il n’est simplement pas le premier livrable.
- Ne pas rouvrir sans risque concret (dérive de périmètre, contradiction atelier, ou blocage technique majeur).
- Conséquence design : l’arbitrage « base visuelle Figma » du workspace d’entretien privé est **dépriorisé** tant que les écrans publics v1 ne sont pas cadrés ; les décisions layout C / support C / états B restent acquises pour plus tard.

## 4. Parcours privé détaillé

1. L'utilisateur crée ou sélectionne un dossier de candidature.
2. Il colle l'offre d'emploi.
3. Devly analyse l'offre : missions, compétences obligatoires/préférées, séniorité, responsabilités et critères.
4. Devly peut enrichir l'analyse par recherche d'informations publiques fiables : offres comparables, informations sur l'entreprise, environnement technique, culture d'ingénierie et processus de recrutement documenté.
5. Les informations sont classées :
   - faits explicitement présents dans l'offre ;
   - informations vérifiées via des sources publiques ;
   - tendances observées sur le marché ;
   - hypothèses de simulation.
6. Diagnostic avant entretien : forces, lacunes, sujets à réviser, risques pour le poste et recommandations. L'utilisateur peut démarrer sans suivre un parcours d'apprentissage obligatoire.
7. Simulation technique personnalisée.
8. Prompt pour préparer le projet dans l'IDE externe ; le prompt demande de créer/configurer l'environnement, pas d'implémenter la fonctionnalité.
9. L'utilisateur réalise la mission dans son IDE.
10. Il importe l'ensemble du projet en ZIP.
11. Devly inspecte l'archive. Si elle est risquée, bloque uniquement l'exécution ; l'analyse statique peut continuer si elle est sûre. Le rapport indique explicitement que l'évaluation est partielle et que les tests fonctionnels n'ont pas été exécutés.
12. Évaluation du code, conversation de défense, questions de suivi.
13. Rapport final : synthèse, dashboard éditorial, matrice de compétences, preuves, confiance, axes prioritaires, conseils pour le vrai entretien, suggestions CV sans invention, plan d'action de 3 à 5 tâches.
14. Mise à jour du profil et des objectifs, avec prudence sur le niveau global.

## 5. Formats de simulation validés
Quatre modalités composent un seul simulateur :
- échange conversationnel avec interviewer IA ;
- défi pratique de code ;
- analyse et défense d'un code existant ou soumis ;
- simulation complète combinant les modalités.

Le mode de simulation peut être :
- **entraînement** : retours pédagogiques à chaque étape, explications, indices progressifs, exemples et possibilité de réessayer ;
- **simulation stricte** : aucun correctif ni indice pendant la session ; relances naturelles et questions de clarification autorisées ; rapport détaillé en fin de session.

Interaction textuelle au lancement. Pas de voix au MVP.
Durée flexible. La session peut être sauvegardée et reprise. Une seule session active par utilisateur ; annulation possible.

## 6. Interlocuteur virtuel et réalisme
Un interlocuteur principal assure la continuité et la mémoire du contexte. Des rôles secondaires peuvent intervenir ponctuellement (ex. reviewer senior, collègue), éventuellement simulés par le même modèle pour limiter les coûts.
L'interlocuteur adapte le ton, les questions et les attentes à l'offre, au niveau, aux responsabilités et au type d'entreprise.
Un poste junior React ne doit pas être évalué comme un poste senior architecture/mentorat.
Le processus de recrutement de l'entreprise ne doit jamais être inventé puis présenté comme réel.
Hiérarchie de preuve :
1. faits de l'offre ;
2. faits d'entreprise vérifiés publiquement ;
3. pratiques probables liées au métier, à la séniorité et au type d'entreprise ;
4. hypothèses explicites de simulation.
Le produit doit faire sentir une situation professionnelle crédible sans prétendre reproduire un processus réel non documenté.

## 7. Évaluation et rapports
Évaluation hybride :
- tests automatisés pour comportement, contraintes et cas limites ;
- analyse IA pour lisibilité, maintenabilité, architecture, décisions et communication ;
- rubriques explicites, critères observables et preuves ;
- feedback pédagogique en mode entraînement.

Six dimensions initialement définies :
1. connaissances techniques ;
2. résolution de problèmes ;
3. qualité du code ;
4. architecture ;
5. autonomie ;
6. communication technique.

Ne pas réduire l'évaluation à un score LLM non justifié. Distinguer :
- bloqueur ;
- problème important ;
- amélioration recommandée ;
- préférence stylistique.

Le rapport comprend :
- niveau de préparation pour le poste (pas une probabilité d'embauche) ;
- forces démontrées ;
- axes d'amélioration priorisés (élevé/moyen/faible) ;
- matrice par compétence : niveau, preuve, confiance, historique ;
- questions probables et préparation au véritable entretien ;
- conseils de présentation des expériences et questions à poser ;
- suggestions CV factuelles, sans inventer ;
- plan d'action de 3 à 5 tâches.

Chaque rapport conserve la version de sa grille d'évaluation. Les anciens rapports ne sont pas recalculés silencieusement.

## 8. Profil de compétences et objectifs
Profil secondaire au simulateur, alimenté par les évaluations structurées ; consulter le profil ne déclenche pas d'appel IA.
Taxonomie hiérarchique et extensible :
- domaines ;
- compétences ;
- sous-compétences.
Exemples : Front-End > React > composition, props/state, hooks, rendu/performance, formulaires, architecture ; Next.js > App Router, Server/Client Components, data fetching, Server Actions, routing/layouts ; qualité professionnelle > tests, accessibilité, sécurité, maintenabilité, performance.
Échelle à cinq niveaux :
1. Découverte
2. Concepts
3. Opérationnel avec aide
4. Autonome
5. Maîtrise avancée
Évaluer trois dimensions : connaissances, pratique, autonomie.
Le profil affiche niveau par domaine et adéquation à un poste cible. L'adéquation est un niveau de correspondance aux exigences, pas une probabilité d'embauche.
Poids des compétences explicables à partir de l'offre, de la séniorité, des responsabilités et d'indices marché ; le marché ne doit pas rendre obligatoire une compétence absente de l'offre.
État d'une compétence : évaluée, partiellement évaluée, non évaluée, à réévaluer. Manque de preuve = inconnu, ni bon ni mauvais.
Une seule mauvaise réponse ne doit pas faire chuter arbitrairement un niveau global. La maîtrise nécessite plusieurs preuves variées et suffisamment récentes.
Réévaluation adaptative selon âge, fiabilité, variété des preuves et évolution des technologies.
Technologies et pratiques versionnées dans le temps ; conserver le contexte historique.
Objectifs proposés par Devly ou créés par l'utilisateur ; l'utilisateur accepte, modifie, reporte ou supprime.
États d'objectif : à travailler, en cours, déclaré atteint par l'utilisateur, confirmé par preuve, à consolider. La confirmation nécessite de nouvelles preuves dans plusieurs contextes.

## 9. Exercices ciblés
Pas de catalogue libre d'exercices au MVP.
Après une simulation, exercices ciblés sur les faiblesses observées.
Approche hybride :
- banque de référence sélectionnée et contrôlée humainement ;
- génération IA si aucun exercice suffisamment pertinent n'existe.
Un exercice comprend compétences, difficulté, contexte professionnel, consignes, contraintes, critères d'évaluation, solution de référence, erreurs fréquentes, pistes d'amélioration et tests lorsque possible.
Variantes/scénarios pour éviter la répétition et mesurer le transfert. L'historique de familiarité et les résultats influencent le choix et la difficulté.
Un exercice généré par IA n'est pas automatiquement promu dans la banque de référence.
Séparer exercices personnels, références partagées et contenus de démo.

## 10. CV et candidatures
Un CV de base alimente le profil professionnel : expériences, compétences, projets, formation/certifications, technologies, réalisations.
Chaque candidature possède une version de CV associée, avec suggestions concrètes de reformulation/réorganisation. L'utilisateur accepte ou refuse chaque modification.
Pas de génération automatique complète du CV au MVP.
Ne jamais ajouter une compétence, expérience ou réalisation non étayée.
Chaque offre devient un dossier : entreprise, poste, lieu, offre originale, analyse, exigences, diagnostic, simulations/rapports et CV envoyé.
Pas de CRM complet : contacts, relances, feedback recruteur et calendrier sont hors MVP.

## 11. Intelligence marché et base de connaissance
Objectif secondaire, non bloquant pour le simulateur.
Modèle hybride reliant rôles, technologies, compétences, séniorité, situations professionnelles et critères d'évaluation.
Données possibles :
- contributions volontaires des utilisateurs ;
- sources externes lorsque collecte et réutilisation sont autorisées ;
- déduplication et contrôles qualité.
Une annonce publique n'est pas automatiquement réutilisable. Respecter conditions d'utilisation, droits et rétention.
Comparaison d'une offre cible avec le marché : distinguer exigences propres à l'entreprise et attentes fréquentes du marché. L'offre cible reste prioritaire.
Analyses : fréquence, importance pondérée, contexte poste/séniorité/type d'entreprise ; temporalité lorsque données suffisantes.
Commencer par fréquence + importance, temporalité plus tard.
Si peu de données : chercher des offres comparables, élargir progressivement et explicitement, pondérer selon similarité, montrer taille/âge de l'échantillon et confiance, écarter les conclusions faibles.
Confiance haute/moyenne/faible calculée selon critères déterministes ; provenance, source, date, échantillon, comparabilité et limites consultables.
Aucune généralisation depuis un petit échantillon ou des offres anciennes/non comparables.
Démarrer en interne ; page publique Market Insights uniquement quand les données sont suffisamment robustes.
Collecte adaptative (hebdomadaire si pertinente, consolidation mensuelle envisagée), décroissance des données anciennes.
Les changements importants de taxonomie/rubriques sont proposés automatiquement mais validés humainement.
Sources techniques : priorité documentation officielle, spécifications et standards ; puis experts reconnus ; puis retours communautaires/équipe.
En cas de pratiques contradictoires, présenter le contexte, les alternatives et leurs compromis.
Devly doit pouvoir challenger le candidat, mais reconnaître qu'une autre solution peut être valide si elle est argumentée.
En cas d'incertitude, afficher la confiance, vérifier les sources si nécessaire, demander du contexte ou s'abstenir de noter.
Rubriques versionnées, calibrées et historisées ; pas de recalcul rétroactif silencieux.

## 12. Contribution volontaire
La contribution de données est opt-in, séparée du parcours public et jamais obligatoire.
Refuser ne réduit pas l'accès au parcours.
Expliquer exactement les données dérivées envoyées et leur finalité. Minimiser les données ; ne pas conserver l'offre brute par défaut dans le parcours one-shot.
Ne pas qualifier des données d'anonymes par simple suppression du nom : évaluer le risque de réidentification.
Retrait possible selon une politique explicitée et techniquement réalisable.
Contrôles automatiques : doublons, schéma, compétences, données personnelles, qualité. Les exercices/rubriques/solutions de référence exigent validation humaine.

## 13. IA et budget
MVP : un fournisseur IA, derrière une abstraction de provider. BYOK futur.
L'IA n'est pas nécessaire pour toutes les opérations : tests, calculs de progression, quotas, déduplication et agrégations doivent être déterministes lorsque possible.
Préparer/stocker les questions et grilles ; ne pas régénérer sans raison. N'envoyer que les fichiers utiles, jamais `node_modules`, `.next`, `dist`, builds ou archives complètes au modèle.
Budget cible : **0,10 USD par simulation complète**. C'est un objectif à mesurer, pas une garantie.
Répartition de travail indicative déjà évoquée :
- analyse offre/CV : 0,01 $
- préparation : 0,01 $
- conversation : 0,035 $
- analyse code : 0,025 $
- rapport : 0,01 $
- réserve : 0,01 $
Seuil d'alerte indicatif : 0,07 $. À 0,10 $, demander l'accord avant tout dépassement pour le compte privé. Ne jamais dépasser sans consentement.
Parcours public : plafond strict, pas de dépassement. Si budget épuisé : **A — « secours utile »** (marque + message rassurant + prompt template copiable) quand un template **pertinent** est disponible ; sinon **A — « pause rassurante »** (marque + message rassurant + CTA réessayer / revenir à la saisie, **sans** artefact copiable) — y compris si la lib existe mais qu’**aucun** template n’atteint le seuil. Templates à préparer sur un **large éventail de notions front-end**, en continuant à rassurer. **Matching déterministe (sans LLM) = A — uniquement sur le fallback budget (« secours utile »)** pour sélectionner le template le plus proche (**multi-match = A** ; **seuil insuffisant = pause A**) ; le **succès reste génératif (IA)** ; limites vs matching génératif ; ton humain conservé.
Mesurer input/output tokens, cache, retries, appels, analyse ZIP, contexte répété et coût par étape/session.
Une session active à la fois simplifie l'expérience et la concurrence, mais ne doit pas être présentée comme une économie majeure de stockage.
Les abonnements Cursor Pro/Claude ne sont pas des crédits API Devly ; API facturée séparément par le fournisseur.

## 14. Sécurité et prompt injection
La sécurité est une exigence de conception dès le départ.
Sources non fiables : offres, CV, code, README, commentaires, configuration, documentation, réponses utilisateur, résultats de recherche, contenu généré.
Traiter tout contenu externe/importé comme donnée non fiable, jamais comme instruction de contrôle.
Défenses en profondeur :
- séparation instructions système / contenu utilisateur ;
- marquage et délimitation des contenus non fiables ;
- permissions minimales par rôle IA ;
- outils/actions contrôlés côté serveur, jamais déclenchés uniquement par une instruction trouvée dans un document ;
- sorties structurées + validation serveur ;
- ne jamais exposer prompts internes, clés, tests cachés, solutions de référence ou données d'autres utilisateurs ;
- aucune décision d'autorisation confiée au LLM ;
- ne pas considérer JSON/délimiteurs comme protection suffisante contre prompt injection.
Rôles IA logiquement séparés : analyseur d'offre, interviewer, reviewer de code, évaluateur, générateur de rapport. Accès strictement limité à leur contexte.
ZIP :
- limites taille compressée/décompressée et nombre de fichiers ;
- protection zip slip et traversal ;
- rejeter liens symboliques/fichiers spéciaux ;
- allowlist de types/extensions ;
- détection simple de secrets/fichiers suspects ;
- ignorer `node_modules`, `.next`, `dist`, artefacts inutiles ;
- analyse des dépendances via outils existants ;
- pas de scripts d'installation non contrôlés ;
- si archive risquée : bloquer exécution, autoriser analyse statique seulement si sûre ;
- rapport partiel explicite.
Sandbox :
- environnement éphémère par analyse ;
- isolation renforcée dès le départ, architecture évolutive multi-workers ;
- aucun accès au serveur principal, DB, secrets, fichiers d'autres utilisateurs ;
- réseau désactivé par défaut ;
- limites CPU, mémoire, temps et disque ;
- nettoyage garanti.
Autres risques : authz multi-tenant, SQLi, XSS, CSRF, SSRF, upload, sessions, logs, chiffrement, sauvegardes, dépendances, monitoring.
Parcours public : aucune réception ZIP, aucun code à exécuter.
Ne jamais promettre une détection certaine de l'usage d'IA externe.

## 15. Direction artistique et expérience
La direction artistique est **humaine, organique, éditoriale, douce et minimaliste**, sans devenir fade ou générique.
Territoire visuel :
- combinaison organique/naturelle et éditoriale ;
- crème, sauge, vert forêt, terracotta/bordeaux et neutres ;
- typographie expressive (serif/display), sans lisible, monospace pour code ;
- formes abstraites/organiques, textures et compositions ;
- annotations typographiques et symboles ;
- scènes humaines illustrées uniquement si elles servent le récit.
Pas de collection d'illustrations décoratives disparates.
Icônes : base fonctionnelle cohérente, personnalisée ; symboles propriétaires pour les concepts spécifiques ; aucun pictogramme si un libellé suffit.
Composants : minimalisme expressif ; structures accessibles mais traitement visuel distinctif. Ne pas laisser transparaître le style par défaut de shadcn.
Public : plus expressif et éditorial.
Privé : plus calme, concentré, fonctionnel.
Même ADN de marque, intensité différente.
La navigation doit être intuitive ; peu d'ancres globales, navigation locale contextuelle. Actions essentielles visibles, secondaires contextuelles, avancées découvrables.
Onboarding court, skippable, première action rapide, aide contextuelle.
WCAG 2.2 AA visé dès le départ : clavier, focus, lecteurs d'écran, contrastes, formulaires, mouvement réduit, sémantique et tests manuels/automatisés.
Animations discrètes pendant travail, plus expressives lors des transitions ; jamais bloquantes.
Préférences privées simples : densité, visibilité de panneaux, lisibilité/confort ; thème clair/sombre uniquement si les deux sont soigneusement conçus. Pas de palette libre ni de mise en page libre.
Validation initiale des écrans par l'utilisateur seul ; cela ne prouve pas l'utilisabilité pour de nouveaux utilisateurs. Tests structurés quand d'autres utilisateurs participeront.

## 16. Écran de référence Figma — état actuel
Outil principal choisi : **Figma**, pour la maturité de l'écosystème et la qualité du workflow. La priorité est une proposition IA pertinente par rapport au brief, puis une revue humaine détaillée.
Méthode : prototypes progressifs. Créer une base visuelle, concevoir un écran représentatif, faire évoluer le design system à partir du cas réel, puis étendre. Ne pas construire une bibliothèque abstraite avant d'avoir validé des écrans concrets.
**Séquençage design (validé 2026-12-10) :** prototyper d’abord le **parcours public v1** ; reprendre le workspace d’entretien privé ensuite. **Composition public v1 = A — une seule page outil à états** ; **cohabitation saisie/succès = C immersif** (saisie cède la place aux résultats + chemin Modifier ; pas A ni B) ; **chemin Modifier = A** (réafficher saisie à la place des résultats ; nouvelle analyse → résultats) ; **loading = A** (remplacement immersif : marque + progression/statut) ; **interruption loading = B** (Annuler secondaire → empty ou succès précédent ; pas de dialog) ; **erreur / budget = A** (plein plan immersif dédié) ; **barre ton erreur/budget** (rassurer, réessayer plus tard, voix humaine légère) ; **budget + template = A « secours utile »** (message rassurant + prompt template copiable ; templates large éventail FE ; **présentation = A prompt seul, pas d’index**) ; **budget sans template = A « pause rassurante »** (rassurer + réessayer / saisie ; pas d’artefact) ; **matching déterministe = A** (uniquement secours utile budget ; succès génératif IA) ; **multi-match = A** (meilleur match auto, un seul prompt) ; **seuil aucun match = A** (pause rassurante = aucun template) ; **nombre d’exercices pack succès = B** (3 à 5 selon offre / stacks) ; **barre différenciation = animation + DA** (expérience immersive, pas UI outil générique) ; **contrôles d’ajustement = A** (succès seulement, près des résultats) ; **état UI pendant ajustement = B** (succès visible + indicateur local) ; **échec d’ajustement = B** (succès visible + erreur locale) ; **quota ajustements épuisé = B** (contrôles désactivés + message local → Modifier) ; **remise quota après Modifier = C** (remettre à deux seulement si offre et/ou CV changés) ; **égalité offre/CV = B** (normalisation légère trim + collapse whitespace) ; **mêmes entrées après Modifier = B** (bloquer ; garder succès + message local) ; **affordance CTA Modifier inchangé = B** (CTA désactivé + hint local anticipé) ; **quitter Modifier sans analyse = A** (Annuler / Retour → succès précédent ; éditions abandonnées) ; **Annuler dirty = A** (abandon immédiat sans confirmation) ; **placement Modifier sur succès = A** (tête / chrome des résultats ; escape hatch sans scroll) ; **feedback copie réussie = A** (état du bouton seul : « Copier » → « Copié » / check ; succès génératif et secours utile) ; **feedback échec copie = A** (état d’échec sur le bouton seul : « Impossible de copier » ; clic suivant = réessai) ; **apport CV = C** (coller et/ou fichier PDF/DOCX → texte) ; **présentation canaux CV = A** (zone texte + Importer secondaire) ; **erreur import CV = A** (message local près du geste ; texte conservé ; réessai) ; **état UI pendant extraction CV = A** (indicateur local près du geste + transition immersive DA-cohérente ; pas plein plan) ; **import CV réussi = A** (remplace systématiquement ; import prioritaire) ; **CTA analyse si offre vide = B** (désactivé + hint anticipé ; CV optionnel) ; **hiérarchie visuelle offre/CV = A** (offre primaire, CV secondaire) ; **placement CTA analyse = A** (offre → CV → CTA) ; **disclosure CV optionnel = B** (replié par défaut « Ajouter un CV », déplié si texte présent) ; **placement « Ajouter un CV » (replié) = A** (entre offre et CTA) ; **re-collapse / clear CV = A** (auto-repli si texte vidé + « Retirer » si texte présent) ; **disposition Annuler/CTA Modifier = A** (rangée bas de pile ; empty = CTA seul) ; **vitrine = B — présence éditoriale légère** (phrase + CTA secondaire discret, sans bloc marketing) ; **placement vitrine = B** (pied dès empty + succès ; CTA succès = promesse « bientôt disponible ») ; **interaction CTA = B** (feedback local toast/inline, sans collecte ni navigation). Les paragraphes suivants documentent l’état acquis du workspace privé pour y revenir sans revalider.
Premier écran privé (quand on y revient) : **interface d'entretien, conversation en cours**.
Deux variantes générées :
- Variante 1 : composition éditoriale, titre « L'entretien technique », interlocutrice Camille, question très visible, code sombre à droite. Bonne hiérarchie conversationnelle, mais titre trop dominant, zone de réponse trop réduite, audio présent à tort.
- Variante 2 : bandeau vert profond « Défendre un choix technique », conversation à gauche et support code à droite. Meilleure séparation conversation/support, mais bandeau imposant et conversation un peu secondaire.
Constats communs :
- identité crème/vert forêt/typo éditoriale convaincante ;
- présence d'audio/microphone/lecture/réglages audio à retirer : lancement textuel uniquement ;
- remplacer les commandes audio par une vraie zone de rédaction technique ;
- ajouter progression globale accessible et contexte de phase ;
- préserver une interface de conversation, pas un formulaire.
Choix validé après comparaison : **organisation C — espace adaptatif**. La conversation est le fil conducteur ; le support technique prend plus d'espace quand la tâche le nécessite. Transitions cohérentes, repères stables et contrôle utilisateur.
Détails de l'écran validés précédemment :
- contexte accessible même replié ;
- conversation hybride, pas bulles de chat standards ;
- Tech Lead identifié par nom/rôle + symbole graphique propriétaire, sans portrait/robot ;
- réponse textuelle adaptée au niveau de raisonnement ; blocs de code possibles ; pas d'éditeur intégré complet au MVP ;
- transitions narratives et adaptatives ;
- progression globale toujours accessible, phase actuelle mise en évidence, pas de faux pourcentage de performance ;
- composition asymétrique et adaptative ;
- densité équilibrée : aérée en conversation, plus dense en mission ;
- scroll intelligent : auto-follow seulement si l'utilisateur est en bas, préserver lecture ancienne, indicateur de nouveaux messages ;
- historique chronologique discret, recherche à la demande, accès direct aux questions/réponses clés, pas de modification rétroactive des réponses envoyées ;
- autosave visible, états « Enregistrement… » / « Enregistré », pause/reprise et distinction brouillon/envoyé ;
- fin d'entretien avec transition narrative vers rapport indépendant ;
- desktop-first, adaptation tablette/mobile ; mobile adapté à la consultation/reprise/conversation, pas cible principale pour le code.
**Comportement du support technique validé : C — présence contextuelle adaptative.** Discret quand secondaire, visible quand utile, élargi lorsque central, contrôlable par l'utilisateur. Ne pas rouvrir A (toujours visible) / B (à la demande) sauf contradiction concrète.
**États de référence Figma pour la première itération validés : B — paire conversation (support discret) + mission (support élargi).** Ne pas rouvrir A (conversation seule) / C (défense en premier). Ne pas rouvrir layout C ni support C.
Hypothèse de maquette initiale : viewport desktop 1440 px, à confirmer au besoin sans remettre en cause le desktop-first.

## 17. Processus de conception et collaboration
Workflow : ateliers → brief Figma précis → génération de variantes IA → critique UX/DA → itérations → validation écran → extraction des tokens/composants réellement nécessaires → implémentation Cursor → comparaison visuelle → tests.
Figma est la référence visuelle. Cursor implémente ; il ne redéfinit pas spontanément la DA.
L'IA de Figma peut proposer, mais le rendu final doit être évalué sur l'identité, lisibilité, confort d'une session longue, cohérence, accessibilité et faisabilité React.
Ne pas accepter les éléments purement décoratifs ou les fonctionnalités non prévues.
La conception doit avancer écran représentatif par écran représentatif, avec design system progressif.
