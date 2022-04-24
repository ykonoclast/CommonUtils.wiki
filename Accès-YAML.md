# Généralités

Les fichiers YAML d'un module sont lus dans le répertoire "YAML", les noms des fichiers et les sous-répertoires sont libres.

Pour que cette fonctionnalité marche le module appelant doit avoir dans son module-info la ligne :
opens res.[nom-module-tireté].YAML


# Mise en oeuvre
La méthode Map<String, Object> getYamlDoc(String p_path) de FileResourceHelper renvoie le contenu complet d'un fichier YAML sous la forme d'une Map.
Dans cette Map :
Tous les objets sont eux-mêmes des Maps.
Tous les tableaux sont des ArrayLists.

Exemple : Soit le fichier YAML suivant :
`{`

    `"traits": ["physique", "coordination", "mental", "volonté", "présence"],`

    `"lbl_attaque": "attaque",`
    `"lbl_parade": "parade",`
    `"lbl_metier": "art & métier",`
    `"arbre_domaines": [{`
	    `"lbl": "analyse",`
	    `"comps": ["empathie", "investigation", "politique"]`
	`}, {`
	    `"lbl": "arts et métiers",`
	    `"comps": ["art & métier"]`
	`}, {`
	    `"lbl": "arts physiques",`
	    `"comps": ["acrobatie", "athlétisme", "équitation"]`
	`}, {`
	    `"lbl": "combat au corps à corps",`
	    `"comps": []`
	`}, {`
	    `"lbl": "combat à distance",`
	    `"comps": []`
	`}, {`
	    `"lbl": "érudition",`
	    `"comps": ["culture", "occultisme", "sciences", "stratégie"]`
	`}, {`
	    `"lbl": "ombres",`
	    `"comps": ["furtivité", "larcin", "sécurité"]`
	`}, {`
	    `"lbl": "nature",`
	    `"comps": ["pièger", "pister", "survie"]`
	`}, {`
	    `"lbl": "social",`
	    `"comps": ["art oratoire", "étiquette", "séduction", "subterfuge"]`
	`}]`
`}`

On veut accéder à la chaîne "sciences" (indice 2) du tableau "comps" de l'objet à lbl : "érudition" du tableau (indice 5) "arbre_domaines". Le code suivant le fera :

`FileResourceHelper instance = FileResourceHelper.getInstance(getClass().getModule().getName());//on récupère l'instance de FileResourceHelper de son module`

`Map<String, Object> map = instance.getYamlDoc("fichier.yaml");//on récupère le fichier YAML sous la forme d'une Map`

`ArrayList<Map<String, Object>> list = (ArrayList<Map<String, Object>>) map.get("arbre_domaines");//on récupère le tableau "arbre_domaines"`

`Map<String, Object> map5 = list.get(5);//On récupère l'objet ayant l'indice 5 dans le tableau précédent`

`ArrayList<String> comps = (ArrayList<String>) map5.get("comps");//On récupère le tableau "comps" dans l'objet précédent`

`System.out.println(comps.get(2));//On récupère la chaîne d'indice 2 dans le tableau précédent`

