# Procédure de construction du projet PHP-MVC

***

## 0.1.0 : Init Project

### Create .gitignore

* Créez un fichier **.gitignore** à la racine du projet
* Renseignez les noms des dossiers & des fichiers que l'on ne souhaite pas commiter avec Git
* [Doc](https://git-scm.com/docs/gitignore)
* [Exemple](https://github.com/philippebeck/php-mvc/blob/master/.gitignore)

### Create composer.json

* Créez un fichier **composer.json** à la racine du projet
* Renseignez les informations importantes tel que le nom du projet, la version, l'autoload & les dépendances PHP
* [Doc](https://getcomposer.org/doc/04-schema.md)
* [Exemple](https://github.com/philippebeck/php-mvc/blob/master/composer.json)

### Add composer.lock

* Ouvrez le terminal à la racine du projet
* Tapez `composer install`
* Cela installera les dépendances PHP, produira le composer.lock & l'autoload
* [Doc](https://getcomposer.org/doc/03-cli.md)

### Create package.json

* Créez un fichier **package.json** dans le dossier public du projet
* Renseignez les informations importantes tel que le nom du projet & les dépendances Frontend
* [Doc](https://docs.npmjs.com/files/package.json)
* [Exemple](https://github.com/philippebeck/php-mvc/blob/master/public/package.json)

### Add package-lock.json

* Ouvrez le terminal dans le dossier public du projet
* Tapez `npm install`
* Cela installera les dépendances Frontend dans le dossier public/nodes_modules/ & produira le package-lock.json
* [Doc](https://docs.npmjs.com/cli/install)

***

## 0.1.1 : Init Controller

### Create Router.php

### Create index.php

### Create MainController.php

### Create HomeController.php

### Create home.twig

***

## 0.1.2 : Init Model

### Create db.sql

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