# Installation et détails techniques

Ce document complète le [README](../README.md) : variables, Docker, Android et résultats des essais.

## Migrations de la base

Le script [run_migrations_local.sh](../weave-db/scripts/run_migrations_local.sh) exige Bash et `psql`. Il lit `PGHOST`, `PGUSER`, `PGDATABASE` et `PGPASSWORD`.

- La migration [01](../weave-db/migrations/01_initial_schema.sql) supprime les tables avant de les recréer : relancer le script efface les données.
- La migration [04](../weave-db/migrations/04_add_circle_id_to_audit_logs.sql) affiche une erreur, car sa contrainte existe déjà dans la 01. Le script applique quand même les suivantes.
- Le [jeu de données](../weave-db/migrations/02_initial_insert.sql) ne contient pas de compte utilisable : il faut en créer un.

## Variables d'environnement

Celles de l'API vont dans `be/.env`, celle du front dans `fe/.env.local`. Ces fichiers ne doivent pas être commités.

| Variables | Rôle | Lues dans |
|---|---|---|
| `DATABASE_URL`, ou `PGHOST`, `PGPORT`, `PGUSER`, `PGPASSWORD`, `PGDATABASE` | Base de données | [db.js](../be/src/config/db.js) |
| `PORT` | Port de l'API, 4000 par défaut | [server.js](../be/src/server.js) |
| `JWT_SECRET` | Signature des sessions, obligatoire | [auth.js](../be/src/middleware/auth.js) |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS`, `EMAIL_FROM`, `FRONTEND_URL` | E-mails et liens qu'ils contiennent | [emailService.js](../be/src/services/emailService.js) |
| `AZURE_STORAGE_CONNECTION_STRING`, ou `AZURE_STORAGE_ACCOUNT_NAME` et `AZURE_STORAGE_ACCOUNT_KEY` ; `AZURE_STORAGE_CONTAINER_NAME` | Envoi de photos | [upload.js](../be/src/routes/upload.js) |
| `FIREBASE_SERVICE_ACCOUNT` | Notifications push (JSON du compte de service) | [firebase.js](../be/src/config/firebase.js) |
| `VITE_API_BASE_URL` | Adresse de l'API pour le front | [client.js](../fe/src/api/client.js) |

Sans SMTP, le code de vérification d'un nouveau compte s'affiche dans la console de l'API. La réinitialisation du mot de passe, elle, exige un SMTP. Sans Azure, aucune photo ne peut être envoyée.

Sans `VITE_API_BASE_URL`, certains écrans passent par le proxy de [vite.config.js](../fe/vite.config.js), qui vise un hôte Docker.

Les origines CORS autorisées sont écrites dans [app.js](../be/src/app.js) et [server.js](../be/src/server.js). La variable `ALLOWED_ORIGINS` de Compose n'est pas lue.

## Docker Compose

Configuration non testée. [docker-compose.yml](../docker-compose.yml) définit PostgreSQL 14, l'API (port 4000) et le front (port 5173).

Depuis la racine du dépôt :

```bash
touch be/.env
docker compose up -d
```

- `be/.env` est exigé par Compose, même vide.
- Les migrations ne sont pas appliquées : il faut lancer le script ci-dessus avec `PGHOST=localhost` et les valeurs `PGUSER`, `PGPASSWORD` et `PGDATABASE` de `docker-compose.yml`.
- Le conteneur du front lance `npm install` sans `--legacy-peer-deps`, commande qui a échoué lors des essais : il peut ne pas démarrer.

## Application Android

Le projet Capacitor est dans [fe/android](../fe/android). Le workflow manuel [android_build.yml](../.github/workflows/android_build.yml) décrit la construction d'un APK de debug ; elle n'a pas été rejouée.

Avant de construire, trois adresses sont à adapter :

- l'adresse de réseau local écrite en dur dans [client.js](../fe/src/api/client.js) ;
- `VITE_API_BASE_URL`, avec la même adresse ;
- celle du serveur de messagerie, écrite en dur dans [Messages.jsx](../fe/src/components/messagerie/Messages.jsx).

La dépendance Capacitor iOS est déclarée, mais le dépôt ne contient pas de projet iOS.

## Résultats des essais

Essais des 29 et 30 décembre 2026, sous Node 26.13, sur une copie sans `fe/.npmrc`, avec un PostgreSQL temporaire plus récent que la version 14. Le fichier `fe/.npmrc` est présent dans le dépôt ; l'installation avec lui n'a pas été testée.

| Vérification | Résultat |
|---|---|
| `npm ci` dans `be` et `fe` | Échec, fichiers de verrouillage désynchronisés |
| `npm install` dans `be` | Réussi |
| `npm install` dans `fe` | Échec : `react-joyride` attend React 15 à 18 |
| `npm install --legacy-peer-deps` dans `fe` | Réussi |
| `npm run dev` dans `be` et `fe` | Démarrage réussi |
| `npm run build` dans `fe` | Réussi |
| `npm run lint` dans `fe` | Échec : 84 erreurs, 12 avertissements |
| Migrations, exécutées par un client Node et non par le script | 01, 02, 05 et 06 appliquées, 04 en erreur |
| Parcours par l'API : compte, cercle, tâches, souvenirs, messages, notes, suppression de compte | Réussis |
| Photos, notifications push, APK, Docker Compose | Non testés |

[be/test](../be/test) est un fichier vide : le dépôt n'a pas de tests automatisés du code de l'application.

## Défauts fonctionnels constatés

- **Bénéficiaire :** le compte créé avec le cercle reste non vérifié et ne peut pas se connecter ([circles.js](../be/src/routes/circles.js)).
- **Export des données :** il contient le compte et les messages, mais laisse vides les cercles, disponibilités, souvenirs, tâches et notes ([users.js](../be/src/routes/users.js)).
- **Compteur d'interventions :** il reste à zéro, car une action manque dans [audits.js](../be/src/utils/audits.js).
- **Modération :** la recherche par morceaux de mots masque aussi des messages anodins ([moderation.js](../be/src/utils/moderation.js)).
- **Suppression de compte :** celle du dernier membre non bénéficiaire efface aussi le cercle ([users.js](../be/src/routes/users.js)).
- **Photo de profil :** avec `VITE_API_BASE_URL` défini comme dans le README, l'adresse d'envoi est fausse ([Profile.jsx](../fe/src/components/Profile.jsx)).

## Intégration continue

Principaux workflows, dont les résultats d'exécution n'ont pas été vérifiés :

- [securite_app.yml](../.github/workflows/securite_app.yml) : contrôle CORS et en-têtes Helmet ;
- [securite_conteneur.yml](../.github/workflows/securite_conteneur.yml) : analyse de l'image du backend avec Trivy ;
- [securite_pentest.yml](../.github/workflows/securite_pentest.yml) : scan OWASP ZAP ;
- [deploy_docker_hub.yml](../.github/workflows/deploy_docker_hub.yml) : publication de l'image du backend sur Docker Hub.

[be/README.md](../be/README.md) et [weave-db/README.md](../weave-db/README.md) contiennent des informations périmées.
