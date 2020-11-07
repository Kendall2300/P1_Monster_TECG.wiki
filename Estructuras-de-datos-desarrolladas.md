### Listener
Para facilitar la comunicación entre el jugador y el rival se integró al código una clase llamada controller la cual se encarga del monitoreo de las acciones realizadas durante el juego. Utiliza e implementa clases propias de java como el "Action Listener" y "Mouse Listener", los cuales se utilizan para verificar y accionar los procedimientos por medio de hilos que hacen funcionar el código de interfaz gráfica "Gui" y las demás clases al mismo tiempo actualizandose en tiempo real.

### Lista Doblemente enlazada
Para la creación historial se implementó una lista doblemente enlazada la cual toma el nombre de la carta que es jugada y la añade dentro de un JLabel que muestra dicho historial dentro de la interfaz gráfica.