# Procédure de construction du projet PHP-MVC

***

## 0.1.0 : Init Project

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
* Cela installera les dépendances PHP dans le dossier _/vendor/_, produira les fichiers **composer.lock** & **autoload.php**
* [Doc](https://getcomposer.org/doc/03-cli.md)

### Create package.json

* Créez un fichier **package.json** dans le dossier _/public/_
* Renseignez les informations importantes tel que le nom du projet & les dépendances Frontend
* [Doc](https://docs.npmjs.com/files/package.json)
* [Exemple](https://github.com/philippebeck/php-mvc/blob/master/public/package.json)

### Add package-lock.json

* Ouvrez le terminal dans le dossier _/public/_
* Tapez `npm install`
* Cela installera les dépendances Frontend dans le dossier _/public/nodes_modules/_ & produira le fichier **package-lock.json**
* [Doc](https://docs.npmjs.com/cli/install)

***

## 0.1.1 : Init Controller

### Create Router.php

* Créez un fichier **Router.php** dans le dossier _/src/_
* La classe **Router** doit gérer les routes vers toutes les méthodes de tous les contrôleurs
* [Exemple](https://github.com/philippebeck/php-mvc/blob/master/src/Router.php)

### Create index.php

* Créez un fichier **index.php** dans le dossier _/public/_
* L'index est le point d'entrée de l'application, sera visible de l'extérieur & ne doit contenir que le strict minimum de logique
* [Exemple](https://github.com/philippebeck/php-mvc/blob/master/public/index.php)

### Create MainController.php

* Créer un fichier **MainController.php** dans le dossier _/src/Controller/_
* La classe **MainController** doit gérer tous les besoins recurrants sur l'ensemble de l'application
* [Exemple](https://github.com/philippebeck/php-mvc/blob/master/src/Controller/MainController.php)

### Create HomeController.php

* Créer un fichier **HomeController.php** dans le dossier _/src/Controller/_
* La classe **HomeController** doit gérer tous les besoins de la page **home** de l'application
* [Exemple](https://github.com/philippebeck/php-mvc/commit/662468e480b4c7a28dafe5ca2af6b401d561bcf0)

### Create home.twig

* Créer un fichier **home.twig** dans le dossier _/src/View/_
* La vue **home** doit afficher tous les éléments que l'on souhaite disponibles à l'accueil de l'application
* [Exemple](https://github.com/philippebeck/php-mvc/commit/2eccbc1d6e68f5fa2221b5c0ca1b44aa3a9a07c7)

***

## 0.1.2 : Init Model

### Create db.sql

* Créer un fichier **db.sql** dans le dossier _/config/_
* La création de la BDD, des tables & l'insertion des données se fait via l'import de ce fichier dans PhpMyAdmin
* [Exemple](https://github.com/philippebeck/php-mvc/blob/master/config/db.sql)

### Create db.php

### Create PDOFactory.php

### Create PDOModel.php

### Create ModelFactory.php

### Create MainModel.php

### Create UserModel.php

### Update HomeController to get Users Datas

### Udpate home.twig to use Users Datas 

***

## 0.1.3 : Init View

### Create navbar.twig to include it

### Create footer.twig to include it

### Create style.css

### Create script.js

### Create layout.twig & link the previous files

### Create PhpMvcExtension.php

### Update home.twig to implement the layout

***

## 0.2.0 : Init App

### Connect to Dependabot, Codacy & Code Climate

### Fix Code to get good Badges

### Make as a Package on Packagist

### Create README.md

### Make as a Template on GitHub

### Create the first Release