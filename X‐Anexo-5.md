Polimorfismo y Principios S.O.L.I.D.
---

#### **Objetivos**
1. Comprender el concepto de **polimorfismo** en programación orientada a objetos.
2. Aplicar el polimorfismo en Python para escribir código más flexible y reutilizable.
3. Introducir los principios **S.O.L.I.D.**, que permiten diseñar software más mantenible y escalable.
4. Relacionar los principios S.O.L.I.D. con las prácticas de programación orientada a objetos.

---

### **Teoría Conceptual**

#### **1. Polimorfismo**
- **Definición:** El polimorfismo permite que un mismo método o función pueda comportarse de diferentes maneras según el objeto que lo llame.
- **Claves del polimorfismo:**
  - **Sobrescritura de métodos:** Cuando una clase hija redefine un método de la clase padre para proporcionar una implementación específica.
  - **Interfaces comunes:** Varias clases pueden compartir la misma interfaz, pero implementar métodos de manera distinta.
  - **Funciones genéricas:** Las funciones pueden operar sobre objetos de diferentes clases, siempre que estos cumplan con la interfaz esperada.

  **Ejemplo:**
  ```python
  class Animal:
      def hacer_sonido(self):
          pass

  class Perro(Animal):
      def hacer_sonido(self):
          print("Guau!")

  class Gato(Animal):
      def hacer_sonido(self):
          print("Miau!")

  def reproducir_sonido(animal):
      animal.hacer_sonido()

  # Uso
  perro = Perro()
  gato = Gato()

  reproducir_sonido(perro)  # Guau!
  reproducir_sonido(gato)   # Miau!
  ```

  **Explicación:**
  - El método `hacer_sonido` tiene diferentes comportamientos según el tipo de objeto (`Perro` o `Gato`) que lo llame.

---

#### **2. Introducción a los Principios S.O.L.I.D.**
- Los principios S.O.L.I.D. son guías para escribir software flexible, extensible y mantenible.  
  - **S**: *Single Responsibility Principle (SRP)*  
    Una clase debe tener una única razón para cambiar, es decir, debe tener una única responsabilidad.
    
  - **O**: *Open/Closed Principle (OCP)*  
    Las clases deben estar abiertas para su extensión, pero cerradas para su modificación.

  - **L**: *Liskov Substitution Principle (LSP)*  
    Los objetos de una clase hija deben poder reemplazar a los de la clase padre sin alterar el funcionamiento del programa.

  - **I**: *Interface Segregation Principle (ISP)*  
    Las clases no deben ser forzadas a depender de interfaces que no utilizan.

  - **D**: *Dependency Inversion Principle (DIP)*  
    Las clases deben depender de abstracciones, no de implementaciones concretas.

---

### **Ejemplos Prácticos**

#### **Ejemplo 1: Polimorfismo con Sobrescritura**
```python
class Forma:
    def area(self):
        pass

class Cuadrado(Forma):
    def __init__(self, lado):
        self.lado = lado

    def area(self):
        return self.lado ** 2

class Circulo(Forma):
    def __init__(self, radio):
        self.radio = radio

    def area(self):
        return 3.14 * self.radio ** 2

formas = [Cuadrado(4), Circulo(3)]

for forma in formas:
    print(f"Área: {forma.area()}")
```

**Explicación:**
- El método `area` se comporta de manera diferente dependiendo de si el objeto es un `Cuadrado` o un `Circulo`.

---

#### **Ejemplo 2: Aplicación del Principio SRP**
```python
class ReporteVentas:
    def generar_reporte(self):
        print("Generando reporte de ventas...")

class ReportePDF:
    def exportar(self, reporte):
        print(f"Exportando reporte a PDF: {reporte}")
```

**Explicación:**
- La clase `ReporteVentas` tiene una única responsabilidad: generar un reporte.
- La clase `ReportePDF` tiene una única responsabilidad: exportar un reporte a formato PDF.

---

#### **Ejemplo 3: Open/Closed Principle (OCP)**
```python
class Envio:
    def costo(self):
        pass

class EnvioTerrestre(Envio):
    def costo(self):
        return 50

class EnvioAereo(Envio):
    def costo(self):
        return 100

def calcular_costo(envio):
    return envio.costo()

terrestre = EnvioTerrestre()
aereo = EnvioAereo()

print(calcular_costo(terrestre))  # 50
print(calcular_costo(aereo))      # 100
```

**Explicación:**
- Se pueden añadir nuevos tipos de `Envio` sin modificar el código existente.

---

### **Ejercicio Propuesto**

1. Implementa una jerarquía de clases para un sistema de transporte:
   - Clase abstracta `Transporte` con un método abstracto `calcular_tiempo(distancia)`.
   - Clases hijas `Bicicleta`, `Auto`, y `Avion` que implementen el método `calcular_tiempo`.
2. Escribe una función que reciba un objeto de tipo `Transporte` y calcule el tiempo para una distancia dada.
3. Aplica al menos dos principios S.O.L.I.D. al diseñar la solución.

---

### **Ampliación Conceptual**
- **Relación entre polimorfismo y OCP:** El polimorfismo permite implementar el principio de abierto/cerrado, ya que se pueden extender funcionalidades sin modificar el código base.
- **Cómo implementar S.O.L.I.D. en Python:**
  - Usa clases abstractas y métodos abstractos para cumplir con el DIP.
  - Divide grandes clases en componentes más pequeños para cumplir con el SRP.

---

### **Referencias Bibliográficas**

1. Lutz, M. (2013). *Learning Python*. O'Reilly Media.  
   ISBN: 978-1449355739.  
   Capítulo 30: Polymorphism.

2. Martin, R. C. (2008). *Clean Code: A Handbook of Agile Software Craftsmanship*. Prentice Hall.  
   ISBN: 978-0132350883.  
   Capítulo 7: SRP, OCP y DIP.

3. Python Software Foundation. (n.d.). *Inheritance*. En [[Python Official Documentation](https://docs.python.org/3/tutorial/classes.html#inheritance)](https://docs.python.org/3/tutorial/classes.html#inheritance).

---

### **Tarea Final**
- Diseña un sistema para gestionar un zoológico:
  - Clase abstracta `Animal` con métodos abstractos `comer()` y `dormir()`.
  - Clases hijas `Tigre`, `Elefante` y `Mono` que implementen estos métodos.
  - Aplica al menos tres principios S.O.L.I.D. en tu solución.
