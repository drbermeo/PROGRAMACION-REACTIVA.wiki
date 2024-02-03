
La programación reactiva es un paradigma de la programación asíncrona orientado al flujo de datos y la propagación del cambio. Los flujos permiten trabajar con datos de manera asincrónica y reactiva, lo que es esencial para manejar eventos en tiempo real. En lugar de esperar activamente los cambios, se reacciona a los eventos a medida que ocurren. Estos flujos pueden representar cualquier cosa, desde clics del usuario hasta actualizaciones de bases de datos o eventos de red.

## MANIFIESTO REACTIVO

Es un conjunto de principios y directrices que definen los valores fundamentales y las características clave de la programación reactiva. Este manifiesto se originó como una respuesta a los desafíos presentados por la creciente necesidad de construir sistemas distribuidos, escalables y tolerantes a fallos. El manifiesto reactivo define las cuatro caracteristicas que debe tener toda aplicación reactiva:

| **Características** | **Definición** |
|-----------------------------|-----------------------------|
| **Responsivos:**|  Los sistemas deben responder de manera rápida a los cambios en las condiciones, proporcionando un rendimiento predecible y consistente,es decir el sistema responde a un tiempo en la medida de lo posible. La responsividad es la piedra angular de la usabilidad y la utilidad, pero más que esto, la responsividad significa que los problemas pueden ser detectados con rapidez y tratados efectivamente.   |
| **Resilientes:**  | Los sistemas deben mantener la capacidad de respuesta incluso en situaciones de error. Esto implica la capacidad de recuperarse y manejar fallos de manera eficaz. La resiliencia asegura que el sistema pueda mantener su funcionalidad incluso en presencia de fallos, minimizando el impacto en la operación general. |
| **Elásticos:**   | La capacidad de los sistemas debe ser escalable, capaz de adaptarse dinámicamente a las cambiantes condiciones de carga y recursos. La elasticidad permite escalar el sistema  horizontal o verticalmente  según la demanda, garantizando un rendimiento óptimo y eficiencia en el uso de recursos.|
| **Orientados a Mensajes:**  | La comunicación basada en mensajes facilita la creación de sistemas desacoplados y permite la escalabilidad al distribuir la carga de trabajo a través de mensajes asincrónicos, lo que asegura bajo acoplamiento, aislamiento y transparencia de ubicación.El uso del intercambio de mensajes explícito posibilita la gestión de la carga, la elasticidad, y el control de flujo, gracias al modelado y monitorización de las colas de mensajes en el sistema, y ​​la aplicación de contrapresión cuando sea necesario. 

