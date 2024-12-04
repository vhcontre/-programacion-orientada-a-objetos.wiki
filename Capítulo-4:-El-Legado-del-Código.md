Herencia
---

El Códex Virtual los llevó esta vez a una biblioteca infinita, con estanterías que parecían extenderse más allá del horizonte. Los estudiantes miraron con asombro las paredes llenas de libros que flotaban suavemente en el aire. En el centro de la biblioteca, Ada los esperaba con un libro abierto en sus manos.  

- "Hoy exploraremos el concepto de **herencia**. Es como un legado en el mundo de la programación: una clase puede heredar características y comportamientos de otra clase, ahorrándonos tiempo y evitando repeticiones innecesarias".  

---

### **El Problema de la Repetición**  
Ada proyectó un holograma con dos clases que parecían similares:  
```python
class Dog:
    def __init__(self, name, breed):
        self.name = name
        self.breed = breed

    def speak(self):
        return "Woof!"

class Cat:
    def __init__(self, name, color):
        self.name = name
        self.color = color

    def speak(self):
        return "Meow!"
```

Los estudiantes observaron cómo el holograma representaba a un perro y un gato, pero Ada señaló algo importante.  
- "¿Qué ven aquí?"  

Mateo respondió:  
- "Ambas clases tienen cosas en común, como el atributo `name` y un método `speak`".  

Ada asintió.  
- "Correcto. La repetición no solo hace el código más largo, sino que dificulta su mantenimiento. Si quisieran agregar algo común a ambos, tendrían que modificar ambas clases por separado. Aquí es donde entra la **herencia**".  

---

### **El Concepto de Herencia**  
Ada dibujó un diagrama de árbol en el aire.  
- "Imaginemos que existe una clase más general, `Animal`, que define las características comunes de todos los animales. Las clases específicas, como `Dog` y `Cat`, pueden heredar de esta clase".  

Reescribió el código:  
```python
class Animal:
    def __init__(self, name):
        self.name = name

    def speak(self):
        return "Sound!"  # Sonido genérico

class Dog(Animal):  # Hereda de Animal
    def __init__(self, name, breed):
        super().__init__(name)  # Llama al constructor de Animal
        self.breed = breed

    def speak(self):  # Sobrescribe el método
        return "Woof!"

class Cat(Animal):  # Hereda de Animal
    def __init__(self, name, color):
        super().__init__(name)  # Llama al constructor de Animal
        self.color = color

    def speak(self):  # Sobrescribe el método
        return "Meow!"
```

Cuando ejecutó el programa, aparecieron un perro y un gato en la biblioteca, ambos saludando a los estudiantes.  
```python
dog = Dog("Buddy", "Golden Retriever")
cat = Cat("Whiskers", "Black")

print(dog.speak())  # Salida: Woof!
print(cat.speak())  # Salida: Meow!
```

- "Aquí, `Dog` y `Cat` heredan de `Animal`, lo que significa que pueden usar sus atributos y métodos. Pero también pueden sobrescribirlos para comportarse de manera específica".  

---

### **Analogía: Familias y Legados**  
Ada usó otra analogía:  
- "Piensen en una familia. Los padres pueden pasar ciertos rasgos a sus hijos, como el color de ojos o la altura. Sin embargo, cada hijo también tiene características únicas que lo distinguen. La herencia en programación funciona de manera similar: una clase padre puede pasar atributos y métodos a sus clases hijas, pero estas pueden personalizarse".  

---

### **Tips de Neurociencia: Conectando con estructuras familiares**  
Ada pausó la lección para dar contexto.  
- "Nuestro cerebro aprende mejor cuando relacionamos conceptos nuevos con algo que ya conocemos. Por eso las analogías y las conexiones con experiencias familiares son tan efectivas. Piensen en la herencia como en su propia familia: comparten rasgos comunes, pero también tienen sus diferencias".  

---

### **Ejercicio Interactivo: Creando Jerarquías de Herencia**  
Ada desafió a los estudiantes a diseñar una jerarquía basada en sus propios intereses. Ana decidió crear clases para vehículos:  
```python
class Vehicle:
    def __init__(self, brand, model):
        self.brand = brand
        self.model = model

    def start(self):
        return "The vehicle starts."

class Car(Vehicle):  # Hereda de Vehicle
    def __init__(self, brand, model, doors):
        super().__init__(brand, model)
        self.doors = doors

    def start(self):
        return "The car's engine roars to life."

class Bicycle(Vehicle):  # Hereda de Vehicle
    def __init__(self, brand, model, type):
        super().__init__(brand, model)
        self.type = type

    def start(self):
        return "The bicycle's pedals begin to turn."
```

Al ejecutarlo, aparecieron un coche y una bicicleta, cada uno con su propia forma de arrancar.  
```python
car = Car("Toyota", "Corolla", 4)
bike = Bicycle("Giant", "Escape 3", "Road")

print(car.start())  # Salida: The car's engine roars to life.
print(bike.start())  # Salida: The bicycle's pedals begin to turn.
```

---

### **Reflexión Final: Reutilizando y Mejorando**  
Al final del día, Ada reunió al grupo en una sala de lectura.  
- "La herencia no solo permite reutilizar el código, sino que también hace que los programas sean más organizados. Piensen en cómo pueden construir jerarquías claras y útiles en sus proyectos".  

Mateo comentó:  
- "Ahora entiendo por qué la herencia es tan poderosa. No solo simplifica, sino que también hace que todo sea más lógico".  

---

### **Tarea con Repetición Espaciada**  
Para reforzar el aprendizaje, Ada les dejó la siguiente tarea:  
- "Diseñen una jerarquía que represente algo complejo, como los roles en una empresa, los tipos de plantas o los géneros musicales. Asegúrense de usar herencia y sobrescribir al menos un método".  

**Resumen del aprendizaje:**  
1. **Concepto clave:** La herencia permite que una clase hija adquiera los atributos y métodos de una clase padre.  
2. **Analogía:** Familias y legados genéticos.  
3. **Técnica neurocientífica:** Relacionar conceptos nuevos con estructuras familiares mejora la comprensión.  

**Anexo Teórico**: 💍 [Herencia](https://github.com/vhcontre/-programacion-orientada-a-objetos/wiki/X%E2%80%90Anexo-4)

**Avance al próximo capítulo:** En la siguiente lección, los estudiantes descubrirán cómo usar la **polimorfismo** para dar aún más flexibilidad a sus objetos y métodos.  