# Généralités
Les properties d'un module sont lues dans le répertoire "app", les noms des fichiers et les sous-répertoires sont libres.

Pour que cette fonctionnalité marche le module appelant doit avoir dans son module-info la ligne :
opens res.[nom-module-tireté].strings


# Mise en oeuvre
Cela passe par la méthode String getAppProperty(String p_baseFilePath, String p_property) de FileResourceHelper, qui prend en paramétre un chemin relatif au répertoire "app" (dont sous-répertoires) et la chaîne clé de property désirée.