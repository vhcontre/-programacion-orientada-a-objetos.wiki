Clases y Objetos
---
El segundo día en el Códex Virtual comenzó con un desafío inesperado. Ada llevó a sus estudiantes a una llanura vacía, donde todo estaba en blanco. Los estudiantes miraron a su alrededor, confundidos.  

- "Hoy construiremos desde cero", anunció Ada. "Para crear algo, primero necesitamos un plano. En programación, ese plano se llama **clase**. Sin clases, no hay objetos".  

Los estudiantes se acomodaron frente a sus consolas virtuales mientras Ada conjuraba un holograma interactivo de una hoja en blanco.  

---

### **Clases: Diseñando el molde**  
Ada dibujó un rectángulo flotante con el dedo. Dentro del rectángulo escribió "Casa" en grandes letras.  

- "Imaginemos que queremos construir una casa. Antes de construirla, necesitamos un plano. Este plano define las características que tendrá cualquier casa que construyamos. En POO, este plano es una **clase**".  

En la consola flotante, Ada comenzó a escribir:  
```python
class House:
    def __init__(self, color, floors):
        self.color = color  # Atributo: el color de la casa
        self.floors = floors  # Atributo: el número de pisos

    def describe(self):  # Método: describe la casa
        return f"This is a {self.floors}-story house painted {self.color}."
```

A medida que escribía, una estructura translúcida de una casa comenzó a aparecer en el horizonte del Códex.  
- "Esta es una **clase**. Define cómo serán nuestras casas, pero aún no hemos construido ninguna".  

---

### **Objetos: Instanciando la clase**  
Ada señaló a los estudiantes.  
- "Ahora vamos a usar esta clase para crear casas reales, únicas, con sus propios atributos. Este proceso se llama **instanciación**".  

Ada añadió más código:  
```python
# Creando objetos (instancias) de la clase House
villa = House("white", 2)
cabin = House("brown", 1)

print(villa.describe())  # Salida: This is a 2-story house painted white.
print(cabin.describe())  # Salida: This is a 1-story house painted brown.
```

De repente, una villa blanca y una cabaña marrón aparecieron frente a ellos, perfectamente formadas.  
- "Cada uno de estos es un **objeto**, construido según el plano de la clase 'House'. Ambos son diferentes, pero siguen las mismas reglas".  

---

### **Analogía: Clases como recetas y objetos como pasteles**  
Ada hizo aparecer un holograma de una receta y varios pasteles.  
- "Piensen en una receta de pastel. La receta es como una clase: define qué ingredientes se necesitan y cómo deben combinarse. Pero la receta no es el pastel. Para obtener el pastel, hay que seguir la receta, y cada pastel que horneen puede ser ligeramente diferente: unos con chocolate, otros con fresas".  

Mateo, uno de los estudiantes, levantó la mano.  
- "¿Entonces cada pastel sería como un objeto único basado en la misma receta?"  
- "Exacto", respondió Ada con una sonrisa. "Cada objeto es una instancia única de su clase".  

---

### **Tips de neurociencia: Aprender creando**  
Ada pausó la simulación por un momento y mostró un gráfico en el cielo del Códex.  
- "Cuando crean algo, ya sea en el mundo virtual o con código, sus cerebros se involucran profundamente. Esto se llama **aprendizaje activo**. Al construir, no solo entienden mejor los conceptos, sino que también fortalecen las conexiones neuronales. Por eso, hoy ustedes serán los arquitectos".  

---

### **Ejercicio interactivo: Construyendo tu propio objeto**  
Ada desafió a los estudiantes a diseñar su propia clase en el simulador. Algunos optaron por crear coches, otros animales o muebles. Ana decidió programar una clase de "Robot":  
```python
class Robot:
    def __init__(self, name, function):
        self.name = name
        self.function = function

    def introduce(self):
        return f"I am {self.name}, and my function is {self.function}."
```

Al ejecutar el código, un robot plateado apareció en el mundo virtual y saludó:  
```python
r2d2 = Robot("R2-D2", "assist humans")
print(r2d2.introduce())
# Salida: I am R2-D2, and my function is assist humans.
```

El simulador se llenó de creaciones únicas: torres futuristas, animales míticos y hasta un dragón que respiraba fuego.  

---

### **Reflexión: Pensando en sistemas**  
Ada reunió al grupo al final de la clase.  
- "Hoy han dado un paso importante. Una clase es más que un plano; es el primer paso para construir sistemas completos. A medida que avancemos, aprenderán cómo conectar estas clases para crear mundos funcionales y complejos".  

Un estudiante preguntó:  
- "¿Podemos usar estas clases para construir algo más grande, como una ciudad?"  
Ada asintió.  
- "Exactamente. Una clase puede ser un bloque pequeño o un componente crítico en un sistema mucho más grande. Todo depende de cómo las diseñen".  

---

### **Tarea y técnicas de repetición espaciada**  
Antes de despedirlos, Ada les asignó un reto:  
- "En casa, diseñen tres clases relacionadas con su vida diaria: un objeto que usen, un lugar que frecuenten y algo vivo. Practiquen creando instancias de cada clase".  

Consciente de que la repetición espaciada mejora la retención, Ada planeó revisar estos conceptos al inicio de la siguiente sesión.  

**Resumen del aprendizaje:**  
1. **Concepto clave:** Las clases son planos para construir objetos; los objetos son instancias de clases.  
2. **Analogía:** Clases como recetas; objetos como pasteles únicos.  
3. **Técnica neurocientífica:** Aprender creando activa el pensamiento crítico y mejora la memoria.  

**Anexo Teórico**: 💍 [Introducción a POO](https://github.com/vhcontre/-programacion-orientada-a-objetos/wiki/X%E2%80%90Anexo-2)

**Avance al próximo capítulo:** En la siguiente lección, los estudiantes aprenderán a proteger los atributos de sus objetos a través de la **encapsulación**.  