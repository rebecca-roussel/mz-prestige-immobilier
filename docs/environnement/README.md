# Environnement de développement

## Objet du document

Ce document décrit l’environnement de développement recommandé pour contribuer
à MZ Prestige Immobilier.

Le projet repose sur un backend Java avec Spring Boot, un frontend Angular et
plusieurs services d’infrastructure exécutés dans des conteneurs Docker.

La configuration présentée ici cible Windows 11 avec WSL2 et Ubuntu 24.04.
Une installation Linux native reste possible à condition de respecter les
versions, les chemins et les prérequis du projet.

## Architecture locale

```text
Windows 11
│
├── Visual Studio Code
├── Windows Terminal
├── Docker Desktop
└── Navigateur
        │
        ▼
WSL2
└── Ubuntu 24.04
    │
    ├── Code source
    ├── Git
    ├── SDKMAN
    ├── Java
    ├── Maven
    ├── NVM
    ├── Node.js
    ├── npm
    ├── Angular CLI
    └── Client Docker
            │
            ▼
        Docker Desktop
        └── Conteneurs Linux
```

Windows héberge les applications graphiques.

Ubuntu héberge le dépôt Git et les outils utilisés pour compiler, tester et
exécuter le projet. Cette séparation rapproche l’environnement local de celui
d’un serveur Linux tout en conservant les applications graphiques sous Windows.

Docker Desktop fonctionne sous Windows. Son moteur Linux reste accessible
depuis Ubuntu grâce à l’intégration WSL2.

## Chaîne d’outils validée

| Outil | Version de référence |
| --- | --- |
| WSL | 2.6.3.0 |
| Ubuntu | 24.04.4 LTS |
| SDKMAN | 5.23.0 |
| Java | Eclipse Temurin 25.0.3 LTS |
| Compilateur Java | javac 25.0.3 |
| Maven | 3.9.16 |
| NVM | 0.40.6 |
| Node.js | 24.18.0 |
| npm | 11.16.0 |
| Angular CLI | 22.0.7 |
| Docker Engine | 29.5.3 |
| Docker Compose | 5.1.4 |
| Visual Studio Code | Version compatible avec WSL |

Ces versions constituent la configuration de référence validée pour le projet.

Les mises à jour correctives peuvent être adoptées après vérification. Toute
mise à jour majeure doit être documentée et validée par les tests du projet.

## Préparer WSL2

WSL signifie **Windows Subsystem for Linux**.

WSL2 permet d’exécuter une distribution Linux directement depuis Windows,
sans double démarrage. Le projet utilise Ubuntu 24.04 comme environnement de
développement Linux.

### Vérifier WSL depuis PowerShell

Exécuter les commandes suivantes dans PowerShell :

```powershell
wsl --version
wsl --list --verbose
wsl --status
```

La distribution du projet doit apparaître avec la version WSL `2`.

Exemple :

```text
NAME              STATE           VERSION
Ubuntu-24.04      Running         2
```

### Vérifier Ubuntu

Exécuter les commandes suivantes dans Ubuntu :

```bash
cat /etc/os-release
uname -m
free -h
df -h ~
```

`cat /etc/os-release` affiche la version de la distribution.

`uname -m` affiche l’architecture matérielle. L’architecture de référence du
projet est `x86_64`.

`free -h` affiche la mémoire vive disponible.

`df -h ~` affiche l’espace disponible sur le disque contenant le dossier
personnel Linux.

## Stocker le dépôt dans Linux

Lorsque les outils de développement sont exécutés dans Ubuntu, le dépôt doit
être conservé dans le système de fichiers Linux.

Exemple :

```bash
mkdir -p ~/projects
cd ~/projects
git clone <repository-url>
cd mz-prestige-immobilier
```

Le dépôt ne doit pas être placé sous `/mnt/c` pour un usage quotidien avec les
outils Linux.

Cette règle évite de mélanger les chemins, les permissions, la sensibilité à la
casse et les comportements des systèmes de fichiers Windows et Linux.

Pour vérifier le dossier courant :

```bash
pwd
```

Exemple de résultat :

```text
/home/<user>/projects/mz-prestige-immobilier
```

## Ouvrir le dépôt dans Visual Studio Code

Visual Studio Code fonctionne sous Windows, mais le dépôt doit être ouvert dans
une fenêtre connectée à Ubuntu.

