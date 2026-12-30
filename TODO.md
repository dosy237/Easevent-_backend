# TODO — ce qu'il reste à faire avant la mise en ligne

Mis à jour le 30 décembre 2026. Couvre les deux dépôts (backend et frontend).

Marché visé : Europe, lancement en France, en français et en euro.

Légende : `[x]` fait · `[ ]` à faire · **(bloquant)** = sans cela, pas de mise en ligne.

## Ordre de travail

1. Docker
2. Configuration et outils
3. Tests
4. Organisation du code
5. Stack et déploiement
6. Plans d'abonnement et commission
7. Paiements
8. Légal et conformité
9. Nouvelles fonctions
10. Publication sur les stores

Les étapes 1 à 5 ne modifient aucune fonctionnalité.

---

## 1. Docker

- [x] Pile de développement du backend : `docker-compose.dev.yml` (API, base, Redis, worker, planificateur)
- [x] Image de la version web du frontend : `Dockerfile`, `docker-compose.yml`
- [x] Modèle de configuration : `.env.example`
- [ ] Image de production sans code monté en volume (aujourd'hui `docker-compose.yml` monte le dossier Git)
- [ ] Utilisateur non privilégié dans l'image du backend
- [ ] Image du backend plus légère (construction en plusieurs étapes, 774 Mo aujourd'hui)
- [ ] Remplacer l'attente fixe de `script/entrypoint.sh` par une vérification de l'état de la base
- [ ] Vérifications d'état (`healthcheck`) dans `docker-compose.yml` de production
- [ ] Politique de redémarrage sur le service `web` de production (absente)
- [ ] Sortir les migrations du démarrage de `web`
- [ ] Un seul fichier pour lancer backend et version web ensemble en local

## 2. Configuration et outils

### Backend

- [ ] Séparer les réglages : développement, test, production
- [ ] Retirer l'adresse email personnelle par défaut de `DEFAULT_FROM_EMAIL` **(bloquant)**
- [ ] `MINISITE_DATASET_ENABLED` à `False` par défaut **(bloquant)**
- [ ] Ruff (analyse et mise en forme) avec sa configuration
- [ ] Vérifications avant commit (`pre-commit`)
- [ ] Séparer `requirements.txt` : production et développement
- [ ] Retirer les dépendances importées nulle part (`Werkzeug`, `dj-database-url`)
- [ ] Mettre `stripe` à jour (version 16 épinglée)
- [ ] Passer `TIME_ZONE` et l'heure de Celery en variables d'environnement

### Frontend

- [ ] Corriger `build.sh` : il réécrit `config.js` sans `ASSETS_BASE`, ce qui casse les images de la version web
- [ ] ESLint et Prettier
- [ ] Retirer l'adresse IP locale codée en dur dans `config.js`
- [ ] Retirer les `console.log` restants de `services/apiClient.js`
- [ ] Ajouter `extra.eas.projectId` à `app.json` (sans lui, pas de notifications push)
- [ ] Remplacer le domaine `easevent.nitypulse.com` par le domaine définitif (`config.js`, `eas.json`, `app.json`)
- [ ] TypeScript : à décider

### Dépôts

- [ ] Protéger la branche `main` : PR obligatoire, tests verts
- [ ] Modèle de PR
- [ ] Renommer le dépôt backend (`Easevent-_backend` contient une faute de frappe) : à décider

## 3. Tests

- [x] Tests du backend lancés dans Docker : 324 tests, 323 réussis
- [ ] Corriger `adminpanel.tests.AdminPanelTest.test_annonces` (dépend d'une clé Cloudinary)
- [ ] Lancer les tests dans la CI avec un service PostgreSQL **(bloquant)**
- [ ] Bloquer le déploiement si un test échoue **(bloquant)**
- [ ] Mesure de couverture
- [ ] Frontend : installer Jest et React Native Testing Library
- [ ] Frontend : tests de `services/apiClient.js` (renouvellement du jeton)
- [ ] Frontend : tests de la connexion, du paiement d'un billet, des limites de plan
- [ ] Frontend : CI (analyse, tests, construction web)
- [ ] Tests de bout en bout : inscription, création d'événement, invitation, achat de billet, scan
- [ ] Test de charge de l'API et du WebSocket

## 4. Organisation du code

### Code du backend

- [ ] Supprimer `seed/images/` : 30 Mo, utilisé nulle part
- [ ] Remplacer les données de démonstration camerounaises (`seed_db`, `seed_demo`, `fixtures/`) par des données françaises
- [ ] Regrouper les règles des plans dans un seul module (voir section 6)
- [ ] Découper `users/views.py` (850 lignes) et `events/views.py` (639 lignes)
- [ ] Fusionner `docs/A_REPRENDRE.md` dans la nouvelle documentation, puis le supprimer

### Code du frontend

- [ ] Découper les écrans de plus de 1 000 lignes : `CreateEventScreen`, `DashboardScreen`, `EventDetailScreen`, `ProfileScreen`, `HomeScreen`
- [ ] Sortir la navigation de `App.js` (506 lignes)
- [ ] Ranger les écrans par domaine (événements, billets, messagerie, compte)
- [ ] Extraire les appels d'API répétés dans des hooks

## 5. Stack et déploiement

- [ ] Choisir l'hébergeur, dans l'Union européenne **(bloquant)**
- [ ] Nom de domaine définitif et certificat HTTPS **(bloquant)**
- [ ] `SECURE_HSTS_SECONDS` activé en production
- [ ] Construire une image par commit, la pousser dans un registre
- [ ] Déploiement sans coupure (aujourd'hui `docker compose down` puis `up`)
- [ ] Retour arrière vers l'image précédente
- [ ] Sauvegarde quotidienne de la base, restauration testée **(bloquant)**
- [ ] Médias dans un stockage objet, `SERVE_MEDIA=False`
- [ ] Suivi des erreurs (backend et application)
- [ ] Surveillance de disponibilité et alertes
- [ ] Journaux centralisés, sans donnée personnelle
- [ ] Emails par un service transactionnel, domaine d'envoi authentifié (SPF, DKIM, DMARC) **(bloquant)**
- [ ] Environnement de préproduction
- [ ] Mot de passe sur Redis
- [ ] Hébergement de la version web

Détail : [docs/DEPLOIEMENT.md](docs/DEPLOIEMENT.md).

## 6. Plans d'abonnement et commission

Grille validée : [docs/PLANS.md](docs/PLANS.md).

- [ ] Registre unique des droits par plan (limites, fonctions, commission)
- [ ] Une seule fonction de vérification côté serveur
- [ ] Valeurs modifiables depuis l'administration
- [ ] Plan Gratuit : 5 événements par mois (1 aujourd'hui)
- [ ] Plan Gratuit : 2 générations de mini-site (3 aujourd'hui)
- [ ] Assistant IA réservé aux plans Standard et Pro
- [ ] Message à tous réservé aux plans Standard et Pro
- [ ] Mention « Easevent » sur le mini-site, retirable en plan Pro
- [ ] Commission selon le plan de l'organisateur : 5 %, 3 %, 1,5 % (taux à confirmer)
- [ ] Commission enregistrée sur le billet à l'achat
- [ ] Route qui renvoie les droits de l'utilisateur
- [ ] Application : verrouiller les écrans avant le refus du serveur
- [ ] Mettre à jour les textes des plans affichés (`subscriptions/services.py`)
- [ ] Règles de retour au plan Gratuit et d'impayé
- [ ] Un test par limite et par plan

## 7. Paiements

Détail : [docs/PAIEMENTS.md](docs/PAIEMENTS.md).

### Compte Stripe

- [ ] Compte Stripe de la société, vérifié **(bloquant)**
- [ ] Activer Connect (comptes Express) **(bloquant)**
- [ ] Déclarer le webhook et ses événements **(bloquant)**
- [ ] Activer le portail client
- [ ] Activer le prélèvement SEPA, Apple Pay, Google Pay
- [ ] Clés de production saisies sur le serveur ([docs/CLES_API.md](docs/CLES_API.md))

### Code

- [ ] Calcul automatique de la TVA sur les abonnements
- [ ] Remboursement à la demande du participant : règle et parcours
- [ ] Vérifier le montant payé dans le webhook Stripe avant de générer le billet
- [ ] Gestion des litiges bancaires (`charge.dispute.created`)
- [ ] Mobile Money : laisser désactivé, masquer les mentions dans l'application
- [ ] Devise : euro seul au lancement, retirer le franc CFA des choix

### Vérifications avant ouverture

- [ ] Parcours complet en mode test : billet, billet offert, panier, abonnement, remboursement
- [ ] Un paiement réel de bout en bout en production

## 8. Légal et conformité

Détail : [docs/LEGAL.md](docs/LEGAL.md). Les textes sont à faire relire par un juriste.

### Données personnelles

- [ ] Hébergement et sauvegardes dans l'Union européenne **(bloquant)**
- [ ] Liste des sous-traitants et contrats **(bloquant)**
- [ ] Transferts hors UE des fournisseurs d'IA : clauses, ou fournisseur européen **(bloquant)**
- [ ] Journal d'entraînement de l'IA : désactivé, ou consentement explicite **(bloquant)**
- [ ] Politique de confidentialité à jour **(bloquant)**
- [ ] Registre des traitements
- [ ] Durées de conservation et suppression automatique
- [ ] Procédure en cas de violation de données
- [ ] Âge minimum à l'inscription
- [ ] Suppression du compte par une adresse web (exigence Google Play)

### Vente

- [ ] Conditions générales relues **(bloquant)**
- [ ] Mentions légales dans l'application et sur les pages web **(bloquant)**
- [ ] Droit de rétractation de 14 jours sur les abonnements
- [ ] Prix affichés toutes taxes comprises
- [ ] Rôle d'intermédiaire écrit dans les conditions (l'organisateur est le vendeur)
- [ ] Règle de remboursement affichée avant l'achat d'un billet

### Contenus des utilisateurs

- [ ] Signaler un contenu ou un utilisateur **(bloquant)**
- [ ] Bloquer un utilisateur **(bloquant)**
- [ ] File de traitement des signalements dans l'administration
- [ ] Règles de modération dans les conditions

## 9. Nouvelles fonctions

### Avant le lancement

- [ ] Connexion avec Google et avec Apple
- [ ] Système de traduction en place (français seul rempli)
- [ ] Notifications push activées (Firebase, clé Apple)
- [ ] SMS activés (compte Twilio, expéditeur déclaré en France)

### Après le lancement

- [ ] Plusieurs catégories de billets (standard, VIP, tarif réduit, prévente)
- [ ] Achat de plusieurs billets en une fois
- [ ] Accompagnants (+1)
- [ ] Billet dans Apple Wallet et Google Wallet
- [ ] Scan des billets hors ligne
- [ ] Codes promo
- [ ] Liste d'attente
- [ ] Ajout au calendrier du téléphone
- [ ] Mode sombre
- [ ] Anglais, à l'ouverture d'autres pays

## 10. Publication sur les stores

- [ ] Compte développeur Google Play
- [ ] Compte développeur Apple
- [ ] Liens ouverts dans l'application : `ANDROID_CERT_SHA256`, `APPLE_TEAM_ID`
- [ ] Icône, captures d'écran, description en français
- [ ] Fiche de confidentialité Apple, formulaire de sécurité des données Google
- [ ] Abonnements sur iOS : valider l'obligation d'achat intégré d'Apple **(bloquant pour iOS)**
- [ ] Compte de démonstration pour les équipes de validation
- [ ] Message de mise à jour disponible dans l'application
- [ ] Tests sur de vrais téléphones Android et iOS
- [ ] Test fermé Google Play (obligatoire avant la production pour un nouveau compte)

## 11. Avant d'ouvrir

- [ ] `DEBUG=False`, `API_DOCS` coupé, `CORS_ALLOW_ALL_ORIGINS` coupé
- [ ] `python manage.py diagnostic` sans échec
- [ ] `python manage.py check --deploy` sans alerte
- [ ] Compte administrateur créé, mot de passe solide
- [ ] Sauvegarde restaurée une fois pour de vrai
- [ ] Revue de sécurité
- [ ] Adresse de support et page d'aide à jour
