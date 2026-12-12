# Architecture IA et budget

## MVP
- Un fournisseur IA derrière une interface provider.
- BYOK plus tard.
- Distinguer tâches IA et tâches déterministes.
- Pré-générer et stocker les questions/rubriques lorsque possible.
- Pas d'appel IA pour consulter/agréger le profil.
- Prompt IDE assemblé depuis template et données structurées quand possible.
- N'envoyer que les fichiers pertinents ; exclure node_modules, .next, dist, builds et fichiers volumineux inutiles.

## Budget
Cible de travail : 0,10 USD par simulation complète, non garantie.
Alerte indicative à 0,07 USD.
À 0,10 USD : demander explicitement l'accord avant dépassement en privé.
Public : arrêt strict au plafond. Si budget épuisé et template **pertinent** disponible : **A — « secours utile »** (message rassurant + prompt template copiable ; **présentation = A — prompt seul, pas d’index** ; **multi-match = A — meilleur match auto, un seul prompt**). Templates à préparer sur un **large éventail de notions front-end**. Sinon **A — « pause rassurante »** (message rassurant + CTA réessayer / saisie, sans artefact) — y compris si la lib existe mais qu’**aucun** template n’atteint le seuil (**seuil = A — comme aucun template**). **Matching déterministe (sans LLM) = A — uniquement sur le fallback budget (« secours utile »)** pour choisir le template le plus proche ; le **succès reste génératif (IA)** avec un pack de **B — 3 à 5 exercices** selon l’offre / les stacks (briefs complets C ; coût/latence variables) ; les **ajustements** (max deux) restent sur le succès avec **indicateur local (B)** — pas de rejeu du loading plein plan ; en **échec d’ajustement = B** (succès visible + erreur locale près des contrôles, pack précédent conservé) — pas de rejeu de l’erreur plein plan A ; **quota épuisé = B** (contrôles visibles désactivés + message local → Modifier) ; **remise quota après Modifier = C** (remettre à deux seulement si offre et/ou CV changés ; mêmes entrées → ne pas remettre) ; **égalité offre/CV = B** (normalisation légère trim + collapse whitespace — déterministe, pas de LLM) ; **mêmes entrées après Modifier = B** (bloquer la ré-analyse ; garder succès + message local — **aucun** nouvel appel IA) ; **affordance CTA Modifier inchangé = B** (CTA désactivé + hint anticipé — **aucun** appel tant qu’égalité B) ; **quitter Modifier sans analyse = A** (Annuler / Retour → succès précédent ; **aucun** appel IA ; éditions abandonnées) ; **Annuler dirty = A** (abandon immédiat sans confirmation — **aucun** appel IA ; brouillons perdus) ; **placement Modifier sur succès = A** (tête / chrome ; escape hatch sans scroll — pas d’impact coût) ; **feedback copie réussie = A** (état du bouton seul — pas d’impact coût) ; **feedback échec copie = A** (état d’échec sur le bouton seul ; clic suivant = réessai — pas d’impact coût) ; **apport CV = C** (coller et/ou fichier PDF/DOCX → texte ; une source de vérité texte — extraction locale / déterministe, pas un second modèle IA) ; **présentation canaux CV = A** (zone texte + Importer secondaire ; fichier → même texte — pas d’impact coût) ; **erreur import CV = A** (message local près du geste ; texte conservé ; réessai — pas d’appel IA) ; **état UI pendant extraction CV = A** (indicateur local près du geste + transition immersive DA-cohérente ; empty/Modifier visibles ; import désactivé ; texte inchangé jusqu’au résultat — extraction locale / déterministe, **pas** de rejeu du loading plein plan ni d’appel IA) ; **import CV réussi = A** (remplace systématiquement ; import prioritaire — pas d’appel IA) ; **CTA analyse si offre vide = B** (désactivé + hint anticipé ; CV optionnel — **aucun** appel IA tant qu’offre vide) ; **hiérarchie offre/CV = A** (offre primaire, CV secondaire ; même ordre empty/Modifier) ; **placement CTA analyse = A** (offre → CV → CTA — pas d’impact coût) ; **disclosure CV = B** (replié par défaut, déplié si texte — pas d’impact coût) ; **placement « Ajouter un CV » (replié) = A** (entre offre et CTA — pas d’impact coût) ; **re-collapse / clear CV = A** (auto-repli si texte vidé + « Retirer » si texte présent — pas d’appel IA) ; **disposition Annuler/CTA Modifier = A** (rangée bas de pile ; empty = CTA seul — pas d’impact coût) ; **interruption loading immersif = B** (Annuler secondaire → empty ou succès précédent ; **aucun** nouvel appel IA ; abort de l’appel en cours — coût partiel possible) ; limites vs matching génératif ; ton humain.
Répartition indicative :
- offre/CV 0,01 $
- préparation 0,01 $
- conversation 0,035 $
- analyse code 0,025 $
- rapport 0,01 $
- réserve 0,01 $

Mesurer par étape : tokens input/output, cache, nombre d'appels, retries, taille de contexte, fichiers analysés et coût final.
Ne pas confondre abonnement Cursor/Claude Code et budget API de l'application.
Le fournisseur/modèle final reste à benchmarker selon qualité française, code review, robustesse prompt injection, latence et coût réel.
