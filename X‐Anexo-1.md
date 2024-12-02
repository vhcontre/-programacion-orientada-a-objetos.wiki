### **Introducción a la Programación Orientada a Objetos**
#### **Objetivos**
1. Comprender qué es la Programación Orientada a Objetos (POO) y sus ventajas frente a otros paradigmas de programación.
2. Conocer los conceptos clave de POO: clases, objetos, atributos y métodos.
3. Identificar cómo Python implementa POO de manera práctica.

---

#### **Teoría Conceptual**

1. **¿Qué es la POO?**
   La **Programación Orientada a Objetos (POO)** es un paradigma de programación que organiza el código en torno a objetos, los cuales representan entidades del mundo real o conceptual.  
   - Un **objeto** es una instancia de una **clase**, y contiene **datos** (atributos) y **comportamientos** (métodos).
   - Este paradigma favorece la modularidad, reutilización y escalabilidad del código.

2. **Ventajas de la POO:**
   - **Modularidad**: El código puede dividirse en partes más pequeñas (clases y objetos).
   - **Reutilización**: Las clases se pueden reutilizar en diferentes contextos.
   - **Mantenimiento**: El código es más legible y fácil de modificar.
   - **Abstracción**: Permite modelar sistemas complejos utilizando conceptos intuitivos.

3. **Conceptos básicos de la POO:**
   - **Clases**: Es el molde o plantilla para crear objetos. Define atributos (datos) y métodos (comportamientos).
   - **Objetos**: Son instancias de una clase. Cada objeto tiene sus propios valores para los atributos definidos en la clase.
   - **Atributos**: Son variables asociadas a una clase u objeto.
   - **Métodos**: Son funciones definidas dentro de una clase que describen los comportamientos de un objeto.

4. **Python y POO:**
   - Python permite implementar POO de forma sencilla utilizando la palabra clave `class` para definir clases y `self` para referirse a los atributos y métodos de un objeto.

---

#### **Ejemplos Prácticos**

1. **Definir una Clase y Crear un Objeto**
```python
# Definir la clase
class Perro:
    def __init__(self, nombre, raza):
        self.nombre = nombre  # Atributo nombre
        self.raza = raza      # Atributo raza

    def ladrar(self):  # Método ladrar
        print(f"{self.nombre} dice: ¡Guau!")

# Crear un objeto
mi_perro = Perro("Firulais", "Labrador")
print(f"Mi perro se llama {mi_perro.nombre} y es un {mi_perro.raza}.")
mi_perro.ladrar()
```

**Salida:**
```
Mi perro se llama Firulais y es un Labrador.
Firulais dice: ¡Guau!
```

---

2. **Modificar y Acceder a Atributos**
```python
# Acceder y modificar atributos
mi_perro.raza = "Golden Retriever"
print(f"Ahora, {mi_perro.nombre} es un {mi_perro.raza}.")
```

**Salida:**
```
Ahora, Firulais es un Golden Retriever.
```

---

3. **Crear Múltiples Objetos de una Clase**
```python
otro_perro = Perro("Max", "Beagle")
otro_perro.ladrar()
```

**Salida:**
```
Max dice: ¡Guau!
```

---

#### **Ejercicio Propuesto**
1. Define una clase llamada `Coche` con los atributos `marca`, `modelo` y `año`.
2. Agrega un método llamado `detalles` que imprima la información del coche.
3. Crea dos objetos de la clase `Coche` con diferentes valores y llama al método `detalles` para ambos.

---

#### **Ampliación Conceptual**

1. **La palabra clave `self`:**  
   - `self` es una referencia al objeto actual de la clase. Se utiliza para acceder a los atributos y métodos del objeto dentro de su clase.

2. **El método `__init__`:**
   - Es el **constructor** en Python y se ejecuta automáticamente cuando se crea un objeto. Sirve para inicializar los atributos del objeto.

3. **Encapsulamiento:**
   - Aunque este concepto se aborda en detalle en semanas posteriores, es importante saber que los atributos y métodos pueden ser públicos o privados.

---

#### **Referencias Bibliográficas**

1. Lutz, M. (2013). *Learning Python*. O'Reilly Media.  
   ISBN: 978-1449355739.  
   Capítulo 25: Classes and OOP.

2. Zelle, J. (2004). *Python Programming: An Introduction to Computer Science*. Franklin, Beedle & Associates Inc.  
   ISBN: 978-1590282410.  
   Capítulo 12: Object-Oriented Programming.

3. Python Software Foundation. (n.d.). *Classes*. En [Python Official Documentation](https://docs.python.org/es/3.13/tutorial/classes.html).

---

### **Tarea**
- Implementar una clase llamada `Estudiante` con los atributos `nombre`, `edad` y `carrera`.
- Agregar un método que imprima un mensaje personalizado con los datos del estudiante.
- Crear una instancia de la clase y probar el método.