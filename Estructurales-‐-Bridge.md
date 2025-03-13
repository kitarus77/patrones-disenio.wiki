## ¿Qué es el patrón Bridge?
El patrón Bridge es útil cuando tienes una jerarquía de clases compleja con abstracciones y implementaciones separadas, y necesitas cambiar alguna sin afectar a la otra. Es una solución que permite desacoplar la interfaz de la implementación, haciendo que ambas evolucionen de manera independiente.

**Conceptos Clave:**
* **Abstracción:** Define la interfaz (lo que se desea hacer).
* **Implementación:** Define la implementación real (cómo se hace).
* **Bridge:** Es la relación entre ambos, permite que las clases de la abstracción y de la implementación estén desacopladas pero trabajen juntas.

## ¿Cuándo usar el patrón Bridge?
**1. Cuando quieras separar la interfaz de la implementación.** Si tienes una clase que necesita diferentes implementaciones, y las implementaciones pueden cambiar independientemente, usa Bridge.<br>
**2. Cuando tengas varias clases con comportamientos que varían según alguna característica**, pero quieres evitar que la cantidad de clases crezca de manera exponencial.<br>
**3. Cuando las clases de la abstracción y la implementación cambian por separado** y quieres evitar combinaciones de clases complejas.

## Resumen
* Bridge es útil cuando tienes una combinación de abstracción y implementación que pueden cambiar independientemente.
* Permite mantener el código flexible, desacoplando la implementación y la interfaz.
* Se utiliza cuando evitar la proliferación de clases derivadas es necesario para la mantenibilidad del sistema.

## Ejemplo del patrón Bridge en Java - Spring Boot
### Paso 1: Definir la Abstracción
La abstracción en este caso es la notificación que necesitamos enviar, y la implementación es el canal de comunicación (correo electrónico o SMS). La abstracción no debe saber nada acerca de cómo se implementan los canales, solo delega el trabajo al canal apropiado.
```java
public abstract class Notificacion {
    protected CanalDeComunicacion canalDeComunicacion;

    public Notificacion(CanalDeComunicacion canalDeComunicacion) {
        this.canalDeComunicacion = canalDeComunicacion;
    }

    public abstract void enviar(String mensaje);
}
```

### Paso 2: Definir los Canales de Comunicación (Implementación)
Los canales de comunicación serán las clases que implementan la lógica específica para cada tipo de comunicación (correo electrónico, SMS, etc.). Estas clases implementarán la interfaz CanalDeComunicacion.
```java
public interface CanalDeComunicacion {
    void enviarMensaje(String mensaje);
}

@Service
public class CanalCorreo implements CanalDeComunicacion {
    @Override
    public void enviarMensaje(String mensaje) {
        // Aquí implementamos la lógica para enviar un correo electrónico
        System.out.println("Enviando correo: " + mensaje);
    }
}

@Service
public class CanalSMS implements CanalDeComunicacion {
    @Override
    public void enviarMensaje(String mensaje) {
        // Aquí implementamos la lógica para enviar un SMS
        System.out.println("Enviando SMS: " + mensaje);
    }
}
```

### Paso 3: Crear Notificaciones Concretas (Abstracción)
Ahora vamos a crear las notificaciones concretas que extienden la abstracción Notificacion. Estas clases utilizan la implementación del canal de comunicación para enviar el mensaje.

```java
public class NotificacionEmail extends Notificacion {
    public NotificacionEmail(CanalDeComunicacion canalDeComunicacion) {
        super(canalDeComunicacion);
    }

    @Override
    public void enviar(String mensaje) {
        // Lógica para personalizar el mensaje de notificación si es necesario
        System.out.println("Enviando notificación por correo electrónico:");
        canalDeComunicacion.enviarMensaje(mensaje);
    }
}

public class NotificacionSMS extends Notificacion {
    public NotificacionSMS(CanalDeComunicacion canalDeComunicacion) {
        super(canalDeComunicacion);
    }

    @Override
    public void enviar(String mensaje) {
        // Lógica para personalizar el mensaje de notificación si es necesario
        System.out.println("Enviando notificación por SMS:");
        canalDeComunicacion.enviarMensaje(mensaje);
    }
}
```

### Paso 4: Inyectar Dependencias y Usar el Patrón Bridge en Spring Boot
Aquí usamos Spring para gestionar las dependencias y la inyección de los canales de comunicación. En este caso, definimos dos tipos de notificación, una por correo electrónico y otra por SMS, y elegimos el canal que se usará en cada caso.
```java
@RestController
@RequestMapping("/notificaciones")
public class NotificacionController {

    private final CanalDeComunicacion canalCorreo;
    private final CanalDeComunicacion canalSMS;

    // Inyección de las dependencias de los canales
    @Autowired
    public NotificacionController(CanalCorreo canalCorreo, CanalSMS canalSMS) {
        this.canalCorreo = canalCorreo;
        this.canalSMS = canalSMS;
    }

    @PostMapping("/enviar-email")
    public String enviarEmail(@RequestBody String mensaje) {
        Notificacion notificacionEmail = new NotificacionEmail(canalCorreo);
        notificacionEmail.enviar(mensaje);
        return "Correo enviado";
    }

    @PostMapping("/enviar-sms")
    public String enviarSMS(@RequestBody String mensaje) {
        Notificacion notificacionSMS = new NotificacionSMS(canalSMS);
        notificacionSMS.enviar(mensaje);
        return "SMS enviado";
    }
}
```