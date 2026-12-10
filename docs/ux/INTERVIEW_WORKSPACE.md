# UX — Workspace d'entretien

## État de référence
Premier écran Figma : entretien technique, échange en cours. Deux concepts ont été générés. L'identité visuelle est prometteuse ; l'utilisateur a validé l'organisation adaptative.
**États à itérer en premier (validé) : B — paire conversation (support discret) + mission (support élargi).** Ne pas commencer par conversation seule ni par défense de code.

## Règles validées
- Conversation comme fil conducteur.
- Espace asymétrique et adaptatif.
- Contexte toujours accessible, même replié.
- Conversation typographique, pas de bulles de chat génériques.
- Interlocuteur : nom/rôle + symbole graphique, sans portrait ni robot.
- Interaction textuelle au lancement.
- Zone de réponse confortable pour raisonnement développé.
- Code et supports contextuels affichables ; pas d'éditeur intégré complet.
- Progression globale toujours accessible, phase actuelle indiquée, pas de pourcentage de performance artificiel.
- Densité aérée en conversation, plus dense en mission.
- Scroll intelligent : suivre seulement si l'utilisateur est en bas ; préserver la lecture d'anciens messages ; proposer retour aux nouveaux.
- Historique chronologique discret, recherche à la demande, accès aux points clés ; réponses envoyées non modifiables rétroactivement.
- Autosave visible ; différencier brouillon et réponse envoyée.
- Pause/reprise sans pénaliser une interruption.
- Transition narrative vers un rapport indépendant en fin de session.
- Desktop-first ; tablette réorganisée ; mobile pour consultation/reprise/conversation.

## Éléments à retirer des maquettes actuelles
- Microphone et « prendre la parole ».
- Réécoute.
- Réglages audio.
Ces éléments contredisent la décision texte uniquement au lancement.

## À renforcer
- Champ de réponse textuel réel avec envoi clair.
- Indicateur de sauvegarde.
- Progression de phase.
- Accès au contexte.
- Hiérarchie conversation/support cohérente.
- État vide, chargement, erreur, interruption et reprise.

## Support technique (validé)
**C — présence contextuelle adaptative** : discret lorsqu'il est secondaire, visible lorsqu'il est utile, s'élargit lorsqu'il devient central ; contrôlable par le candidat. Voir `docs/decisions/WORKSHOP_DECISIONS.md`.
