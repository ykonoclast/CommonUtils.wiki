# Conventions et prérequis
## Répertoires et fichiers standards
CommonUtils fonctionne à l'échelle du module et s'attend à trouver, pour chaque module, la structure suivante :

Répertoire "res" à la racine du module (sous NetBeans, dans les sous-répertoires "classes" et, éventuellement, "test" de "src"). Dans ce répertoire doit se trouver un sous-répertoire avec le nom du module **avec les points remplacés par des tirets "-"**.

Dans le répertoire de module, trois sous-répertoires (tous facultatifs si l'on n'appelle pas une ressource devant y être placée) :
* "strings" : contient deux fichiers standards : "generalstrings.properties" (contenant toutes les chaînes du module) et "exceptions.properties" (contenant les messages d'erreur) ; ces deux fichiers peuvent être déclinés en locales pour l'i18n.
* "app" : contenant les autres fichiers .properties de l'application (nommage et sous-répertoires libres)
* "YAML" : contenant tous les fichiers YAML/JSON de l'application (nommage et sous-répertoires libres)


## Prérequis techniques
* le jar de SnakeYaml2 (SnakeYaml-engine) version modularisée doit être sur le modulepath de l'application appelant CommonUtils
* le module-info des modules appelant doit utiliser la directive "opens" pour chacun des trois répertoires standards de CommonUtils (sous la forme de package). Ce sera re-précisé dans les pages détaillant les accès.

# Point d'entrée général
L'accès aux fonctionnalités se fait par la classe FileResourceHelper, précisément sa méthode getInstance, laquelle prend le nom de module en paramétre (utiliser getClass().getModule().getName() comme paramétre). L'instance retournée permet d'accéder aux méthodes exploitant les ressources, voir pages dédiées pour cela.

