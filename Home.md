Welcome to the angular-unju-practica wiki!

Desarrollador 1 (Figueroa Maximiliano): Arquitectura Base y Slider (Parte 1 - Punto 1)
​Este rol se encarga de preparar el esqueleto del proyecto y el primer componente visual.
​Crear un proyecto nuevo en Angular y configurar el acceso a los puntos mediante un menú utilizando routing.  
​Crear el componente "punto1" y utilizar Bootstrap para maquetar la salida de la interfaz.  
​Desarrollar un Slide Personalizado definiendo en el controlador un array de objetos como fuente de datos.  
​Estructurar los objetos del evento con nombre, descripción y una fotografía descriptiva.  
​Programar los botones y eventos necesarios para adelantar y retrasar las imágenes del slide.  


Desarrollador 2 (Alvarez Matias): Catálogo y Carrito de Compras (Parte 1 - Punto 2)
​Este rol se enfoca en el manejo de múltiples arrays y la integración de modales de Bootstrap.
​Crear el componente "punto2" para mostrar Productos Destacados mediante una lista de cards.  
​Definir en el controlador un array de objetos predefinido (con nombre, descripción, imagen y precio) que será consumido por la vista HTML.  
​Implementar el botón "agregar al carrito" para insertar un solo producto a la vez en un array secundario que represente el carrito.  
​Integrar un botón que active un modal de Bootstrap.  
​Configurar el modal para mostrar la lista de los productos elegidos y calcular el TOTAL a abonar.


​Desarrollador 3 (Daza Martin): Juego de Memoria (Parte 1 - Punto 3)
​Este rol es el más intensivo en lógica de estado y manipulación de eventos en el DOM.
​Crear el componente "punto3" maquetando la salida con Bootstrap y CSS para un tablero de 12 elementos.  
​Programar la distribución aleatoria de 6 parejas diferentes e inicializar el juego con todas las cartas tapadas usando una imagen neutral.  
​Implementar los botones "REINICIAR" para resetear el juego e "INICIAR" para comenzar la partida.  
​Programar el botón "INTENTAR" y gestionar el contador de intentos del jugador al voltear dos cartas.  
​Desarrollar la lógica de validación: si las cartas coinciden quedan descubiertas, y si fallan se vuelven a tapar restando un intento.  
​Gestionar el fin del juego (victoria al descubrir el tablero o derrota por falta de intentos) y bloquear los clics sobre elementos ya volteados.


​Desarrollador 4 (Rios Mario o Mamani Franco): Formulario y Lógica de Negocios (Parte 2)
​Este rol se encarga de la captura de datos y la reactividad del formulario de inscripción.
​Crear el formulario para capturar un objeto "Inscripcion" con los campos: dni, precio, categoriaAlumno, fechaInscripcion, email y curso.  
​Implementar una Lista Desplegable para seleccionar el tipo de alumno: 1 = Estudiante, 2 = egresado, 3 = particular.  
​Programar el evento de cambio para calcular los descuentos automáticamente: 35% para estudiantes, 50% para egresados y 0% para particulares.  
​Asegurar que el cálculo se actualice tanto al cambiar el tipo de alumno en la lista como al modificar el precio del curso.  
​Implementar la directiva ngIf para mostrar el precio total en una caja LABEL dentro del formulario, únicamente si el precio y el tipo de alumno fueron ingresados.  

Desarrollador 5 (Rios Mario o Mamani Franco): Servicios Angular, Tablas y Pipes (Parte 2)
​Este rol se encarga de la persistencia de datos (simulada) y la presentación estructurada de la información.
​Conectar el botón REGISTRAR del formulario para guardar las inscripciones en un array.  
​Crear y gestionar un Servicio de Angular para manejar todas las operaciones CRUD del array de inscripciones.  
​Implementar la librería angular-datatable en una sección inferior al formulario para mostrar todas las inscripciones realizadas.  
​Desarrollar una sección que muestre un resumen contabilizando las inscripciones por categoría de alumno y el total general.  
​Aplicar pipes de Angular para formatear visualmente la información, como los precios y las fechas (ej. formato dd/MM/yyyy). 