## PATRÓN OBSERVER
![](https://refactoring.guru/images/patterns/content/observer/observer.png?id=6088e31e1b0d4a417506a66614dcf065)
 
**También llamado:** Observador, Publicación-Suscripción, Modelo-patrón, Event-Subscriber, Listener.

**Observer**  es un patrón de diseño de comportamiento que te permite definir un mecanismo de suscripción para notificar a varios objetos sobre cualquier evento que le suceda al objeto que están observando.

Este patrón se encuentra en la categoría de patrones de comportamiento y es particularmente útil en el desarrollo de sistemas donde la modificación en un objeto debe provocar cambios en otros objetos sin acoplarlos de manera directa.

**Componentes del Patrón Observer:**
 
El patrón Observer trabaja con dos tipos de actores: por un lado, **el sujeto**, es decir, el objeto cuyo estado quiere vigilarse a largo plazo. Por otro lado, están los objetos **observadores**, que han de ser informados de cualquier cambio en el sujeto. Sin el patrón Observer, los objetos observadores tendrían que solicitar al sujeto regularmente que les envíe actualizaciones acerca de su estado (actualizaciones de estado). 
A la vez hay otros componentes como : 
*  **Concreto de Sujeto (Concrete Subject):** es una implementación específica del "Sujeto". Esta clase concreta no solo representa un objeto observado, sino que también implementa la lógica específica del dominio asociada con ese objeto. Por ejemplo, si estamos implementando un reloj como sujeto, el "Concreto de Sujeto" podría manejar la lógica para el avance del tiempo.
* **Concreto de Observador (Concrete Observer):** es una implementación específica del "Observador". Esta clase concreta define cómo debe reaccionar cuando recibe una notificación del "Sujeto" sobre cambios en su estado. 

## TABLA COMPARATIVA DE LAS VENTAJAS Y DESVENTAJAS DE LA PROGRAMACIÓN REACTIVA
![image](https://github.com/drbermeo/PROGRAMACION-REACTIVA/assets/20620067/4e8b9c4c-e09d-44a0-a83e-e4fe7a28d070)


En **Scala** : La programación reactiva en Scala  ofrece varias ventajas y desventajas, dependiendo del contexto y los requisitos específicos del proyecto. Aquí tienes algunas de ellas:

![image](https://github.com/drbermeo/PROGRAMACION-REACTIVA/assets/20620067/6476b9ec-2c57-49f9-aba1-ab141447141d)
 
## FRAMEWORKS REACTIVOS

Estos frameworks reactivos proporcionan herramientas y abstracciones que facilitan la implementación de sistemas reactivos, permitiendo a los desarrolladores trabajar con flujos de datos asincrónicos y construir aplicaciones que sean escalables, resilientes y responsivas. La elección de un marco específico dependerá de los requisitos del proyecto y de las preferencias tecnológicas del equipo de desarrollo.

Existen varias bibliotecas y frameworks que facilitan la implementación de la programación reactiva en diferentes lenguajes de programación.

1. **Reactor:**

Es un framework reactivo desarrollado por Pivotal y se utiliza comúnmente en aplicaciones Java. Proporciona una implementación del modelo de programación reactiva basado en el patrón Reactor. Tambien tiene integraciones con Kotlin.

2. **Akka:**

Es un toolkit y framework para construir sistemas concurrentes y distribuidos. Utiliza el modelo de actores para abordar problemas de concurrencia y escalabilidad en sistemas reactivos. Akka se puede utilizar con dos lenguajes de programación principales: Scala y Java. 

3. **RxJava:**

Es una extensión de la biblioteca ReactiveX para Java, que implementa el patrón de Observador (Observer) y proporciona un conjunto de operadores para trabajar con secuencias de datos asincrónicos. Se utiliza en la programación con Java.

4. **Spring Reactor:**

Es una parte del proyecto Spring Framework que ofrece un modelo de programación reactiva para construir sistemas basados en mensajes. Se puede utilizar con dos lenguajes de programación principales: Java y Kotlin.

5. **Vert.x:**

Es un toolkit para construir aplicaciones reactivas y escalables en la máquina virtual de Java. Ofrece un modelo de concurrencia basado en el sistema de actores y permite la creación de aplicaciones reactivas en varios lenguajes: Java, JavaScript (Node.js), Groovy, Ruby, Ceylon, y Scala.

6. **Play Framework:**

Es un framework web reactiva y escalable basado en el modelo de actores. Proporciona herramientas para el desarrollo de aplicaciones web y APIs REST de manera reactiva. Play Framework se puede utilizar con dos lenguajes de programación principales: Scala y Java. 

## OPERADORES

En programación reactiva, los operadores son funciones o métodos que se aplican a flujos de datos para transformar, filtrar, combinar o manipular esos flujos de manera declarativa. Estos operadores permiten trabajar con flujos de eventos de manera más eficiente y expresiva. La programación reactiva brinda a los desarrolladores una amplia variedad de operadores que pueden ser seleccionados y combinados para modelar la lógica de la aplicación de manera efectiva. La elección de operadores y su secuencia depende directamente de los requisitos y objetivos específicos de la aplicación que están siendo desarrollados.

Entre ellos existe:
* map: Transforma cada elemento del flujo aplicando una función.
Uso: observable.map(x => transformar(x))
* filter: Filtra los elementos del flujo basándose en una condición.
Uso: observable.filter(x => condicion(x))
* merge: Combina múltiples flujos en uno solo, emitiendo eventos de todos los flujos.
* concat:Concatena múltiples flujos en uno solo, emitiendo eventos de un flujo antes de pasar al siguiente.
* zip: Combina elementos correspondientes de múltiples flujos en pares.
* flatMap (o mergeMap): Aplica una función a cada elemento del flujo, produciendo un nuevo flujo, y "aplana" los resultados.
* debounce: Ignora eventos que ocurren en rápida sucesión y emite solo el último evento después de un periodo de tiempo.
* scan: Acumula valores de manera acumulativa aplicando una función a cada elemento del flujo.


## EJEMPLOS
Algunos ejemplos de aplicaciones o sistemas que requieren de implementación de la programación reactiva son: 
* Aplicaciones web interactivas que actualizan datos automáticamente sin necesidad de recargar la página.
* Sistemas de transmisión de datos en tiempo real, aplicaciones de monitoreo en tiempo real.
* Sistemas que deben manejar un gran número de conexiones concurrentes.
* Aplicaciones que deben recuperarse de fallos sin afectar la experiencia del usuario.
* Sistemas donde los cambios en un componente no afectan directamente a otros componentes.

### Bibliografias
[¿Qué es la programación reactiva?](https://www.youtube.com/watch?v=tUB3rNsMYAk)

[¿Qué es la Programación Reactiva?](https://www.youtube.com/watch?v=GNsixfN4cW4)

[Programación Reactiva](https://ferestrepoca.github.io/paradigmas-de-programacion/reactive/reactive_teoria/index.html)

### CÓDIGO EN SCALA

En el archivo **build.sbt**, agrega la dependencia para Akka Streams:
```scala
libraryDependencies += "com.typesafe.akka" %% "akka-stream" % "2.6.20"
```
Crea un archivo  de objeto Scala y agrega el siguiente código:
```scala
/* Información del Código:
Es un programa simple en el cual el Emisor envía números al Observador, y al
final del flujo, el Observador imprime un mensaje y termina el sistema de actores*/

// Importación de Paquetes
import akka.actor.{Actor, ActorRef, ActorSystem, Props}

// Definición de Mensajes
case class NuevoValor(value: Int)
case object FinFlujo
case object EmitirNumeros

// Actor Observador
class Observador extends Actor {
  def receive: Receive = {
    case NuevoValor(value) =>
      println(s"Observador: Nuevo valor recibido: $value")
    case FinFlujo =>
      println("Observador: Fin del flujo")
      context.system.terminate()
  }
}

// Actor Emisor
class Emisor(observer: ActorRef) extends Actor {
  def receive: Receive = {
    case EmitirNumeros =>
      val numbers = 3 to 9
      numbers.foreach(observer ! NuevoValor(_))
      observer ! FinFlujo
  }
}
//OBJETO PRINCIPAL
object reactive {

    def main(args: Array[String]): Unit = {
      // Crear el sistema de actores
      val system = ActorSystem("ReactiveSystem")
      // Crear el actor observador
      val observador = system.actorOf(Props(classOf[Observador]), "observador")
      // Crear el actor emisor y pasarle el observador como referencia
      val emisor = system.actorOf(Props(new Emisor(observador)), "emisor")
      // Iniciar el flujo de eventos
      emisor ! EmitirNumeros
    }
}
```


