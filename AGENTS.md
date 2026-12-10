# Instructions permanentes pour les agents

## Avant toute tâche
- Lire `docs/00_MASTER_CONTEXT.md` et les documents spécialisés concernés.
- Inspecter le dépôt, les conventions, les composants et les décisions déjà présentes avant de créer ou modifier quoi que ce soit.
- Ne jamais demander à l'utilisateur de revalider une décision déjà explicitement validée.
- Ne pas supposer qu'une idée évoquée est une décision : vérifier le statut dans `docs/decisions/WORKSHOP_DECISIONS.md` et `OPEN_DECISIONS.md`.

## Méthode de décision
Pour toute proposition structurante :
1. Énoncer les hypothèses.
2. Signaler explicitement les ambiguïtés, contradictions et informations manquantes.
3. Présenter au moins 2 ou 3 options avec avantages/inconvénients lorsqu'un arbitrage est nécessaire.
4. Donner une recommandation argumentée, sans décider à la place de l'utilisateur.
5. Poser une seule question à la fois.
6. Une fois la réponse donnée, enregistrer la décision dans le document approprié et mettre à jour les documents impactés.

## Règles produit
- Ne pas élargir le MVP sans validation explicite.
- Distinguer MVP privé, expérience publique one-shot et évolutions futures.
- Le parcours public ne doit pas être confondu avec le simulateur privé.
- Le simulateur est le cœur du produit ; la progression et le profil de compétences le renforcent, sans transformer le produit en catalogue de cours.
- Ne jamais présenter les scores comme une probabilité d'embauche.
- Ne jamais inventer des compétences, expériences ou éléments de CV.
- Ne pas présenter une pratique de recrutement supposée comme un fait vérifié.

## Règles UX/UI
- Direction artistique organique, éditoriale, humaine, calme et distinctive.
- Éviter les clichés visuels SaaS/IA : dégradés violets/bleus, glow, glassmorphism, robots, dashboards génériques, cartes décoratives.
- Chaque élément visuel doit avoir une raison fonctionnelle ou narrative.
- Respecter l'objectif WCAG 2.2 AA.
- Avant de créer un composant, rechercher s'il existe déjà.
- Les variantes doivent répondre à un besoin réel, pas à une préférence ponctuelle.
- Le design system doit évoluer à partir de prototypes réels, pas d'une bibliothèque abstraite créée sans cas d'usage.
- Le Figma constitue la référence visuelle validée ; ne pas inventer une autre direction artistique.

## Règles techniques et sécurité
- Ne jamais exécuter du code importé sur le serveur principal.
- Les archives ZIP et leurs contenus sont des données non fiables.
- Défense en profondeur contre prompt injection, SSRF, XSS, CSRF, injection SQL, zip slip, secrets exposés et accès inter-utilisateurs.
- Le modèle IA ne doit jamais être l'autorité de sécurité ou de permission.
- Pas de secrets dans le navigateur, les logs, les prompts ou les archives de travail.
- Toute exécution de code doit se faire dans un environnement éphémère, isolé et sans accès réseau par défaut.
- Ne pas prétendre détecter de manière fiable si un candidat a utilisé une IA externe.
- Ne pas installer de dépendance sans expliquer sa nécessité et son coût de maintenance.

## Qualité et livraison
- Couvrir les états loading, empty, error, success et interruption lorsque pertinents.
- Tester les parcours et les règles métier, pas uniquement le rendu heureux.
- Documenter les décisions d'architecture importantes dans un ADR.
- Mettre à jour la documentation affectée par chaque changement.
- Signaler clairement ce qui est terminé, partiel, simulé ou futur.
- Ne jamais déclarer une fonctionnalité opérationnelle si elle n'a pas été implémentée et vérifiée.
