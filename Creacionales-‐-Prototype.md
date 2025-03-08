## ¿Qué es el patrón Prototype?
Este patrón permite copiar objetos existentes sin depender de sus clases exactas. La idea principal es que en lugar de crear una nueva instancia de una clase de cero, clonamos un objeto existente y lo modificamos según sea necesario.

Es útil cuando la creación de un objeto es costosa o complicada, y preferimos reutilizar una instancia existente (prototipo) para crear nuevas instancias con características similares.

## ¿Cuándo usar el patrón Prototype?
**1. La creación de objetos es costosa.** Si la creación de un objeto lleva mucho tiempo o recursos (por ejemplo, objetos complejos, con muchas dependencias o configuraciones), puedes crear un prototipo y clonar este objeto para obtener nuevos objetos con el mismo estado.<br>
**2. Se necesita crear objetos similares de manera eficiente.** Si varios objetos comparten propiedades o comportamientos similares, puedes clonar un objeto base y luego modificar solo lo que sea necesario.<br>
**3. Cuando no quieres acoplarte a clases concretas.** Si no quieres depender de la creación de objetos directamente por su clase concreta, puedes utilizar un objeto prototipo y clonarlo sin conocer los detalles exactos de la clase.

## Resumen
* El Prototype es un patrón creacional que permite crear nuevos objetos clonando un objeto existente (prototipo) en lugar de crear uno nuevo desde cero.
* Es útil cuando la creación de un objeto es costosa o cuando necesitamos instanciar objetos similares con ligeras variaciones.

## Ejemplo del patrón Prototype en Java - Spring Boot
1. Definir la interfaz Prototype
```java
@Getter
@Setter
@AllArgsConstructor
@ToString
public class Producto implements Prototype {
    private String nombre;
    private double precio;

    @Override
    public Prototype clonar() {
        return new Producto(this.nombre, this.precio);
    }
}
```
2. Crear un servicio para manejar las órdenes
```java
@Service
public class OrdenService {

    // El prototipo de orden
    private Orden ordenPrototipo;

    public OrdenService() {
        // Suponemos que la orden original está en estado "pendiente"
        this.ordenPrototipo = new Orden("123", "pendiente");
    }

    // Método para clonar y actualizar el estado de la orden
    public Orden clonarYActualizarOrden(String nuevoEstado) {
        Orden ordenClonada = (Orden) ordenPrototipo.clonar();
        ordenClonada.setEstado(nuevoEstado);  // Actualizamos el estado de la orden clonada
        return ordenClonada;
    }
}
```
3. Crear un controlador para interactuar con el servicio
```java
@RestController
@RequestMapping("/ordenes")
public class OrdenController {

    @Autowired
    private OrdenService ordenService;

    @PostMapping("/crear")
    public String crearOrden(@RequestParam String estado) {
        Orden nuevaOrden = ordenService.clonarYActualizarOrden(estado);
        return "Orden creada: " + nuevaOrden;
    }
}
```

![image](https://github.com/user-attachments/assets/f27bdc8f-3e9d-49e1-8320-586cfef0d99f)