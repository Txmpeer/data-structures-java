# Data Structures & Algorithms in Java

Implementación de estructuras de datos y algoritmos fundamentales desarrollados desde cero en Java.

---

## 📦 Estructura del proyecto

⚠️ Todos los archivos deben permanecer en la misma carpeta, ya que algunas estructuras comparten dependencias.

---

## 🧠 Estructuras implementadas

### 🌳 Árboles

- BinaryTree.java → implementación básica de árbol binario  
- BinaryTreeADT.java → interfaz del árbol  
- NodoArbol.java → nodo del árbol  
- NodoAVL.java → nodo para árbol AVL  
- ArbolAVL.java → árbol balanceado (AVL)  
- arbolLogN.java → implementación con complejidad log(n)

---

### 📊 Listas

- miLista.java → lista enlazada personalizada  
- Nodo.java → nodo base  

---

### 📚 Pilas y Colas

- PilaA.java → implementación de pila  
- PilaADT.java → interfaz de pila  
- ColaA.java → implementación de cola  
- ColaADT.java → interfaz de cola  

---

### ⚡ Heaps

- MinHeap.java → heap mínimo  

---

### 🎲 Skip Lists

- SkipList.java → implementación principal  
- Skiplist2.java → variante  
- NodoSkip.java → nodo  

---

### 🧪 Otros

- EDA.java / EDA1.java → pruebas y ejercicios  
- Ejercicios.java → ejercicios adicionales  
- ExceptionColeccionVacia.java → manejo de errores  

---

## ⚙️ Cómo ejecutar

1. Compilar:

```bash
javac *.java
```

2. Ejecutar pruebas:
```bash
java EDA

java EDA1
```

## 💻 Ejemplo de código

A continuación se muestra una implementación de una pila (stack) utilizando un arreglo:

```java
public void push(T elemento) {
    if (top == datos.length - 1) {
        throw new RuntimeException("La pila está llena");
    }
    datos[++top] = elemento;
}

public T pop() {
    if (isEmpty()) {
        throw new RuntimeException("La pila está vacía");
    }
    return datos[top--];
}
```

🎯 Qué demuestra este proyecto
Implementación desde cero de estructuras de datos
Uso de interfaces (ADT)
Manejo de memoria y estructuras dinámicas
Pensamiento algorítmico

👨‍💻 Autor

Julian Quiroz
ITAM – Finanzas y Ciencia de Datos