# Aprediendo-SOLID
Repositorio dado para los conceptos basicos de Metodologia Solid para buenas practicas


#  Programación Orientada a Objetos (POO)

---

## ¿Qué es la Programación Orientada a Objetos?

La **Programación Orientada a Objetos (POO)** es un paradigma de programación que organiza el código en **objetos**, los cuales representan entidades del mundo real.

### Un objeto tiene:

* **Atributos** → características o datos de la Entidad
* **Métodos o Funciones** → acciones de la Entidad que se habla

### Objetivo de la POO

* Reutilizar código
* Organizar mejor los programas
* Facilitar mantenimiento y escalabilidad

---

# 2. Conceptos Fundamentales de la POO

## 🔸 Clase

Es una **plantilla o modelo** para crear objetos.

```java
class Persona {
    String nombre;
    int edad;
}
```
Es la parte esencial para crear los atributos y métodos
---

## 🔸 Objeto

Es una **instancia de una clase**. Con la ayuda del metodo constructor brinda o conecta datos proporcionados por uno.

```java
Persona p1 = new Persona();
```

---

## 🔸 Atributo

Son las variables dentro de una clase.

```java
String nombre;
int edad;
```

---

## 🔸 Método

Son las funciones que definen comportamientos.

```java
void saludar() {
    System.out.println("Hola");
}
```
## Importante saber?
Que al crear un objeto puedes interactura con las funciones y atributos que posee para poder desarrollar lo basico que es el CRUD de cada objeto.
---

# 3. Los 4 Pilares de la POO

Los pilares son los principios fundamentales que hacen poderosa a la POO. Para desarrollar mayor seguridad dentro de los objetos que se crear para resguardar los datos que se introduciran durante su creación, ya sean datos privados o publicos con sus diversas características

---

## 1️. Encapsulamiento

### ¿Qué es?

Consiste en **ocultar los datos internos** de un objeto y permitir acceso solo mediante métodos.

### Objetivo

Proteger la información.

### 🔹 Ejemplo

```java
class Cuenta {
    private double saldo;

    public void depositar(double monto) {
        saldo += monto;
    }

    public double getSaldo() {
        return saldo;
    }
}
```

`saldo` no puede modificarse directamente. Esto se debe entender que el atributo creado es de tipo privado y que solo con un metodo se podria modificar, ya que `saldo` es un atributo muy personal para la clase.

---

## 2️. Abstracción

### ¿Qué es?

Consiste en **mostrar solo lo esencial y ocultar los detalles complejos**. Dependiendo de lo que se quiere crear se puede desarrollar el metodo `abstracción`.


### 🔹 Ejemplo en código

```java
abstract class Animal {
    abstract void hacerSonido();
}
```
Se detalla un metodo de abstracción para la clase animal para que pueda tener una acción. 
### dato: la palabra `abstract` es un tipo de dato para que la clase sea abstracto.
---

## 3️. Herencia

### ¿Qué es?

Permite que una clase herede atributos y métodos de otra.

### Beneficio

Reutilización de código.

### 🔹 Ejemplo

```java
class Animal {
    void comer() {
        System.out.println("Está comiendo");
    }
}

class Perro extends Animal {
    void ladrar() {
        System.out.println("Guau");
    }
}
```

`Perro` hereda el método `comer()`.

### DATO:
Se utiliza extends cuando hay herencia dentro de clases que se quieren interactuar, "ES UN" 
Se utiliza implements cuando quiera conectar interfaces para la clase, "PUEDE HACER"

Importante se puede utilizar una solo `extends` y varios `implements`
---

## 4️. Polimorfismo

### ¿Qué es?

Significa “muchas formas”. Permite que un mismo método tenga diferentes comportamientos.

### 🔹 Tipos de Polimorfismo

### Polimorfismo por sobrecarga (Overloading)

```java
int suma(int a, int b) {
    return a + b;
}

double suma(double a, double b) {
    return a + b;
}
```

### Polimorfismo por sobrescritura (Overriding)

```java
class Animal {
    void sonido() {
        System.out.println("Sonido genérico");
    }
}

class Gato extends Animal {
    @Override
    void sonido() {
        System.out.println("Miau");
    }
}
```

---

# 4. Resumen General

| Pilar           | ¿Qué hace?                        | Beneficio         |
| --------------- | --------------------------------- | ----------------- |
| Encapsulamiento | Protege datos                     | Seguridad         |
| Abstracción     | Oculta complejidad                | Simplicidad       |
| Herencia        | Reutiliza código                  | Menos duplicación |
| Polimorfismo    | Permite múltiples comportamientos | Flexibilidad      |

---

# 5. Ejemplo Completo Integrando Todo

```java
class Vehiculo {
    protected String marca;

    public void encender() {
        System.out.println("Vehículo encendido");
    }
}

class Auto extends Vehiculo {
    @Override
    public void encender() {
        System.out.println("Auto encendido");
    }
}
```



