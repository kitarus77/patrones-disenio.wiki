## ¿Qué es el Factory Method?
El Factory Method es un patrón de diseño creacional que proporciona una forma de crear objetos sin especificar la clase exacta del objeto que se va a crear. En lugar de instanciar directamente una clase, se delega la responsabilidad de la creación a una subclase o a un método específico (factory method). El patrón Factory Method es utilizado cuando tienes una superclase o interfaz con múltiples implementaciones, y necesitas crear objetos de estas implementaciones de manera flexible.

## ¿Cuándo usar el Factory Method?
**1. No sabes de antemano qué clase exacta necesitas instanciar.**<br>
**2. Quieres delegar la creación de objetos a una subclase.**<br>
**3. Tu sistema debe ser flexible y escalable,** permitiendo agregar nuevos tipos de objetos sin cambiar el código cliente.<br>
**4. Quieres centralizar la lógica de creación.** El patrón Factory permite controlar cómo se instancian los objetos, facilitando la administración del ciclo de vida de los mismos.

## Resumen
* El Factory Method es un patrón creacional que permite delegar la creación de objetos a una subclase.
* Se usa cuando quieres ocultar la complejidad de la creación de objetos y delegarla a fábricas especializadas.

## Ejemplo del patrón Factory Method en Java - Spring Boot
1. Definir una interfaz o clase base
```java
public interface PagoService {
    void procesarPago();
}
```
2. Implementaciones concretas de la interfaz
```java
@Service
public class PagoPayPalService implements PagoService {
    @Override
    public void procesarPago() {
        // Lógica asociada al método de pago de Paypal
        System.out.println("Procesando pago con PayPal");
    }
}

@Service
public class PagoTarjetaCreditoService implements PagoService {
    @Override
    public void procesarPago() {
        // Lógica asociada al método de pago de Tarjeta de Crédito
        System.out.println("Procesando pago con Tarjeta de Crédito");
    }
}
```
3. La clase Factory (donde se define el Factory Method)
```java
@Service
public class PagoServiceFactory {

    @Autowired
    private PagoPayPalService pagoPayPalService;

    @Autowired
    private PagoTarjetaCreditoService pagoTarjetaCreditoService;

    public PagoService crearPagoService(String tipo) {
        if (tipo.equalsIgnoreCase("paypal")) {
            return pagoPayPalService;
        } else if (tipo.equalsIgnoreCase("tarjeta")) {
            return pagoTarjetaCreditoService;
        }
        throw new IllegalArgumentException("Servicio de pago no soportado");
    }
}
```
4. Usar el Factory en un controlador de Spring Boot:
```java
@RestController
@RequestMapping("/pago")
public class PagoController {

    @Autowired
    private PagoServiceFactory pagoServiceFactory;

    @PostMapping("/procesar")
    public String procesarPago(@RequestParam String tipoPago) {
        PagoService pagoService = pagoServiceFactory.crearPagoService(tipoPago);
        pagoService.procesarPago();
        return "Pago procesado";
    }
}
```

## Ejemplo práctico
Todos los ejemplos los puedes encontrar en la rama master del repositorio patrones-disenio haciendo click en el siguiente [enlace](https://github.com/kitarus77/patrones-disenio)