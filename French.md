# Procédure de construction du projet PHP-MVC

***

## Init Project

### Create .gitignore

* Créez un fichier **.gitignore** à la racine
* Renseignez les noms des dossiers & des fichiers que l'on ne souhaite pas commiter avec Git
* [Doc](https://git-scm.com/docs/gitignore)
* [Exemple](https://github.com/philippebeck/php-mvc/blob/master/.gitignore)

### Create composer.json

* Créez un fichier **composer.json** à la racine
* Renseignez les informations importantes tel que le nom du projet, la version, l'autoload & les dépendances PHP
* [Doc](https://getcomposer.org/doc/04-schema.md)
* [Exemple](https://github.com/philippebeck/php-mvc/blob/master/composer.json)

### Add composer.lock

* Ouvrez le terminal à la racine
* Tapez `composer install`
* Cela installera les dépendances PHP dans le dossier */vendor/*, produira les fichiers **composer.lock** & **autoload.php**
* [Doc](https://getcomposer.org/doc/03-cli.md)

### Create package.json

* Créez un fichier **package.json** dans le dossier */public/*
* Renseignez les informations importantes tel que le nom du projet & les dépendances Frontend
* [Doc](https://docs.npmjs.com/files/package.json)
* [Exemple](https://github.com/philippebeck/php-mvc/blob/master/public/package.json)

### Add package-lock.json

* Ouvrez le terminal dans le dossier */public/*
* Tapez `npm install`
* Cela installera les dépendances Frontend dans le dossier _/public/nodes_modules/_ & produira le fichier **package-lock.json**
* [Doc](https://docs.npmjs.com/cli/install)

***

## Init Controller

### Create Router.php

* Créez un fichier **Router.php** dans le dossier */src/*
* La classe **Router** doit gérer les routes vers toutes les méthodes de tous les contrôleurs
* [Exemple](https://github.com/philippebeck/php-mvc/blob/master/src/Router.php)

### Create index.php

* Créez un fichier **index.php** dans le dossier */public/*
* L'index est le point d'entrée de l'application, sera visible de l'extérieur & ne doit contenir que le strict minimum de logique
* [Exemple](https://github.com/philippebeck/php-mvc/blob/master/public/index.php)

### Create MainController.php

* Créez un fichier **MainController.php** dans le dossier */src/Controller/*
* La classe **MainController** doit gérer tous les besoins recurrants sur l'ensemble de l'application
* [Exemple](https://github.com/philippebeck/php-mvc/blob/master/src/Controller/MainController.php)

### Create HomeController.php

* Créez un fichier **HomeController.php** dans le dossier */src/Controller/*
* La classe **HomeController** doit gérer tous les besoins de la page **home** de l'application
* [Exemple](https://github.com/philippebeck/php-mvc/commit/662468e480b4c7a28dafe5ca2af6b401d561bcf0)

### Create home.twig

* Créez un fichier **home.twig** dans le dossier */src/View/*
* La vue **home** doit afficher tous les éléments que l'on souhaite disponibles à l'accueil de l'application
* [Exemple](https://github.com/philippebeck/php-mvc/commit/2eccbc1d6e68f5fa2221b5c0ca1b44aa3a9a07c7)

***

## Init Model

### Create db.sql

* Créez un fichier **db.sql** dans le dossier */config/*
* La création de la BDD, des tables & l'insertion des données se fait via l'import de ce fichier dans PhpMyAdmin
* [Exemple](https://github.com/philippebeck/php-mvc/blob/master/config/db.sql)

### Create db.php

* Créez un fichier **db.php** dans le dossier */config/*
* L'accès à la BDD se fait grâce aux Contantes Globales définies dans ce fichier
* [Exemple](https://github.com/philippebeck/php-mvc/blob/master/config/db.php)

### Create PDOFactory.php

* Créez un fichier **PDOFactory.php** dans le dossier */src/Model/Factory/*
* Crée la connexion à SQL via PDO si elle n'existe pas & renvoie PDO
* [Exemple](https://github.com/philippebeck/php-mvc/blob/master/src/Model/Factory/PDOFactory.php)

### Create PDOModel.php

* Créez un fichier **PDOModel.php** dans le dossier */src/Model/*
* Prépare les requêtes requises en paramètres, les exécute & renvoie un résultat
* [Exemple](https://github.com/philippebeck/php-mvc/blob/master/src/Model/PDOModel.php)

### Create ModelFactory.php

* Créez un fichier **ModelFactory.php** dans le dossier */src/Model/Factory/*
* Crée le Model s'il n'existe pas & le renvoie
* [Exemple](https://github.com/philippebeck/php-mvc/blob/master/src/Model/Factory/ModelFactory.php)

### Create MainModel.php

* Créez un fichier **MainModel.php** dans le dossier */src/Model/*
* La classe **MainModel** est abstraite & doit être héritée par toutes les modèles de l'application
* Cette classe mère **crée les requêtes CRUD** pour l'ensemble de l'application
* [Exemple](https://github.com/philippebeck/php-mvc/blob/master/src/Model/MainModel.php)

### Create UserModel.php

* Créez un fichier **UserModel.php** dans le dossier */src/Model/*
* La classe **UserModel** gère les requêtes vers la BDD pour la table **User**
* L'absence de méthode dans son corps se justifie par l'utilisation de l'héritage de la classe **MainModel**
* [Exemple](https://github.com/philippebeck/php-mvc/blob/master/src/Model//UserModel.php)

### Update HomeController to get Users Datas

* Modifiez le fichier **HomeController.php**
* L'ajout d'un appel au modèle **UserModel** via le **ModelFactory** pour lister les données est nécessaire pour récupérer les informations
* L'ajout d'un argument supplémentaire (pour renvoyer une variable contenant les données des utilisateurs sous forme de tableau) est alors possible pour permettre l'accès à ces données depuis la vue **home**
* [Exemple](https://github.com/philippebeck/php-mvc/commit/5d5543a963b92fd6c7269dc4eee8c0656e5e27dc)

### Udpate home.twig to use Users Datas

* Modifiez le fichier **home.twig** afin d'utiliser les données récupérées depuis la **BDD**
* L'ajout d'une structure HTML pour accueillir une seconde partie est préférable
* L'ajout dans cette seconde partie d'une boucle sur le tableau récupéré permet d'en afficher le contenu utilisateur par utilisateur
* [Exemple](https://github.com/philippebeck/php-mvc/commit/ca790e46d918c4f6f8044b657ef96eb37c559aa0)

***

## Init View

### Create navbar.twig to include it

* Créez un fichier **navbar.twig** dans le dossier */src/View/layout/*
* La création d'un fichier dont la balise principale est une balise **<nav>** & contenant uniquement le code HTML de la navbar permet de l'inclure dans le layout grâce à la fonction Twig **include()**
* [Exemple](https://github.com/philippebeck/php-mvc/blob/master/src/View/layout/navbar.twig)

### Create footer.twig to include it

* Créez un fichier **footer.twig** dans le dossier */src/View/layout/*
* La création d'un fichier dont la balise principale est une balise **<footer>** & contenant uniquement le code HTML du footer permet de l'inclure dans le layout grâce à la fonction Twig **include()**
* [Exemple](https://github.com/philippebeck/php-mvc/blob/master/src/View/layout/footer.twig)

### Create style.css

* Créez un fichier **style.css** dans le dossier */public/css/*
* Ce fichier **CSS** contient le code CSS personnalisé de l'application
* [Exemple](https://github.com/philippebeck/php-mvc/blob/master/public/css/style.css)

### Create script.js

* Créez un fichier **script.js** dans le dossier */public/js/*
* Ce fichier **JS** contient le code JS personnalisé de l'application
* [Exemple](https://github.com/philippebeck/php-mvc/blob/master/public/js/script.js)

### Create layout.twig & link the previous files

* Créez un fichier **layout.twig** dans le dossier */src/View/layout/*
* Ce fichier contient la structure principale de toutes les vues & appelle grâce à la fonction **block()** les informations spécifiques de chaque vue
* [Exemple](https://github.com/philippebeck/php-mvc/blob/master/src/View/layout/layout.twig)

### Create PhpMvcExtension.php

* Créez un fichier **PhpTwigExtension.php** dans le dossier */src/Controller/Extension/*
* Ce fichier permet de définir des éléments tel que des méthodes afin que ces éléments soient utilisables depuis les vues Twig
* [Doc](https://symfony.com/doc/current/templating/twig_extension.html)
* [Exemple](https://github.com/philippebeck/php-mvc/tree/master/src/Controller/Extension/PhpMvcExtension.php)

### Update home.twig to implement the layout

* Modifiez le fichier **home.twig** afin d'intégrer le layout
* L'intégration du layout se fait en appelant le layout avec le mot clef **extends**, puis en définissant les blocks de données à intégrer avec la fonction **block()**
* [Exemple](https://github.com/philippebeck/php-mvc/blob/master/src/View/home.twig)

***

## Init App

### Connect to Dependabot, Codacy & Code Climate

* Connectez le projet à Dependabot, Codacy & Code Climate
* Les liaisons à ces outils permettent une gestion automatique des dépendances du projet, ainsi que de la qualité & de la maintenabilité de son code
* [Dependabot](https://dependabot.com)
* [Codacy](https://www.codacy.com)
* [Code Climate](https://codeclimate.com)

### Fix Code to get good Badges

* Effectuez les corrections possibles concernant les issues présentées par les outils
* Un badge permet de voir en temps réel le niveau de qualité & de maintenabilité du projet

### Make as a Package on Packagist

* Si l'on souhaite faire un package gérable avec **Composer** de son projet
* Soumettez le projet sur Packagist, puis reliez-le à l'aide d'un Webhook depuis les *Settings* du repository
* [Submit @Packgist](https://packagist.org/packages/submit)

### Create README.md

* Modifiez le fichier **README.md**
* Ce fichier contient les informations principales du projet : sa description, sa procédure d'installation, ses liens, ses badges, etc...
* [Exemple](https://github.com/philippebeck/php-mvc/blob/master/README.md)

### Make as a Template on GitHub

* Si l'on souhaite faire un template GitHub de son projet
* Cochez la case *Template repository* dans les *Settings* du repository
* Un bouton *Use this template* devient alors apparent & permet d'initialiser un nouveau projet à partir du code du projet Template

### Create the first Release

* La création d'un Release permet de proposer une version finie du projet
* Mais également, concernant **Packagist**, cela permet la mise à jour automatique du package (tant que le numéro de version est nouveau)