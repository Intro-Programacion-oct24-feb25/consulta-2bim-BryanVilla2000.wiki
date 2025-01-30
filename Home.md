# **Recursividad**

La **recursividad** es un concepto fundamental en programación y matemáticas que se refiere a la capacidad de una función o proceso de llamarse a sí mismo para resolver un problema. Es una técnica poderosa que permite simplificar problemas complejos dividiéndolos en subproblemas más pequeños y manejables.

---

## **Definición de Recursividad**
Una función recursiva es aquella que se define en términos de sí misma. Esto significa que, durante su ejecución, la función se llama a sí misma para resolver una versión más simple del problema original.

---

## **Componentes de la Recursividad**
1. **Caso Base**:
   - Es la condición que detiene la recursión.
   - Sin un caso base, la función entraría en un bucle infinito.
   - Ejemplo: En el cálculo del factorial de un número, el caso base es `factorial(0) = 1`.

2. **Caso Recursivo**:
   - Es la parte de la función donde se llama a sí misma, reduciendo el problema a un subproblema más pequeño.
   - Ejemplo: En el factorial, el caso recursivo es `factorial(n) = n * factorial(n - 1)`.

---

## **Ejemplo de Recursividad en Matemáticas**
El **factorial de un número** es un ejemplo clásico de recursividad:
- **Caso Base**: `factorial(0) = 1`
- **Caso Recursivo**: `factorial(n) = n * factorial(n - 1)`

---

## **Ventajas de la Recursividad**
1. **Simplificación de problemas**: Permite resolver problemas complejos dividiéndolos en subproblemas más pequeños.
2. **Código más legible**: En muchos casos, las soluciones recursivas son más fáciles de entender que sus equivalentes iterativas.
3. **Natural para ciertos problemas**: Es ideal para problemas con estructura recursiva, como recorrer árboles o resolver problemas de divide y vencerás.

---

## **Desventajas de la Recursividad**
1. **Consumo de memoria**: Cada llamada recursiva ocupa espacio en la pila de ejecución, lo que puede llevar a un desbordamiento de pila (stack overflow) si la recursión es muy profunda.
2. **Ineficiencia en algunos casos**: Algunos problemas recursivos pueden ser menos eficientes que sus soluciones iterativas debido a la sobrecarga de llamadas a funciones.

---

## **Aplicaciones de la Recursividad**
1. **Cálculo de factoriales y potencias**.
2. **Recorrido de estructuras de datos** (árboles, grafos, listas enlazadas).
3. **Algoritmos de ordenación** (QuickSort, MergeSort).
4. **Problemas de divide y vencerás** (búsqueda binaria, Torres de Hanói).

---

## **Referencias Bibliográficas**
1. **"Introduction to the Theory of Computation" by Michael Sipser**.
2. **"Structure and Interpretation of Computer Programs" (SICP) by Harold Abelson and Gerald Jay Sussman**.