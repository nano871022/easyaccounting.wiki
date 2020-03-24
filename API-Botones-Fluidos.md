Esta api se contruye para poder tener una forma rapida y comoda de configurar los botones para la interfaz, es lo mas usado para crearlos para el grupo de guardar, eliminar, actualizar, cancelar, ya que usualmente se ennucentran en el mismo panel.

Las funciones usadas son:
* Stream: En la cual se pasa la clase del panel. Ejemplo: HBox.class
* setLayout: En la cual se pasa la instancia del panel donde se van a crear los botones. **Ejemplo:** botones:HBox
* setName: En la cual se pasa el nombre que se mostrara en el boton, en lo posible pasar en internacionalización. **Ejemplo:** fxml.btn.add
* setReference: En la cual se pasa el nombre que se mostrara en el tooltip, solo se puede usar este o setName.
* action: En este paso se pondra la accion a realizar el metodo debe ser sin retorno (void) y sin parametros entrada (). **Ejemplo:** void accion(); y se puede pasar de la siguiente forma this::accion.
* icon: En este paso se pondra el icono a mostrar en el boton, tambien se puede ver que cuando se usa el reference este solo muestra el icono y no el nombre del boton, Glyph.SAVE, **Glyph** es de la api aweasome.
* isVisible: Esta funcion es una funcion sobre cargada, la cual contiene diferentes tipos de parametros; Boolean y BooleanProperty. Se recomienda el boolean property ya que se pueden realizar cambios de estado, tambien se recomienda usar los que ya se encuentran sobre ABean que es save,edit,delete.
*setCommand: En este paso se pondra la letra a la cual el boton sera asignada la accion y trabajara con el comando **ALT+(LETRA).**
* build: Esta funcion se usa para cuando se termina de realizar la especificacion se proceda a la construccion de los bonotes y sean cargados sobre el panel creado para este caso.

**Nota:** Para finalizar se le indica que cuando se realiza la configuración cada vez que se ponda un setName o setReference se crea un nuevo boton y los siguientes funciones usadas sera tomadas para el ultimo setName/setReference usado, también se indica que el build es lo ultimo que se pone ya que es la funcion final despues de esto nada sera tomado.