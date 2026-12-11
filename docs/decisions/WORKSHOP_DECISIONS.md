# Journal des ateliers — décisions validées

Ce registre reprend les ateliers dans l'ordre. Il est volontairement compact mais doit empêcher toute revalidation inutile.

## Ateliers 01–10 — Fondations du simulateur
01. **C** — outil personnel pouvant devenir un produit ; compte privé personnel, démo publique isolée, utilisateurs futurs avec BYOK envisagé.
02. **C** — mission principale : simuler des entretiens techniques.
03. **A+B+C+D** — quatre modalités : entretien conversationnel, défi pratique, analyse/défense de code, simulation complète. Texte uniquement au lancement ; difficulté adaptative ; offre d'emploi comme point d'entrée ; session reprenable ; une seule active, annulable.
04. **C** — double mode : entraînement pédagogique avec retours à chaque étape ; simulation stricte sans correction pendant la session, rapport final.
05. **C** — personnalisation selon offre et niveau ; diagnostic initial léger ; questions structurées avec relances adaptatives.
06. **C** — rapport à chaque entretien + profil de compétences évolutif ; profil secondaire ; agrégation déterministe depuis les évaluations structurées.
07. **B privé / A public à cette étape** — exercices ciblés après simulation en privé ; pas de parcours d'apprentissage personnalisé en public. Cette portée publique a ensuite été simplifiée à l'atelier 26.
08. **C** — banque d'exercices contrôlée + génération IA si aucun exercice adapté ; qualité et validation humaine pour références.
09. **C** — exercices en situations professionnelles avec variantes, historique et difficulté adaptative ; pas de catalogue libre.
10. **C** — tests automatisés + analyse IA du code + grille explicite ; sandbox sécurisé requis ; tests cachés non exposés.

## Ateliers 11–20 — IDE externe, expérience professionnelle, candidatures
11. **MVP : prompt IDE externe + import ZIP** — pas d'éditeur intégré, pas de ZIP de projet généré/téléchargé ; le candidat travaille dans son IDE puis importe le projet terminé en ZIP. Deux modes : sans IA (limites de garantie à expliciter) et avec IA (évaluer usage critique, vérification, compréhension).
12. **B** — situation de travail professionnelle comme expérience centrale ; le parcours complet suit offre, échange technique, ticket réel, IDE externe, revue/défense, rapport.
13. **C** — interlocuteur principal continu + rôles secondaires occasionnels ; adaptation réelle à l'offre, au niveau et au contexte de recrutement.
14. **C** — approche hybride pour réalisme entreprise : faits vérifiés, pratiques probables, hypothèses explicitement marquées.
15. **C** — recherche externe enrichit l'offre (offres comparables, entreprise, marché) ; offre cible prioritaire.
16. **B** — diagnostic avant entretien ; lancement possible sans parcours de révision obligatoire.
17. **C** — évaluation par compétence, preuves, confiance, exemples ; inconnue si non évaluée.
18. **C** — rapport synthétique, visuel et détaillé, avec readiness poste, forces, lacunes, matrice, conseils entretien/CV, plan d'action 3–5 tâches.
19. **B** — dossier par offre avec entreprise, poste, lieu, annonce, analyse, sessions/rapports et CV associé ; pas de CRM complet.
20. **C** — profil professionnel permanent extrait du CV de base + versions CV par candidature ; ne jamais inventer.

## Ateliers 21–30 — CV, accès public, fournisseur IA, exercices
21. **B** — Devly propose des modifications concrètes de CV, acceptées/refusées individuellement ; pas de génération intégrale automatique. Public one-shot sans stockage.
22. **C** — parcours public sans compte, protection légère (rate limit, anti-bot, quotas, limites de fichiers si concernés) et suppression temporaire ; les fonctionnalités publiques seront ensuite encore réduites.
23. **C** — deux modes futurs : fournisseur Devly ou BYOK ; MVP un seul provider avec abstraction ; fonctions non-IA accessibles sans clé.
24. **Choix économique** — privilégier une API peu coûteuse, pay-as-you-go, un fournisseur initial, comparer qualité/coût sur scénarios réels. Cursor Pro ne constitue pas un crédit API pour Devly.
25. **C privé / plafond public** — demander accord avant dépassement du budget privé cible ; aucun dépassement automatique ; public strictement plafonné.
26. **Périmètre public simplifié** — une offre → prompt IDE + conseils ciblés ; aucun CV, ZIP, simulation, compte ou conservation.
27. **B** — prompt : contexte, objectifs, contraintes techniques, bonnes pratiques, critères d'acceptation ; préparer l'environnement sans coder la fonctionnalité.
28. **B** — assistant IDE comme mentor progressif, mais comportement non garanti techniquement par Devly.
29. **B** — conseils accompagnés d'importance, de maîtrise concrète et de pertinence pour l'offre ; pas de liens/exercices publics.
30. **A** — une page résultat, prompt d'abord, conseils ensuite, copie en un clic.

