# DevOps
## Exercice 1

1. Identifier pourquoi MySQL ne démarre pas :
    Le problème est simple il y a les variables MYSQL_USER et MYSQL_PASSWORD, mais MySQL 8 attend aussi MYSQL_ROOT_PASSWORD
2. Corriger les problèmes de connexion WordPress ↔ MySQL
    Ajout de la variable MYSQL_ROOT_PASSWORD: rootpassword
3. Sécuriser la configuration (mots de passe, réseau)
    créer un fichier .env et ajouter les mots de passes en variables, séparer les conteneurs en deux réseaux (frontend-backend) avec Mysql accessible uniquement en interne
4. Tester l'accès à WordPress (port 8080) et PhpMyAdmin (port 8081)
    Après correction, WordPress et PhpMyAdmin sont bien accessibles

## Exercice 2

1. Identifier pourquoi Nextcloud affiche "Internal Server Error"
    L'absence de cache Redis créer l'erreur
2. Intégrer Redis comme cache pour Nextcloud
    ajout de la partie Redis :
      redis:
        image: redis:alpine
        command: redis-server --requirepass ${REDIS_PASSWORD}
        networks:
          - backend
3. Mettre en place les health checks appropriés
    nextcloud:
      healthcheck:
        test: ["CMD", "curl", "-f", "http://localhost/status.php"]
        interval: 30s      # vérifie toutes les 30s
        timeout: 10s       # échec si pas de réponse en 10s
        retries: 3         # 3 échecs = unhealthy
        start_period: 60s  # laisse 60s à Nextcloud pour démarrer

    postgres:
      healthcheck:
        test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER} -d ${POSTGRES_DB}"]
        interval: 10s
        timeout: 5s
        retries: 5
        start_period: 30s
    
    redis:
      healthcheck:
        test: ["CMD", "redis-cli", "-a", "${REDIS_PASSWORD}", "ping"]
        interval: 10s
        timeout: 5s
        retries: 5
        start_period: 10s

    Explication des commandes de test :
    - Nextcloud → `curl -f http://localhost/status.php` : Nextcloud expose une page `/status.php` qui retourne `{"installed":true}` quand tout va bien
    - Postgres → `pg_isready` : outil natif PostgreSQL qui vérifie si la base accepte des connexions
    - Redis → `redis-cli ping` : Redis répond `PONG` si il est opérationnel (avec le `-a` pour s'authentifier)

4. Tester l'accès à Nextcloud et la création d'un utilisateur admin
    Nextcloud est bien accessible et le formulaire de création d'admin fonctionne également