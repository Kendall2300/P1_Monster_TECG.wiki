Para la implementación de la interfaz gráfica se implementó un paquete llamado "Gui" el cual incluye una serie de clases que se encuentran interconectadas y se manejan por medio de una clase llamada "Gui", de manera que tanto la visualización del código y la comunicación del mismo sea más eficiente.

Para el manejo de las cartas se implementaron clases que controlan tanto el coste del mana como el ataque y los efectos de las cartas. Estas son controladas a través de una clase llamada "Carta".

Para facilitar la comunicación entre el jugador y el rival se integró al código una clase llamada controller la cual se encarga del monitoreo de las acciones realizadas durante el juego. Utiliza e implementa clases propias de java como el "Action Listener" y "Mouse Listener", los cuales se utilizan para verificar y accionar los procedimientos por medio de hilos que hacen funcionar el código de interfaz gráfica "Gui" y las demás clases al mismo tiempo actualizandose en tiempo real.

Para la creación historial se implementó una lista doblemente enlazada la cual toma el nombre de la carta que es jugada y la añade dentro de un Jlabel que muestra dicho historial dentro de la interfaz gráfica.

Para facilitar el control de errores se implementó un paquete de nombre "Exceptions" el cual contiene una serie de excepciones personalizadas, las cuales cada una se encuentra en una clase, y son controladas por una sola clase llamada "UnexpectedFormatException" que se hereda de la clase de Java "Exception".

