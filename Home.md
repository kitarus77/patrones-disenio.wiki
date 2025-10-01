# Patrones de diseño
Los patrones de diseño son soluciones
habituales a problemas comunes en el diseño de
software. Cada patrón es como un plano que se
puede personalizar para resolver un problema de
diseño particular de tu código.

## Creacionales
Estos patrones se enfocan en la creación de objetos de una manera que sea adecuada para la situación, permitiendo la flexibilidad al crear instancias de clases y reduciendo el acoplamiento entre el cliente y la clase que necesita ser instanciada.

| Nombre | Descripción | Ejemplo |
|--------------|--------------| ---------------|
| [Factory Method](https://github.com/kitarus77/patrones-disenio/wiki/Creacionales-%E2%80%90-Factory-Method) | Permite crear objetos a través de una interfaz sin exponer la lógica de creación. | Crear distintos tipos de Pedido: estándar, urgente, con descuento. |
| Abstract Factory | Permite producir familias de objetos relacionados sin especificar sus clases concretas. | Crear objetos de Pedido y Notificacion para diferentes regiones (ES, US) con la misma fábrica. |
| [Prototype](https://github.com/kitarus77/patrones-disenio/wiki/Creacionales-%E2%80%90-Prototype)| Permite crear nuevos objetos clonando un objeto existente (prototipo) en lugar de crear uno nuevo desde cero.<br>Es útil cuando la creación de un objeto es costosa o cuando necesitamos instanciar objetos similares con ligeras variaciones. | Clonar plantillas de pedidos para generar nuevas órdenes similares. |
| Builder | Construye objetos complejos paso a paso, separando la construcción de la representación. | Crear un Pedido con muchos atributos opcionales (productos, descuentos, promociones). |
| Singleton | Garantiza una única instancia de una clase en toda la aplicación. | Un cliente Kafka o un Logger centralizado. |

## Estructurales
Estos patrones se centran en la composición de clases y objetos, buscando optimizar la estructura de un sistema y cómo sus partes interactúan entre sí.

| Nombre | Descripción | Ejemplo |
|--------------|--------------|--------------|
| Adapter | Permite que una clase existente sea usada a través de una interfaz. | Adapter HTTP para llamar a otro microservicio (InventarioClientAdapter). |
| Decorator | Permite añadir funcionalidades a objetos colocando estos objetos dentro de objetos encapsuladores especiales que contienen estas funcionalidades. | Añadir logging o métricas a servicios de negocio sin modificar la clase base. |
| Facade | Proporciona una interfaz simplificada a una biblioteca, un framework o cualquier otro grupo complejo de clases. | Un servicio PedidoFacade que coordina validación, descuento y notificación. |
| Proxy | Un proxy controla el acceso al objeto original, permitiéndote hacer algo antes o después de que la solicitud llegue al objeto original. | Por ejemplo los Aspects de Spring AOP |
| Composite | Permite componer objetos en estructuras de árbol y trabajar con esas estructuras como si fueran objetos individuales. | Manejar pedidos simples y combos como un solo objeto para cálculo de total. |

## Comportamiento
Estos patrones se enfocan en la interacción entre objetos y cómo distribuir la responsabilidad entre ellos.

| Nombre | Descripción | Ejemplo|
|--------------|--------------|--------------|
| Strategy | Permite intercambiar algoritmos en tiempo de ejecución. | Aplicar distintos tipos de descuento según tipo de cliente. |
| Observer | Permite que varios objetos se notifiquen automáticamente ante cambios de estado. | Eventos de Kafka: pedido creado → inventario y notificaciones reaccionan. |
| Command | Convierte una solicitud en un objeto independiente que contiene toda la información sobre la solicitud. Esta transformación te permite parametrizar los métodos con diferentes solicitudes, retrasar o poner en cola la ejecución de una solicitud y soportar operaciones que no se pueden realizar. | Implementar un sistema de comandos para actualizar inventario o cancelar pedidos. |
| Template | Define el esqueleto de un algoritmo en la superclase pero permite que las subclases sobrescriban pasos del algoritmo sin cambiar su estructura. | Procesamiento de pedidos: validar → persistir → notificar (cada paso puede variar según tipo de pedido). |
| Chain Responsability | Permite pasar una solicitud a lo largo de una cadena de handlers hasta que alguno la procesa. | Validaciones de pedidos encadenadas: stock → crédito → edad mínima → etc. |
| Mediator | Centraliza la comunicación entre objetos, evitando que se conozcan entre sí. Se comunican a través del mediador. | Servicio de coordinación que orquesta inventario, pago y notificación. |




