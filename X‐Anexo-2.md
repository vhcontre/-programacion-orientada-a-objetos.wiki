### **Clases y Objetos**

#### **Teoría**

La semana 2 profundiza en los conceptos esenciales para manejar clases y objetos en Python.

---

#### **1. Clases**
Una clase es un **molde** o **plantilla** para crear objetos. Define los atributos (datos) y métodos (funciones) que todos los objetos de esa clase compartirán.

**Sintaxis básica**:
```python
class NombreClase:
    # Constructor
    def __init__(self, atributo1, atributo2):
        self.atributo1 = atributo1
        self.atributo2 = atributo2
    
    # Método
    def metodo(self):
        print("Este es un método.")
```

**Componentes clave de una clase**:
1. **Nombre de la clase**: Usa la convención de "PascalCase" (mayúsculas al inicio de cada palabra).
2. **Atributos**: Variables asociadas a la clase u objeto.
3. **Métodos**: Funciones que definen comportamientos para la clase.

---

#### **2. Objetos**
Un objeto es una **instancia** de una clase. Cada objeto tiene:
- Sus propios datos (atributos).
- Acceso a los métodos definidos en su clase.

**Ejemplo**:
```python
# Definición de una clase
class Persona:
    def __init__(self, nombre, edad):
        self.nombre = nombre
        self.edad = edad
    
    def saludar(self):
        print(f"Hola, soy {self.nombre} y tengo {self.edad} años.")

# Crear un objeto
persona1 = Persona("Víctor", 25)
persona1.saludar()
```

---

#### **3. Constructor (`__init__`)**
El constructor es un método especial que se ejecuta automáticamente cuando se crea un objeto. Sirve para inicializar los atributos de un objeto.

**Características**:
- Siempre se llama `__init__`.
- Recibe como primer argumento `self`, que se refiere a la instancia actual del objeto.

**Ejemplo**:
```python
class Coche:
    def __init__(self, marca, modelo, año):
        self.marca = marca
        self.modelo = modelo
        self.año = año
```

---

#### **4. Métodos**
Los métodos son funciones definidas dentro de una clase. Se utilizan para realizar operaciones o definir comportamientos de los objetos.

**Tipos de métodos**:
1. **Métodos de instancia**: Usan `self` para acceder a los atributos y métodos de un objeto.
   ```python
   def descripcion(self):
       print(f"Este coche es un {self.marca} {self.modelo}.")
   ```

2. **Métodos de clase** (más adelante en el curso): Usan `@classmethod` y se relacionan con la clase en lugar de con objetos específicos.
3. **Métodos estáticos** (más adelante en el curso): Usan `@staticmethod` y no dependen de la clase ni de los objetos.

---

#### **Práctica**

**Ejercicio 1: Definir una clase `Libro`.**
- **Atributos**: `titulo`, `autor`, `anio`.
- **Métodos**:
  1. `descripcion()`: Imprime una descripción del libro.
  2. `es_antiguo()`: Indica si el libro tiene más de 50 años.
  
**Solución sugerida**:
```python
class Libro:
    def __init__(self, titulo, autor, anio):
        self.titulo = titulo
        self.autor = autor
        self.anio = anio
    
    def descripcion(self):
        print(f"{self.titulo}, escrito por {self.autor} en {self.anio}.")
    
    def es_antiguo(self):
        if 2024 - self.anio > 50:
            print(f"{self.titulo} es un libro antiguo.")
        else:
            print(f"{self.titulo} no es un libro antiguo.")

# Crear objetos y probar métodos
libro1 = Libro("Cien años de soledad", "Gabriel García Márquez", 1967)
libro1.descripcion()
libro1.es_antiguo()

libro2 = Libro("Sapiens", "Yuval Noah Harari", 2011)
libro2.descripcion()
libro2.es_antiguo()
```

---

**Ejercicio 2: Clase `Rectángulo` para calcular área y perímetro.**
- **Atributos**: `base`, `altura`.
- **Métodos**:
  1. `calcular_area()`: Devuelve el área del rectángulo.
  2. `calcular_perimetro()`: Devuelve el perímetro.

**Solución sugerida**:
```python
class Rectangulo:
    def __init__(self, base, altura):
        self.base = base
        self.altura = altura
    
    def calcular_area(self):
        return self.base * self.altura
    
    def calcular_perimetro(self):
        return 2 * (self.base + self.altura)

# Crear un objeto y probar los métodos
rectangulo1 = Rectangulo(10, 5)
print(f"Área: {rectangulo1.calcular_area()}")  # Área: 50
print(f"Perímetro: {rectangulo1.calcular_perimetro()}")  # Perímetro: 30
```

---

#### **Conceptos clave a recordar**
1. Las **clases** son plantillas; los **objetos** son instancias.
2. Usa el **constructor (`__init__`)** para inicializar atributos.
3. Los métodos definen las **acciones** de los objetos.
4. Usa `self` para acceder a atributos y métodos de un objeto dentro de la clase.

**Anexo Teórico**: 💍 [Clases y Objetos](https://docs.python.org/es/3.13/tutorial/classes.html)
