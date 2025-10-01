# Creacionales
Creación de objetos sin acoplamiento entre cliente e interfaz.

## Factory: 
permite crear objetos mediante interfaz sin exponer la lógica de creación -> Varios tipoas de pedidos.
## Builder: 
permite crear objetos complejos, paso a paso separando construcción y representación -> Objeto Pedido con muchos atributos no obligatorios.

# Estructurales
Organizar clases y objetos en estructuras más grandes y flexibles.

## Adapter: 
Mediante interfaces separa las acciones que puede hacer de las implementaciones -> ports & adapters
## Decorator: 
Añade responsabilidades a objetos dinámicamente -> Añade por ejemplo logging o metricas a servicios
## Facade: 
Proporciona una simple interfaz a un conjunto d einterfaces más complejas -> Servicio PedidoFacade que coordina validaciones, descuentos...

# Comportamiento
Como interactuan los objetos entre sí y distribución de responsabilidades

## Strategy: 
intercambio de algoritmos en runtime -> aplicar distintos tipos de descuento según cliente
## Observer: 
varios objetos se notifican entre si ante cambios de estado -> Eventos de kafka
## Template: 
Define una plantilla base de algoritmo para crear subclases especificas de cada uno -> cada paso de un proceso puede variar según el tipo de pedido

