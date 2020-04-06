## PHP Coding Standards Fixer

https://github.com/FriendsOfPHP/PHP-CS-Fixer

1. Installation

```bash
composer require --dev friendsofphp/php-cs-fixer
```

2. Exécuter la correction automatique

Sous Unix

```bash
vendor/bin/php-cs-fixer fix --using-cache=no --rules=@Symfony src
```

Sous Windows

```bash
vendor\bin\php-cs-fixer fix --using-cache=no --rules=@Symfony src
```


## PHPStan

https://github.com/phpstan/phpstan

1. Installation

```bash
composer require --dev phpstan/phpstan-symfony
composer require --dev phpstan/phpstan-doctrine
composer require --dev phpstan/phpstan-phpunit
composer require --dev phpstan/extension-installer
```

2. Création du fichier de configuration ```phpstan.neon``` à la racine du projet symfony

```yml
parameters:
  level: 3
  paths:
    - %currentWorkingDirectory%/src
    - %currentWorkingDirectory%/tests
  symfony:
    container_xml_path: '%currentWorkingDirectory%/var/cache/dev/App_KernelDevDebugContainer.xml'
  autoload_directories:
    - %currentWorkingDirectory%/tests
  excludes_analyse:
    - %currentWorkingDirectory%/src/Migrations
```

3. Lancer PHPStan pour vérifier notre code métier

Sous unix

```bash
vendor/bin/phpstan analyse
```

Sous windows

```bash
vendor\bin\phpstan analyse
```

Pour changer le niveau d'exigence de 0 à 7 (7 est le plus stricte)
 
```bash
vendor\bin\phpstan analyse -l 5
```