Depuis le dossier du projet :

```bash
code .
```

Le point `.` représente le dossier courant.

La fenêtre Visual Studio Code doit afficher une indication comparable à :

```text
WSL: Ubuntu-24.04
```

### Vérifier la connexion WSL de Visual Studio Code

Ouvrir un terminal intégré puis exécuter :

```bash
pwd
uname -a
```

`pwd` doit afficher un chemin Linux.

`uname -a` doit mentionner Linux et WSL2.

Les commandes du projet doivent également utiliser les installations Linux :

```bash
command -v java
command -v mvn
command -v node
command -v npm
command -v ng
command -v docker
```

Les chemins Java et Maven doivent provenir de SDKMAN.

Les chemins Node.js, npm et Angular CLI doivent provenir de NVM.

## Configurer Java et Maven

Le backend utilise Java. Maven prend en charge ses dépendances, sa compilation,
ses tests et sa construction.

SDKMAN gère les versions Java et Maven installées dans Ubuntu.

### Installer SDKMAN

Vérifier la présence des utilitaires nécessaires :

```bash
command -v curl
command -v zip
command -v unzip
```

Installer les utilitaires manquants :

```bash
sudo apt update
sudo apt install -y curl zip unzip
```

Installer SDKMAN :

```bash
curl -s "https://get.sdkman.io" | bash
```

Charger SDKMAN dans le terminal courant :

```bash
source "$HOME/.sdkman/bin/sdkman-init.sh"
```

### Vérifier SDKMAN

```bash
sdk version
command -v sdk
```

SDKMAN est installé dans le dossier personnel de l’utilisateur :

```text
~/.sdkman
```

Il ne doit pas être installé avec `sudo`.

### Installer Eclipse Temurin 25

Le projet utilise Eclipse Temurin, une distribution d’OpenJDK.

Installer le JDK de référence :

```bash
sdk install java 25.0.3-tem
```

Afficher la version active :

```bash
sdk current java
```

### Vérifier le JDK Java

```bash
java -version
javac -version
command -v java
command -v javac
echo "$JAVA_HOME"
```

Les chemins attendus commencent par :

```text
~/.sdkman/candidates/java/
```

`JAVA_HOME` doit désigner la racine du JDK actif :

```text
~/.sdkman/candidates/java/current
```

### Comprendre la compilation Java

Un fichier Java contient le code source :

```text
HelloJava.java
```

Le compilateur `javac` transforme ce fichier en bytecode :

```text
HelloJava.class
```

La chaîne d’exécution est la suivante :

```text
HelloJava.java
       │
       │ javac
       ▼
HelloJava.class
       │
       │ JVM
       ▼
Programme exécuté
```

Compiler un fichier :

```bash
javac HelloJava.java
```

Exécuter la classe compilée :

```bash
java HelloJava
```

Le fichier `.java` contient le code écrit par la développeuse ou le
développeur.

Le fichier `.class` contient le bytecode exécuté par la machine virtuelle Java.

### Installer Maven 3.9

Installer Maven avec SDKMAN :

```bash
sdk install maven 3.9.16
```

Afficher la version active :

```bash
sdk current maven
```

### Vérifier Maven

```bash
mvn -version
command -v mvn
```

La sortie doit confirmer que Maven utilise le JDK Java 25 installé avec SDKMAN.

Exemple :

```text
Apache Maven 3.9.16
Java version: 25.0.3
```

Le chemin de Maven doit commencer par :

```text
~/.sdkman/candidates/maven/
```

### Utiliser les principales commandes Maven

Compiler le code principal :

```bash
mvn compile
```

Exécuter les tests :

```bash
mvn test
```

Construire l’application :

```bash
mvn package
```

Supprimer les fichiers générés :

```bash
mvn clean
```

Le fichier principal de configuration Maven se nomme :

```text
pom.xml
```

POM signifie **Project Object Model**.

### Respecter la structure Maven

```text
backend/
├── pom.xml
├── src/
│   ├── main/
│   │   ├── java/
│   │   └── resources/
│   └── test/
│       ├── java/
│       └── resources/
└── target/
```

`src/main/java` contient le code Java de l’application.

`src/main/resources` contient les fichiers de configuration et les ressources.

`src/test/java` contient les tests Java.

