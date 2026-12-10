# Gouvernance du design system

## Méthode
Prototypes progressifs : établir les fondations nécessaires, concevoir des écrans représentatifs, observer les besoins réels, formaliser tokens et composants, puis étendre.

## Fondations partagées
- Couleurs sémantiques.
- Typographie.
- Espacements.
- Rayons, bordures et surfaces.
- Ombres uniquement si utiles.
- Iconographie et symboles.
- Breakpoints.
- Focus, contrastes, reduced motion.

## Compositions spécialisées
- Public one-shot.
- Espace privé.
- Conversation d'entretien.
- Mission technique.
- Défense/revue de code.
- Rapport.

## Règles composants
- Rechercher avant de créer.
- Un composant partagé doit avoir plusieurs usages réels ou une responsabilité transversale claire.
- Les composants métier peuvent être spécialisés.
- Les variantes doivent correspondre à un besoin fonctionnel documenté.
- Ne pas abstraire trop tôt.
- Éviter la duplication visuelle et fonctionnelle.
- Ne pas exposer les styles par défaut d'une bibliothèque.

## Validation
- Revue manuelle de chaque écran par l'utilisateur au départ.
- Vérifier responsive, états, clavier, focus, contraste, lecteurs d'écran.
- Comparer implémentation et Figma.
- Tests utilisateurs structurés lorsque d'autres utilisateurs seront disponibles.
