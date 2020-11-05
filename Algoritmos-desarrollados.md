Para la implementación de la interfaz gráfica se implementó un paquete llamado "gui" el cual incluye una serie de clases que se encuentran interconectadas y se manejan por medio de una clase llamada "Gui", de manera que tanto la visualización del código y la comunicación del mismo sea más eficiente.

Para el manejo de las cartas se implementaron clases que controlan tanto el coste del mana como el ataque y los efectos de las cartas. Estas son controladas a través de una clase llamada "Carta".

Para facilitar la comunicación entre el jugador y el rival se integró al código una clase llamada controller la cual se encarga del monitoreo de las acciones realizadas durante el juego. Utiliza 

Para la creación historial se implementó una lista doblemente enlazada la cual toma el nombre de la carta que es jugada y la añade dentro de un Jlabel que muestra dicho historial dentro de la interfaz gráfica.