# Easevent — backend

API de l'application Easevent : organiser un événement de bout en bout (invitations,
billets, paiements, messagerie, mini-site généré par IA).

Marché visé : Europe, lancement en France.

- Application mobile et web : dépôt [easevent_frontend](https://github.com/dosy237/easevent_frontend)
- Ce qu'il reste à faire avant la mise en ligne : [TODO.md](TODO.md)

## Démarrage rapide

Il faut Docker et Docker Compose.

```bash
cp .env.example .env
# renseigner SECRET_KEY et DB_PASSWORD dans .env
docker compose -f docker-compose.dev.yml up --build
```

L'API répond sur <http://localhost:8003>. Vérification :

```bash
curl http://localhost:8003/api/events/publics/
```

Compte de démonstration (plan Pro, événements, invités) :

```bash
docker compose -f docker-compose.dev.yml exec web python manage.py seed_demo
```

La commande affiche l'email et le mot de passe créés.

Détail : [docs/INSTALLATION.md](docs/INSTALLATION.md).

## Technique

| Élément | Choix |
| --- | --- |
| Langage | Python 3.11 |
| Cadre | Django 5.2, Django REST Framework |
| Base de données | PostgreSQL 15 |
| Cache, file de tâches, temps réel | Redis 7 |
| Tâches de fond | Celery (worker et planificateur) |
| Temps réel | Django Channels, servi par daphne |
| Authentification | JWT (accès 15 min, rafraîchissement 7 jours avec rotation) |
| Paiements | Stripe Checkout et Stripe Connect |

## Organisation du code

| Dossier | Rôle |
| --- | --- |
| `easevent/` | Réglages, routage principal, Celery, envoi des emails |
| `users/` | Comptes, connexion, vérification email et téléphone, données personnelles |
| `events/` | Événements, quotas par plan, équipe, souvenirs, statistiques |
| `invitations/` | Invitations par email et SMS, liste des invités, pages publiques |
| `rsvp/` | Questions posées aux invités et réponses |
| `tickets/` | Billets, QR code, scan à l'entrée, paiement, billets offerts |
| `baskets/` | Panier commun d'un événement |
| `subscriptions/` | Plans Gratuit, Standard, Pro |
| `messaging/` | Messagerie, temps réel, assistant IA, message à tous |
| `notifications/` | Notifications dans l'application, push, rappels |
| `social/` | Amis |
| `minisite/` | Mini-site généré par IA |
| `adminpanel/` | Administration, clés de service chiffrées, diagnostic |
| `analytics/` | Mesures d'usage |

## Documentation

| Document | Contenu |
| --- | --- |
| [TODO.md](TODO.md) | Tout ce qu'il reste à faire avant la mise en ligne |
| [docs/INSTALLATION.md](docs/INSTALLATION.md) | Lancer le projet en local, commandes utiles |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | Services, flux principaux, tâches planifiées |
| [docs/CONFIGURATION.md](docs/CONFIGURATION.md) | Variables d'environnement |
| [docs/TESTS.md](docs/TESTS.md) | Lancer les tests, état actuel |
| [docs/PLANS.md](docs/PLANS.md) | Plans d'abonnement : grille validée et écart avec le code |
| [docs/PAIEMENTS.md](docs/PAIEMENTS.md) | Stripe, commission, remboursements |
| [docs/DEPLOIEMENT.md](docs/DEPLOIEMENT.md) | Déploiement actuel et cible |
| [docs/LEGAL.md](docs/LEGAL.md) | Obligations pour un lancement en Europe |
| [docs/CLES_API.md](docs/CLES_API.md) | Saisir les clés de service sur le serveur |
| [docs/A_REPRENDRE.md](docs/A_REPRENDRE.md) | Notes historiques de mise en service |
