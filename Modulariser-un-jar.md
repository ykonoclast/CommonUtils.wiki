Le script suivant prend en paramétre un fichier .jar et le modularise, ce peut être utilisé pour produise une version modulaire de SankeYaml.jar par exemple.

`#!/bin/sh`

`mkdir temp`

`echo "generating module-info.java"`

`jdeps --generate-module-info temp `

`cd temp`

`cd *`

`mkdir classes`

`cd classes`

`echo "unpacking jar to allow compiling module-info.java"`

`jar xf ../../../`

`echo "compiling module-info.java"`

`javac -d . ../module-info.java`

`echo "updating source jar with module descriptor"`

`jar uf ../../../ -C . module-info.class`
