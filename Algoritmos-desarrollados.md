### Gui
Para la implementación de la interfaz gráfica se implementó un paquete llamado "Gui" el cual incluye una serie de clases que se encuentran interconectadas y se manejan por medio de una clase llamada "Gui", de manera que tanto la visualización del código y la comunicación del mismo sea más eficiente.

### Carta
Para el manejo de las cartas se implementaron clases que controlan tanto el coste del mana como el ataque y los efectos de las cartas. Estas son controladas a través de una clase llamada "Carta".

### Exceptions
Para facilitar el control de errores se implementó un paquete de nombre "Exceptions" el cual contiene una serie de excepciones personalizadas, las cuales cada una se encuentra en una clase, y son controladas por una sola clase llamada "UnexpectedFormatException" que se hereda de la clase de Java "Exception".

### Board
Para el manejo de la creación del tablero se introdujo una clase llamada "Board" la cual se encarga de llamar otras que generan y producen las instancias necesarias para generar un tablero completamente utilizable.
