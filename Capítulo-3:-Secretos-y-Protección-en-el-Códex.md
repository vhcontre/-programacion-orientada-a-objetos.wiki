Encapsulación
---
El grupo de estudiantes ingresó al Códex Virtual una vez más. Esta vez, el ambiente era un castillo medieval con una serie de puertas cerradas. Frente a cada puerta, había un objeto que representaba un desafío. Ada los esperaba en la entrada, sosteniendo una llave brillante.  

- "Hoy hablaremos sobre la **encapsulación**, el arte de proteger los datos en programación. Al igual que estas puertas, los atributos de un objeto no siempre deben ser accesibles para todos. Aprenderemos a protegerlos para que solo se usen de manera controlada".  

---

### **El Problema de los Atributos Públicos**  
Ada creó un holograma con un objeto simple: un cofre del tesoro.  
```python
class TreasureChest:
    def __init__(self, content):
        self.content = content  # Atributo público
```

Con un gesto, Ada abrió el cofre y mostró monedas de oro.  
- "Este cofre tiene un atributo `content`, que contiene su tesoro. Ahora bien, cualquier programa puede modificar directamente este contenido sin restricciones".  

Demostró cómo un estudiante modificaba el contenido:  
```python
chest = TreasureChest("gold coins")
print(chest.content)  # Salida: gold coins
chest.content = "rocks"  # Modificación directa
print(chest.content)  # Salida: rocks
```

Las monedas de oro del cofre se transformaron en piedras, dejando a los estudiantes atónitos.  
- "¿Ven? Esto puede ser un problema. Los datos importantes necesitan protección. Aquí es donde entra la encapsulación".  

---

### **Encapsulación: Manteniendo los datos seguros**  
Ada continuó con un nuevo diseño del cofre:  
```python
class TreasureChest:
    def __init__(self, content):
        self.__content = content  # Atributo privado

    def get_content(self):  # Método para acceder al contenido
        return self.__content

    def set_content(self, new_content):  # Método para modificar el contenido
        if new_content in ["gold coins", "silver coins"]:
            self.__content = new_content
        else:
            print("Invalid content!")
```

El cofre se transformó en uno con un candado.  
- "El atributo ahora está protegido por dos guías: un método `get_content` para consultar su valor y otro, `set_content`, para modificarlo de forma controlada".  

Demostró su funcionamiento:  
```python
chest = TreasureChest("gold coins")
print(chest.get_content())  # Salida: gold coins
chest.set_content("silver coins")  # Cambio permitido
print(chest.get_content())  # Salida: silver coins
chest.set_content("rocks")  # Cambio rechazado
# Salida: Invalid content!
```

Cuando intentaron cambiar el contenido a piedras, el candado se cerró y apareció un mensaje de error.  

---

### **Analogía: Una caja fuerte con una combinación**  
Ada explicó con una historia:  
- "Imaginen una caja fuerte en casa. Guardan cosas valiosas allí. ¿Dejarían la caja abierta todo el tiempo? Probablemente no. Usarían una combinación para limitar quién puede acceder a ella. Los métodos `get_content` y `set_content` son como esa combinación: una forma de garantizar que los datos estén seguros y se usen correctamente".  

Mateo preguntó:  
- "¿Por qué no dejar los datos siempre públicos si sabemos cómo manejarlos?"  

Ada sonrió.  
- "Porque no siempre somos nosotros quienes usan nuestros objetos. En sistemas grandes, múltiples partes del programa interactúan, y las cosas pueden salir mal. La encapsulación no es solo para proteger los datos; también ayuda a que los programas sean más claros y fáciles de mantener".  

---

### **Tips de Neurociencia: Aprender resolviendo problemas**  
Ada mostró un gráfico en el cielo del Códex:  
- "Resolver problemas activa las áreas del cerebro responsables del razonamiento lógico. Por eso, enfrentaremos desafíos hoy. Cada uno de ustedes recibirá un objeto mal diseñado y tendrá que encapsularlo".  

---

### **Ejercicio Interactivo: Protegiendo tus Objetos**  
Cada estudiante recibió un objeto simple que necesitaba encapsulación. Ana, por ejemplo, trabajó con un objeto que representaba una cuenta bancaria:  
```python
class BankAccount:
    def __init__(self, balance):
        self.__balance = balance  # Atributo privado

    def get_balance(self):
        return self.__balance

    def deposit(self, amount):
        if amount > 0:
            self.__balance += amount
        else:
            print("Invalid deposit amount!")

    def withdraw(self, amount):
        if 0 < amount <= self.__balance:
            self.__balance -= amount
        else:
            print("Invalid withdrawal!")
```

El grupo probó sus objetos:  
```python
account = BankAccount(1000)
print(account.get_balance())  # Salida: 1000
account.deposit(500)
print(account.get_balance())  # Salida: 1500
account.withdraw(2000)  # Salida: Invalid withdrawal!
```

Algunos intentaron romper las reglas, pero el sistema respondió con restricciones claras.  

---

### **Reflexión Final: La importancia de las reglas**  
Al final de la sesión, Ada reunió al grupo en una sala del castillo.  
- "Encapsular datos es como poner reglas claras en un sistema. En la vida real, también establecemos límites para proteger lo valioso. Piensen en esto cuando diseñen objetos: ¿qué datos deben protegerse y qué reglas deben aplicarse?"  

Un estudiante, impresionado, comentó:  
- "Ahora entiendo por qué la encapsulación no es solo una opción, sino una necesidad".  

---

### **Tarea con Repetición Espaciada**  
Ada dejó la siguiente tarea:  
- "Diseñen una clase que represente un sistema que conozcan bien, como una biblioteca, un teléfono móvil o una tienda. Asegúrense de encapsular los datos importantes y permitir su acceso mediante métodos".  

**Resumen del aprendizaje:**  
1. **Concepto clave:** La encapsulación protege los datos de un objeto, permitiendo acceso y modificaciones controladas.  
2. **Analogía:** Atributos como contenido de una caja fuerte; métodos como la combinación que regula el acceso.  
3. **Técnica neurocientífica:** Aprender resolviendo problemas fortalece las habilidades de razonamiento lógico y retención.  

**Anexo Teórico**
::bell::[Encapsulamiento](https://github.com/vhcontre/-programacion-orientada-a-objetos/wiki/X%E2%80%90Clase-2:-Abstracci%C3%B3n-y-Encapsulamiento)

**Avance al próximo capítulo:** En la próxima lección, los estudiantes explorarán cómo las clases pueden heredar características y comportamientos de otras, introduciéndose en el mundo de la **herencia**.  