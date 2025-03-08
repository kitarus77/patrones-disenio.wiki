# Factory Method
## ¿Qué es el Factory Method?
El Factory Method es un patrón de diseño creacional que proporciona una forma de crear objetos sin especificar la clase exacta del objeto que se va a crear. En lugar de instanciar directamente una clase, se delega la responsabilidad de la creación a una subclase o a un método específico (factory method). El patrón Factory Method es utilizado cuando tienes una superclase o interfaz con múltiples implementaciones, y necesitas crear objetos de estas implementaciones de manera flexible.

## ¿Cuándo usar el Factory Method?
1. No sabes de antemano qué clase exacta necesitas instanciar.
2. Quieres delegar la creación de objetos a una subclase.
3. Tu sistema debe ser flexible y escalable, permitiendo agregar nuevos tipos de objetos sin cambiar el código cliente.
4. Quieres centralizar la lógica de creación. El patrón Factory permite controlar cómo se instancian los objetos, facilitando la administración del ciclo de vida de los mismos.

## Ejemplo del patrón Factory Method en Java y Spring Boot
1. Definir una interfaz o clase base (en este caso, Producto)
```java
public interface Producto {
   void operar();
}
```
2. Implementaciones concretas de la interfaz (ProductoA y ProductoB)
```java
public class ProductoA implements Producto {
    @Override
    public void operar() {
        System.out.println("Operando con ProductoA");
    }
}

public class ProductoB implements Producto {
    @Override
    public void operar() {
        System.out.println("Operando con ProductoB");
    }
}
```
3. La clase Factory (donde se define el Factory Method)
```java
public abstract class Fabrica {
    public abstract Producto crearProducto();
}

```
4. Implementaciones concretas de la Factory
```java
public class FabricaProductoA extends Fabrica {
    @Override
    public Producto crearProducto() {
        return new ProductoA(); // devuelve una instancia de ProductoA
    }
}

public class FabricaProductoB extends Fabrica {
    @Override
    public Producto crearProducto() {
        return new ProductoB(); // devuelve una instancia de ProductoB
    }
}
```
5. Usar la fábrica en el cliente
```java
public class Cliente {
    public static void main(String[] args) {
        Fabrica fabrica = new FabricaProductoA();  // Puedes cambiar a FabricaProductoB fácilmente
        Producto producto = fabrica.crearProducto();  // Aquí la creación está centralizada

        producto.operar();  // Esto puede ser un ProductoA o ProductoB
    }
}

```
![image](https://github.com/user-attachments/assets/f27bdc8f-3e9d-49e1-8320-586cfef0d99f)