`target` contient les fichiers générés par Maven. Son contenu ne doit pas être
modifié manuellement ni versionné dans Git.

## Configurer Node.js et Angular

Node.js exécute les outils nécessaires au développement du frontend Angular.

NVM gère les versions de Node.js installées dans Ubuntu.

npm gère les dépendances JavaScript et TypeScript du frontend.

### Installer NVM

Installer NVM :

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.6/install.sh | bash
```

Recharger la configuration Bash :

```bash
source "$HOME/.bashrc"
```

### Vérifier NVM

```bash
nvm --version
command -v nvm
echo "$NVM_DIR"
```

Le dossier attendu est :

```text
~/.nvm
```

NVM est une fonction Bash. `command -v nvm` peut donc afficher simplement :

```text
nvm
```

### Installer Node.js 24

```bash
nvm install 24
nvm use 24
nvm alias default 24
```

`nvm use 24` sélectionne Node.js 24 dans le terminal courant.

`nvm alias default 24` sélectionne cette branche dans les futurs terminaux.

### Vérifier Node.js et npm

```bash
node --version
npm --version
command -v node
command -v npm
nvm current
nvm alias default
```

Les chemins prioritaires doivent commencer par :

```text
~/.nvm/versions/node/
```

Afficher toutes les commandes portant ces noms :

```bash
type -a node
type -a npm
```

Une installation Windows de npm peut rester visible en seconde position dans
WSL. La version Linux installée avec NVM doit toujours apparaître en premier.

Node.js ne doit pas être installé avec :

```bash
sudo apt install nodejs
```

Les paquets npm ne doivent pas être installés avec `sudo`.

### Installer Angular CLI 22

Installer Angular CLI pour l’utilisateur courant :

```bash
npm install --global @angular/cli@22
```

Cette installation fournit la commande `ng`.

La future application Angular déclarera également sa propre version locale
d’Angular CLI dans son fichier `package.json`.

### Vérifier Angular CLI

```bash
ng version
command -v ng
npm list --global @angular/cli --depth=0
```

La commande `ng` doit provenir du dossier NVM.

Exemple :

```text
~/.nvm/versions/node/<version>/bin/ng
```

Angular CLI permet notamment de :

- créer un workspace Angular
- générer des composants et des services
- lancer le serveur de développement
- exécuter les tests
- construire les fichiers de production

## Configurer Docker Desktop

Docker exécute les services techniques du projet dans des conteneurs Linux
isolés.

Les services envisagés comprennent notamment :

- PostgreSQL
- Keycloak
- MinIO
- Mailpit

Docker Desktop fonctionne sous Windows. Le terminal Ubuntu utilise le client
Docker pour communiquer avec son moteur.

### Activer le moteur WSL2

Dans Docker Desktop, ouvrir :

```text
Settings
└── General
    └── Use the WSL 2 based engine
```

Activer l’option `Use the WSL 2 based engine`.

### Activer l’intégration Ubuntu

Dans Docker Desktop, ouvrir :

```text
Settings
└── Resources
    └── WSL Integration
```

Activer l’intégration avec la distribution utilisée par le projet, par exemple :

```text
Ubuntu-24.04
```

Appliquer les modifications puis redémarrer Docker Desktop si nécessaire.

### Vérifier Docker Desktop

Depuis Ubuntu :

```bash
docker version
docker compose version
docker info
```

`docker version` doit afficher deux sections :

```text
Client
Server
```

La section `Client` décrit la commande Docker utilisée dans Ubuntu.

La section `Server` confirme que cette commande communique avec le moteur
Docker Desktop.

Un second moteur Docker ne doit pas être installé directement dans Ubuntu
lorsque Docker Desktop assure déjà l’intégration WSL2.

Ne pas exécuter :

```bash
sudo apt install docker
sudo apt install docker.io
```

## Installer les extensions Visual Studio Code

Les extensions recommandées sont déclarées dans :

```text
.vscode/extensions.json
```

| Domaine | Extension |
| --- | --- |
| WSL | `ms-vscode-remote.remote-wsl` |
| Java | `vscjava.vscode-java-pack` |
| Spring Boot | `vmware.vscode-boot-dev-pack` |
| Angular | `angular.ng-template` |
| Conteneurs | `ms-azuretools.vscode-containers` |
| YAML | `redhat.vscode-yaml` |
| Markdown | `davidanson.vscode-markdownlint` |
| GitHub Actions | `github.vscode-github-actions` |
| GitHub | `github.vscode-pull-request-github` |

Le fichier `extensions.json` recommande les extensions, mais ne les installe
pas automatiquement.

Afficher les extensions installées :

```bash
code --list-extensions --show-versions | sort
```

L’extension expérimentale TypeScript Nightly n’est pas nécessaire. Le frontend
utilisera la version de TypeScript déclarée par Angular dans le projet.

## Vérifier l’environnement complet

Depuis le terminal intégré de Visual Studio Code :

```bash
pwd
uname -a