## Ateliers 31–40 — Personnalisation, contributions, données
31. **C** — détecter la séniorité ; laisser modifier ; si absente, l'indiquer sans inventer.
32. **C** — longueur du prompt adaptative à la complexité.
33. **C** — langue de l'offre détectée ; prompt/conseils dans cette langue ; changement possible.
34. **C** — génération initiale + max deux ajustements (niveau/langue/complexité) ; pas de chat libre ; ne recalculer que le nécessaire.
35. **C** — protections combinées : limites individuelles, IP, anti-bot, longueur offre, budget global journalier.
36. **C** — si budget public épuisé, prompt statique généré par template ; sinon indisponibilité.
37. **C** — parcours public utile seul et vitrine du simulateur privé.
38. **B** — contribution volontaire, consentement explicite ; données personnelles privées par défaut ; retrait selon politique.
39. **C** — contrôles automatiques de qualité/doublons/schéma/PII ; validation humaine pour exercices et rubriques de référence.
40. **C** — taxonomie hybride rôles, technologies, compétences, séniorité, situations, critères.

## Ateliers 41–50 — Intelligence marché et différenciation
41. **C** — fréquence, importance pondérée, temporalité et contexte ; démarrer fréquence + importance, temporalité plus tard.
42. **C** — comparer offre cible et marché, séparer exigences entreprise et tendances ; offre prioritaire ; provenance, date, confiance, limites.
43. **C** — contributions volontaires + sources externes autorisées + déduplication/qualité.
44. **C** — collecte adaptative, hebdomadaire si pertinente, consolidation mensuelle envisagée, décroissance des données anciennes.
45. **C** — si données faibles : comparer strictement, élargir graduellement, montrer échantillon/âge/confiance, exclure conclusions faibles.
46. **C** — confiance haute/moyenne/faible visible ; détails provenance, échantillon, date et limites à la demande ; calcul déterministe.
47. **C** — intelligence marché d'abord interne ; page publique seulement quand les données sont robustes.
48. **C** — taxonomie légère en parallèle, sans bloquer le simulateur.
49. **C** — amélioration continue via contributions consenties ; analyser qualité/calibration ; humain valide les changements importants.
50. **C** — différenciation : situations professionnelles réelles, IDE personnel, défense des choix, évaluation par preuves. Positionnement Frontend Readiness Lab.

## Ateliers 51–60 — Sécurité, progression, taxonomie
51. **C** — isolation renforcée du sandbox dès le départ, architecture évolutive. MVP privé personnel ; pas de ZIP public.
52. **C** — contrôles de sécurité progressifs et simples au début ; utiliser outils existants.
53. **B** — archive risquée : bloquer exécution, autoriser analyse statique si sûre ; rapport partiel explicite.
54. **C** — analyse statique professionnelle complète via outils existants : structure, TS, React/Next, lisibilité, complexité, tests, a11y, performance, sécurité, erreurs et pratiques.
55. **C** — profil de compétences évolutif et objectifs professionnels personnalisés.
56. **C** — objectifs recommandés par Devly ou créés par l'utilisateur ; contrôle utilisateur.
57. **C** — validation hybride : déclaration utilisateur puis preuves futures ; états à travailler/en cours/déclaré/confirmé/consolider.
58. **C** — taxonomie hiérarchique et extensible domaines/compétences/sous-compétences.
59. **C** — cinq niveaux (Découverte, Concepts, Opérationnel avec aide, Autonome, Maîtrise avancée) et trois dimensions (connaissances, pratique, autonomie).
60. **C** — profil par domaine + adéquation à un poste ; pas de probabilité d'embauche.

## Ateliers 61–70 — Évaluation, évolution technique, incertitude
61. **C** — pondération des compétences à partir de l'offre, séniorité, responsabilités et marché, avec explication.
62. **C** — absence de preuve = non évalué/inconnu, pas bon ou mauvais.
63. **C** — réévaluation adaptative selon ancienneté, fiabilité, variété et évolution.
64. **C** — technologies/pratiques versionnées ; préserver le contexte historique.
65. **C** — détection/proposition automatique, validation humaine des changements importants ; MVP manuel/simple.
66. **C** — sources : docs officielles/spécifications/standards, experts reconnus, communauté/équipe.
67. **C** — pratiques contradictoires : présenter alternatives et compromis selon contexte.
68. **C** — Devly peut challenger une réponse ; reconnaître qu'une autre solution est valable si justifiée.
69. **C** — expliciter confiance, vérifier sources, demander contexte ou s'abstenir si preuve faible.
70. **C** — grilles versionnées/calibrées avec critères observables ; historique, cohérence, pas de recalcul silencieux.

