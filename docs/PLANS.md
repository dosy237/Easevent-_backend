# Plans d'abonnement

## Grille validée (30 décembre 2026)

| | Gratuit | Standard | Pro |
| --- | --- | --- | --- |
| Prix mensuel | 0 € | 9,99 € | 24,99 € |
| Prix annuel | 0 € | 99,90 € | 249,90 € |
| Événements par mois | 5 | illimité | illimité |
| Invités par événement | 50 | 500 | illimité |
| Générations de mini-site par événement | 2 | 15 | illimité |
| Export de la liste d'invités | non | oui | oui |
| Assistant IA et message à tous | non | oui | oui |
| Mini-site sans marque Easevent | non | non | oui |
| Commission sur les billets | 5 % | 3 % | 1,5 % |

L'équipe, les statistiques et les finances restent ouvertes à tous les plans.

Les trois taux de commission restent à confirmer. Ils doivent être réglables sans redéploiement.

## Écart avec le code actuel

| Règle | Dans le code | Cible | Où |
| --- | --- | --- | --- |
| Événements par mois, Gratuit | 1 | 5 | `PLAN_EVENT_LIMITS`, `easevent/settings.py` |
| Générations de mini-site, Gratuit | 3 | 2 | `MINISITE_GENERATION_LIMITS`, `easevent/settings.py` |
| Invités par événement | 50 / 500 / illimité | inchangé | `PLAN_GUEST_LIMITS` |
| Export des invités | Standard et Pro | inchangé | `EXPORT_PLANS`, `invitations/organizer_views.py` |
| Assistant IA | ouvert à tous | Standard et Pro | `messaging/assistant.py` |
| Message à tous | ouvert à tous | Standard et Pro | `events/team_views.py` |
| Mini-site sans marque | n'existe pas | Pro | à créer |
| Commission | 3 % pour tous | selon le plan | `PLATFORM_FEE_PERCENT`, `tickets/stripe_service.py` |
| Textes des plans affichés | anciens chiffres | à aligner | `PLANS`, `subscriptions/services.py` |

## Comment les limites sont appliquées aujourd'hui

Le serveur fait foi. Il refuse l'action avec un code, que l'application traduit en invitation
à changer de plan (`utils/plans.js` côté frontend).

| Code renvoyé | Cas |
| --- | --- |
| `plan_event_limit` | Quota d'événements du mois atteint |
| `plan_limit` | Nombre d'invités ou de générations dépassé |
| `plan_required` | Fonction réservée à un plan payant |

Le plan d'un utilisateur est dans `User.subscription_plan`. Seuls les webhooks Stripe le
modifient (`subscriptions/services.py`), jamais l'application.

## Travail à faire

Les règles sont dispersées dans trois fichiers et le nom des plans est répété. Cible :

1. Un registre unique des droits : limites, fonctions réservées et taux de commission par plan.
2. Une seule fonction de vérification, appelée partout.
3. Des valeurs modifiables depuis l'administration.
4. Une route qui renvoie les droits de l'utilisateur, pour que l'application verrouille
   les écrans avant le refus du serveur.
5. La commission enregistrée sur le billet au moment de l'achat : un changement de plan ne
   modifie pas les ventes passées.
6. Un test par limite et par plan.

## Règles à trancher

| Question | Proposition |
| --- | --- |
| Retour au plan Gratuit avec plus de 50 invités | Rien n'est supprimé, les ajouts sont bloqués |
| Retour au plan Gratuit avec l'assistant activé | Coupé à la fin de la période payée |
| Paiement de l'abonnement en échec | Droits conservés pendant la période de relance de Stripe, puis plan Gratuit |
| Événements déjà créés au-delà du quota | Conservés, seule la création est bloquée |
