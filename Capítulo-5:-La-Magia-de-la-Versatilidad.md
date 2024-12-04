Polimorfismo
---

El Códex Virtual llevó a los estudiantes a un circo lleno de artistas y actos sorprendentes. Había magos, acróbatas, y animales realizando trucos. Ada estaba en el centro del escenario, vestida con un traje de maga, sosteniendo un bastón brillante que parecía cambiar de forma con cada movimiento.  

- "Hoy hablaremos del **polimorfismo**, un concepto que da a los objetos la capacidad de comportarse de diferentes maneras, dependiendo de cómo se utilicen. Es una de las características más fascinantes de la programación orientada a objetos".  

Los estudiantes se acomodaron en las gradas, mientras Ada hacía aparecer hologramas de código en el aire.  

---

### **El Problema de la Rigidez**  
Ada señaló a un grupo de animales holográficos: un perro, un gato y un pájaro. Cada uno hacía sonidos diferentes.  

```python
class Dog:
    def speak(self):
        return "Woof!"

class Cat:
    def speak(self):
        return "Meow!"

class Bird:
    def speak(self):
        return "Tweet!"
```

Ada creó una lista con estos animales:  
```python
animals = [Dog(), Cat(), Bird()]
```

Cuando intentó recorrer la lista y llamar al método `speak`, todo funcionó perfectamente.  
```python
for animal in animals:
    print(animal.speak())
# Salida:
# Woof!
# Meow!
# Tweet!
```

- "Esto es **polimorfismo**. Aunque cada animal tiene su propia implementación del método `speak`, todos comparten el mismo comportamiento: responder a la llamada de este método. Esto nos permite tratarlos de forma uniforme, sin preocuparnos por sus detalles específicos".  

---

### **El Concepto de Polimorfismo**  
Ada explicó mientras el circo mostraba nuevos trucos.  
- "Polimorfismo significa *muchas formas*. En POO, permite usar una interfaz común para manejar diferentes tipos de objetos. Es como en este circo: todos los artistas pueden actuar, pero cada uno tiene su propio estilo. Lo importante es que todos entienden qué significa 'actuar'".  

Para profundizar, Ada creó una clase base:  
```python
class Performer:
    def perform(self):
        raise NotImplementedError("Subclasses must implement this method")
```

Y luego las clases específicas:  
```python
class Juggler(Performer):
    def perform(self):
        return "Juggling with three flaming torches!"

class Acrobat(Performer):
    def perform(self):
        return "Performing a backflip on a tightrope!"

class Magician(Performer):
    def perform(self):
        return "Pulling a rabbit out of a hat!"
```

Cuando recorrió una lista de artistas:  
```python
performers = [Juggler(), Acrobat(), Magician()]
for performer in performers:
    print(performer.perform())
# Salida:
# Juggling with three flaming torches!
# Performing a backflip on a tightrope!
# Pulling a rabbit out of a hat!
```

Cada uno ejecutó su acto único, pero todos fueron tratados como un `Performer`.  

---

### **Analogía: Instrumentos en una Orquesta**  
Ada usó otra metáfora para aclarar el concepto.  
- "Piensen en una orquesta. Cada músico toca un instrumento diferente, pero todos siguen la misma partitura y entienden el concepto de 'tocar'. Esto es polimorfismo: una interfaz común con diferentes implementaciones".  

---

### **Tips de Neurociencia: Aprender con variabilidad controlada**  
Ada pausó la lección y explicó un principio importante.  
- "Nuestro cerebro retiene mejor los conceptos cuando los enfrentamos en diferentes contextos. Por eso, vamos a practicar polimorfismo con objetos de mundos diferentes".  

---

### **Ejercicio Interactivo: Explorando Polimorfismo**  
Cada estudiante diseñó un conjunto de clases basadas en un tema de su elección. Mateo, por ejemplo, eligió el tema de vehículos:  
```python
class Vehicle:
    def move(self):
        raise NotImplementedError("Subclasses must implement this method")

class Car(Vehicle):
    def move(self):
        return "Driving on the road."

class Boat(Vehicle):
    def move(self):
        return "Sailing on the water."

class Plane(Vehicle):
    def move(self):
        return "Flying through the sky."
```

Luego probó su implementación:  
```python
vehicles = [Car(), Boat(), Plane()]
for vehicle in vehicles:
    print(vehicle.move())
# Salida:
# Driving on the road.
# Sailing on the water.
# Flying through the sky.
```

---

### **Aplicación en un Problema Real**  
Ada propuso un desafío:  
- "Imaginen que están diseñando un sistema de reservas para transporte. ¿Cómo usarían polimorfismo para manejar diferentes tipos de vehículos?"  

Ana respondió con una solución:  
```python
class Vehicle:
    def book_ticket(self):
        raise NotImplementedError("Subclasses must implement this method")

class Car(Vehicle):
    def book_ticket(self):
        return "Car reserved for your journey."

class Boat(Vehicle):
    def book_ticket(self):
        return "Boat ticket booked for your cruise."

class Plane(Vehicle):
    def book_ticket(self):
        return "Flight ticket confirmed."
```

Esto permitió un manejo uniforme de las reservas:  
```python
vehicles = [Car(), Boat(), Plane()]
for vehicle in vehicles:
    print(vehicle.book_ticket())
```

---

### **Reflexión Final: La Flexibilidad del Polimorfismo**  
Al final del día, Ada resumió:  
- "El polimorfismo nos da flexibilidad y nos permite escribir código más limpio y manejable. Al diseñar sistemas, siempre piensen en cómo pueden unificar el comportamiento de diferentes clases bajo una misma interfaz".  

---

### **Tarea con Repetición Espaciada**  
Ada dejó el siguiente ejercicio:  
- "Diseñen una jerarquía que represente un ecosistema. Incluyan al menos una clase base y tres clases derivadas. Cada clase debe implementar un método `interact` que represente cómo interactúa con el ecosistema".  

**Resumen del aprendizaje:**  
1. **Concepto clave:** Polimorfismo permite que diferentes objetos respondan a la misma interfaz de maneras únicas.  
2. **Analogía:** Artistas en un circo o músicos en una orquesta.  
3. **Técnica neurocientífica:** Variabilidad controlada fortalece la comprensión al aplicar conceptos en diferentes contextos.  

**Anexo Teórico**: 💍 [Polimorfismo] (https://github.com/vhcontre/-programacion-orientada-a-objetos/wiki/X%E2%80%90Anexo-5)

**Avance al próximo capítulo:** En la siguiente lección, los estudiantes explorarán cómo manejar **excepciones** para crear programas más robustos y preparados para el cambio.  