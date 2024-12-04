¡Vamos a ello! Aquí está el desarrollo detallado para la **Semana 2: Abstracción y Encapsulamiento**.

---

### **Semana 2: Abstracción y Encapsulamiento**

#### **Objetivos**
1. Comprender qué es la abstracción y cómo se utiliza para simplificar sistemas complejos.
2. Explorar el concepto de encapsulamiento y su importancia en la POO.
3. Implementar atributos privados y métodos en Python para proteger datos.

---

#### **Teoría Conceptual**

1. **Abstracción:**
   - La abstracción consiste en ocultar los detalles internos de una clase y mostrar únicamente las funcionalidades relevantes al usuario.  
   - Ayuda a enfocarse en lo que hace un objeto en lugar de cómo lo hace.  

   **Ejemplo del mundo real:** Un automóvil tiene un volante y pedales que permiten manejarlo (interfaz visible). Los detalles del motor, transmisión y otros mecanismos internos están ocultos.

2. **Encapsulamiento:**
   - El encapsulamiento restringe el acceso directo a algunos de los atributos y métodos de un objeto para proteger la integridad de los datos.  
   - Se logra mediante el uso de atributos privados y métodos específicos para acceder y modificar esos datos.

   En Python:  
   - Los atributos privados se definen utilizando un guion bajo (`_`) o dos guiones bajos (`__`).
   - Métodos **getter** y **setter** proporcionan una forma controlada de acceder o modificar los atributos privados.

---

#### **Ejemplos Prácticos**

1. **Abstracción en Python:**
   ```python
   class Cafetera:
       def __init__(self):
           self.__agua = 100  # Atributo privado (oculto)

       def preparar_cafe(self):  # Método público (interfaz visible)
           if self.__agua > 0:
               self.__usar_agua()
               print("☕ Café preparado")
           else:
               print("❌ No hay agua suficiente")

       def __usar_agua(self):  # Método privado
           self.__agua -= 10  # Reducir agua
           print(f"Nivel de agua: {self.__agua}%")

   # Crear un objeto
   cafetera = Cafetera()
   cafetera.preparar_cafe()  # Llamada al método público
   ```
   **Salida:**
   ```
   Nivel de agua: 90%
   ☕ Café preparado
   ```

---

2. **Encapsulamiento con Atributos Privados y Métodos Getter y Setter:**
   ```python
   class Persona:
       def __init__(self, nombre, edad):
           self.nombre = nombre
           self.__edad = edad  # Atributo privado

       # Método Getter
       def obtener_edad(self):
           return self.__edad

       # Método Setter
       def establecer_edad(self, nueva_edad):
           if nueva_edad > 0:
               self.__edad = nueva_edad
           else:
               print("La edad debe ser positiva")

   # Crear un objeto
   persona = Persona("Ana", 25)
   print(persona.obtener_edad())  # Usar el método getter

   persona.establecer_edad(30)    # Usar el método setter
   print(persona.obtener_edad())
   ```
   **Salida:**
   ```
   25
   30
   ```

---

3. **Combinando Abstracción y Encapsulamiento:**
   ```python
   class CuentaBancaria:
       def __init__(self, titular, saldo):
           self.titular = titular
           self.__saldo = saldo  # Atributo privado

       def depositar(self, monto):
           if monto > 0:
               self.__saldo += monto
               print(f"Depósito exitoso. Nuevo saldo: {self.__saldo}")
           else:
               print("Monto no válido")

       def retirar(self, monto):
           if monto <= self.__saldo:
               self.__saldo -= monto
               print(f"Retiro exitoso. Nuevo saldo: {self.__saldo}")
           else:
               print("Saldo insuficiente")

   cuenta = CuentaBancaria("Juan", 1000)
   cuenta.depositar(500)
   cuenta.retirar(300)
   cuenta.retirar(2000)  # Intentar retirar más de lo disponible
   ```
   **Salida:**
   ```
   Depósito exitoso. Nuevo saldo: 1500
   Retiro exitoso. Nuevo saldo: 1200
   Saldo insuficiente
   ```

---

#### **Ejercicio Propuesto**
1. Crea una clase llamada `Libro` con los atributos privados `titulo`, `autor` y `precio`.
2. Implementa métodos getter y setter para controlar el acceso a estos atributos.
3. Agrega un método público que imprima los detalles del libro.
4. Crea un objeto de la clase `Libro` y prueba los métodos implementados.

---

#### **Ampliación Conceptual**

1. **Control de Acceso en Python:**
   - **Atributos públicos:** Se puede acceder directamente.
   - **Atributos protegidos (`_atributo`):** Convención para indicar que no deberían modificarse directamente.
   - **Atributos privados (`__atributo`):** Se ocultan del acceso externo.

2. **Propiedades (`@property`):**
   - En Python, los métodos getter y setter se pueden simplificar usando decoradores (`@property` y `@nombre.setter`), que transforman métodos en propiedades.

   **Ejemplo básico:**
   ```python
   class Producto:
       def __init__(self, nombre, precio):
           self.nombre = nombre
           self.__precio = precio

       @property
       def precio(self):
           return self.__precio

       @precio.setter
       def precio(self, nuevo_precio):
           if nuevo_precio > 0:
               self.__precio = nuevo_precio
           else:
               print("El precio debe ser positivo")
   ```

---

#### **Referencias Bibliográficas**

1. Lutz, M. (2013). *Learning Python*. O'Reilly Media.  
   ISBN: 978-1449355739.  
   Capítulo 27: Object Oriented Programming.

2. Hetland, M. (2005). *Beginning Python: From Novice to Professional*. Apress.  
   ISBN: 978-1590595190.  
   Capítulo 6: Classes and Object-Oriented Programming.

3. Python Software Foundation. (n.d.). *Private Variables*. En [[Python Official Documentation](https://docs.python.org/3/tutorial/classes.html#private-variables)](https://docs.python.org/3/tutorial/classes.html#private-variables).

---

### **Tarea**
- Diseña una clase `Banco` con atributos privados como `clientes` (lista) y métodos para agregar y listar clientes de forma segura.
- Implementa métodos que simulen operaciones bancarias básicas (depósitos y retiros) protegiendo los datos de cada cliente.

---

¿Continuamos con la **Semana 3** o ajustamos algún detalle de esta? 😊