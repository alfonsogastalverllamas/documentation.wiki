# 🧼 Clean Code

El concepto de **Clean Code** fue popularizado por **Robert C. Martin (Uncle Bob)** en su libro *“Clean Code: A Handbook of Agile Software Craftsmanship”*. Su objetivo es escribir código que sea **fácil de leer, entender, modificar y mantener** por cualquier desarrollador, no solo por su autor original.

---

## ✅ ¿Por qué es importante el Clean Code?

| Razón               | Explicación                                                                 |
|---------------------|------------------------------------------------------------------------------|
| 👁️ Legibilidad      | Código claro permite entender rápidamente qué hace una función o clase.     |
| 🔁 Mantenibilidad    | Facilita hacer cambios sin introducir errores.                              |
| 🤝 Colaboración      | Cualquiera del equipo puede trabajar sobre el mismo código sin confusión.   |
| 🐛 Menos bugs        | El código claro es menos propenso a errores.                                |
| 📈 Escalabilidad     | Proyectos bien estructurados son más fáciles de escalar en complejidad.     |
| 💸 Ahorro de costes  | Se reduce el tiempo de desarrollo, mantenimiento y depuración.              |

---

## 🧱 Pilares Fundamentales del Clean Code

| Pilar                       | Descripción                                                        | Ejemplo                                      |
|----------------------------|--------------------------------------------------------------------|----------------------------------------------|
| **Nombres significativos** | Usa nombres que expresen intención.                                | `calculateTotal()` es mejor que `calc()`     |
| **Funciones pequeñas**     | Cada función debe hacer una sola cosa.                             | `sendEmail()` no debería también validar datos |
| **Evita comentarios innecesarios** | El código debe explicarse solo. Los comentarios solo si aportan valor. | Mejorar el nombre en vez de comentar algo obvio |
| **Evita duplicación**      | Reutiliza lógica común en funciones o clases.                      | `isValidEmail()` en vez de validar varias veces |
| **Código expresivo**       | El código debe contar una historia clara.                          | `if user.isAdmin()` vs `if u.flag == 1`       |
| **Manejo de errores limpio** | Usa excepciones, evita `if-else` anidados complejos.             | `try-except` bien estructurado                |
| **Menos dependencias**     | Clases/módulos poco acoplados.                                     | Separar lógica de negocio de UI               |
| **Formateo consistente**   | Sigue convenciones de estilo.                                      | Indentación clara, uso de linters             |

---

## 🔑 Conceptos Clave

| Concepto                           | Descripción                                                    |
|------------------------------------|----------------------------------------------------------------|
| **SRP (Single Responsibility Principle)** | Cada módulo o clase debe tener una única responsabilidad.     |
| **DRY (Don't Repeat Yourself)**    | No dupliques lógica. Extrae a funciones reutilizables.         |
| **KISS (Keep It Simple, Stupid)**  | No compliques el código innecesariamente.                      |
| **YAGNI (You Aren’t Gonna Need It)** | No implementes cosas que aún no necesitas.                    |
| **Refactorización continua**       | Mejora progresivamente el código sin cambiar su comportamiento.|

---

# 📌 Ejemplos específicos de Clean Code vs Dirty Code

---

## 1️⃣ Nombres de variables y funciones

### ❌ Dirty Code

```python
def d(a, b):
    return a - b
```

### ✅ Clean Code

```python
def calculate_discount(price: float, discount: float) -> float:
    return price - discount
```

## 2️⃣ Funciones largas vs funciones pequeñas

### ❌ Dirty Code

```python
def process_order(order):
    # validate
    if not order.items:
        raise Exception("No items")
    if order.total <= 0:
        raise Exception("Total must be positive")
    # calculate taxes
    tax = order.total * 0.2
    # save to db
    save_to_database(order, tax)
    # send confirmation
    send_confirmation_email(order)
```

### ✅ Clean Code

```python
def process_order(order):
    validate_order(order)
    tax = calculate_tax(order.total)
    save_to_database(order, tax)
    send_confirmation_email(order)

def validate_order(order):
    if not order.items:
        raise Exception("No items in order")
    if order.total <= 0:
        raise Exception("Total must be positive")

def calculate_tax(amount: float) -> float:
    return amount * 0.2
```


## 3️⃣ Estructura de control limpia vs anidada


### ❌ Dirty Code

```python
def get_status(age):
    if age > 0:
        if age < 18:
            return "Minor"
        else:
            return "Adult"
    else:
        return "Invalid"
```


### ✅ Clean Code

```python
def get_status(age: int) -> str:
    if age <= 0:
        return "Invalid"
    if age < 18:
        return "Minor"
    return "Adult"
```

## 4️⃣ Comentarios innecesarios vs código expresivo

### ❌ Dirty Code

```python
# function to add two numbers
def f(x, y):
    return x + y
```

### ✅ Clean Code

```python
def add_numbers(first: int, second: int) -> int:
    return first + second
```

## 5️⃣ Repetición de lógica vs reutilización

### ❌ Dirty Code

```python
def is_valid_email(email):
    return "@" in email and "." in email

def register_user(email):
    if "@" in email and "." in email:
        print("Email válido")
```


### ✅ Clean Code

```python
def is_valid_email(email: str) -> bool:
    return "@" in email and "." in email

def register_user(email: str):
    if is_valid_email(email):
        print("Email válido")

```
