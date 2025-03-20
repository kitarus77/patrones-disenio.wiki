# Patrones de diseño
Los patrones de diseño son soluciones
habituales a problemas comunes en el diseño de
software. Cada patrón es como un plano que se
puede personalizar para resolver un problema de
diseño particular de tu código.

## Creacionales
Estos patrones se enfocan en la creación de objetos de una manera que sea adecuada para la situación, permitiendo la flexibilidad al crear instancias de clases y reduciendo el acoplamiento entre el cliente y la clase que necesita ser instanciada.

| Nombre | Descripción | Enlace |
|--------------|--------------|--------------|
| Factory Method | Permite delegar la creación de objetos a una subclase.<br>Se usa cuando quieres ocultar la complejidad de la creación de objetos y delegarla a fábricas especializadas. | [Guía de uso](https://github.com/kitarus77/patrones-disenio/wiki/Creacionales-%E2%80%90-Factory-Method) |
| Abstract Factory | Permite producir familias de objetos relacionados sin especificar sus clases concretas. |  |
| Prototype| Permite crear nuevos objetos clonando un objeto existente (prototipo) en lugar de crear uno nuevo desde cero.<br>Es útil cuando la creación de un objeto es costosa o cuando necesitamos instanciar objetos similares con ligeras variaciones. | [Guía de uso](https://github.com/kitarus77/patrones-disenio/wiki/Creacionales-%E2%80%90-Prototype) |
| Builder | Permite construir objetos complejos paso a paso. Este patrón nos permite producir distintos tipos y representaciones de un objeto empleando el mismo código de construcción. |  |
| Singleton | Permite asegurarnos de que una clase tenga una única instancia, a la vez que proporciona un punto de acceso global a dicha instancia. |  |

## Estructurales
Estos patrones se centran en la composición de clases y objetos, buscando optimizar la estructura de un sistema y cómo sus partes interactúan entre sí.

| Nombre | Descripción | Enlace |
|--------------|--------------|--------------|
| Adapter | Permite la colaboración entre objetos con interfaces incompatibles. |  |
| Bridge | Permite dividir una clase grande o un grupo de clases estrechamente relacionadas, en dos jerarquías separadas (abstracción e implementación) que pueden desarrollarse independientemente la una de la otra. | [Guía de uso](https://github.com/kitarus77/patrones-disenio/wiki/Estructurales-%E2%80%90-Bridge) |
| Composite | Permite componer objetos en estructuras de árbol y trabajar con esas estructuras como si fueran objetos individuales. |  |
| Decorator | Permite añadir funcionalidades a objetos colocando estos objetos dentro de objetos encapsuladores especiales que contienen estas funcionalidades. |  |
| Facade | Proporciona una interfaz simplificada a una biblioteca, un framework o cualquier otro grupo complejo de clases. |  |
| Flyweight | Permite mantener más objetos dentro de la cantidad disponible de memoria RAM compartiendo las partes comunes del estado entre varios objetos en lugar de mantener toda la información en cada objeto. |  |
| Proxy | Permite proporcionar un sustituto o marcador de posición para otro objeto. Un proxy controla el acceso al objeto original, permitiéndote hacer algo antes o después de que la solicitud llegue al objeto original. |  |

## Comportamiento
Estos patrones se enfocan en la interacción entre objetos y cómo distribuir la responsabilidad entre ellos.

| Nombre | Descripción | Enlace |
|--------------|--------------|--------------|
| Chain Responsability | Permite pasar solicitudes a lo largo de una cadena de manejadores. Al recibir una solicitud, cada manejador decide si la procesa o si la pasa al siguiente manejador de la cadena. |  |
| Command | Convierte una solicitud en un objeto independiente que contiene toda la información sobre la solicitud. Esta transformación te permite parametrizar los métodos con diferentes solicitudes, retrasar o poner en cola la ejecución de una solicitud y soportar operaciones que no se pueden realizar. |  |
| Iterator | Permite recorrer elementos de una colección sin exponer su representación subyacente (lista, pila, árbol, etc.). |  |
| Mediator | Permite reducir las dependencias caóticas entre objetos. El patrón restringe las comunicaciones directas entre los objetos, forzándolos a colaborar únicamente a través de un objeto mediador. |  |
| Memento | Permite guardar y restaurar el estado previo de un objeto sin revelar los detalles de su implementación. |  |
| Observer | Permite definir un mecanismo de suscripción para notificar a varios objetos sobre cualquier evento que le suceda al objeto que están observando. |  |
| State | Permite a un objeto alterar su comportamiento cuando su estado interno cambia. Parece como si el objeto cambiara su clase. |  |
| Strategy | Permite definir una familia de algoritmos, colocar cada uno de ellos en una clase separada y hacer sus objetos intercambiables. |  |
| Template | Define el esqueleto de un algoritmo en la superclase pero permite que las subclases sobrescriban pasos del algoritmo sin cambiar su estructura. |  |
| Visitor | Permite separar algoritmos de los objetos sobre los que operan. |  |



