
### **Anexo 4: Interfaces y Clases Abstractas**

#### **Objetivos**
1. Comprender el concepto de **interfaces** en la programación orientada a objetos (POO).
2. Explorar las **clases abstractas** y su uso para definir estructuras de clases sin implementación completa.
3. Implementar ejemplos de clases abstractas e interfaces en Python, enfocándonos en la flexibilidad y reutilización del código.

---

#### **Teoría Conceptual**

1. **Clases Abstractas:**
   - Una **clase abstracta** es una clase que no puede ser instanciada directamente. Sirve como una plantilla para otras clases.  
   - Las clases abstractas pueden contener métodos con o sin implementación. Los métodos sin implementación son llamados **métodos abstractos** y deben ser implementados en las clases derivadas.
   - El propósito de las clases abstractas es proporcionar una estructura básica y forzar a las clases hijas a implementar ciertos métodos.
   
   **Sintaxis en Python (con el módulo `abc`):**
   ```python
   from abc import ABC, abstractmethod

   class Animal(ABC):
       @abstractmethod
       def hacer_sonido(self):
           pass

   class Perro(Animal):
       def hacer_sonido(self):
           print("Guau!")
   ```

   **Ejemplo del mundo real:** Una clase abstracta `Forma` podría tener un método `area()` que debe ser implementado por clases hijas como `Círculo` o `Rectángulo`.

2. **Interfaces:**
   - En Python, no existe una estructura de **interfaz** como en otros lenguajes (Java, C#). Sin embargo, se puede lograr un comportamiento similar utilizando clases abstractas con métodos que no tengan implementación.
   - El uso de interfaces permite definir un conjunto de métodos que deben ser implementados por cualquier clase que "implemente" la interfaz, garantizando que las clases tengan una estructura común.

   **Diferencia clave entre interfaz y clase abstracta:**
   - Las **clases abstractas** pueden tener métodos con implementación, mientras que las **interfaces** solo definen la firma de los métodos.

---

#### **Ejemplos Prácticos**

1. **Clase Abstracta con Métodos Abstractos:**
   ```python
   from abc import ABC, abstractmethod

   class Animal(ABC):
       @abstractmethod
       def hacer_sonido(self):
           pass

   class Perro(Animal):
       def hacer_sonido(self):
           print("Guau!")

   class Gato(Animal):
       def hacer_sonido(self):
           print("Miau!")

   # Uso
   perro = Perro()
   gato = Gato()

   perro.hacer_sonido()  # Guau!
   gato.hacer_sonido()   # Miau!
   ```

   **Explicación:**
   - La clase `Animal` es abstracta y contiene un método abstracto `hacer_sonido`.  
   - Las clases `Perro` y `Gato` deben implementar este método, de lo contrario, Python lanzará un error al intentar instanciar una clase hija sin implementar el método abstracto.

---

2. **Implementación de una Interfaz (Clase Abstracta con Métodos Abstractos):**
   ```python
   from abc import ABC, abstractmethod

   class Volador(ABC):
       @abstractmethod
       def volar(self):
           pass

   class Pato(Volador):
       def volar(self):
           print("El pato está volando")

   class Avion(Volador):
       def volar(self):
           print("El avión está volando")

   # Uso
   pato = Pato()
   avion = Avion()

   pato.volar()  # El pato está volando
   avion.volar()  # El avión está volando
   ```

   **Explicación:**
   - La clase `Volador` es una interfaz abstracta que define el método `volar()`.  
   - Tanto `Pato` como `Avion` implementan el método `volar()`, lo que asegura que ambos objetos tengan este comportamiento.

---

3. **Clase Abstracta con Métodos Concretos y Abstractos:**
   ```python
   from abc import ABC, abstractmethod

   class Figura(ABC):
       @abstractmethod
       def area(self):
           pass

       def imprimir_detalles(self):
           print(f"Área: {self.area()}")

   class Circulo(Figura):
       def __init__(self, radio):
           self.radio = radio

       def area(self):
           return 3.14 * self.radio ** 2

   class Rectangulo(Figura):
       def __init__(self, largo, ancho):
           self.largo = largo
           self.ancho = ancho

       def area(self):
           return self.largo * self.ancho

   # Uso
   circulo = Circulo(5)
   rectangulo = Rectangulo(4, 6)

   circulo.imprimir_detalles()  # Área: 78.5
   rectangulo.imprimir_detalles()  # Área: 24
   ```

   **Explicación:**
   - La clase `Figura` es abstracta y define un método abstracto `area()`, pero también contiene un método concreto `imprimir_detalles()`, que puede ser utilizado por todas las clases hijas.
   - Las clases `Circulo` y `Rectangulo` implementan el método `area()` de manera diferente.

---

#### **Ejercicio Propuesto**
1. Crea una clase abstracta llamada `Vehiculo` con un método abstracto `arrancar()`.
2. Crea dos clases `Coche` y `Moto` que hereden de `Vehiculo` y sobreescriban el método `arrancar()` para simular el arranque de un coche y una moto.
3. Implementa un método `detalles()` en cada clase hija para mostrar la información del vehículo.

---

#### **Ampliación Conceptual**

1. **Métodos Abstractos en Python:**
   - Un **método abstracto** es un método declarado en una clase abstracta que no tiene implementación en dicha clase. Las clases hijas deben proporcionar su propia implementación.
   - Las clases abstractas pueden tener métodos concretos (con implementación) además de métodos abstractos.

2. **Interfaces vs. Clases Abstractas:**
   - En otros lenguajes como Java, las interfaces no pueden tener implementación. En Python, esto se logra utilizando clases abstractas con métodos abstractos.
   - Python no tiene un sistema formal de interfaces como Java o C#, pero su sistema de clases abstractas funciona de manera similar.

3. **Uso de `@abstractmethod`:**
   - Este decorador se utiliza para marcar un método como abstracto. Si no se implementa este método en una clase hija, Python lanzará un error `TypeError` al intentar instanciar la clase hija.

---

#### **Referencias Bibliográficas**

1. Lutz, M. (2013). *Learning Python*. O'Reilly Media.  
   ISBN: 978-1449355739.  
   Capítulo 29: Abstract Base Classes.

2. Hetland, M. (2005). *Beginning Python: From Novice to Professional*. Apress.  
   ISBN: 978-1590595190.  
   Capítulo 8: Inheritance, Polymorphism, and Abstract Classes.

3. Python Software Foundation. (n.d.). *Abstract Base Classes*. En [[Python Official Documentation](https://docs.python.org/3/library/abc.html)](https://docs.python.org/3/library/abc.html).

---

### **Tarea**
- Crea una jerarquía de clases para una tienda online.  
  1. Clase abstracta `Producto` con un método abstracto `precio_final()`.  
  2. Clases hijas `Libro`, `Electrodomestico`, `Ropa` que implementen el método `precio_final()` para calcular el precio después de aplicar un descuento.
  3. Implementa un método `detalles()` en cada clase hija para mostrar la información del producto.

---

¿Listo para la **Semana 5** o quieres hacer algún ajuste en esta? 😊