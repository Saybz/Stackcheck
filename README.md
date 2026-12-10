# Stackcheck

Dépôt public de framing / décisions produit pour **Stackcheck**.

- **Produit / dépôt :** Stackcheck (`Saybz/Stackcheck`)
- **Noms de travail antérieurs :** Frontend Readiness Lab, Dryrun, Devly (interne — pas une marque validée)
- **Contenu :** passation Product Discovery (ateliers 01–103), contraintes UX/DA/sécurité/IA, instructions agents Cursor
- **Hors périmètre de ce dépôt pour l’instant :** implémentation de l’application produit

Ce n’est **pas** le monorepo applicatif ; c’est la mémoire de décisions et le point de reprise conception.

## Démarrage

1. Lire `AGENTS.md`.
2. Lire `docs/00_MASTER_CONTEXT.md` en entier : source de vérité consolidée.
3. Lire `CURSOR_INITIALIZATION_PROMPT.md` et le coller dans le chat de l’agent Cursor.
4. Demander à l’agent un état des lieux, sans reposer les décisions déjà validées.
5. Consulter `docs/decisions/OPEN_DECISIONS.md` pour les seuls points encore ouverts.

## Hiérarchie des sources de vérité

1. Décisions explicitement validées par l’utilisateur dans le journal des ateliers.
2. `docs/00_MASTER_CONTEXT.md` qui les consolide.
3. Documents spécialisés du dossier.
4. Code existant du dépôt applicatif (quand disponible), à inspecter avant toute proposition d’architecture.
5. Hypothèses de l’agent, toujours identifiées comme telles.

En cas de contradiction, ne pas choisir silencieusement : signaler le conflit, citer les deux éléments et demander un arbitrage uniquement si la décision ne peut pas être déduite des décisions explicites.

## Important

- **Stackcheck** est le nom produit/dépôt actuel. Les mentions **Devly**, **Dryrun** ou **Frontend Readiness Lab** dans les journaux d’ateliers sont historiques.
- Le produit n’est pas une certification reconnue et ne garantit pas un recrutement.
- Le périmètre MVP privé est personnel, utilisé initialement par une seule personne.
- Le parcours public est volontairement très limité : une offre d’emploi → un prompt pour IDE externe + des conseils ciblés. Aucun compte, CV, ZIP ou entretien public dans ce parcours.
- **Dernière décision validée :** organisation entretien **C — espace adaptatif** + panneau support **C — présence contextuelle adaptative**.