## Ateliers 71–80 — Place du progrès et identité visuelle
71. **C** — simulation reste le cœur ; profil/objectifs/recommandations mis à jour naturellement.
72. **C** — accueil orienté action : reprendre simulation, préparer candidature, démarrer ; aperçu progression.
73. **E** — direction artistique mêlant éditorial audacieux, chaleur humaine et interactions expérimentales sélectives ; public expressif, privé fonctionnel.
74–77. **Territoire et personnalité** — mélange rencontre, rigueur professionnelle, exploration et défi ; partenaire humain/intelligent, exigeant sans jugement arbitraire ; ton adaptatif selon contexte, sans prétendre ressentir des émotions humaines.
78. **C** — navigation privée stable et discrète, avec espaces de travail qui changent selon activité ; ne pas figer sidebar/topbar avant design.
79. **C** — UI d'entretien évolue par phase ; transitions cohérentes, prévisibles, sans perte de contexte.
80. **D** — présence du Tech Lead subtile pendant échange, plus visible à l'accueil/changements/moments clés ; identité constante, pas d'émotions simulées.

## Ateliers 81–90 — Progression, densité, navigation
81. **D** — progression globale toujours accessible + annonces contextuelles.
82. **D** — intensité visuelle adaptative : expressive aux transitions, naturelle en conversation, calme en tâche, concentrée en revue, éditoriale dans le rapport.
83. **D** — auto-layout intelligent selon contexte + réglages simples ; pas de drag-and-drop libre.
84. **B** — préférences simples persistées en privé (densité, panneaux, etc.) ; public léger.
85. **C** — animations discrètes pendant travail, expressives aux transitions, micro-interactions fonctionnelles ; reduced motion.
86. **C** — trois familles typographiques : expressive serif/display, sans lisible, monospace code ; proportions variables public/privé.
87. **C** — palette hybride naturelle/éditoriale, sans codes visuels IA ; couleurs finales non figées.
88. **C+A** — direction organique/naturelle + éditoriale : crème, sauge/forêt, terracotta/bordeaux, tons terreux ; humaine, douce, minimaliste.
89. **C** — navigation minimaliste contextuelle, intuitive, sans cacher les fonctions.
90. **C** — actions essentielles visibles, secondaires contextuelles, avancées découvrables.

## Ateliers 91–103 — Onboarding, accessibilité, design system
91. **C** — onboarding court, première action rapide, aide contextuelle, skippable ; public plus direct.
92. **B** — objectif WCAG 2.2 AA dès le départ ; pas de personnalisation avancée au début.
93. **C** — ton adaptatif : accueillant, naturel, professionnel, direct, pédagogique, factuel, encourageant sans flatterie artificielle.
94. **C** — erreurs : indices progressifs en entraînement, aucune correction en simulation stricte, rapport final hiérarchisé.
95. **C** — résultats : synthèse éditoriale + visualisations sélectives + preuves ; éviter fausse précision.
96. **C** — langage graphique hybride, éléments porteurs de sens, cohérence de forme/texture/composition.
97. **A+C, B ponctuel** — formes abstraites/organiques + typographie/annotations/symboles ; scènes humaines seulement si justifiées narrativement.
98. **C** — base d'icônes fonctionnelle personnalisée + symboles propriétaires ; pas d'icône si libellé suffit.
99. **C** — composants fonctionnels au minimalisme expressif ; pas d'apparence shadcn par défaut.
100. **C** — transitions narratives/contextuelles, discrètes pendant travail, composition change aux phases ; repères conservés, reduced motion.
101. **B** — MVP : thème clair/sombre si bien conçus, densité, lisibilité/confort ; pas de couleurs libres ni composition libre.
102. **C** — design system modulaire : fondations communes, composants partagés, compositions spécialisées public/privé/entretien/mission/rapport.
103. **A** — validation initiale par l'utilisateur seul, revue visuelle/fonctionnelle manuelle ; tests utilisateurs structurés plus tard.

