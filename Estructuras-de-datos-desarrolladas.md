### Listener
Para facilitar la comunicación entre el jugador y el rival se integró al código una clase llamada controller la cual se encarga del monitoreo de las acciones realizadas durante el juego. Utiliza e implementa clases propias de java como el "Action Listener" y "Mouse Listener", los cuales se utilizan para verificar y accionar los procedimientos por medio de hilos que hacen funcionar el código de interfaz gráfica "Gui" y las demás clases al mismo tiempo actualizandose en tiempo real.

### Lista Doblemente enlazada
Para la creación historial se implementó una lista doblemente enlazada la cual toma el nombre de la carta que es jugada y la añade dentro de un JLabel que muestra dicho historial dentro de la interfaz gráfica.

### Singleton
Para la creación del "Deck" y evitar que exista una instancia doble de esta se utilizó el singleton haciendo el deck de cada usario una instancia unica durante todo el desarrollo del juego.

### Builder
Para la creación y facilitar el desarrollo se decidio implementar builder que nos permite desarrollar objetos comlejos por medio de la utiización de vario constructores.