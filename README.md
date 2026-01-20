# 🚀 FizzBuzz: Math Class Survival Kit

Este proyecto es una implementación en **Java** del clásico desafío lógico "FizzBuzz". Diseñado para automatizar la respuesta ante la presión de una clase de matemáticas con 33 alumnos y evitar el error humano bajo estrés.

## 📝 El Problema

El objetivo es imprimir una secuencia de números del 1 al 100 siguiendo reglas específicas de divisibilidad. Es un ejercicio fundamental para entender la **prioridad de condiciones** en la programación.

### Reglas del Juego

| Condición | Respuesta |
| :--- | :--- |
| Número divisible por **3** | `Fizz` |
| Número divisible por **5** | `Buzz` |
| Número divisible por **3 y 5** | `FizzBuzz` |
| Resto de casos | El número original |

---

## 🛠️ Implementación Técnica

La solución utiliza un bucle `for` y una estructura condicional `if-else if-else`. 

### Lógica de Prioridad

El punto crítico de este programa es evaluar primero la condición más restrictiva ($i \pmod 3 = 0$ y $i \pmod 5 = 0$). Si evaluamos las condiciones simples primero, los múltiplos de 15 nunca llegarán a mostrar el mensaje "FizzBuzz", rompiendo la lógica del juego.



```java
public class FizzBuzz {
    public static void main(String[] args) {
        for (int i = 1; i <= 100; i++) {
            if (i % 3 == 0 && i % 5 == 0) {
                System.out.println("FizzBuzz");
            } else if (i % 3 == 0) {
                System.out.println("Fizz");
            } else if (i % 5 == 0) {
                System.out.println("Buzz");
            } else {
                System.out.println(i);
            }
        }
    }
}