## Décisions postérieures aux ateliers 103
- Outil principal de design : **Figma**.
- Méthode : prototypes progressifs ; écran représentatif, design system dérivé des cas réels, puis extension.
- Premier écran (workspace privé, quand on y revient) : entretien technique en cours.
- Deux variantes Figma ont été générées ; l'utilisateur a choisi l'organisation **C — espace adaptatif**.
- **Comportement du panneau de support technique = C — présence contextuelle adaptative** (confirmé) : discret lorsqu'il est secondaire, visible lorsqu'il est utile, s'élargit lorsqu'il devient central ; le candidat peut l'ouvrir/réduire. Ne plus présenter A/B/C comme ouvert.
- **États de référence Figma pour la première itération privée = B — paire conversation (support discret) + mission (support élargi)** (confirmé). Deux états liés dès la première itération ; ne pas commencer par conversation seule (A) ni par défense de code (C). Ne pas rouvrir l'organisation C ni le support C.
- **Ordre de livraison v1 = parcours public one-shot d’abord, MVP privé ensuite** (confirmé, 2026-12-10). Changement de **séquençage / priorité** uniquement : les frontières produit ne changent pas. Public reste offre → prompt IDE + conseils (pas de compte, pas de stockage, pas de ZIP). Privé (simulateur, ZIP, rapport, profil) vient après. Ne pas rouvrir sans risque concret (dérive de périmètre, contradiction atelier, ou blocage technique majeur). La base visuelle Figma privée (variante 1 / 2 / recomposition) reste ouverte mais **dépriorisée** tant que le design public v1 n’a pas ses propres écrans.
- **Composition d’écrans du parcours public v1 = A — une seule page outil à états** (confirmé, 2026-12-10). Saisie (CV optionnel + offre) et résultats sur la **même page à états** : vide → chargement → succès / erreur / budget épuisé ; ajustements niveau / langue / complexité **sur place**. Cohabitation = page unique à états, **pas** un layout dual permanent (voir cohabitation C immersive). Ne pas rouvrir B (deux écrans saisie→résultat) ni C (landing éditoriale puis outil) sans risque concret.
- **Vitrine du simulateur privé sur le public v1 = B — présence éditoriale légère** (confirmé, 2026-12-10). Sur la page outil unique : une courte phrase + CTA secondaire discret ; **pas** de bloc marketing dédié. Honore l’atelier 37 (utile seul **et** vitrine) sans densifier la page ni rejouer une landing. Ne pas rouvrir A (discret uniquement / quasi silencieux) ni C (vitrine proéminente / section dédiée) sans risque concret.
- **Placement de la vitrine B selon les états = B — pied discret dès l’état vide, aussi sur succès** (confirmé, 2026-12-10). Bandeau / pied léger dès empty ; repris sur succès ; absent ou minimal pendant loading. Ne pas exiger la vitrine sur erreur / budget (contrairement à l’option C écartée). **Sur succès :** le CTA vers le simulateur privé est une **promesse** — indiquer clairement « bientôt disponible », pas un accès live au produit privé. Ne pas rouvrir A (uniquement sur succès) ni C (tous les états stables) sans risque concret.
- **Premier viewport / état vide public v1 = marque + outil** (confirmé, 2026-12-10). Aligné sur la reco B antérieure (composition marque + outil) : le nom produit est un signal hero ; l’outil est immédiatement utilisable. Ne pas rouvrir « outil seul » ni « narration d’abord » sans risque concret.
- **Amendement de périmètre public v1 — CV optionnel + sorties enrichies** (direction utilisateur validée, 2026-12-10). Sur la page outil unique (composition A) :
  1. **État vide :** marque + outil ; l’utilisateur peut **optionnellement importer un CV** et **coller une offre d’emploi**.
  2. **Puis :** analyse en cours.
  3. **Résultats** qui incluent : (1) conseils sur l’offre **relativement au CV** ; (2) conseils sur le **CV** ; (3) génération d’un **prompt d’environnement d’exercices** lié à l’offre — **plusieurs exercices** couvrant des notions adaptées.
  - **Conservé :** public = v1 avant le privé ; composition A (page unique à états) ; vitrine B (présence éditoriale légère) ; pas de compte ; **pas de stockage durable** sauf nouvelle direction explicite ; pas de ZIP ; pas de simulation d’entretien.
  - **Tension documentée :** les ateliers 21/26 et le libellé historique « pas de CV sur le public » sont **amendés** pour le public v1 par cette direction utilisateur. Ne pas réappliquer silencieusement l’ancienne règle « aucun CV » ; ne pas inventer non plus de compte ni de conservation durable.
