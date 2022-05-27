![download](https://user-images.githubusercontent.com/73245265/170789740-f8bc7f19-18bf-4cc2-97e8-85b7e35b5e9a.png)

# Universidad Técnica Particular de Loja
### **Intregrantes:** 

- Renny Poma 
- Luis Granda

### Manejo y Utilizacion de Threads Model y Actor Model en java
### > Definicion de Threads Model

Tenemos que un thread dentro de un programa es el único control de flujo. Las Threads también se los denomina como procesos livianos (lightweight process) o tambien como "Contexto de ejecucion" ya que, cada uno de los thread debe contar con recursos propios. No obstante, en un programa toda thread tiende a compartir muchos recursos,como por ejemplo los archivos abiertos y el espacio en memoria. 

Para Java en la clase Thread se encuentran encapsulados los hilos.Para la creacion de los hilos existen dos maneras de realizarlo: la primera es crear una clase que implemente la interfaz Runnable que nos obliga a definir el método run(), y la segunda seria heredar de Thread redefiniendo el método run().

### >Concepto del Modelo de Actores

El Actor Model o modelo actor es un modelo conceptual de comunicación concurrente basado en lo que se conoce como “actores”, el cual es un proceso de computación o una función explicita y que cumplen con la función de enviar mensajes y se comportan de una manera determinada ante la recepción de cada uno.

Los actores tienen la capacidad de crear otros actores y tienen la destreza de supervisar a los que crean. La creación de estos actores sirve para delegar diferentes tipos de tareas, lo cual es útil para aliviar algunas responsabilidades y diseñar un buen modelo de actores. Se debe de intentar de que cada uno de los actores tenga el menor número de competencias posible, de tal manera que quede claro qué mensajes debe procesar cada actor, cómo deben reaccionar a los mismos y cómo deben manejar errores. Si un actor no puede manipular un error, entonces deberá pasar el problema a su supervisor, de esta manera, se logra que cada error generado sea manejado por el actor adecuado.

Las características de un actor son las siguientes:

•	Toda la computación es efectuada dentro del actor

•	Los actores solo pueden comunicarse por mensajes

•	En respuesta a un mensaje recibido un actor puede cambiar su estado o comportamiento

•	Crear un número infinito de actores hijos

•	Enviar mensajes a otros actores


Para poder trabajar con el modelo de actores en el ejercicio planteado nos ayudaremos de una biblioteca de código abierto llamada Akka la cual nos ayudara ha desarrollar fácilmente aplicaciones concurrentes y distribuidas utilizando Java o Scala aprovechando el Modelo Actor. 