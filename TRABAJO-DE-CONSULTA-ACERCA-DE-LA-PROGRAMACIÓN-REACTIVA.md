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


La programación reactiva ofrece diversas ventajas y desventajas. A continuación, se presentan algunas de las más importantes:

Ventajas:
Responsividad y Experiencia del Usuario:

Ventaja: Permite construir interfaces de usuario altamente responsivas y fluidas al manejar eventos y actualizaciones en tiempo real.
Ejemplo: Aplicaciones web interactivas que actualizan datos automáticamente sin necesidad de recargar la página.
Manejo Eficiente de Flujos de Datos:

Ventaja: Facilita la gestión eficiente de flujos de datos asincrónicos, como eventos de red, actualizaciones de bases de datos, etc.
Ejemplo: Sistemas de transmisión de datos en tiempo real, aplicaciones de monitoreo en tiempo real.
Escalabilidad:

Ventaja: Ofrece una arquitectura escalable que se adapta bien a sistemas distribuidos y concurrentes.
Ejemplo: Sistemas que deben manejar un gran número de conexiones concurrentes.
Manejo de Errores y Resiliencia:

Ventaja: Proporciona mecanismos para gestionar errores de manera más efectiva y mantener la resiliencia del sistema.
Ejemplo: Aplicaciones que deben recuperarse de fallos sin afectar la experiencia del usuario.
Desacoplamiento de Componentes:

Ventaja: Facilita el desacoplamiento entre componentes, lo que mejora la modularidad y la mantenibilidad del código.
Ejemplo: Sistemas donde los cambios en un componente no afectan directamente a otros componentes.
Composición Funcional:

Ventaja: Permite la composición funcional de operaciones en flujos de datos, facilitando la construcción y comprensión del código.
Ejemplo: Transformaciones declarativas en flujos de datos utilizando operadores reactivos.
Desventajas:
Curva de Aprendizaje:

Desventaja: Puede tener una curva de aprendizaje pronunciada, especialmente para desarrolladores acostumbrados a enfoques más tradicionales.
Ejemplo: Adaptarse a nuevos conceptos y abstracciones en bibliotecas reactivas.
Complejidad en la Depuración:

Desventaja: La asincronía y la complejidad en la gestión de flujos pueden dificultar la depuración y el seguimiento de la lógica del programa.
Ejemplo: Identificación de errores en flujos asincrónicos.
Costo Computacional Adicional:

Desventaja: Puede haber un costo computacional adicional asociado con la administración de flujos reactivos.
Ejemplo: Sobrecarga en el rendimiento al gestionar grandes cantidades de eventos.
Complejidad de Implementación:

Desventaja: La implementación de patrones reactivos puede requerir más código y complejidad en comparación con enfoques más tradicionales.
Ejemplo: Necesidad de gestionar observadores, suscripciones, y otros elementos en sistemas reactivos.
Potencial Abuso de Conceptos:

Desventaja: Puede haber un riesgo de abusar de los conceptos reactivos, lo que podría llevar a un código difícil de entender y mantener.
Ejemplo: Uso excesivo de operadores reactivos sin una justificación clara.
## FRAMEWORKS REACTIVOS
Existen varias bibliotecas y frameworks que facilitan la implementación de la programación reactiva en diferentes lenguajes de programación. Algunos ejemplos incluyen RxJava, RxJS, Reactor y Akka.
## OPERADORES
En programación reactiva, los operadores son funciones o métodos que se aplican a flujos de datos (también conocidos como observables) para transformar, filtrar, combinar o manipular esos flujos de manera declarativa. Estos operadores permiten trabajar con flujos de eventos de manera más eficiente y expresiva. A continuación, se presentan algunos operadores comunes utilizados en programación reactiva:

Operadores Básicos:
Map:

Descripción: Transforma cada elemento del flujo de datos aplicando una función.
Ejemplo: observable.map(x => x * 2)
Filter:

Descripción: Filtra los elementos del flujo de datos según una condición.
Ejemplo: observable.filter(x => x > 0)
Scan:

Descripción: Acumula los elementos del flujo de datos aplicando una función acumulativa.
Ejemplo: observable.scan((acc, value) => acc + value, 0)
Merge:

Descripción: Combina múltiples flujos de datos en uno solo, emitiendo eventos de todos los flujos.
Ejemplo: Observable.merge(observable1, observable2)
Operadores Temporales:
Debounce:

Descripción: Retrasa la emisión de eventos hasta que transcurre un período de tiempo sin nuevos eventos.
Ejemplo: observable.debounce(500)
Throttle:

Descripción: Emite un evento y luego ignora eventos subsiguientes durante un período de tiempo.
Ejemplo: observable.throttle(1000)
Interval:

Descripción: Emite eventos en intervalos regulares de tiempo.
Ejemplo: Observable.interval(1000)
Operadores de Combinación:
Concat:

Descripción: Concatena múltiples flujos de datos, emitiendo eventos en orden.
Ejemplo: Observable.concat(observable1, observable2)
Zip:

Descripción: Combina eventos de múltiples flujos en pares, emitiendo un nuevo par cada vez que se reciben eventos en todos los flujos.
Ejemplo: Observable.zip(observable1, observable2, (x, y) => x + y)
Operadores de Control de Flujo:
SwitchMap:

Descripción: Transforma cada elemento del flujo en otro flujo y se suscribe al último, cancelando la suscripción al flujo anterior.
Ejemplo: observable.switchMap(x => getNuevoObservable(x))
TakeUntil:

Descripción: Emite eventos hasta que otro flujo emite su primer evento.
Ejemplo: observable.takeUntil(observableDeControl)
Estos son solo algunos ejemplos de operadores en programación reactiva. La elección de operadores depende de los requisitos específicos del problema que estás abordando. La familiarización con estos operadores te permitirá trabajar de manera más eficiente con flujos de datos en entornos reactivos. Las bibliotecas reactivas populares como RxJava, RxJS, Reactor y Akka Streams proporcionan una amplia gama de operadores para facilitar el desarrollo en este paradigma.

funciones puras que modifican el flujo de datos antes de llegar al observer.




## EJEMPLOS
###Bibliografias
https://www.youtube.com/watch?v=tUB3rNsMYAk
https://www.youtube.com/watch?v=GNsixfN4cW4
https://ferestrepoca.github.io/paradigmas-de-programacion/reactive/reactive_teoria/index.html