- **Hiérarchie de l’état succès public v1 = A — prompt multi-exercices d’abord, conseils ensuite (conditionnés au CV)** (confirmé, 2026-12-10). Sur le succès de la page outil unique : artefact IDE en tête ; puis les conseils. **Si CV fourni :** conseils offre↔CV et conseils CV. **Sans CV :** conseils ciblés sur l’offre seule (pas de blocs « relatifs au CV » / « sur le CV »). Prolonge l’atelier 30 (prompt d’abord) sans placeholders frustrants. Ne pas rouvrir B (conseils d’abord) ni C (blocs conseils toujours visibles en état « à compléter » sans CV) sans risque concret.
- **Artefact IDE succès public v1 = B — prompt d’environnement / setup (une seule copie) + index d’exercices scannable** (confirmé, 2026-12-10). Un prompt copiable prépare le projet / mentor (copie en un clic) ; à côté ou dessous, une liste courte scannable (titres + objectifs) des exercices couverts — **l’index n’est pas copié**. Une seule action IDE. Ne pas rouvrir A (pack unique mur de texte) ni C (un prompt copiable par exercice / mini-catalogue) sans risque concret.
- **Ordre interne des conseils (si CV) sous l’artefact IDE = A — offre↔CV d’abord, puis conseils CV** (confirmé, 2026-12-10). Sur le succès public v1 avec CV : après le prompt env + index, afficher d’abord le bloc d’adéquation offre / profil, puis le bloc d’améliorations CV. Sans CV : conseils offre seule (inchangé). Ne pas rouvrir B (CV d’abord) ni C (bloc fusionné unique) sans risque concret.
- **Contenu du prompt env/setup copié = C — setup + briefs complets** (confirmé, 2026-12-10). Le prompt copié vers l’IDE contient la préparation d’environnement / contrat mentor **et** les briefs complets de chaque exercice (consignes, contraintes, critères). L’index UI (titres + objectifs) reste scannable et **non copié**. Ne pas rouvrir A (setup + contrat mentor seulement) ni B (setup + titres/objectifs seulement) sans risque concret.
- **Barre qualité exercices public v1 (contrainte validée, non optionnelle)** (confirmé, 2026-12-10). Les exercices générés doivent être **utiles, cohérents et pertinents** par rapport à **l’offre d’emploi** et aux **stacks demandés**. Ce n’est pas un nice-to-have : c’est un critère de qualité produit à respecter dès la génération.
- **Mémoire du CV optionnel pendant la session publique = B — mémoire de session navigateur** (confirmé, 2026-12-10). Si un CV est fourni, il reste disponible **en mémoire de session du navigateur** pour les ajustements sur place (niveau / langue / complexité) ; il est **effacé à la fermeture d’onglet / au rechargement**. **Aucun stockage durable** (pas de localStorage persistant, pas de profil, pas de TTL serveur). Ne pas rouvrir A (requête seule / renvoyer le CV à chaque ajustement) ni C (mémoire serveur éphémère) sans risque concret.
- **Interaction du CTA « bientôt disponible » (vitrine B) = B — feedback local au clic** (confirmé, 2026-12-10). Un clic déclenche un message léger (**toast** ou **inline**) confirmant que le simulateur arrive bientôt ; **aucune collecte** (pas d’email / waitlist), **aucune navigation** hors page, pas de lien vers un privé live. Ne pas rouvrir A (libellé / état passif sans feedback) ni C (collecte d’intérêt / waitlist) sans risque concret.
- **Placement des contrôles d’ajustement (niveau / langue / complexité) = A — uniquement sur l’état succès, visibles près des résultats** (confirmé, 2026-12-10). Après la première génération : contrôles à côté / au-dessus de l’artefact IDE et des conseils ; **max deux** ajustements (atelier 34) ; **pas** de pré-réglages sur l’état vide (empty reste marque + saisie). Ne pas rouvrir B (pré-réglages dès empty + succès) ni C (succès seulement, derrière un panneau « Affiner » replié) sans risque concret.
- **Cohabitation saisie / succès public v1 = C — saisie cède la place aux résultats + chemin Modifier (immersif)** (direction utilisateur validée, 2026-12-10). Après l’analyse, la zone de saisie (CV optionnel + offre) **cède la place** aux résultats ; l’expérience doit se sentir **immersive** avec une **évolution visuelle** saisie → résultats (transition immersive, **pas** une cohabitation spatiale dense). L’utilisateur peut toujours **modifier après succès** via un chemin Modifier (même page). **Proche de l’option C** antérieure (saisie remplacée + chemin modifier). **Ne pas traiter comme A** (résumé replié toujours visible) **ni B** (champs complets toujours visibles). Ne réinterprète pas la composition A comme un layout dual permanent : cohabitation = **même page à états**, pas saisie + résultats simultanés en densifiant le succès.
- **Chemin « Modifier » après succès = A — réafficher la saisie à la place des résultats (même page)** (confirmé, 2026-12-10). Un geste « Modifier » fait céder les résultats à la zone CV + offre ; après une **nouvelle analyse**, les résultats reprennent la place (même logique immersive). Ne pas rouvrir B (panneau / tiroir d’édition par-dessus le succès) ni C (édition inline minimale sans quitter le succès) sans risque concret.
- **État loading public v1 = A — remplacement immersif** (confirmé, 2026-12-10). Pendant l’analyse, la saisie (CV optionnel + offre) **cède la place** à un état loading dédié (**marque + progression / statut**), puis au succès. Un seul premier plan à la fois ; cohérent avec cohabitation C et Modifier A. Ne pas rouvrir B (saisie visible figée + indicateur) ni C (overlay / voile sur la saisie) sans risque concret.
- **Barre différenciation expérience public v1 (contrainte validée, non optionnelle)** (confirmé, 2026-12-10). Le produit doit se démarquer par la **qualité d’animation** et la **direction artistique** : expérience **immersive**, pas une UI d’outil générique. Ce n’est pas un nice-to-have : c’est un critère de qualité produit à respecter dès le prototype public v1 (en restant aligné ateliers 85/100 : expressif aux transitions, reduced motion).
- **États erreur d’analyse et budget épuisé public v1 = A — remplacement immersif dédié (plein plan)** (confirmé, 2026-12-10). Comme loading / succès : un seul premier plan (marque + message + action) — erreur → réessayer / revenir à la saisie ; budget → « secours utile » (template) ou « pause rassurante » (sans template) selon atelier 36. Ne pas rouvrir B (retour immédiat à la saisie + bandeau inline) ni C (overlay / modal) sans risque concret.
- **Barre ton erreur / budget public v1 (contrainte validée, non optionnelle)** (confirmé, 2026-12-10). Rassurer l’utilisateur ; inviter à réessayer plus tard ; voix humaine avec humour léger et subtil — maximiser l’humanisation, pas le froid corporate.
- **Contenu de l’état budget épuisé quand un template est disponible = A — plan immersif « secours utile »** (confirmé, 2026-12-10). Marque + message rassurant (barre ton validée) + **prompt template copiable** — l’utilisateur repart avec quelque chose d’utile, pas seulement une excuse. Ne pas rouvrir B (message seul + invitation à revenir) ni C (succès dégradé avec bandeau « version template ») sans risque concret.
- **Barre préparation templates budget (contrainte validée, non optionnelle)** (confirmé, 2026-12-10). Préparer des templates qui couvrent un **large éventail de notions front-end** ; continuer à **rassurer** l’utilisateur sur cet état. Ce n’est pas un nice-to-have : c’est un critère de secours utile dès le public v1.
- **Contenu de l’état budget épuisé quand aucun template n’est disponible = A — plan immersif « pause rassurante »** (confirmé, 2026-12-10). Marque + message rassurant (barre ton validée) + CTA « réessayer plus tard » / revenir à la saisie — **sans** artefact copiable. Complète l’atelier 36 (template si possible, sinon indisponibilité) sans inventer un second secours utile. Ne pas rouvrir B (ressource légère hors prompt) ni C (retour forcé saisie + bandeau) sans risque concret.
- **Intention validée — matching non-IA pour le fallback public v1** (direction utilisateur, 2026-12-10). Quand une offre est collée : **préférer un matching déterministe** (mots-clés / règles contre une bibliothèque de templates FE) pour proposer des templates proches de certains rôles / technos — **sans appeler un LLM** pour ce matching. Limites à assumer vs un matching génératif ; conserver la barre ton humaine.
- **Portée du matching déterministe offre → templates = A — uniquement sur le fallback budget (« secours utile »)** (confirmé, 2026-12-10). Le matching déterministe sert à choisir / proposer le(s) template(s) le(s) plus proche(s) quand le budget est épuisé et qu’un template est disponible. Le chemin **succès reste génératif (IA)**. Ne pas rouvrir B (aussi enrichir le succès) ni C (matching déterministe seul pour l’offre → template, même en succès) sans risque concret.
- **Présentation du secours utile (budget + template) = A — prompt template seul (pas d’index scannable)** (confirmé, 2026-12-10). Le plan immersif reste marque + message rassurant + **une** copie du prompt template. **Pas** d’index titres/objectifs à côté (l’index scannable reste réservé au succès génératif B). Ne pas rouvrir B (prompt + index comme le succès) ni C (index seul sans prompt copiable) sans risque concret.
- **Comportement multi-match du matching déterministe (secours utile) = A — meilleur match auto (un seul prompt)** (confirmé, 2026-12-10). Si plusieurs templates matchent l’offre, le système choisit silencieusement le plus proche ; le plan reste marque + message + **une** copie. **Pas** de liste de choix ni de plusieurs boutons « copier ». Ne pas rouvrir B (liste courte 2–3 puis une copie) ni C (plusieurs prompts copiables en parallèle) sans risque concret.
- **Aucun match sous le seuil de pertinence = A — pause rassurante (comme « aucun template »)** (confirmé, 2026-12-10). Si la bibliothèque existe mais qu’**aucun** template n’atteint le seuil de pertinence pour l’offre collée : même plan immersif que budget sans template — marque + message rassurant + CTA réessayer / saisie — **sans** artefact copiable. Ne pas rouvrir B (template générique FE forcé) ni C (secours « match faible » explicite) sans risque concret.
- **Nombre d’exercices du pack succès génératif public v1 = B — 3 à 5 selon l’offre / les stacks** (confirmé, 2026-12-10). Le générateur choisit dans la fourchette selon la densité de l’offre et des stacks demandés ; l’index scannable et le prompt C (setup + briefs complets) suivent ce nombre. Honore la barre qualité (utiles / cohérents / pertinents) sans figer un quota trop rigide. Ne pas rouvrir A (3 fixes) ni C (2 légers) sans risque concret.
- **État UI pendant un ajustement (niveau / langue / complexité) sur le succès = B — succès reste visible + indicateur local** (confirmé, 2026-12-10). Pendant un recalcul d’ajustement (max deux, atelier 34), les résultats restent à l’écran ; un **indicateur local** près des contrôles signale le recalcul. **Pas** de loading immersif plein plan (A) ni d’overlay / voile (C). Distingue l’affinage du premier loading A. Ne pas rouvrir A ni C sans risque concret.
- **Échec d’un ajustement sur le succès = B — succès reste visible + erreur locale près des contrôles** (confirmé, 2026-12-10). Si un recalcul d’ajustement échoue, le **pack précédent reste** ; un **message d’erreur local** près des contrôles / de l’indicateur explique l’échec et propose de réessayer l’ajustement. **Pas** d’erreur immersif plein plan (A) ni de toast éphémère sans message durable (C). Prolonge l’indicateur local B ; l’erreur plein plan A reste réservée à la première analyse / budget. Ne pas rouvrir A ni C sans risque concret.
- **Quota d’ajustements épuisé (max deux) = B — contrôles visibles mais désactivés + message local** (confirmé, 2026-12-10). Une fois les deux ajustements utilisés, les contrôles **restent visibles** mais **désactivés** ; un **message local** (même zone que l’indicateur / l’erreur locale) explique la limite et **pointe vers Modifier** pour une nouvelle analyse. **Pas** de masquage des contrôles (A) ni de contrôles encore cliquables avec toast au clic (C). Prolonge le cluster local B ; Modifier A reste la porte pour un nouveau cycle. Ne pas rouvrir A ni C sans risque concret.
- **Remise du quota d’ajustements après Modifier → nouvelle analyse réussie = C — seulement si offre et/ou CV ont changé** (confirmé, 2026-12-10 ; correction utilisateur après A). Après Modifier A puis une **nouvelle analyse réussie** : remettre le quota à **deux** **uniquement** si l’**offre** et/ou le **CV** ont changé par rapport au pack précédent ; **mêmes entrées → ne pas remettre** le compteur. **Pas** A (remettre à deux à chaque nouvelle analyse) ni B (quota figé pour toute la session d’onglet). Complète le cluster quota B + Modifier A ; les plafonds anti-abus (rate limit / budget) restent distincts. Ne pas rouvrir A ni B sans risque concret.
- **Critère d’égalité offre / CV pour la remise du quota C = B — comparaison normalisée légère** (confirmé, 2026-12-10). Avant de juger « changé » : **trim** + **collapse** des espaces / sauts de ligne redondants sur l’offre et le texte CV. Contenu substantiellement identique après normalisation = **mêmes entrées** → pas de remise. **Pas** A (comparaison stricte caractère à caractère) ni C (empreinte / similarité sémantique agressive). Complète la remise C sans sémantique opaque ; casse / ponctuation hors scope de cette normalisation légère. Ne pas rouvrir A ni C sans risque concret.
- **Modifier → analyse avec offre/CV inchangés (après égalité B) = B — bloquer la ré-analyse ; garder le succès précédent + message local** (confirmé, 2026-12-10). Si après Modifier A l’utilisateur relance une analyse alors que l’offre et le CV sont **inchangés** après normalisation légère B : **pas** de nouvelle analyse (pas d’appel IA, pas de loading) ; **garder le succès précédent** ; **message local** (même esprit que quota/erreur locale B) — rien n’a changé ; modifier l’offre ou le CV pour relancer (et éventuellement récupérer le quota via remise C). **Pas** A (autoriser un nouveau tirage à entrées égales) ni C (confirmation explicite avant l’appel). Complète le cluster anti-boucle C+B ; aligne le feedback local déjà validé. Ne pas rouvrir A ni C sans risque concret.
- **Affordance du CTA d’analyse sur Modifier tant que offre/CV sont inchangés = B — CTA désactivé + hint local anticipé** (confirmé, 2026-12-10). Tant que l’égalité B dit « inchangé », le CTA d’analyse est **désactivé** avec un **hint local anticipé** près du bouton ; il se **réactive** dès qu’offre et/ou CV changent (après la même normalisation légère). **Pas** A (CTA cliquable puis application du blocage B au clic) ni C (confirmation avant le blocage). Prolonge le cluster blocage B + quota B (contrôles désactivés) ; évite un clic mort. Ne pas rouvrir A ni C sans risque concret.
- **Quitter Modifier sans nouvelle analyse = A — geste « Annuler / Retour » qui réaffiche le succès précédent** (confirmé, 2026-12-11). Contrôle **secondaire** sur l’écran Modifier ; **transition immersive inverse** (Modifier → succès) ; **éditions non analysées abandonnées**. **Pas** B (pas de geste dédié ; rester sur la saisie jusqu’à analyse / rechargement) ni C (auto-retour au succès si entrées inchangées après délai / blur). Complète Modifier A + CTA B : sortie lisible quand le CTA est désactivé. Ne pas rouvrir B ni C sans risque concret.
- **Annuler / Retour dirty = A — abandon immédiat sans confirmation** (confirmé, 2026-12-11). Même si dirty (égalité B = changé) : retour immersif inverse au succès précédent ; **brouillons perdus sans dialog**. **Pas** B (confirmation locale seulement si dirty) ni C (soft undo / toast « Reprendre »). Complète Annuler A sans modal ni second état brouillon. Ne pas rouvrir B ni C sans risque concret.
- **Placement du geste « Modifier » sur le succès = A — en tête des résultats / chrome du succès** (confirmé, 2026-12-11). Escape hatch **toujours visible sans scroll** (près du haut du plan succès). **Pas** B (groupé avec les contrôles d’ajustement) ni C (en bas après les conseils). Distingue sortie d’état (Modifier A) de l’affinage local (ajustements A) ; complète le chrome succès sans densifier la zone d’ajustement. Ne pas rouvrir B ni C sans risque concret.
- **Feedback après copie réussie du prompt = A — état du bouton seul** (confirmé, 2026-12-11). Sur succès génératif **et** secours utile : le contrôle « Copier » bascule temporairement en « Copié » / check. **Pas** B (toast / inline) ni C (bouton + toast). Confirmation collée à l’action primaire ; distinct du feedback vitrine B (toast/inline). Ne pas rouvrir B ni C sans risque concret.
- **Feedback après échec de copie du prompt = A — état d’échec sur le bouton seul** (confirmé, 2026-12-11). Sur succès génératif **et** secours utile : le contrôle bascule temporairement en « Impossible de copier » ; le **clic suivant = réessai**. **Pas** B (toast / inline) ni C (bouton + toast). Même canal que le succès copie A ; pas de second canal. Ne pas rouvrir B ni C sans risque concret.
- **Apport du CV optionnel (empty / Modifier) = C — coller et/ou fichier** (confirmé, 2026-12-11). L’utilisateur peut **coller du texte** et/ou **déposer un fichier** (PDF/DOCX → texte extrait) ; **une seule source de vérité texte** pour la mémoire session B et l’égalité B. **Pas** A (texte seul) ni B (fichier seul). Complète l’amendement CV optionnel sans inventer de stockage durable ni de ZIP. Ne pas rouvrir A ni B sans risque concret.
- **Présentation UI des deux canaux CV (empty / Modifier) = A — zone texte + geste secondaire « Importer un fichier »** (confirmé, 2026-12-11). Textarea primaire ; import PDF/DOCX en lien ou bouton secondaire ; le fichier remplit la **même** source de vérité texte. **Pas** B (deux zones distinctes empilées / côte à côte) ni C (surface unifiée coller-ou-déposer). Honore l’apport C sans densifier empty / Modifier ; anti-clutter pour un CV optionnel. Ne pas rouvrir B ni C sans risque concret.
