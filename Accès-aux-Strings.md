# Généralités
Les Strings d'un module sont lues dans le répertoire "strings", via le fichier "exceptions.properties" et "generalstrings.properties"

Pour que cette fonctionnalité marche le module appelant doit avoir dans son module-info la ligne :
opens res.[nom-module-tireté].strings

# Strings générales
La méthode getString(String p_property, Locale p_locale) est disponible dans une instance de FileResourceHelper.
Elle prend en paramétre la property dans generalstrings.properties et une locale.
La locale peut être simplement Locale.getDefault()

# Exceptions
CommonUtils fournit plusieurs racines de messages d'erreur standards, eux-mêmes localisables (de base français et anglais existent, si la locale passée en paramétre n'est ni français ni anglais, on utilise la locale par défaut du système, si celle-ci n'est elle-même ni français ni anglais, c'est l'anglais qui est utilisé).

Les méthodes suivantes sont disponibles :
* void paramAberrant(String p_propExcep, Locale p_locale) : émet une IllegalArgumentException avec un message issu des textes standards du fichier "exceptions.properties".
* void paramAberrant(String p_propExcep, String p_complementTexte, Locale p_locale) : idem que ci-dessus, mais avec un complément de texte libre.
* void mauvaiseMethode(String p_propExcep, Locale p_locale) : émet une IllegalStateException avec un message issu des textes standards du fichier "exceptions.properties".
* void mauvaiseMethode(String p_propExcep, String p_complementTexte, Locale p_locale) : idem que ci-dessus, mais avec un complément de texte libre.
* void fichIntrouvable(String p_propExcep, Locale p_locale) : émet une FileNotFoundException avec un message issu des textes standards du fichier "exceptions.properties".
* void fichIntrouvable(String p_propExcep, String p_complementTexte, Locale p_locale) : idem que ci-dessus, mais avec un complément de texte libre.

 

