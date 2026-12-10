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
Public : arrêt strict au plafond. Si budget épuisé et template disponible : **A — « secours utile »** (message rassurant + prompt template copiable). Templates à préparer sur un **large éventail de notions front-end**. Sinon **A — « pause rassurante »** (message rassurant + CTA réessayer / saisie, sans artefact). **Intention validée :** pour le fallback, quand une offre est collée, **préférer un matching déterministe** (mots-clés / règles vs bibliothèque FE) **sans LLM** pour proposer des templates proches — limites vs matching génératif ; ton humain ; portée exacte (budget seul vs aussi succès) encore ouverte.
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
