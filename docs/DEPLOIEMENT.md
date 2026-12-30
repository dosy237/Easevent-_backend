# Déploiement

## Aujourd'hui

- Un serveur, joignable sur `easevent.nitypulse.com`.
- nginx sur le serveur (HTTPS, proxy inverse) : modèle dans [`nginx.conf`](../nginx.conf).
- Les services tournent avec `docker-compose.yml`.
- Chaque envoi sur `main` déclenche `.github/workflows/deploy.yml` :
  1. connexion SSH au serveur ;
  2. `git pull origin main` ;
  3. `docker compose down` ;
  4. `docker compose up -d --build`.

| Service | Port local | Rôle |
| --- | --- | --- |
| `web` | 8009 | API (gunicorn) |
| `realtime` | 18010 | WebSocket (daphne) |
| `db` | 5436 | PostgreSQL |
| `redis` | — | Cache, file de tâches |
| `celery`, `celery-beat` | — | Tâches de fond et planifiées |

Les migrations et la collecte des fichiers statiques se lancent au démarrage de `web`
(`script/entrypoint.sh`).

## Limites connues

| Problème | Conséquence |
| --- | --- |
| Les tests ne sont pas lancés avant le déploiement | Une régression part en production |
| `docker compose down` puis `up` | Coupure du service à chaque mise en ligne |
| Le code est monté en volume depuis le dossier Git | La version en ligne dépend de l'état du dossier, pas d'une image |
| Aucun retour arrière | Il faut annuler le commit et redéployer |
| Aucune sauvegarde automatique | Perte de données en cas de panne du disque |
| Médias sur le disque du serveur, servis par Django | Lent, et perdus avec le serveur |
| Aucun suivi des erreurs | Les pannes se découvrent par les utilisateurs |
| Attente fixe de 5 secondes avant les migrations | Démarrage fragile si la base est lente |

## Cible

1. La CI lance les tests. Un échec bloque la suite.
2. La CI construit une image étiquetée par commit et la pousse dans un registre.
3. Le serveur tire l'image, sans dossier Git ni code monté.
4. Les migrations passent dans une étape à part, avant le remplacement des conteneurs.
5. Les conteneurs sont remplacés un par un : pas de coupure.
6. Retour arrière : relancer l'image du commit précédent.
7. Hébergement dans l'Union européenne.
8. Sauvegarde quotidienne de la base, restauration testée.
9. Médias dans un stockage objet.
10. Suivi des erreurs et surveillance de disponibilité.

## Mise en service d'un nouveau serveur

1. Installer Docker et nginx.
2. Cloner le dépôt, créer `.env` à partir de `.env.example` avec `DEBUG=False`.
3. Renseigner `ALLOWED_HOSTS`, `PUBLIC_BASE_URL` en HTTPS, `CORS_ALLOWED_ORIGINS`.
4. Reprendre `nginx.conf`, puis obtenir le certificat (`certbot --nginx`).
5. `docker compose up -d --build`.
6. `docker compose exec web python manage.py createsuperuser`.
7. Saisir les clés de service : [CLES_API.md](CLES_API.md).
8. `docker compose exec web python manage.py diagnostic`.
9. Déclarer l'adresse du webhook dans Stripe : [PAIEMENTS.md](PAIEMENTS.md).

En cas de changement de serveur, garder la même `SECRET_KEY` : les numéros de téléphone
des invités sont chiffrés avec elle.

## Applications mobiles

Construites avec EAS, depuis le dépôt frontend :

| Profil | Sortie | Commande |
| --- | --- | --- |
| `preview` | APK Android de test | `npm run build:apk` |
| `production` | Bundle Android pour le Play Store | `npm run build:aab` |

L'adresse de l'API est fixée par profil dans `eas.json`.

## Version web

Image nginx construite depuis le dépôt frontend (`Dockerfile`). L'adresse de l'API est
figée à la construction :

```bash
docker build --build-arg EXPO_PUBLIC_API_URL=https://<domaine-api> -t easevent-web .
```

L'origine de la version web doit figurer dans `CORS_ALLOWED_ORIGINS` côté backend.
