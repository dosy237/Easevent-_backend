# Configuration

Toute la configuration passe par des variables d'environnement, lues dans `.env`
(modèle : [`.env.example`](../.env.example)). Les réglages sont dans `easevent/settings.py`.

Une variable vide désactive la fonction correspondante, sans erreur.

## Obligatoires

| Variable | Rôle |
| --- | --- |
| `SECRET_KEY` | Signature des jetons et chiffrement des numéros de téléphone. Ne jamais la changer en production. |
| `DB_NAME`, `DB_USER`, `DB_PASSWORD`, `DB_HOST`, `DB_PORT` | Connexion PostgreSQL |
| `ALLOWED_HOSTS` | Noms de domaine acceptés, séparés par des virgules |

## Django

| Variable | Défaut | Rôle |
| --- | --- | --- |
| `DEBUG` | `False` | Mode développement. Toujours `False` en production. |
| `BASE_URL` | `http://127.0.0.1:8003` | Adresse du serveur |
| `PUBLIC_BASE_URL` | `BASE_URL` | Adresse publique en HTTPS : liens des emails, des PDF, retours Stripe |
| `FRONTEND_URL` | vide | Adresse de la version web. Vide : les liens des emails ouvrent des pages du backend. |
| `CORS_ALLOWED_ORIGINS` | `localhost:3000` | Origines autorisées de la version web |
| `CORS_ALLOW_ALL_ORIGINS` | valeur de `DEBUG` | Ne jamais activer en production |
| `CSRF_TRUSTED_ORIGINS` | `PUBLIC_BASE_URL` | Origines des formulaires des pages web |
| `SECURE_HSTS_SECONDS` | `0` | `31536000` une fois le site servi uniquement en HTTPS |
| `API_DOCS` | valeur de `DEBUG` | Expose `/api/docs/` |
| `SERVE_MEDIA` | `True` | Django sert `/media/`. `False` quand nginx ou un stockage objet s'en charge. |

## Redis

| Variable | Rôle |
| --- | --- |
| `REDIS_URL` | Adresse complète. Dans Docker : `redis://redis:6379/0`. |
| `REDIS_HOST`, `REDIS_PORT` | Utilisées seulement si `REDIS_URL` est vide |

## Emails

| Variable | Rôle |
| --- | --- |
| `EMAIL_BACKEND` | Vide : envoi réel. `django.core.mail.backends.console.EmailBackend` : affichage dans les journaux. |
| `EMAIL_PROVIDER` | `smtp` (défaut) ou `auto` (SendGrid puis SMTP en secours) |
| `DEFAULT_FROM_EMAIL` | Adresse d'expédition |
| `EMAIL_HOST`, `EMAIL_PORT`, `EMAIL_HOST_USER`, `EMAIL_HOST_PASSWORD` | Serveur SMTP |
| `SENDGRID_API_KEY` | Clé SendGrid |

## Paiements

| Variable | Défaut | Rôle |
| --- | --- | --- |
| `STRIPE_SECRET_KEY` | vide | Clé secrète Stripe |
| `STRIPE_WEBHOOK_SECRET` | vide | Secret de signature du webhook |
| `STRIPE_CONNECT_COUNTRY` | `FR` | Pays des comptes des organisateurs |
| `PLATFORM_FEE_PERCENT` | `3` | Commission sur chaque billet payant |
| `STRIPE_PRICE_STANDARD_MONTHLY`, `_STANDARD_ANNUAL`, `_PRO_MONTHLY`, `_PRO_ANNUAL` | vide | Prix Stripe des abonnements. Vides : créés au premier achat. |
| `NOTCHPAY_PUBLIC_KEY`, `NOTCHPAY_HASH_KEY` | vide | Mobile Money. À laisser vide pour l'Europe. |

Voir [PAIEMENTS.md](PAIEMENTS.md).

## Services facultatifs

| Variable | Service |
| --- | --- |
| `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET` | Vidéos des événements |
| `TWILIO_ACCOUNT_SID`, `TWILIO_AUTH_TOKEN`, `TWILIO_MESSAGING_SERVICE_SID` ou `TWILIO_FROM_NUMBER` | SMS |
| `GEMINI_API_KEY`, `GROQ_API_KEY`, `OPENROUTER_API_KEY`, `MISTRAL_API_KEY` | Mini-site et assistant |
| `GOOGLE_MAPS_API_KEY` | Cartes et adresses |
| `PUSH_ENABLED`, `EXPO_ACCESS_TOKEN` | Notifications push |

## Mini-site par IA

| Variable | Défaut | Rôle |
| --- | --- | --- |
| `MINISITE_ASYNC` | `True` | Génération par Celery. `False` : dans la requête. |
| `MINISITE_AI_TIMEOUT` | `40` | Délai d'un appel à un modèle, en secondes |
| `MINISITE_DATASET_ENABLED` | `True` dans le code | Journal d'entraînement. Mettre `False` sans consentement des utilisateurs. |
| `MINISITE_DATASET_DIR` | `data/minisite` | Dossier du journal |

## Chiffrement

| Variable | Rôle |
| --- | --- |
| `PHONE_ENCRYPTION_KEY` | Clé des numéros de téléphone. Vide : dérivée de `SECRET_KEY`. |
| `KEYS_ENCRYPTION_KEY` | Clé des clés de service saisies dans l'administration. Vide : dérivée de `SECRET_KEY`. |

Changer l'une de ces clés rend les données déjà chiffrées illisibles.

## Application mobile

| Variable | Rôle |
| --- | --- |
| `ANDROID_PACKAGE`, `IOS_BUNDLE_ID` | Identifiants de l'application |
| `ANDROID_CERT_SHA256`, `APPLE_TEAM_ID` | Ouverture des liens directement dans l'application |
| `ANDROID_STORE_URL`, `IOS_STORE_URL`, `APP_DOWNLOAD_URL` | Liens de téléchargement des pages publiques |

## Réglages dans le code

Ces valeurs sont dans `easevent/settings.py` et non dans l'environnement :

| Réglage | Valeur | Rôle |
| --- | --- | --- |
| `PLAN_EVENT_LIMITS` | Gratuit 1 | Événements par mois |
| `PLAN_GUEST_LIMITS` | 50 / 500 / illimité | Invités par événement |
| `MINISITE_GENERATION_LIMITS` | 3 / 15 / illimité | Générations de mini-site par événement |
| `INVITE_BATCH_MAX` | 100 | Invités par envoi |
| `DEFAULT_THROTTLE_RATES` | — | Limites de requêtes par usage |

Les valeurs des plans vont changer : voir [PLANS.md](PLANS.md).

## Développement seulement

Lues par `docker-compose.dev.yml` :

| Variable | Défaut | Rôle |
| --- | --- | --- |
| `DEV_API_PORT` | `8003` | Port de l'API sur la machine |
| `DEV_API_BIND` | `127.0.0.1` | `0.0.0.0` pour tester depuis un téléphone |
| `DEV_DB_PORT` | `5437` | Port de PostgreSQL sur la machine |
