# Installation en local

Tout tourne dans Docker. Aucune installation de Python, PostgreSQL ou Redis sur la machine.

## 1. Backend

```bash
cp .env.example .env
```

Dans `.env`, renseigner au minimum :

- `SECRET_KEY` : `python3 -c "import secrets; print(secrets.token_urlsafe(50))"`
- `DB_PASSWORD` : n'importe quelle valeur en local

Puis :

```bash
docker compose -f docker-compose.dev.yml up --build
```

| Service | Rôle | Adresse |
| --- | --- | --- |
| `web` | API et WebSocket (`/ws/`) | <http://localhost:8003> |
| `db` | PostgreSQL | `localhost:5437` |
| `redis` | Cache, file de tâches, temps réel | interne |
| `celery` | Tâches de fond | — |
| `celery-beat` | Tâches planifiées | — |

Les migrations s'appliquent au démarrage. Le code est monté dans les conteneurs : le
serveur se recharge à chaque modification.

Les emails ne partent pas : ils s'affichent dans les journaux
(`docker compose -f docker-compose.dev.yml logs -f web celery`).

## 2. Frontend

Dans le dépôt [easevent_frontend](https://github.com/dosy237/easevent_frontend).

Version web dans Docker :

```bash
docker compose up --build        # http://localhost:8080
```

Développement mobile avec Expo :

```bash
npm install --legacy-peer-deps
echo "EXPO_PUBLIC_API_URL=http://localhost:8003" > .env.local
npx expo start
```

Sur un téléphone, `localhost` désigne le téléphone. Il faut alors :

1. lancer le backend avec `DEV_API_BIND=0.0.0.0` ;
2. mettre l'adresse de la machine sur le réseau local dans `EXPO_PUBLIC_API_URL`
   (exemple : `http://192.168.1.20:8003`) ;
3. ajouter cette adresse à `ALLOWED_HOSTS` dans le `.env` du backend.

## 3. Commandes utiles

Préfixe commun : `docker compose -f docker-compose.dev.yml exec web python manage.py`

| Commande | Effet |
| --- | --- |
| `seed_demo` | Crée un compte de démonstration en plan Pro et affiche ses identifiants |
| `seed_demo --delete` | Supprime ce compte et ses données |
| `createsuperuser` | Crée un administrateur (accès à `/admin/`) |
| `diagnostic` | Vérifie la configuration du serveur |
| `keys` | Enregistre les clés de service, voir [CLES_API.md](CLES_API.md) |
| `test` | Lance les tests, voir [TESTS.md](TESTS.md) |
| `makemigrations` / `migrate` | Migrations de la base |

Documentation interactive de l'API (seulement si `DEBUG=True`) :
<http://localhost:8003/api/docs/>

## 4. Arrêter et repartir de zéro

```bash
docker compose -f docker-compose.dev.yml down        # arrête, garde la base
docker compose -f docker-compose.dev.yml down -v     # arrête et efface la base
```

## 5. Problèmes courants

| Symptôme | Cause probable |
| --- | --- |
| `DB_PASSWORD manquant dans .env` | Le fichier `.env` n'existe pas ou la variable est vide |
| Port 8003 déjà pris | `DEV_API_PORT=8004 docker compose -f docker-compose.dev.yml up` |
| L'application web n'atteint pas l'API | `EXPO_PUBLIC_API_URL` est figée à la construction : reconstruire l'image |
| Erreur 400 « DisallowedHost » | Ajouter l'adresse utilisée à `ALLOWED_HOSTS` |
| Paiement indisponible | Normal sans `STRIPE_SECRET_KEY`, voir [PAIEMENTS.md](PAIEMENTS.md) |
