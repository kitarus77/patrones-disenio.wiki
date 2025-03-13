## ¿Qué es el patrón Bridge?
El patrón Bridge es útil cuando tienes una jerarquía de clases compleja con abstracciones y implementaciones separadas, y necesitas cambiar alguna sin afectar a la otra. Es una solución que permite desacoplar la interfaz de la implementación, haciendo que ambas evolucionen de manera independiente.

**Conceptos Clave:**
* Abstracción: Define la interfaz (lo que se desea hacer).
* Implementación: Define la implementación real (cómo se hace).
* Bridge: Es la relación entre ambos, permite que las clases de la abstracción y de la implementación estén desacopladas pero trabajen juntas.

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
´´´java
public abstract class Notificacion {
    protected CanalDeComunicacion canalDeComunicacion;

    public Notificacion(CanalDeComunicacion canalDeComunicacion) {
        this.canalDeComunicacion = canalDeComunicacion;
    }

    public abstract void enviar(String mensaje);
}

´´´
