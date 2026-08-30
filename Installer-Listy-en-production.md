# Installer Listy en production

Ce guide déploie Listy sur un serveur Linux x86_64 avec Docker Compose. Il
installe Caddy, le frontend, le backend, SuperTokens et PostgreSQL. Caddy est
la seule entrée publique : il gère HTTPS et sert l’application sous
`/listy/`.

## Avant de commencer

Préparez un nom de domaine qui pointe vers l’adresse IP du serveur et laissez
entrer les connexions TCP sur les ports 80 et 443. Docker Engine et le plugin
Docker Compose doivent être installés sur le serveur.

L’installation emploie des images publiées sur GitHub Container Registry. Les
références fournies avec chaque release sont immuables : utilisez le tag de
release ou, de préférence, son digest. N’utilisez jamais `latest`. Les paquets
GHCR doivent être publics pour que cette procédure fonctionne sans
authentification Docker ; sinon, connectez-vous préalablement avec
`docker login ghcr.io`.

> **Avertissement :** Listy ne fournit pas encore de sauvegarde ni de
> procédure de restauration. N’installez pas de données irremplaçables sans
> stratégie PostgreSQL externe.

## 1. Créer les fichiers de configuration

Créez un dossier privé sur le serveur. Téléchargez les deux fichiers ci-dessous
et enregistrez-les sous les noms indiqués : ce sont les deux seuls fichiers
nécessaires au démarrage.

- [`docker-compose.yml`](https://raw.githubusercontent.com/zemoa/listy/master/compose.production.yaml)
- [`.env`](https://raw.githubusercontent.com/zemoa/listy/master/environment.env.example)

Modifiez toutes les valeurs de `.env` :

- `LISTY_GHCR_OWNER` et `LISTY_IMAGE_REFERENCE` sont fournis par la release ;
  conservez le préfixe `:` pour un tag ou utilisez `@sha256:…` pour un digest ;
- `LISTY_PUBLIC_DOMAIN` est votre nom de domaine ;
- les trois mots de passe PostgreSQL doivent être longs et distincts ;
- `LISTY_BOOTSTRAP_ADMIN_LOGIN` et `LISTY_BOOTSTRAP_ADMIN_PASSWORD` créent le
  premier administrateur.

Sécurisez immédiatement ce fichier :

```bash
chmod 600 .env
```

Les mots de passe PostgreSQL doivent uniquement contenir des lettres et des
chiffres, car les deux mots de passe applicatifs sont utilisés dans des URL
PostgreSQL internes. L’identifiant `admin` crée le compte de connexion
`admin@listy.admin`. Ne versez jamais `.env` dans Git et ne le partagez pas.

Le chemin `/listy/` est fixe pour cette version. N’exposez pas PostgreSQL,
SuperTokens ou le backend : seuls les ports 80 et 443 du service `frontend`
sont publics.

## 2. Démarrer et vérifier

Téléchargez les images et démarrez la pile :

```bash
docker compose pull
docker compose up -d
docker compose ps
```

Les services doivent devenir `healthy`. L’image PostgreSQL Listy crée les rôles
et les bases de données lors de la première initialisation du volume. Ouvrez
ensuite `https://<votre-domaine>/listy/`, puis connectez-vous avec le compte
`<identifiant>@listy.admin` créé à l’étape précédente.

Pour suivre le démarrage ou rechercher une erreur :

```bash
docker compose logs --follow
```

## Exploiter Listy

### Mise à jour

Remplacez uniquement `LISTY_IMAGE_REFERENCE` dans `.env`, puis exécutez :

```bash
docker compose pull
docker compose up -d
docker compose ps
```

Ne supprimez pas les volumes `postgres-data`, `caddy-data` et `caddy-config`
lors d’une mise à jour normale : ils conservent les données, les certificats
HTTPS et la configuration Caddy.

### Diagnostic rapide

- Vérifiez le DNS et les ports 80/443 si Caddy ne parvient pas à obtenir son
  certificat.
- Vérifiez les valeurs de `.env` si PostgreSQL, SuperTokens ou le backend
  échouent au démarrage.
- Consultez `docker compose logs postgres` si SuperTokens reste bloqué : les
  rôles et bases sont créés au premier démarrage du volume.
- Consultez `docker compose logs backend` et `docker compose logs frontend`
  si l’URL HTTPS ou l’authentification ne fonctionne pas.

Les journaux locaux sont automatiquement limités par Docker. Les contrôles de
santé, les journaux et une vérification manuelle après chaque mise à jour sont
la supervision fournie par cette première version.
