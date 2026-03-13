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