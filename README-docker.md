# Rapport de TP - Conteneurisation Dragon Tap

## 1) Composition de l'equipe

Ce TP a ete realise par :
- Katel HIGNARD
- Juliann MERIT

## 2) Stack choisie

- Orchestration : Docker Compose
- Base de donnees : PostgreSQL 16 (`cellar`)
- Backend : Spring Boot Java (`innkeeper-java`)
- Frontend : application React servie par Nginx (`board`)

## 3) Commandes pour builder et lancer

Les commandes suivantes sont executees depuis la racine du projet `dragon-tap-docker`.

### 3.1 Construire les images

```powershell
docker compose build
```

### 3.2 Demarrer l'ensemble des services

```powershell
docker compose up -d
```

### 3.3 Afficher les journaux d'execution

```powershell
docker compose logs -f
```

### 3.4 Demarrer un service cible

```powershell
docker compose up <nom_service>
```

### 3.5 Arreter l'environnement

```powershell
docker compose down
```

### 3.6 Reinitialiser completement (avec volumes)

```powershell
docker compose down -v
```

## 4) Problemes rencontres et solutions

### Probleme 1 - Erreur Nginx au demarrage du frontend

**Symptome**
- Le service `board` echoue avec l'erreur :
- `"worker_processes" directive is not allowed here in /etc/nginx/conf.d/app.conf:1`

**Analyse**
- Une configuration Nginx globale (directives `worker_processes`, `events`, `http`) est interpretee comme un fichier de `conf.d`.
- Dans ce contexte, ces directives ne sont pas autorisees.

**Solution mise en place**
1. Verifier la destination de copie de la configuration globale : `/etc/nginx/nginx.conf`.
2. Rebuild du service sans cache pour supprimer toute image obsolete.

```powershell
docker compose build --no-cache board
docker compose up board
```

**Conclusion**
- Les directives globales Nginx doivent rester dans `nginx.conf`, pas dans `conf.d/*.conf`.

### Probleme 2 - Incoherence entre le code local et l'etat des conteneurs

**Symptome**
- Les corrections locales ne sont pas visibles au lancement.

**Analyse**
- Une ancienne image ou un ancien conteneur est reutilise.

**Solution mise en place**

```powershell
docker compose down
docker compose build --no-cache
docker compose up -d
```

**Conclusion**
- En cas de doute, relancer une reconstruction propre de l'ensemble des services.

### Probleme 3 - Mauvais hostname dans `SPRING_DATASOURCE_URL`

**Symptome**
- Le backend ne se connecte pas a la base avec :
- `SPRING_DATASOURCE_URL=jdbc:postgresql://dragon-tap_cellar:5432/dragontap`

**Analyse**
- Dans Docker Compose, la resolution DNS entre services utilise le **nom du service**.
- `dragon-tap_cellar` correspond au nom de conteneur, pas au hostname attendu pour l'interconnexion Compose.

**Solution mise en place**
- Utiliser le nom de service `cellar` :
- `SPRING_DATASOURCE_URL=jdbc:postgresql://cellar:5432/dragontap`

**Conclusion**
- Pour les communications inter-conteneurs, utiliser systematiquement les noms de services Compose.

## 5) Verifications finales

### 5.1 Etat des services

```powershell
docker compose ps
```

### 5.2 Configuration Compose resolue

```powershell
docker compose config
```

### 5.3 Verification reseau Docker

```powershell
docker compose network inspect dragon-tap_net
```

Si ce nom n'existe pas, verifier le nom exact du reseau genere par Compose.

### 5.4 Endpoints de controle
- Frontend : `http://localhost:80/`
- API : `http://localhost:80/api/health`

