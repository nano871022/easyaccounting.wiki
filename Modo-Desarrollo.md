Para trabajar en modo desarrollo, compilar y lanzar la aplicación usar el siguiente script

`export path_props=path_donde_se_encuentran_properties_configuracion`

`export ConsolePrint=true`

`cd git/pyt/pyt-contabilidad/`

`mvn clean install`

`java -jar pyt-app/target/easy-accounting.jar`

No olvidar que se debe tener instalada la version 10 de java o ajustar la futura para tener el javafx por defecto, se presentar errores con versiones futuras debido a que el jdk no incorpora el java fx