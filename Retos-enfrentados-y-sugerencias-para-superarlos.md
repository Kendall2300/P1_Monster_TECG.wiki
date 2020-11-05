# Retos Enfrentados
1. Falta de tiempo para dedicar al desarrollo e investigación para el correcto desarrollo del proyecto.
1. Errores a la hora de cargar las imágenes para las cartas.
1. El controlador puede no llegar a lanzar las excepciones que surgen durante el juego.
1. El tablero puede no actualizarse inmediatamente una carta es jugada.
1. Trabajar con tantas clases puede no ser beneficioso a la hora de revisar los bugs dentro del juego.

# Sugerencias para superarlos
1. Establecer un cronograma de tiempos esperados para el desarrollo de ciertas fases del proyecto.
1. Asegurarse de introducir los path a las imágenes antes de escribir el código que va a llamar dicha imagen.
1. Esto sucede no por error del controlador, si no por la mala implementación de un metodo qu es llamado por la misma, la mejor solución es asegurar que todos los metodos funcionan debidamente antes de implementarlos en el controlador.
1. Esto sucede porque existe un dato mal incluido en los metodos update del código del panel correspondiente.
1. Reducir las clases puede ser un gran opcion puesto que algunas repiten varios metodos muy similares.