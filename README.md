# WEAVE

WEAVE est une plateforme web et mobile qui aide les proches et les aidants d'une personne âgée à se coordonner.

Projet du BUT Informatique, IUT2 de Grenoble, réalisé par une équipe de 7. Chef de projet : Yanis Debbal. Responsables réalisation : Anas Kiouaz et Gabriel Schoenfelder.

**Prix du meilleur prototype 2025-2026 de la promotion, IUT2 de Grenoble.**

![Calendrier hebdomadaire d'un cercle dans WEAVE](fe/public/Capture%20Ecran2.png)

## Problème

Aider une personne âgée implique souvent plusieurs personnes. Il faut savoir qui vient, quand, et pour quoi faire. WEAVE réunit ces informations dans un « cercle », un espace propre à chaque personne aidée.

## Démo

<https://weave-steel.vercel.app>

L'accueil et les formulaires s'affichent, mais l'API en ligne ne répond plus (constat du 29 décembre 2026) : la connexion et l'inscription n'aboutissent pas. Pour essayer l'application, il faut la lancer en local.

## Fonctions principales

- **Cercles d'aide :** création, code d'invitation et rôles administrateur, aidant ou bénéficiaire ([circles.js](be/src/routes/circles.js)).
- **Calendrier et tâches :** création, inscription de volontaires et validation ([tasks.js](be/src/routes/tasks.js)).
- **Messagerie :** conversations reçues en direct par Socket.IO ([conversations.js](be/src/routes/conversations.js)).
- **Souvenirs :** journal partagé avec humeur, commentaires et export PDF ([Memories.jsx](fe/src/components/Memories.jsx)).
- **Profil :** compétences et disponibilités de chaque aidant ([profile_module.js](be/src/routes/profile_module.js)).
- **Administration :** membres et journal d'activité du cercle ([Admin.jsx](fe/src/components/Admin.jsx)).

## Architecture

```mermaid
flowchart LR
    Client["Web et Android<br/>React, Vite, Capacitor"]
    API["API Node.js<br/>Express, Socket.IO"]
    DB[("PostgreSQL")]
    Ext["Services externes<br/>Azure Blob, SMTP, Firebase"]

    Client -->|"HTTP et WebSocket"| API
    API --> DB
    API --> Ext
```

Le code est réparti entre [fe](fe/package.json) (interface web et projet Android), [be](be/package.json) (API) et [weave-db](weave-db/migrations/01_initial_schema.sql) (schéma SQL de 13 tables).

## Rôle d'Anas Kiouaz

**Responsable réalisation**, avec Gabriel Schoenfelder. Exemples de son travail, visibles dans l'historique :

- **Cercles :** choix du cercle après la connexion ([6db43fa](https://github.com/anaskiouaz/WEAVE/commit/6db43fa)) et protection des pages par authentification ([1545d3e](https://github.com/anaskiouaz/WEAVE/commit/1545d3e)).
- **Calendrier :** fenêtre de création d'une tâche ([413c657](https://github.com/anaskiouaz/WEAVE/commit/413c657)) et tâches groupées par date ([15f1771](https://github.com/anaskiouaz/WEAVE/commit/15f1771)).
- **Données personnelles :** consentements à l'inscription ([c5897d9](https://github.com/anaskiouaz/WEAVE/commit/c5897d9)) et suppression de compte ([357c5c5](https://github.com/anaskiouaz/WEAVE/commit/357c5c5)).
- **Déploiement :** image Docker de l'API ([1b6170c](https://github.com/anaskiouaz/WEAVE/commit/1b6170c)) et sa publication automatique ([7ae2d06](https://github.com/anaskiouaz/WEAVE/commit/7ae2d06)).

Au 6 avril 2026, il est l'auteur de 141 des 268 commits de `main`, sans compter les fusions ni les doublons. Ce nombre ne mesure pas à lui seul la contribution de chacun.

**Équipe :** Yanis Debbal (chef de projet), Anas Kiouaz et Gabriel Schoenfelder (responsables réalisation), Redon Brahimi, Abdessalam Khattri, Rayan Nyabi et Kilian Nauleau.

## Installation

Prérequis : Git, Node.js 22.12 ou plus récent, Bash, `psql` et une base PostgreSQL vide nommée `weave_local`.

1. Récupère le code et crée les tables. Attention, le script efface les tables existantes ; l'erreur affichée par la migration 04 est sans conséquence.

   ```bash
   git clone https://github.com/anaskiouaz/WEAVE.git
   cd WEAVE/weave-db
   export PGHOST=localhost PGDATABASE=weave_local
   export PGUSER='<utilisateur>' PGPASSWORD='<mot de passe>'
   bash scripts/run_migrations_local.sh
   ```

2. Crée `be/.env`, en encodant les caractères spéciaux du mot de passe (`@` devient `%40`) :

   ```env
   DATABASE_URL=postgres://<utilisateur>:<mot de passe>@localhost:5432/weave_local
   JWT_SECRET=<longue chaîne aléatoire>
   ```

3. Crée `fe/.env.local` :

   ```env
   VITE_API_BASE_URL=http://localhost:4000/api
   ```

4. Lance l'API, puis le front dans un second terminal, chaque fois depuis la racine du dépôt :

   ```bash
   cd be && npm install && npm run dev
   ```

   ```bash
   cd fe && npm install --legacy-peer-deps && npm run dev
   ```

5. Ouvre <http://localhost:5173> et crée un compte. Sans serveur SMTP, le code de vérification s'affiche dans la console de l'API.

Variables, Docker, Android et résultats détaillés : [docs/installation.md](docs/installation.md).

## Tests

Le dépôt n'a pas de tests automatisés du code de l'application. Les parcours principaux de l'API et le build du front ont été vérifiés à la main en local, avec succès ; le lint signale 84 erreurs ([détail](docs/installation.md#résultats-des-essais)).

## Limites

- **Sécurité :** prototype non sécurisé pour un usage réel, à ne pas utiliser avec de vraies données de santé.
- **Incidents :** le formulaire de signalement n'est pas relié à l'API.
- **Bénéficiaire :** son compte est créé avec le cercle, mais il ne peut pas encore se connecter.
- **Export des données personnelles :** il est incomplet.
- **Mobile :** seul Android est présent, et les adresses du serveur doivent être adaptées avant la construction.

## Licence

Aucune licence n'est définie.
