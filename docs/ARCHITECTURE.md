# Architecture

## Vue d'ensemble

```
 Application mobile (Android, iOS)        Version web
 Expo / React Native                      Expo web, servie par nginx
              \                             /
               \   HTTPS (REST, JWT)       /
                \  WebSocket /ws/         /
                 v                       v
        +-----------------------------------+
        |  nginx (HTTPS, proxy inverse)     |
        +---------+---------------+---------+
                  |               |
           +------v-----+   +-----v------+
           |    web     |   |  realtime  |
           |  gunicorn  |   |   daphne   |
           | API REST   |   | WebSocket  |
           +------+-----+   +-----+------+
                  |               |
        +---------v---------------v---------+
        |  PostgreSQL            Redis      |
        +---------^---------------^---------+
                  |               |
           +------+-----+   +-----+-------+
           |   celery   |   | celery-beat |
           |   worker   |   | planificat. |
           +------------+   +-------------+
```

En développement, un seul processus (`runserver`, fourni par daphne) sert l'API et le
WebSocket : le service `realtime` n'existe pas dans `docker-compose.dev.yml`.

## Services externes

| Service | Usage | Sans clé |
| --- | --- | --- |
| Stripe | Billets, abonnements, versement aux organisateurs | Paiements désactivés |
| Fournisseur d'emails | Vérification de compte, invitations, rappels | Aucun email envoyé |
| Twilio | SMS d'invitation, vérification du numéro | Invitation créée, SMS non envoyé |
| Cloudinary | Vidéos des événements | Envoi de vidéo indisponible |
| Gemini, Groq, OpenRouter, Mistral | Mini-site et assistant | Génération indisponible |
| Expo Push | Notifications push | Notifications dans l'application seulement |
| Google Maps | Adresses et cartes | OpenStreetMap |
| Notch Pay | Mobile Money | Choix masqué (cas voulu pour l'Europe) |

Les clés se lisent dans l'environnement, ou chiffrées en base depuis l'administration
(`adminpanel/keys.py`). La valeur en base l'emporte, sans redémarrage.

## Flux principaux

### Connexion

1. `POST /api/auth/login/` renvoie un jeton d'accès (15 min) et un jeton de rafraîchissement (7 jours).
2. Le client renouvelle l'accès par `POST /api/auth/token/refresh/`. Le jeton de
   rafraîchissement change à chaque usage, l'ancien est mis en liste noire.
3. Mots de passe hachés en Argon2.

### Billet payant

1. `POST /api/events/<id>/tickets/` crée un billet « en attente ».
2. `POST /api/tickets/<id>/checkout/` renvoie l'adresse de la page Stripe Checkout.
3. Stripe appelle `POST /api/stripe/webhook/`. La signature est vérifiée.
4. Le billet passe à « généré » sous verrou sur l'événement, pour ne pas dépasser la capacité.
5. L'application interroge le billet jusqu'à sa génération.

Le client ne peut jamais marquer un billet comme payé : seul le webhook le fait.

### Invitations

1. L'organisateur envoie une liste d'emails ou de numéros (100 par envoi au plus).
2. Celery envoie par vagues de 20, toutes les 15 secondes.
3. Le lien `/i/<jeton>/` ouvre l'application, ou une page web si elle n'est pas installée.
4. Le jeton est rattaché au compte à la connexion.

### Messagerie en temps réel

1. Le client ouvre `/ws/` et s'authentifie par son premier message (le jeton n'est jamais dans l'adresse).
2. Messages, indicateur de saisie, accusés de lecture et badges arrivent par ce canal.
3. Sans WebSocket, l'application interroge l'API toutes les 4 secondes.

### Mini-site

1. `POST /api/events/<id>/minisite/generate/` lance une génération (tâche Celery).
2. Plusieurs modèles se relaient : direction artistique, rédaction, critique.
3. Six propositions sont renvoyées, l'organisateur en choisit une puis la retouche.

## Tâches planifiées

| Tâche | Fréquence | Rôle |
| --- | --- | --- |
| `notifications.tasks.send_event_reminders` | chaque heure, à la minute 5 | Rappels J-7, J-1, jour J |
| `notifications.tasks.send_daily_summaries` | 20 h 00 | Bilan des confirmations pour les organisateurs |
| `invitations.tasks.retry_stuck_deliveries` | toutes les 10 minutes | Relance un envoi resté bloqué |
| `notifications.tasks.nightly_cleanup` | 3 h 30 | Billets et invitations expirés, notifications de plus de 90 jours |

Heure de référence : Europe/Paris.

## Routes de l'API

| Préfixe | Application |
| --- | --- |
| `/api/auth/` | `users` |
| `/api/events/` | `events`, `rsvp`, `minisite` |
| `/api/invitations/`, `/api/users/search/` | `invitations` |
| `/api/tickets/`, `/api/gifts/`, `/api/payments/`, `/api/stripe/webhook/` | `tickets` |
| `/api/baskets/` | `baskets` |
| `/api/subscriptions/` | `subscriptions` |
| `/api/conversations/` | `messaging` |
| `/api/notifications/` | `notifications` |
| `/api/friends/` | `social` |
| `/api/admin/` | `adminpanel` |
| `/i/<jeton>/`, `/e/<id>/` | Pages web publiques d'invitation et de partage |

La liste complète est dans la documentation interactive : `/api/docs/` quand `DEBUG=True`.

## Sécurité en place

- Limitation du nombre de requêtes par usage (connexion, inscription, envoi d'invitations, paiements).
- Numéros de téléphone des invités chiffrés en base.
- Webhooks de paiement signés et vérifiés.
- Photos de la messagerie servies par lien signé.
- Documentation de l'API coupée en production.
- Base de données et Redis non exposés sur Internet.
