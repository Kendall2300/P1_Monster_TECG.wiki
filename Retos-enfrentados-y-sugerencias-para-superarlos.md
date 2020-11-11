# Retos Enfrentados
1. Falta de tiempo para dedicar al desarrollo e investigación para el correcto desarrollo del proyecto.
1. Errores a la hora de cargar las imágenes para las cartas.
1. El controlador puede no llegar a lanzar las excepciones que surgen durante el juego.
1. El tablero puede no actualizarse inmediatamente una carta es jugada.
1. Trabajar con tantas clases puede no ser beneficioso a la hora de revisar los bugs dentro del juego.
1. Los hechizos y secretos no cancelan si se toca la x del panel options que se crea.

# Sugerencias para superarlos
1. Establecer un cronograma de tiempos esperados para el desarrollo de ciertas fases del proyecto.
1. Asegurarse de introducir los path a las imágenes antes de escribir el código que va a llamar dicha imagen.
1. Esto sucede no por error del controlador, si no por la mala implementación de un metodo qu es llamado por la misma, la mejor solución es asegurar que todos los metodos funcionan debidamente antes de implementarlos en el controlador.
1. Esto sucede porque existe un dato mal incluido en los metodos update del código del panel correspondiente.
1. Reducir las clases puede ser un gran opcion puesto que algunas repiten varios metodos muy similares.
1. Se puede resolver indicandolo en el controller con una sentencia de if solo es necesario configurarlo.

# Lecciones Aprendidas
1. Siempre se va a fallar más de una vez y las cosas no van a salir como se esperaban.
1. Si un problema se resuelve 20 más aparecen.
1. La correcta gestión del tiempo es una de las partes más importantes durante el desarrollo un proyecto.
1. Consultar la documentación oficial de una clase cuando ocurre un error del cual no se tiene conocimiento.
1. La piedra angular en el desarrollo de un proyecto es la colaboración por parte de todos los miembros del grupo.
1. La mejor manera de progresar es no rendirse.