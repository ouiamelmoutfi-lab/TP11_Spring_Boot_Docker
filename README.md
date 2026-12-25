# Lab 11 — Conteneurisation de Spring Boot avec Podman

Copie de consultation du [projet publié](https://github.com/KOSYSH/spring-boot-docker-lab). Les captures proviennent de la démonstration de ce projet.

## Projet Spring Boot

**Figure 01 — Java et Podman dans VS Code.** Le terminal confirme la présence de Java 17 et de Podman.

![Java et Podman dans VS Code](captures/01-prerequis.png)

**Figure 02 — Projet Spring Initializr.** L’archive Spring Initializr est téléchargée puis extraite dans le dossier du lab.

![Projet Spring Initializr](captures/02-initializr.png)

**Figure 03 — Configuration Maven dans VS Code.** Le projet utilise Spring Boot 4.2.1 avec Java 17 et Spring Web.

![Configuration Maven dans VS Code](captures/03-pom.png)

**Figure 04 — Classe principale dans VS Code.** DemoApplication démarre l’application Spring Boot.

![Classe principale dans VS Code](captures/04-application.png)

**Figure 05 — Contrôleur REST dans VS Code.** La route /hello renvoie le message demandé.

![Contrôleur REST dans VS Code](captures/05-controleur.png)

**Figure 06 — Configuration de Spring Boot.** Le port 8080 est utilisé par défaut.

![Configuration de Spring Boot](captures/06-configuration.png)

**Figure 07 — Maven Wrapper dans le terminal.** Le wrapper lance Maven avec Java 17.

![Maven Wrapper dans le terminal](captures/07-maven.png)

## Exécution locale et création du JAR

**Figure 08 — Démarrage local avec Maven.** Spring Boot démarre son serveur sur le port 8080.

![Démarrage local avec Maven](captures/08-run-local.png)

**Figure 09 — Page locale dans Chrome.** La route /hello répond pendant l’exécution avec Maven.

![Page locale dans Chrome](captures/09-hello-local.png)

**Figure 10 — Construction du JAR dans VS Code.** Maven compile et empaquette l’application.

![Construction du JAR dans VS Code](captures/10-package.png)

**Figure 11 — Fichier JAR généré.** Le JAR exécutable est présent dans le dossier target.

![Fichier JAR généré](captures/11-jar.png)

**Figure 12 — Lancement du JAR autonome.** Java démarre l’application directement depuis le JAR.

![Lancement du JAR autonome](captures/12-execution-jar.png)

**Figure 13 — Réponse du JAR dans Chrome.** La route /hello répond avec le JAR autonome.

![Réponse du JAR dans Chrome](captures/13-hello-jar.png)

## Première image

**Figure 14 — Dockerfile simple dans VS Code.** L’image Temurin JDK 17 reçoit le JAR et définit sa commande de démarrage.

![Dockerfile simple dans VS Code](captures/14-dockerfile.png)

**Figure 15 — Construction de la première image.** Podman construit et tague l’image 1.0.

![Construction de la première image](captures/15-build-simple.png)

**Figure 16 — Première image dans Podman.** L’image 1.0 est disponible localement.

![Première image dans Podman](captures/16-image.png)

**Figure 17 — Démarrage du conteneur Spring Boot.** Le port 8080 du conteneur est publié en local.

![Démarrage du conteneur Spring Boot](captures/17-run.png)

**Figure 18 — Réponse du conteneur dans Chrome.** Le conteneur sert la même route /hello.

![Réponse du conteneur dans Chrome](captures/18-hello-conteneur.png)

**Figure 19 — État et port du conteneur.** Podman affiche le conteneur actif et le port publié.

![État et port du conteneur](captures/19-inspect.png)

## Variable d’environnement et logs

**Figure 20 — Route greet dans VS Code.** La route /greet lit GREETING et utilise Bonjour par défaut.

![Route greet dans VS Code](captures/20-greeting-code.png)

**Figure 21 — Nouveau JAR.** Maven reconstruit le JAR contenant la route /greet.

![Nouveau JAR](captures/21-repackage.png)

**Figure 22 — Reconstruction de l’image.** La nouvelle image contient le JAR mis à jour.

![Reconstruction de l’image](captures/22-rebuild.png)

**Figure 23 — Arrêt et suppression du premier conteneur.** Le premier conteneur est supprimé avant de relancer l’image.

![Arrêt et suppression du premier conteneur](captures/23-stop.png)

**Figure 24 — Lancement avec GREETING.** La variable GREETING reçoit la valeur Salut.

![Lancement avec GREETING](captures/24-env.png)

**Figure 25 — Message personnalisé dans Chrome.** La route /greet affiche « Salut depuis Spring Boot! ».

![Message personnalisé dans Chrome](captures/25-salut.png)

**Figure 26 — Logs Spring Boot.** On retrouve dans les journaux le démarrage du serveur et du contrôleur.

![Logs Spring Boot](captures/26-logs.png)

**Figure 27 — Suppression du conteneur de test.** Le conteneur est arrêté et supprimé après le test.

![Suppression du conteneur de test](captures/27-nettoyage.png)

## Image multi-stage

**Figure 28 — Dockerfile multi-stage dans VS Code.** Maven construit le JAR et l’image finale Temurin JRE 17 l’exécute.

![Dockerfile multi-stage dans VS Code](captures/28-multi-stage.png)

**Figure 29 — Fichier .dockerignore dans VS Code.** Le JAR local et les fichiers inutiles sont exclus du contexte de construction.

![Fichier .dockerignore dans VS Code](captures/29-ignore.png)

**Figure 30 — Construction de l’image 2.0.** Podman construit les deux étapes et tague l’image finale.

![Construction de l’image 2.0](captures/30-build-optimise.png)

**Figure 31 — Comparaison des tailles.** L’image passe de 365 Mo à 212 Mo lors de la comparaison.

![Comparaison des tailles](captures/31-tailles.png)

**Figure 32 — Démarrage de l’image optimisée.** L’image 2.0 démarre avec la valeur de salutation par défaut.

![Démarrage de l’image optimisée](captures/32-run-optimise.png)

**Figure 33 — Valeur par défaut dans Chrome.** La route /greet affiche « Bonjour depuis Spring Boot! ».

![Valeur par défaut dans Chrome](captures/33-bonjour.png)

**Figure 34 — Arrêt du conteneur optimisé.** Le port local est libéré pour le test PostgreSQL.

![Arrêt du conteneur optimisé](captures/34-arret-final.png)

## Connexion PostgreSQL

**Figure 35 — Vérification JDBC dans VS Code.** L’application vérifie la connexion lorsque les variables de la base sont fournies.

![Vérification JDBC dans VS Code](captures/35-jdbc.png)

**Figure 36 — Image avec le pilote PostgreSQL.** L’image 2.0 est reconstruite avec le pilote JDBC.

![Image avec le pilote PostgreSQL](captures/36-build-jdbc.png)

**Figure 37 — Création du réseau privé.** Le réseau demo-net relie Spring Boot et PostgreSQL.

![Création du réseau privé](captures/37-reseau.png)

**Figure 38 — Démarrage de PostgreSQL.** Le conteneur PostgreSQL initialise la base mydb sur le réseau privé.

![Démarrage de PostgreSQL](captures/38-postgres.png)

**Figure 39 — État de PostgreSQL.** PostgreSQL accepte les connexions.

![État de PostgreSQL](captures/39-postgres-pret.png)

**Figure 40 — Lancement de l’application avec PostgreSQL.** Les variables d’environnement désignent la base pg-demo.

![Lancement de l’application avec PostgreSQL](captures/40-app-db.png)

**Figure 41 — Connexion vérifiée dans les logs.** Spring Boot confirme sa connexion à la base mydb.

![Connexion vérifiée dans les logs](captures/41-connexion-db.png)

**Figure 42 — Application connectée dans Chrome.** La route /hello répond après la connexion à PostgreSQL.

![Application connectée dans Chrome](captures/42-app-db.png)

**Figure 43 — Nettoyage de l’environnement de test.** Les conteneurs du lab et leur réseau sont retirés.

![Nettoyage de l’environnement de test](captures/43-fin.png)