sdk version
java -version
javac -version
mvn -version

nvm --version
node --version
npm --version
ng version

docker version
docker compose version
```

Les commandes doivent toutes être exécutées dans Ubuntu sous WSL2.

Les chemins des outils peuvent être contrôlés avec :

```bash
command -v java
command -v javac
command -v mvn
command -v node
command -v npm
command -v ng
command -v docker
```

## Reprendre le travail après un redémarrage

Démarrer Docker Desktop.

Ouvrir Ubuntu puis rejoindre le dépôt :

```bash
cd ~/projects/mz-prestige-immobilier
```

Ouvrir le projet dans une fenêtre Visual Studio Code connectée à WSL :

```bash
code .
```

Contrôler les principaux outils :

```bash
java -version
mvn -version
node --version
ng version
docker version
```

## Appliquer la politique de mise à jour

Une notification de mise à jour ne justifie pas, à elle seule, une migration.

Avant toute mise à jour majeure :

1. consulter les notes de version officielles
2. vérifier les matrices de compatibilité
3. créer une branche dédiée
4. mettre à jour les fichiers de version du projet
5. exécuter tous les tests
6. documenter les changements
7. fusionner uniquement après validation

Les versions utilisées par le projet devront progressivement être enregistrées
dans des fichiers dédiés, notamment :

```text
.sdkmanrc
.nvmrc
pom.xml
package.json
package-lock.json
```

## Résoudre les problèmes courants

### La commande Docker est introuvable dans Ubuntu

Cause probable : l’intégration WSL de Docker Desktop n’est pas activée.

Vérifier :

```text
Docker Desktop
└── Settings
    └── Resources
        └── WSL Integration
```

Activer la distribution Ubuntu utilisée par le projet.

### npm utilise une installation Windows

Afficher toutes les occurrences :

```bash
type -a npm
```

La première ligne doit pointer vers NVM :

```text
~/.nvm/versions/node/
```

Si un ancien chemin reste mémorisé par Bash :

```bash
hash -r
```

### SDKMAN n’est pas chargé

Recharger SDKMAN :

```bash
source "$HOME/.sdkman/bin/sdkman-init.sh"
```

Vérifier ensuite :

```bash
sdk version
```

### NVM n’est pas chargé

Recharger la configuration Bash :

```bash
source "$HOME/.bashrc"
```

Vérifier ensuite :

```bash
nvm --version
```

### Maven utilise une mauvaise version de Java

Contrôler les deux environnements :

```bash
java -version
mvn -version
echo "$JAVA_HOME"
```

Maven doit utiliser le même JDK que la commande `java`.

## Documentation officielle

- [Documentation WSL](https://learn.microsoft.com/windows/wsl/)
- [Systèmes de fichiers Windows et Linux avec WSL](https://learn.microsoft.com/windows/wsl/filesystems)
- [Visual Studio Code avec WSL](https://code.visualstudio.com/docs/remote/wsl)
- [Docker Desktop avec WSL2](https://docs.docker.com/desktop/features/wsl/)
- [SDKMAN](https://sdkman.io/)
- [Utilisation de SDKMAN](https://sdkman.io/usage/)
- [Eclipse Temurin](https://adoptium.net/temurin/)
- [Installation de Maven](https://maven.apache.org/install.html)
- [Structure standard d’un projet Maven](https://maven.apache.org/guides/introduction/introduction-to-the-standard-directory-layout.html)
- [NVM](https://github.com/nvm-sh/nvm)
- [Configuration locale d’Angular CLI](https://angular.dev/tools/cli/setup-local)
- [Compatibilité des versions Angular](https://angular.dev/reference/versions)
- [Extensions Java pour Visual Studio Code](https://code.visualstudio.com/docs/java/extensions)
