# Prochaines étapes de travail

## Ordre de livraison validé
1. **v1 — parcours public one-shot** : offre → prompt IDE + conseils ; pas de compte, pas de stockage, pas de ZIP.
2. **Ensuite — MVP privé** : simulateur, import ZIP, rapport, profil (après v1 public).

Ne pas confondre séquençage et périmètre : le simulateur reste le cœur produit ; il est seulement livré en second.

## Composition public v1 validée
**A — une seule page outil à états** : saisie + résultat (prompt puis conseils) + ajustements sur place ; états vide → chargement → succès / erreur / budget. Pas de multi-écrans ni de landing obligatoire en v1.

## Vitrine public v1 validée
**B — présence éditoriale légère** : courte phrase + CTA secondaire discret pointant vers le simulateur privé ; pas de section marketing dédiée. Compatible atelier 37 sans densifier la page outil.

## Étape immédiate — cadrer puis designer le public v1
1. Trancher le prochain arbitrage de cadrage public (hiérarchie visuelle marque / saisie / résultat — voir Project store `docs/next-framing-question.md`).
2. Prototyper en Figma **la page outil unique** du parcours public (états empty / loading / success / error / budget), avec vitrine B discrète, dans le territoire DA déjà validé (public plus expressif/éditorial).
3. Couvrir les deux ajustements max (niveau, langue, complexité) **sur place**, et le fallback budget (template / indisponibilité).
4. Extraire tokens/composants réellement nécessaires depuis cette page publique.
5. Auditer le dépôt avant de figer stack/architecture pour la génération publique (provider, quotas, anti-abus).

## Reporté jusqu’au MVP privé
- Itération Figma du workspace d’entretien à partir de l’espace adaptatif C + support C, sur les états de référence **B — conversation (support discret) + mission (support élargi)** ; base visuelle variante 1 / 2 / recomposition encore ouverte.
- Retirer audio, zone de réponse textuelle entretien, autosave session, transitions conversation → mission → défense → rapport.
- Sandbox, import ZIP, profil de compétences, exercices ciblés.

## Ensuite (après public v1)
- Reprendre le design privé (C + C + B) puis transitions, rapport, parcours offre → diagnostic → préparation.
- Décomposer le MVP privé en slices verticales testables.

## Règle de progression
Ne pas élargir le public v1 vers le simulateur. Un arbitrage à la fois. Ne pas coder le produit sans demande explicite.
