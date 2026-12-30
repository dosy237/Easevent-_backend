# Tests

## Lancer les tests du backend

La pile de développement doit tourner (voir [INSTALLATION.md](INSTALLATION.md)).

```bash
docker compose -f docker-compose.dev.yml exec web python manage.py test
```

Une application ou un test précis :

```bash
docker compose -f docker-compose.dev.yml exec web python manage.py test tickets
docker compose -f docker-compose.dev.yml exec web python manage.py test tickets.tests.TicketFlowTest
```

Les tests créent leur propre base (`test_<DB_NAME>`) et la détruisent à la fin. Ils
n'appellent aucun service externe : Stripe, Twilio et les modèles d'IA sont simulés.

Pendant les tests, `easevent/settings.py` bascule seul sur un cache en mémoire, des tâches
Celery exécutées sur place et un hachage rapide des mots de passe.

## État au 30 décembre 2026

| | |
| --- | --- |
| Tests | 324 |
| Réussis | 323 |
| Échec | 1 |
| Durée | environ 30 secondes |

Échec connu : `adminpanel.tests.AdminPanelTest.test_annonces`. Le test appelle Cloudinary
sans le simuler et échoue quand `CLOUDINARY_CLOUD_NAME` est vide. À corriger en simulant
l'appel.

## Répartition

| Application | Fichiers de tests |
| --- | --- |
| `events` | `tests.py`, `tests_engagement.py`, `tests_fx_tz.py`, `tests_lifecycle.py`, `tests_quota.py`, `tests_team.py`, `tests_video.py` |
| `tickets` | `tests.py`, `tests_gifts.py`, `tests_mobile_money.py` |
| `messaging` | `tests.py`, `tests_assistant.py`, `tests_realtime.py` |
| `adminpanel` | `tests.py`, `tests_aliases.py`, `tests_key_checks.py`, `tests_keys.py`, `tests_seed_demo.py` |
| `users`, `invitations`, `rsvp`, `baskets`, `subscriptions`, `notifications`, `social`, `minisite`, `analytics` | `tests.py` |
| `easevent` | `tests_mail.py` |

## Ce qui manque

| Manque | Détail |
| --- | --- |
| Tests dans la CI | `.github/workflows/deploy.yml` les saute. Il faut un service PostgreSQL dans le workflow. |
| Mesure de couverture | Aucune. À ajouter avec `coverage`. |
| Tests du frontend | Aucun test, aucun outil installé |
| Tests de bout en bout | Aucun parcours complet (inscription, création d'événement, achat de billet) |
| Tests des plans | Un test par limite et par plan, à écrire avec le registre des droits |

## Écrire un test

- Un fichier `tests.py` ou `tests_<sujet>.py` dans l'application concernée.
- Hériter de `django.test.TestCase`, comme les tests existants.
- Simuler tout appel externe avec `unittest.mock.patch`.
- Un test ne doit dépendre d'aucune variable du `.env`.
