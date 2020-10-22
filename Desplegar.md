Para poder desplegar la aplicación despues que se tenga el ccompilado, se debe realizar una configuracioón en variables de ambiente o pasar dicha configuración por propiedades en la ejecucion de la aplización, esto lo que permite es dejar configurada la aplicacion en carpeta independientes segun necesidades.

La variable de entorno necesaria se llama **path_props** en la cual contendra los diferentes archivos de configuración como lo son data.properties, log.properties, name-sql.properties, connection-jdbc.properties, menu.properties y simple-service.properties, todos estas configuraciones deben encontrarse en donde se indica la variable de entorno.

En linux se crea **export path_props=ruta-configuracion-propiedades**

En windows **set path_props=ruta-configuracion-propiedads**

Cuando se ejecuta por ambiente solo se llama el jar ejemplo: java -jar easy-accounting.jar

Si se desea pasar por propiedades sería
java -jar easy-accounting.jar -Dpath_properties=ruta-configuracion-propiedades

Otra variable de entorno usada es **ConsolePrint** con la cual cuando se imprime en el log,siempre se imprimira en consola de la ejecución si no se habilita a **false** en la consula donde se ejecuta nunca muestra nada que se imprima en el log, pero si se pone en **true** se mostrara en el consola, esto es usado para modo de desarrollo.

**Nota:** Siempre se buscara primero por propiedad y despues por ambiente.
Para el despliegue recordar tener version de java 10 instalada, ya que se presenta errores con posterior y openjdk ya no se suministra el javafx con el JDK