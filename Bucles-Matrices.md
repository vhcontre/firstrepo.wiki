### **Ejercicio 105**

**Enunciado:**  
Cargar una matriz de **5x5** desde teclado.

-   Calcular la **sumatoria** de los valores alojados en una de sus **diagonales**.
-   Calcular el **promedio** de los valores de la **otra diagonal**.
-   Mostrar los resultados en pantalla.

Solución en **Python**, con **docstrings**:

```python
def cargar_matriz(filas, columnas):
    """
    Carga una matriz de tamaño filas x columnas con valores ingresados por el usuario.

    Parámetros:
    filas (int): Número de filas de la matriz.
    columnas (int): Número de columnas de la matriz.

    Retorna:
    list: Matriz cargada con valores enteros.
    """
    matriz = []
    print("Ingrese los valores de la matriz:")
    for i in range(filas):
        fila = []
        for j in range(columnas):
            valor = int(input(f"Ingrese el valor para la posición [{i}][{j}]: "))
            fila.append(valor)
        matriz.append(fila)
    return matriz

def calcular_diagonales(matriz):
    """
    Calcula la suma de la diagonal principal y el promedio de la diagonal secundaria.

    Parámetros:
    matriz (list): Matriz cuadrada (NxN).

    Retorna:
    tuple: Suma de la diagonal principal y promedio de la diagonal secundaria.
    """
    n = len(matriz)
    suma_principal = sum(matriz[i][i] for i in range(n))
    suma_secundaria = sum(matriz[i][n - 1 - i] for i in range(n))
    promedio_secundaria = suma_secundaria / n
    return suma_principal, promedio_secundaria

def mostrar_resultados(suma_principal, promedio_secundaria):
    """
    Muestra en pantalla los resultados de la suma y el promedio calculado.

    Parámetros:
    suma_principal (int): Suma de la diagonal principal.
    promedio_secundaria (float): Promedio de la diagonal secundaria.
    """
    print(f"\nSuma de la diagonal principal: {suma_principal}")
    print(f"Promedio de la diagonal secundaria: {promedio_secundaria:.2f}")

# Programa principal
FILAS = 5
COLUMNAS = 5

matriz = cargar_matriz(FILAS, COLUMNAS)
suma, promedio = calcular_diagonales(matriz)
mostrar_resultados(suma, promedio)

```

----------

### **Explicación del código:**

1.  **Función `cargar_matriz`**
    
    -   Pide al usuario que ingrese los valores de la matriz de **5x5**.
    -   Los valores se almacenan en una lista de listas (matriz).
2.  **Función `calcular_diagonales`**
    
    -   Calcula la **suma** de la diagonal **principal**.
    -   Calcula la **suma** de la diagonal **secundaria** y luego su **promedio**.
3.  **Función `mostrar_resultados`**
    
    -   Imprime los resultados en pantalla con dos decimales en el promedio.

----------

### **Ejemplo de ejecución:**

```
Ingrese los valores de la matriz:
Ingrese el valor para la posición [0][0]: 1
Ingrese el valor para la posición [0][1]: 2
...
Ingrese el valor para la posición [4][4]: 25

Suma de la diagonal principal: 65
Promedio de la diagonal secundaria: 13.00

```

----
### **Ejercicio 106**

**Enunciado:**  
Realizar un programa que genere **3 vectores de 10 posiciones cada uno**.

1.  El **primer vector** debe contener los números del **1 al 10**.
2.  El **segundo vector** debe contener el **cuadrado** de cada número del primer vector.
3.  El **tercer vector** debe contener el **cubo** de cada número del primer vector.
4.  Mostrar los tres vectores en pantalla.

----------

Solución en **Python**, con **docstrings**:

```python
def generar_vectores(tamanio):
    """
    Genera tres vectores de tamaño dado:
    - Primer vector: Números del 1 al tamaño.
    - Segundo vector: Cuadrado de los números del primer vector.
    - Tercer vector: Cubo de los números del primer vector.

    Parámetros:
    tamaño (int): Cantidad de elementos de los vectores.

    Retorna:
    tuple: Tres listas representando los vectores generados.
    """
    vector1 = [i for i in range(1, tamanio + 1)]
    vector2 = [i ** 2 for i in vector1]
    vector3 = [i ** 3 for i in vector1]
    return vector1, vector2, vector3

def mostrar_vectores(vector1, vector2, vector3):
    """
    Muestra en pantalla los tres vectores generados.

    Parámetros:
    vector1 (list): Números del 1 al tamaño.
    vector2 (list): Cuadrado de los números del primer vector.
    vector3 (list): Cubo de los números del primer vector.
    """
    print("\nPrimer Vector (1 al 10):", vector1)
    print("Segundo Vector (Cuadrados):", vector2)
    print("Tercer Vector (Cubos):", vector3)

# Programa principal
TAMANIO_VECTOR = 10
v1, v2, v3 = generar_vectores(TAMANIO_VECTOR)
mostrar_vectores(v1, v2, v3)

```

----------

### **Explicación del código:**

1.  **Función `generar_vectores(tamaño)`**
    
    -   Genera tres listas:
        -   **Primer vector:** números del **1 al 10**.
        -   **Segundo vector:** cada número del primero **elevado al cuadrado**.
        -   **Tercer vector:** cada número del primero **elevado al cubo**.
    -   Retorna las tres listas.
2.  **Función `mostrar_vectores(vector1, vector2, vector3)`**
    
    -   Muestra los tres vectores en pantalla.

----------

### **Ejemplo de ejecución:**

```
Primer Vector (1 al 10): [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
Segundo Vector (Cuadrados): [1, 4, 9, 16, 25, 36, 49, 64, 81, 100]
Tercer Vector (Cubos): [1, 8, 27, 64, 125, 216, 343, 512, 729, 1000]

```

----------
### **Ejercicio 107**

**Enunciado:**  
Realizar un programa que, mediante un **menú de opciones**, permita trabajar con un **vector de 10 números reales**.  
Las opciones del menú son:

-   **A)** Cargar el vector.
-   **B)** Mostrar el vector ordenado.

⚠️ _El enunciado menciona "switch-case", pero en Python se usa `if-elif-else` o `match-case` (desde Python 3.10). En este caso usaré `if-elif-else`._

----------

Solución en **Python**, con **docstrings**:

```python
def cargar_vector(tamanio):
    """
    Permite al usuario ingresar un vector de números reales.

    Parámetros:
    tamaño (int): Cantidad de elementos del vector.

    Retorna:
    list: Vector cargado con los valores ingresados por el usuario.
    """
    vector = []
    print(f"Ingrese {tamaño} números reales:")
    for i in range(tamanio):
        valor = float(input(f"Ingrese el valor {i + 1}: "))
        vector.append(valor)
    return vector

def mostrar_vector_ordenado(vector):
    """
    Muestra el vector ordenado de menor a mayor.

    Parámetros:
    vector (list): Lista de números reales.
    """
    print("\nVector ordenado:", sorted(vector))

def menu():
    """
    Muestra un menú interactivo para cargar y mostrar un vector ordenado.
    """
    vector = []
    while True:
        print("\nMenú de Opciones:")
        print("A) Cargar el vector")
        print("B) Mostrar el vector ordenado")
        print("C) Salir")
        opcion = input("Elija una opción: ").upper()

        if opcion == "A":
            vector = cargar_vector(10)
        elif opcion == "B":
            if not vector:
                print("El vector está vacío. Cárguelo primero.")
            else:
                mostrar_vector_ordenado(vector)
        elif opcion == "C":
            print("Saliendo del programa...")
            break
        else:
            print("Opción inválida. Intente nuevamente.")

# Programa principal
menu()

```

----------

### **Explicación del código:**

1.  **Función `cargar_vector(tamanio)`**
    
    -   Permite al usuario ingresar **10 números reales** y los almacena en una lista.
2.  **Función `mostrar_vector_ordenado(vector)`**
    
    -   Muestra el vector **ordenado de menor a mayor**.
3.  **Función `menu()`**
    
    -   Muestra el **menú de opciones**.
    -   Si el usuario elige **"A"**, carga el vector.
    -   Si elige **"B"**, verifica si el vector tiene datos y lo muestra ordenado.
    -   Si elige **"C"**, **finaliza el programa**.
    -   Si elige una opción inválida, muestra un **mensaje de error** y vuelve al menú.

----------

### **Ejemplo de ejecución:**

```
Menú de Opciones:
A) Cargar el vector
B) Mostrar el vector ordenado
C) Salir
Elija una opción: A
Ingrese 10 números reales:
Ingrese el valor 1: 4.5
Ingrese el valor 2: 2.1
...
Ingrese el valor 10: 8.3

Menú de Opciones:
A) Cargar el vector
B) Mostrar el vector ordenado
C) Salir
Elija una opción: B

Vector ordenado: [2.1, 3.7, 4.5, 5.2, 6.0, 7.1, 7.5, 8.3, 9.0, 10.2]

```
-----
### **Ejercicio 108**

**Enunciado:**  
Hacer un programa que permita leer **20 números enteros** (positivos y negativos) distintos de **cero**. Luego:

1.  **Mostrar el vector** tal como fue ingresado.
2.  **Ordenar y mostrar los positivos** en **forma decreciente**.
3.  **Ordenar y mostrar los negativos** en **forma creciente**.

----------

Solución en **Python**, con **docstrings**:

```python
def cargar_vector(cantidad):
    """
    Permite al usuario ingresar una cantidad determinada de números enteros distintos de cero.

    Parámetros:
    cantidad (int): Cantidad de números a ingresar.

    Retorna:
    list: Lista con los números ingresados por el usuario.
    """
    vector = []
    print(f"Ingrese {cantidad} números enteros (positivos o negativos, distintos de cero):")
    for i in range(cantidad):
        while True:
            try:
                valor = int(input(f"Ingrese el número {i + 1}: "))
                if valor != 0:
                    vector.append(valor)
                    break
                else:
                    print("El número no puede ser cero. Intente nuevamente.")
            except ValueError:
                print("Entrada inválida. Debe ingresar un número entero.")
    return vector

def mostrar_vector(vector, mensaje):
    """
    Muestra en pantalla un vector con un mensaje descriptivo.

    Parámetros:
    vector (list): Lista de números enteros.
    mensaje (str): Mensaje descriptivo a mostrar antes del vector.
    """
    print(f"\n{mensaje}: {vector}")

def procesar_vector(vector):
    """
    Separa los números positivos y negativos de un vector, los ordena y los muestra.

    Parámetros:
    vector (list): Lista de números enteros.
    """
    positivos = sorted([num for num in vector if num > 0], reverse=True)
    negativos = sorted([num for num in vector if num < 0])

    mostrar_vector(vector, "Vector ingresado")
    mostrar_vector(positivos, "Positivos ordenados en forma decreciente")
    mostrar_vector(negativos, "Negativos ordenados en forma creciente")

# Programa principal
CANTIDAD_NUMEROS = 20
vector_numeros = cargar_vector(CANTIDAD_NUMEROS)
procesar_vector(vector_numeros)

```

----------

### **Explicación del código:**

1.  **Función `cargar_vector(cantidad)`**
    
    -   Pide al usuario **20 números enteros distintos de 0** y los almacena en una lista.
    -   Controla que la entrada sea **un número entero válido** y **distinto de cero**.
2.  **Función `mostrar_vector(vector, mensaje)`**
    
    -   Recibe un vector y un mensaje descriptivo, luego lo imprime.
3.  **Función `procesar_vector(vector)`**
    
    -   Separa los **positivos** y los **ordena en forma decreciente**.
    -   Separa los **negativos** y los **ordena en forma creciente**.
    -   Llama a `mostrar_vector()` para imprimir cada resultado.

----------

### **Ejemplo de ejecución:**

```
Ingrese 20 números enteros (positivos o negativos, distintos de cero):
Ingrese el número 1: 5
Ingrese el número 2: -3
...
Ingrese el número 20: -8

Vector ingresado: [5, -3, 12, -7, 6, -1, 9, -2, 4, -6, -9, 8, -5, 3, 10, -4, -8, 7, -10, 2]
Positivos ordenados en forma decreciente: [12, 10, 9, 8, 7, 6, 5, 4, 3, 2]
Negativos ordenados en forma creciente: [-10, -9, -8, -7, -6, -5, -4, -3, -2, -1]

```
-----

### **Ejercicio 109**

**Enunciado:**

1.  **Inicializar** en **cero** una matriz de **6 filas x 5 columnas**.
2.  Permitir la **carga de valores enteros** en una posición determinada, pidiendo:
    -   **Número de fila**
    -   **Número de columna**
    -   **Valor a ingresar**
3.  **Mostrar la matriz**:
    -   **Por filas**
    -   **Por columnas**

----------

Solución en **Python**, con **docstrings**:

```python
def inicializar_matriz(filas, columnas):
    """
    Crea una matriz de tamaño filas x columnas inicializada con ceros.

    Parámetros:
    filas (int): Número de filas de la matriz.
    columnas (int): Número de columnas de la matriz.

    Retorna:
    list: Matriz de ceros de tamaño filas x columnas.
    """
    return [[0] * columnas for _ in range(filas)]

def cargar_matriz(matriz):
    """
    Permite al usuario ingresar valores en posiciones específicas de la matriz.

    Parámetros:
    matriz (list): Matriz a modificar.
    """
    while True:
        print("\nIngrese la posición donde cargar un valor (-1 para terminar):")
        fila = int(input("Ingrese el número de fila (0-5): "))
        if fila == -1:
            break
        columna = int(input("Ingrese el número de columna (0-4): "))
        if 0 <= fila < len(matriz) and 0 <= columna < len(matriz[0]):
            valor = int(input("Ingrese el valor entero: "))
            matriz[fila][columna] = valor
        else:
            print("Posición inválida. Intente nuevamente.")

def mostrar_matriz_por_filas(matriz):
    """
    Muestra la matriz por filas.

    Parámetros:
    matriz (list): Matriz a mostrar.
    """
    print("\nMatriz mostrada por filas:")
    for fila in matriz:
        print(fila)

def mostrar_matriz_por_columnas(matriz):
    """
    Muestra la matriz por columnas.

    Parámetros:
    matriz (list): Matriz a mostrar.
    """
    print("\nMatriz mostrada por columnas:")
    columnas = len(matriz[0])
    for c in range(columnas):
        columna = [fila[c] for fila in matriz]
        print(f"Columna {c}: {columna}")

# Programa principal
FILAS = 6
COLUMNAS = 5

matriz = inicializar_matriz(FILAS, COLUMNAS)
cargar_matriz(matriz)
mostrar_matriz_por_filas(matriz)
mostrar_matriz_por_columnas(matriz)

```

----------

### **Explicación del código:**

1.  **Función `inicializar_matriz(filas, columnas)`**
    
    -   Crea una matriz de **6x5** llena de ceros.
2.  **Función `cargar_matriz(matriz)`**
    
    -   Permite al usuario ingresar valores en posiciones específicas de la matriz.
    -   Pide **fila, columna y valor**, asegurando que las posiciones sean **válidas**.
    -   Se puede salir de la carga ingresando **-1** en la fila.
3.  **Función `mostrar_matriz_por_filas(matriz)`**
    
    -   Imprime la matriz **fila por fila**.
4.  **Función `mostrar_matriz_por_columnas(matriz)`**
    
    -   Muestra los valores organizados **por columnas**.

----------

### **Ejemplo de ejecución:**

```
Ingrese la posición donde cargar un valor (-1 para terminar):
Ingrese el número de fila (0-5): 2
Ingrese el número de columna (0-4): 3
Ingrese el valor entero: 8

Ingrese la posición donde cargar un valor (-1 para terminar):
Ingrese el número de fila (0-5): -1

Matriz mostrada por filas:
[0, 0, 0, 0, 0]
[0, 0, 0, 0, 0]
[0, 0, 0, 8, 0]
[0, 0, 0, 0, 0]
[0, 0, 0, 0, 0]
[0, 0, 0, 0, 0]

Matriz mostrada por columnas:
Columna 0: [0, 0, 0, 0, 0, 0]
Columna 1: [0, 0, 0, 0, 0, 0]
Columna 2: [0, 0, 0, 0, 0, 0]
Columna 3: [0, 0, 8, 0, 0, 0]
Columna 4: [0, 0, 0, 0, 0, 0]

```

------
### **Ejercicio 110**

**Enunciado:**  
Cargar una matriz de **5x5** desde teclado y calcular:

1.  La **sumatoria** de los valores alojados en la **diagonal principal**.
2.  El **promedio** de los valores alojados en la **diagonal secundaria**.
3.  Mostrar los resultados en pantalla.

----------

Solución en **Python**, con **docstrings**:

```python
def cargar_matriz(filas, columnas):
    """
    Permite al usuario ingresar valores en una matriz de tamaño filas x columnas.

    Parámetros:
    filas (int): Número de filas de la matriz.
    columnas (int): Número de columnas de la matriz.

    Retorna:
    list: Matriz cargada con valores enteros ingresados por el usuario.
    """
    matriz = []
    print("Ingrese los valores de la matriz:")
    for i in range(filas):
        fila = []
        for j in range(columnas):
            valor = int(input(f"Ingrese el valor para la posición [{i}][{j}]: "))
            fila.append(valor)
        matriz.append(fila)
    return matriz

def calcular_diagonales(matriz):
    """
    Calcula la suma de la diagonal principal y el promedio de la diagonal secundaria.

    Parámetros:
    matriz (list): Matriz cuadrada (NxN).

    Retorna:
    tuple: Suma de la diagonal principal y promedio de la diagonal secundaria.
    """
    n = len(matriz)
    suma_principal = sum(matriz[i][i] for i in range(n))
    suma_secundaria = sum(matriz[i][n - 1 - i] for i in range(n))
    promedio_secundaria = suma_secundaria / n
    return suma_principal, promedio_secundaria

def mostrar_resultados(suma_principal, promedio_secundaria):
    """
    Muestra en pantalla los resultados de la suma y el promedio calculado.

    Parámetros:
    suma_principal (int): Suma de la diagonal principal.
    promedio_secundaria (float): Promedio de la diagonal secundaria.
    """
    print(f"\nSuma de la diagonal principal: {suma_principal}")
    print(f"Promedio de la diagonal secundaria: {promedio_secundaria:.2f}")

# Programa principal
FILAS = 5
COLUMNAS = 5

matriz = cargar_matriz(FILAS, COLUMNAS)
suma, promedio = calcular_diagonales(matriz)
mostrar_resultados(suma, promedio)

```

----------

### **Explicación del código:**

1.  **Función `cargar_matriz(filas, columnas)`**
    
    -   Permite al usuario ingresar **25 valores** para una **matriz de 5x5**.
2.  **Función `calcular_diagonales(matriz)`**
    
    -   **Suma** los valores de la **diagonal principal**.
    -   **Suma** los valores de la **diagonal secundaria** y calcula su **promedio**.
3.  **Función `mostrar_resultados(suma_principal, promedio_secundaria)`**
    
    -   Muestra la **sumatoria** de la diagonal principal.
    -   Muestra el **promedio** de la diagonal secundaria con **dos decimales**.

----------

### **Ejemplo de ejecución:**

```
Ingrese los valores de la matriz:
Ingrese el valor para la posición [0][0]: 1
Ingrese el valor para la posición [0][1]: 2
...
Ingrese el valor para la posición [4][4]: 25

Suma de la diagonal principal: 65
Promedio de la diagonal secundaria: 13.00

```
----
### **Ejercicio 111**

**Enunciado:**

1.  Cargar una matriz de **5x3** desde teclado.
2.  Obtener la **matriz transpuesta**.
3.  Mostrar la **matriz original** y la **transpuesta** en pantalla.

----------

Solución en **Python**, con **docstrings**:

```python
def cargar_matriz(filas, columnas):
    """
    Permite al usuario ingresar valores en una matriz de tamaño filas x columnas.

    Parámetros:
    filas (int): Número de filas de la matriz.
    columnas (int): Número de columnas de la matriz.

    Retorna:
    list: Matriz cargada con valores enteros ingresados por el usuario.
    """
    matriz = []
    print("Ingrese los valores de la matriz:")
    for i in range(filas):
        fila = []
        for j in range(columnas):
            valor = int(input(f"Ingrese el valor para la posición [{i}][{j}]: "))
            fila.append(valor)
        matriz.append(fila)
    return matriz

def calcular_transpuesta(matriz):
    """
    Calcula la transpuesta de una matriz.

    Parámetros:
    matriz (list): Matriz de tamaño MxN.

    Retorna:
    list: Matriz transpuesta de tamaño NxM.
    """
    filas = len(matriz)
    columnas = len(matriz[0])
    transpuesta = [[matriz[i][j] for i in range(filas)] for j in range(columnas)]
    return transpuesta

def mostrar_matriz(matriz, mensaje):
    """
    Muestra una matriz con un mensaje descriptivo.

    Parámetros:
    matriz (list): Matriz a mostrar.
    mensaje (str): Mensaje descriptivo antes de la matriz.
    """
    print(f"\n{mensaje}:")
    for fila in matriz:
        print(fila)

# Programa principal
FILAS = 5
COLUMNAS = 3

matriz = cargar_matriz(FILAS, COLUMNAS)
transpuesta = calcular_transpuesta(matriz)

mostrar_matriz(matriz, "Matriz original")
mostrar_matriz(transpuesta, "Matriz transpuesta")

```

----------

### **Explicación del código:**

1.  **Función `cargar_matriz(filas, columnas)`**
    
    -   Permite al usuario ingresar **15 valores** para una matriz de **5x3**.
2.  **Función `calcular_transpuesta(matriz)`**
    
    -   Intercambia filas y columnas, generando una **matriz transpuesta de 3x5**.
3.  **Función `mostrar_matriz(matriz, mensaje)`**
    
    -   Muestra la **matriz original** y la **transpuesta** en pantalla.

----------

### **Ejemplo de ejecución:**

#### **Entrada (Matriz 5x3)**

```
Ingrese el valor para la posición [0][0]: 1
Ingrese el valor para la posición [0][1]: 2
Ingrese el valor para la posición [0][2]: 3
Ingrese el valor para la posición [1][0]: 4
Ingrese el valor para la posición [1][1]: 5
Ingrese el valor para la posición [1][2]: 6
...
Ingrese el valor para la posición [4][2]: 15

```

#### **Salida**

```
Matriz original:
[1, 2, 3]
[4, 5, 6]
[7, 8, 9]
[10, 11, 12]
[13, 14, 15]

Matriz transpuesta:
[1, 4, 7, 10, 13]
[2, 5, 8, 11, 14]
[3, 6, 9, 12, 15]

```

----------

### **Ejercicio 112**

**Enunciado:**

1.  Cargar dos matrices de **3x3** desde teclado.
2.  Calcular el **producto de matrices** y almacenarlo en una **nueva matriz**.
3.  Mostrar las **matrices originales** y el **resultado** en pantalla.

----------

Solución en **Python**, con **docstrings**:

```python
def cargar_matriz(filas, columnas, nombre):
    """
    Permite al usuario ingresar valores en una matriz de tamaño filas x columnas.

    Parámetros:
    filas (int): Número de filas de la matriz.
    columnas (int): Número de columnas de la matriz.
    nombre (str): Nombre de la matriz para mostrar en pantalla.

    Retorna:
    list: Matriz cargada con valores enteros ingresados por el usuario.
    """
    matriz = []
    print(f"\nIngrese los valores de la matriz {nombre}:")
    for i in range(filas):
        fila = []
        for j in range(columnas):
            valor = int(input(f"Ingrese el valor para la posición [{i}][{j}]: "))
            fila.append(valor)
        matriz.append(fila)
    return matriz

def multiplicar_matrices(matriz_a, matriz_b):
    """
    Calcula el producto de dos matrices cuadradas de tamaño 3x3.

    Parámetros:
    matriz_a (list): Primera matriz de tamaño 3x3.
    matriz_b (list): Segunda matriz de tamaño 3x3.

    Retorna:
    list: Matriz resultante del producto de matriz_a y matriz_b.
    """
    resultado = [[0] * 3 for _ in range(3)]
    for i in range(3):
        for j in range(3):
            for k in range(3):
                resultado[i][j] += matriz_a[i][k] * matriz_b[k][j]
    return resultado

def mostrar_matriz(matriz, mensaje):
    """
    Muestra una matriz con un mensaje descriptivo.

    Parámetros:
    matriz (list): Matriz a mostrar.
    mensaje (str): Mensaje descriptivo antes de la matriz.
    """
    print(f"\n{mensaje}:")
    for fila in matriz:
        print(fila)

# Programa principal
FILAS = 3
COLUMNAS = 3

matriz_a = cargar_matriz(FILAS, COLUMNAS, "A")
matriz_b = cargar_matriz(FILAS, COLUMNAS, "B")
matriz_producto = multiplicar_matrices(matriz_a, matriz_b)

mostrar_matriz(matriz_a, "Matriz A")
mostrar_matriz(matriz_b, "Matriz B")
mostrar_matriz(matriz_producto, "Matriz Producto")

```

----------

### **Explicación del código:**

1.  **Función `cargar_matriz(filas, columnas, nombre)`**
    
    -   Pide al usuario ingresar los valores de **dos matrices de 3x3**.
2.  **Función `multiplicar_matrices(matriz_a, matriz_b)`**
    
    -   Calcula el **producto de matrices** siguiendo la regla: C[i][j]=∑k=02A[i][k]×B[k][j]C[i][j] = \sum_{k=0}^{2} A[i][k] \times B[k][j]
    -   Se usa un **triple bucle** para realizar la multiplicación.
3.  **Función `mostrar_matriz(matriz, mensaje)`**
    
    -   Muestra las matrices **A, B y el producto** en pantalla.

----------

### **Ejemplo de ejecución:**

#### **Entrada (Matrices 3x3)**

```
Ingrese los valores de la matriz A:
Ingrese el valor para la posición [0][0]: 1
Ingrese el valor para la posición [0][1]: 2
Ingrese el valor para la posición [0][2]: 3
Ingrese el valor para la posición [1][0]: 4
Ingrese el valor para la posición [1][1]: 5
Ingrese el valor para la posición [1][2]: 6
Ingrese el valor para la posición [2][0]: 7
Ingrese el valor para la posición [2][1]: 8
Ingrese el valor para la posición [2][2]: 9

Ingrese los valores de la matriz B:
Ingrese el valor para la posición [0][0]: 9
Ingrese el valor para la posición [0][1]: 8
Ingrese el valor para la posición [0][2]: 7
Ingrese el valor para la posición [1][0]: 6
Ingrese el valor para la posición [1][1]: 5
Ingrese el valor para la posición [1][2]: 4
Ingrese el valor para la posición [2][0]: 3
Ingrese el valor para la posición [2][1]: 2
Ingrese el valor para la posición [2][2]: 1

```

#### **Salida**

```
Matriz A:
[1, 2, 3]
[4, 5, 6]
[7, 8, 9]

Matriz B:
[9, 8, 7]
[6, 5, 4]
[3, 2, 1]

Matriz Producto:
[30, 24, 18]
[84, 69, 54]
[138, 114, 90]

```

----------
### **Ejercicio 113**

**Enunciado:**

1.  Cargar una matriz de **3x3** desde teclado (**MatOrigen**).
2.  Analizar cada valor de la matriz y generar una nueva **MatDestino**:
    -   **Si el valor es par**, se coloca un **1** en la misma posición.
    -   **Si el valor es impar**, se coloca un **0** en la misma posición.
3.  Mostrar la **MatOrigen** y la **MatDestino**.

----------

Solución en **Python**, con **docstrings**:

```python
def cargar_matriz(filas, columnas):
    """
    Permite al usuario ingresar valores en una matriz de tamaño filas x columnas.

    Parámetros:
    filas (int): Número de filas de la matriz.
    columnas (int): Número de columnas de la matriz.

    Retorna:
    list: Matriz cargada con valores enteros ingresados por el usuario.
    """
    matriz = []
    print("Ingrese los valores de la matriz:")
    for i in range(filas):
        fila = []
        for j in range(columnas):
            valor = int(input(f"Ingrese el valor para la posición [{i}][{j}]: "))
            fila.append(valor)
        matriz.append(fila)
    return matriz

def generar_matriz_destino(matriz):
    """
    Genera la matriz destino según la regla:
    - 1 si el número es par.
    - 0 si el número es impar.

    Parámetros:
    matriz (list): Matriz original.

    Retorna:
    list: Matriz destino con 1s y 0s.
    """
    return [[1 if matriz[i][j] % 2 == 0 else 0 for j in range(len(matriz[0]))] for i in range(len(matriz))]

def mostrar_matriz(matriz, mensaje):
    """
    Muestra una matriz con un mensaje descriptivo.

    Parámetros:
    matriz (list): Matriz a mostrar.
    mensaje (str): Mensaje descriptivo antes de la matriz.
    """
    print(f"\n{mensaje}:")
    for fila in matriz:
        print(fila)

# Programa principal
FILAS = 3
COLUMNAS = 3

matriz_origen = cargar_matriz(FILAS, COLUMNAS)
matriz_destino = generar_matriz_destino(matriz_origen)

mostrar_matriz(matriz_origen, "Matriz Origen")
mostrar_matriz(matriz_destino, "Matriz Destino")

```

----------

### **Explicación del código:**

1.  **Función `cargar_matriz(filas, columnas)`**
    
    -   Pide al usuario ingresar **9 valores** para una **matriz de 3x3**.
2.  **Función `generar_matriz_destino(matriz)`**
    
    -   Genera una nueva matriz con:
        -   **1** si el número es **par**.
        -   **0** si el número es **impar**.
3.  **Función `mostrar_matriz(matriz, mensaje)`**
    
    -   Imprime la **Matriz Origen** y la **Matriz Destino**.

----------

### **Ejemplo de ejecución:**

#### **Entrada (Matriz Origen 3x3)**

```
Ingrese el valor para la posición [0][0]: 1
Ingrese el valor para la posición [0][1]: 2
Ingrese el valor para la posición [0][2]: 3
Ingrese el valor para la posición [1][0]: 4
Ingrese el valor para la posición [1][1]: 5
Ingrese el valor para la posición [1][2]: 6
Ingrese el valor para la posición [2][0]: 7
Ingrese el valor para la posición [2][1]: 8
Ingrese el valor para la posición [2][2]: 9

```

#### **Salida**

```
Matriz Origen:
[1, 2, 3]
[4, 5, 6]
[7, 8, 9]

Matriz Destino:
[0, 1, 0]
[1, 0, 1]
[0, 1, 0]

```

----------
### **Ejercicio 114**

**Enunciado:**

1.  Cargar una matriz de **3x3** desde teclado (**MatOrigen**).
2.  Generar un **vector de 2 posiciones** (**VecDestino**):
    -   **Posición 0**: Suma de los números **impares** en la matriz.
    -   **Posición 1**: Suma de los números **pares** en la matriz.
3.  Mostrar la **MatOrigen** y el **VecDestino**.

----------

Solución en **Python**, con **docstrings**:

```python
def cargar_matriz(filas, columnas):
    """
    Permite al usuario ingresar valores en una matriz de tamaño filas x columnas.

    Parámetros:
    filas (int): Número de filas de la matriz.
    columnas (int): Número de columnas de la matriz.

    Retorna:
    list: Matriz cargada con valores enteros ingresados por el usuario.
    """
    matriz = []
    print("Ingrese los valores de la matriz:")
    for i in range(filas):
        fila = []
        for j in range(columnas):
            valor = int(input(f"Ingrese el valor para la posición [{i}][{j}]: "))
            fila.append(valor)
        matriz.append(fila)
    return matriz

def generar_vector_destino(matriz):
    """
    Calcula la suma de los números impares y la suma de los números pares de una matriz.

    Parámetros:
    matriz (list): Matriz de tamaño 3x3.

    Retorna:
    list: Vector con la suma de impares en la posición 0 y la suma de pares en la posición 1.
    """
    suma_impares = 0
    suma_pares = 0

    for fila in matriz:
        for num in fila:
            if num % 2 == 0:
                suma_pares += num
            else:
                suma_impares += num

    return [suma_impares, suma_pares]

def mostrar_matriz(matriz, mensaje):
    """
    Muestra una matriz con un mensaje descriptivo.

    Parámetros:
    matriz (list): Matriz a mostrar.
    mensaje (str): Mensaje descriptivo antes de la matriz.
    """
    print(f"\n{mensaje}:")
    for fila in matriz:
        print(fila)

def mostrar_vector(vector, mensaje):
    """
    Muestra un vector con un mensaje descriptivo.

    Parámetros:
    vector (list): Vector a mostrar.
    mensaje (str): Mensaje descriptivo antes del vector.
    """
    print(f"\n{mensaje}: {vector}")

# Programa principal
FILAS = 3
COLUMNAS = 3

matriz_origen = cargar_matriz(FILAS, COLUMNAS)
vector_destino = generar_vector_destino(matriz_origen)

mostrar_matriz(matriz_origen, "Matriz Origen")
mostrar_vector(vector_destino, "Vector Destino (Suma de impares, Suma de pares)")

```

----------

### **Explicación del código:**

1.  **Función `cargar_matriz(filas, columnas)`**
    
    -   Pide al usuario ingresar **9 valores** para una **matriz de 3x3**.
2.  **Función `generar_vector_destino(matriz)`**
    
    -   Calcula la **suma de impares** y la **suma de pares** en la matriz.
    -   Devuelve un **vector de 2 posiciones** con los resultados.
3.  **Funciones `mostrar_matriz` y `mostrar_vector`**
    
    -   Muestran la **Matriz Origen** y el **Vector Destino**.

----------

### **Ejemplo de ejecución:**

#### **Entrada (Matriz Origen 3x3)**

```
Ingrese el valor para la posición [0][0]: 1
Ingrese el valor para la posición [0][1]: 2
Ingrese el valor para la posición [0][2]: 3
Ingrese el valor para la posición [1][0]: 4
Ingrese el valor para la posición [1][1]: 5
Ingrese el valor para la posición [1][2]: 6
Ingrese el valor para la posición [2][0]: 7
Ingrese el valor para la posición [2][1]: 8
Ingrese el valor para la posición [2][2]: 9

```

#### **Salida**

```
Matriz Origen:
[1, 2, 3]
[4, 5, 6]
[7, 8, 9]

Vector Destino (Suma de impares, Suma de pares): [25, 20]

```

_(Suma de impares: 1+3+5+7+9 = 25, Suma de pares: 2+4+6+8 = 20)_

----------
### **Ejercicio 115**

**Enunciado:**

1.  Cargar la **edad de 100 alumnos** en un vector, ingresando los datos **correlativamente** por su número de **legajo** (_el índice del vector coincide con el legajo_).
2.  **Calcular la edad promedio**.
3.  **Mostrar los números de legajo** de los alumnos cuya **edad supere el promedio**.

----------

Solución en **Python**, con **docstrings**:

```python
def cargar_edades(cantidad):
    """
    Permite al usuario ingresar las edades de los alumnos, posicionadas por su número de legajo.

    Parámetros:
    cantidad (int): Número total de alumnos.

    Retorna:
    list: Vector con las edades de los alumnos.
    """
    edades = []
    print(f"Ingrese las edades de {cantidad} alumnos:")
    for i in range(cantidad):
        edad = int(input(f"Ingrese la edad del alumno con legajo {i + 1}: "))
        edades.append(edad)
    return edades

def calcular_promedio(edades):
    """
    Calcula la edad promedio de los alumnos.

    Parámetros:
    edades (list): Lista con las edades de los alumnos.

    Retorna:
    float: Edad promedio.
    """
    return sum(edades) / len(edades)

def obtener_legajos_superiores(edades, promedio):
    """
    Obtiene los legajos de los alumnos cuya edad supera el promedio.

    Parámetros:
    edades (list): Lista con las edades de los alumnos.
    promedio (float): Edad promedio.

    Retorna:
    list: Lista con los números de legajo de los alumnos cuya edad supera el promedio.
    """
    return [i + 1 for i in range(len(edades)) if edades[i] > promedio]

def mostrar_resultados(promedio, legajos_superiores):
    """
    Muestra la edad promedio y los números de legajo de los alumnos con edad superior al promedio.

    Parámetros:
    promedio (float): Edad promedio.
    legajos_superiores (list): Lista con los números de legajo de los alumnos cuya edad supera el promedio.
    """
    print(f"\nEdad promedio: {promedio:.2f}")
    if legajos_superiores:
        print("Alumnos cuya edad supera el promedio:", legajos_superiores)
    else:
        print("Ningún alumno supera la edad promedio.")

# Programa principal
CANTIDAD_ALUMNOS = 100

edades_alumnos = cargar_edades(CANTIDAD_ALUMNOS)
promedio_edades = calcular_promedio(edades_alumnos)
legajos_superiores = obtener_legajos_superiores(edades_alumnos, promedio_edades)

mostrar_resultados(promedio_edades, legajos_superiores)

```

----------

### **Explicación del código:**

1.  **Función `cargar_edades(cantidad)`**
    
    -   Permite al usuario ingresar **100 edades**, donde cada índice representa el **número de legajo** del alumno.
2.  **Función `calcular_promedio(edades)`**
    
    -   Calcula la **edad promedio** de los alumnos.
3.  **Función `obtener_legajos_superiores(edades, promedio)`**
    
    -   Genera una lista con los **números de legajo** de los alumnos cuya edad **supera el promedio**.
4.  **Función `mostrar_resultados(promedio, legajos_superiores)`**
    
    -   Muestra el **promedio de edad**.
    -   Muestra los **números de legajo** de los alumnos cuya edad es **mayor al promedio**.

----------

### **Ejemplo de ejecución:**

#### **Entrada**

```
Ingrese la edad del alumno con legajo 1: 18
Ingrese la edad del alumno con legajo 2: 20
Ingrese la edad del alumno con legajo 3: 22
...
Ingrese la edad del alumno con legajo 100: 25

```

#### **Salida**

```
Edad promedio: 21.45
Alumnos cuya edad supera el promedio: [3, 7, 15, 21, 50, 85, 100]

```

----------
### **Ejercicio 116**

**Enunciado:**  
Basado en el ejercicio anterior (**Ejercicio 115**), ahora se debe:

1.  **Ingresar las edades en forma aleatoria**:
    -   Se solicita el **número de legajo** (de 1 a 100).
    -   Se posiciona en el **índice correspondiente** y se ingresa la **edad**.
2.  **Calcular el porcentaje** de alumnos que tienen más de **18 años**.

----------

Solución en **Python**, con **docstrings**:

```python
def cargar_edades_aleatorio(cantidad):
    """
    Permite al usuario ingresar las edades de los alumnos en forma aleatoria,
    solicitando el número de legajo antes de ingresar la edad.

    Parámetros:
    cantidad (int): Número total de alumnos.

    Retorna:
    list: Vector con las edades de los alumnos (0 si no se ingresó un valor para ese legajo).
    """
    edades = [0] * cantidad  # Inicializamos con 0 (sin datos)
    
    print("Ingrese las edades en forma aleatoria (legajo entre 1 y 100, -1 para finalizar):")
    while True:
        legajo = int(input("Ingrese número de legajo (1-100): "))
        if legajo == -1:
            break
        if 1 <= legajo <= cantidad:
            edad = int(input(f"Ingrese la edad del alumno con legajo {legajo}: "))
            edades[legajo - 1] = edad  # Almacenamos en el índice correcto
        else:
            print("Número de legajo inválido. Intente nuevamente.")
    
    return edades

def calcular_porcentaje_mayores(edades, edad_limite):
    """
    Calcula el porcentaje de alumnos que tienen más de edad_limite años.

    Parámetros:
    edades (list): Lista con las edades de los alumnos.
    edad_limite (int): Edad mínima a considerar.

    Retorna:
    float: Porcentaje de alumnos que superan la edad límite.
    """
    total_ingresados = sum(1 for edad in edades if edad > 0)
    mayores_edad = sum(1 for edad in edades if edad > edad_limite)
    
    if total_ingresados == 0:
        return 0  # Evitamos división por cero si no se ingresaron edades
    
    return (mayores_edad / total_ingresados) * 100

def mostrar_resultados(edades, porcentaje):
    """
    Muestra las edades ingresadas y el porcentaje de alumnos mayores de 18 años.

    Parámetros:
    edades (list): Lista con las edades de los alumnos.
    porcentaje (float): Porcentaje de alumnos mayores de 18 años.
    """
    print("\nEdades ingresadas por legajo:")
    for i, edad in enumerate(edades):
        if edad > 0:
            print(f"Legajo {i + 1}: {edad} años")
    
    print(f"\nPorcentaje de alumnos mayores de 18 años: {porcentaje:.2f}%")

# Programa principal
CANTIDAD_ALUMNOS = 100
EDAD_LIMITE = 18

edades_alumnos = cargar_edades_aleatorio(CANTIDAD_ALUMNOS)
porcentaje_mayores = calcular_porcentaje_mayores(edades_alumnos, EDAD_LIMITE)

mostrar_resultados(edades_alumnos, porcentaje_mayores)

```

----------

### **Explicación del código:**

1.  **Función `cargar_edades_aleatorio(cantidad)`**
    
    -   Pide **número de legajo** y luego la **edad**, permitiendo el ingreso en **cualquier orden**.
    -   Se almacena la edad en la **posición correcta** del vector.
    -   Se puede terminar el ingreso con **"-1"**.
2.  **Función `calcular_porcentaje_mayores(edades, edad_limite)`**
    
    -   Cuenta cuántos alumnos tienen **más de 18 años**.
    -   Calcula el **porcentaje sobre los legajos con edad ingresada**.
3.  **Función `mostrar_resultados(edades, porcentaje)`**
    
    -   Muestra las **edades ingresadas**.
    -   Imprime el **porcentaje de alumnos mayores de 18 años**.

----------

### **Ejemplo de ejecución:**

#### **Entrada**

```
Ingrese número de legajo (1-100): 5
Ingrese la edad del alumno con legajo 5: 17
Ingrese número de legajo (1-100): 20
Ingrese la edad del alumno con legajo 20: 22
Ingrese número de legajo (1-100): 50
Ingrese la edad del alumno con legajo 50: 19
Ingrese número de legajo (1-100): 10
Ingrese la edad del alumno con legajo 10: 16
Ingrese número de legajo (1-100): -1

```

#### **Salida**

```
Edades ingresadas por legajo:
Legajo 5: 17 años
Legajo 10: 16 años
Legajo 20: 22 años
Legajo 50: 19 años

Porcentaje de alumnos mayores de 18 años: 50.00%

```

_(De 4 alumnos ingresados, 2 tienen más de 18 años → 50%)_

----------
### **Ejercicio 117**

**Enunciado:**

1.  Cargar **15 palabras** en una **matriz** (máximo **20 letras por palabra**).
2.  Ingresar una **letra** y buscar la **primera coincidencia** en cada palabra.
3.  Desde la coincidencia en adelante, mostrar la parte de la palabra restante.
4.  Si la letra no está en la palabra, se muestra la palabra completa.

----------

Solución en **Python**, con **docstrings**:

```python
def cargar_palabras(cantidad, max_largo):
    """
    Permite al usuario ingresar una lista de palabras con un límite de caracteres.

    Parámetros:
    cantidad (int): Número total de palabras a ingresar.
    max_largo (int): Máximo de caracteres por palabra.

    Retorna:
    list: Lista con las palabras ingresadas.
    """
    palabras = []
    print(f"Ingrese {cantidad} palabras (máximo {max_largo} letras por palabra):")
    for i in range(cantidad):
        while True:
            palabra = input(f"Ingrese la palabra {i + 1}: ").strip()
            if len(palabra) > max_largo:
                print(f"La palabra no puede tener más de {max_largo} letras. Intente nuevamente.")
            else:
                palabras.append(palabra)
                break
    return palabras

def buscar_letra_en_palabras(palabras, letra):
    """
    Busca la primera aparición de la letra en cada palabra y muestra la palabra desde esa posición.

    Parámetros:
    palabras (list): Lista de palabras ingresadas.
    letra (str): Letra a buscar en cada palabra.

    Retorna:
    list: Lista con las palabras modificadas según la posición de la letra encontrada.
    """
    palabras_modificadas = []
    for palabra in palabras:
        pos = palabra.find(letra)
        if pos != -1:
            palabras_modificadas.append(palabra[pos:])  # Desde la primera aparición en adelante
        else:
            palabras_modificadas.append(palabra)  # Si no está la letra, se muestra completa
    return palabras_modificadas

def mostrar_resultados(palabras_originales, palabras_modificadas):
    """
    Muestra la comparación entre las palabras originales y las palabras modificadas.

    Parámetros:
    palabras_originales (list): Lista con las palabras originales.
    palabras_modificadas (list): Lista con las palabras modificadas según la búsqueda de la letra.
    """
    print("\nResultados:")
    for original, modificado in zip(palabras_originales, palabras_modificadas):
        print(f"Palabra original: {original} → Resultado: {modificado}")

# Programa principal
CANTIDAD_PALABRAS = 15
MAX_LETRAS = 20

palabras = cargar_palabras(CANTIDAD_PALABRAS, MAX_LETRAS)
letra_buscada = input("\nIngrese una letra para buscar en las palabras: ").strip()[0]  # Tomamos solo la primera letra

palabras_modificadas = buscar_letra_en_palabras(palabras, letra_buscada)
mostrar_resultados(palabras, palabras_modificadas)

```

----------

### **Explicación del código:**

1.  **Función `cargar_palabras(cantidad, max_largo)`**
    
    -   Pide al usuario ingresar **15 palabras**, validando que no superen **20 caracteres**.
2.  **Función `buscar_letra_en_palabras(palabras, letra)`**
    
    -   Busca la **primera ocurrencia** de la letra en cada palabra.
    -   Si la encuentra, muestra la **parte de la palabra desde la coincidencia**.
    -   Si no está en la palabra, muestra la palabra **completa**.
3.  **Función `mostrar_resultados(palabras_originales, palabras_modificadas)`**
    
    -   Compara las **palabras originales** con las **palabras resultantes** y las muestra en pantalla.

----------

### **Ejemplo de ejecución:**

#### **Entrada**

```
Ingrese 15 palabras (máximo 20 letras por palabra):
Ingrese la palabra 1: Holanda
Ingrese la palabra 2: Chau
Ingrese la palabra 3: Andrea
...
Ingrese una letra para buscar en las palabras: a

```

#### **Salida**

```
Resultados:
Palabra original: Holanda → Resultado: anda
Palabra original: Chau → Resultado: au
Palabra original: Andrea → Resultado: Andrea

```

_(Si la letra está en la palabra, se muestra desde esa posición en adelante. Si no, se muestra completa.)_

----------
### **Ejercicio 118**

**Enunciado:**  
Para **regular la temperatura y la humedad de un ambiente climatizado**, se registran **hora por hora** los siguientes datos:

-   **Día** (1 a 30)
-   **Hora** (0 a 23)
-   **Temperatura** (matriz de 24x30)
-   **Humedad** (matriz de 24x30)

El programa debe mostrar:

1.  **Día por día**, la **temperatura máxima registrada** y la **hora en que ocurrió**.
2.  **Promedio de temperatura y humedad** de todo el mes.
3.  **Cantidad de días** en los que la **temperatura media estuvo fuera** del rango **21-23°C**.

----------

Solución en **Python**, con **docstrings**:

```python
def cargar_datos(dias, horas):
    """
    Permite al usuario ingresar la temperatura y la humedad registradas por hora y día.

    Parámetros:
    dias (int): Número total de días.
    horas (int): Número total de horas por día.

    Retorna:
    tuple: Dos matrices (temperatura y humedad) de tamaño 24x30 con los valores ingresados.
    """
    temperatura = [[0] * dias for _ in range(horas)]
    humedad = [[0] * dias for _ in range(horas)]

    print("Ingrese los datos de temperatura y humedad por día y hora:")
    for dia in range(dias):
        for hora in range(horas):
            temp = float(input(f"Temperatura del día {dia + 1}, hora {hora}: "))
            hum = float(input(f"Humedad del día {dia + 1}, hora {hora}: "))
            temperatura[hora][dia] = temp
            humedad[hora][dia] = hum
    
    return temperatura, humedad

def obtener_temperatura_maxima(temperatura, dias, horas):
    """
    Obtiene la temperatura máxima registrada por día y la hora en que ocurrió.

    Parámetros:
    temperatura (list): Matriz de temperatura.
    dias (int): Número total de días.
    horas (int): Número total de horas por día.

    Retorna:
    list: Lista con tuplas (día, temperatura máxima, hora de ocurrencia).
    """
    max_temp_por_dia = []
    for dia in range(dias):
        max_temp = max(temperatura[hora][dia] for hora in range(horas))
        hora_max = next(h for h in range(horas) if temperatura[h][dia] == max_temp)
        max_temp_por_dia.append((dia + 1, max_temp, hora_max))
    
    return max_temp_por_dia

def calcular_promedios(temperatura, humedad):
    """
    Calcula los promedios de temperatura y humedad del mes.

    Parámetros:
    temperatura (list): Matriz de temperatura.
    humedad (list): Matriz de humedad.

    Retorna:
    tuple: Promedio de temperatura y promedio de humedad.
    """
    total_temp = sum(sum(fila) for fila in temperatura)
    total_hum = sum(sum(fila) for fila in humedad)
    cantidad_datos = len(temperatura) * len(temperatura[0])

    return total_temp / cantidad_datos, total_hum / cantidad_datos

def contar_dias_fuera_rango(temperatura, dias, horas, min_temp, max_temp):
    """
    Cuenta cuántos días la temperatura media estuvo fuera del rango especificado.

    Parámetros:
    temperatura (list): Matriz de temperatura.
    dias (int): Número total de días.
    horas (int): Número total de horas por día.
    min_temp (float): Límite inferior del rango aceptable.
    max_temp (float): Límite superior del rango aceptable.

    Retorna:
    int: Número de días con temperatura media fuera del rango.
    """
    dias_fuera = 0
    for dia in range(dias):
        temp_promedio = sum(temperatura[hora][dia] for hora in range(horas)) / horas
        if temp_promedio < min_temp or temp_promedio > max_temp:
            dias_fuera += 1
    return dias_fuera

def mostrar_resultados(max_temps, promedio_temp, promedio_hum, dias_fuera):
    """
    Muestra los resultados obtenidos.

    Parámetros:
    max_temps (list): Lista con la temperatura máxima de cada día y la hora en que ocurrió.
    promedio_temp (float): Promedio mensual de temperatura.
    promedio_hum (float): Promedio mensual de humedad.
    dias_fuera (int): Número de días con temperatura media fuera del rango permitido.
    """
    print("\nTemperatura máxima por día:")
    for dia, temp, hora in max_temps:
        print(f"Día {dia}: {temp:.2f}°C a las {hora}:00 horas")

    print(f"\nPromedio mensual de temperatura: {promedio_temp:.2f}°C")
    print(f"Promedio mensual de humedad: {promedio_hum:.2f}%")
    print(f"\nDías con temperatura media fuera del rango 21-23°C: {dias_fuera}")

# Programa principal
DIAS = 30
HORAS = 24
TEMP_MIN = 21
TEMP_MAX = 23

temperatura, humedad = cargar_datos(DIAS, HORAS)
max_temps = obtener_temperatura_maxima(temperatura, DIAS, HORAS)
promedio_temp, promedio_hum = calcular_promedios(temperatura, humedad)
dias_fuera = contar_dias_fuera_rango(temperatura, DIAS, HORAS, TEMP_MIN, TEMP_MAX)

mostrar_resultados(max_temps, promedio_temp, promedio_hum, dias_fuera)

```

----------

### **Explicación del código:**

1.  **Función `cargar_datos(dias, horas)`**
    
    -   Permite al usuario ingresar **temperatura y humedad** para cada **día y hora**.
    -   Se almacenan en **dos matrices de 24x30**.
2.  **Función `obtener_temperatura_maxima(temperatura, dias, horas)`**
    
    -   Busca la **temperatura máxima** de cada día.
    -   Guarda el **día, la temperatura y la hora en que ocurrió**.
3.  **Función `calcular_promedios(temperatura, humedad)`**
    
    -   Calcula los **promedios mensuales** de **temperatura y humedad**.
4.  **Función `contar_dias_fuera_rango(temperatura, dias, horas, min_temp, max_temp)`**
    
    -   Cuenta los **días en que la temperatura media estuvo fuera** del rango **21-23°C**.
5.  **Función `mostrar_resultados(max_temps, promedio_temp, promedio_hum, dias_fuera)`**
    
    -   Muestra los **resultados** en pantalla.

----------

### **Ejemplo de ejecución:**

```
Temperatura máxima por día:
Día 1: 27.50°C a las 14:00 horas
Día 2: 26.20°C a las 13:00 horas
...
Día 30: 28.10°C a las 16:00 horas

Promedio mensual de temperatura: 22.85°C
Promedio mensual de humedad: 55.40%

Días con temperatura media fuera del rango 21-23°C: 10

```

_(Ejemplo con datos hipotéticos. El usuario ingresa valores reales en la ejecución.)_

----------
### **Ejercicio 119**

**Enunciado:**  
Escribir un programa que:

1.  **Pida una contraseña** al usuario.
2.  **Permita hasta tres intentos** para ingresarla correctamente.
3.  Si el usuario acierta, muestra **"Enhorabuena!"** y finaliza.
4.  Si el usuario falla tres veces, muestra **"Lo siento, contraseña equivocada"** y finaliza.

----------

Solución en **Python**, con **docstrings**:

```python
def verificar_contraseña(contraseña_correcta, intentos_max):
    """
    Permite al usuario ingresar una contraseña y verifica si es correcta.
    Se tienen hasta intentos_max intentos antes de bloquear el acceso.

    Parámetros:
    contraseña_correcta (str): La contraseña establecida como correcta.
    intentos_max (int): Número máximo de intentos permitidos.

    Retorna:
    None
    """
    intentos = 0

    while intentos < intentos_max:
        contraseña_ingresada = input("Ingrese la contraseña: ")
        
        if contraseña_ingresada == contraseña_correcta:
            print("Enhorabuena!")
            return  # Termina la función si la contraseña es correcta
        
        intentos += 1
        print(f"Contraseña incorrecta. Intentos restantes: {intentos_max - intentos}")

    print("Lo siento, contraseña equivocada.")

# Programa principal
CONTRASEÑA = "secreta123"  # Puedes cambiarla por otra contraseña
INTENTOS_MAXIMOS = 3

verificar_contraseña(CONTRASEÑA, INTENTOS_MAXIMOS)

```

----------

### **Explicación del código:**

1.  **Función `verificar_contraseña(contraseña_correcta, intentos_max)`**
    -   Pide al usuario ingresar una **contraseña**.
    -   Si es correcta, muestra **"Enhorabuena!"** y termina.
    -   Si es incorrecta, resta un **intento** y muestra los intentos restantes.
    -   Si el usuario falla **3 veces**, muestra **"Lo siento, contraseña equivocada."**.

----------

### **Ejemplo de ejecución:**

#### **Caso 1: Contraseña correcta en el primer intento**

```
Ingrese la contraseña: secreta123
Enhorabuena!

```

#### **Caso 2: Contraseña incorrecta, pero acertada en el tercer intento**

```
Ingrese la contraseña: abc
Contraseña incorrecta. Intentos restantes: 2

Ingrese la contraseña: xyz
Contraseña incorrecta. Intentos restantes: 1

Ingrese la contraseña: secreta123
Enhorabuena!

```

#### **Caso 3: Tres intentos fallidos**

```
Ingrese la contraseña: 123
Contraseña incorrecta. Intentos restantes: 2

Ingrese la contraseña: 456
Contraseña incorrecta. Intentos restantes: 1

Ingrese la contraseña: 789
Lo siento, contraseña equivocada.

```

----------
### **Ejercicio 120**

**Enunciado:**  
Dada una **matriz de 3x3** con valores ingresados desde teclado, el programa debe permitir al usuario seleccionar opciones mediante un **menú**:

1.  **Elegir fila o columna**.
2.  **Elegir operación matemática**:
    -   **1) Suma**
    -   **2) Resta**
3.  Mostrar el **resultado** de la operación.

----------

Solución en **Python**, con **docstrings**:

```python
def cargar_matriz(filas, columnas):
    """
    Permite al usuario ingresar valores en una matriz de tamaño filas x columnas.

    Parámetros:
    filas (int): Número de filas de la matriz.
    columnas (int): Número de columnas de la matriz.

    Retorna:
    list: Matriz cargada con valores enteros ingresados por el usuario.
    """
    matriz = []
    print("Ingrese los valores de la matriz:")
    for i in range(filas):
        fila = []
        for j in range(columnas):
            valor = int(input(f"Ingrese el valor para la posición [{i}][{j}]: "))
            fila.append(valor)
        matriz.append(fila)
    return matriz

def operar_fila(matriz, fila, operacion):
    """
    Realiza la operación (suma o resta) en una fila de la matriz.

    Parámetros:
    matriz (list): Matriz de tamaño 3x3.
    fila (int): Índice de la fila a operar.
    operacion (int): 1 para suma, 2 para resta.

    Retorna:
    int: Resultado de la operación en la fila.
    """
    valores = matriz[fila]
    return sum(valores) if operacion == 1 else valores[0] - sum(valores[1:])

def operar_columna(matriz, columna, operacion):
    """
    Realiza la operación (suma o resta) en una columna de la matriz.

    Parámetros:
    matriz (list): Matriz de tamaño 3x3.
    columna (int): Índice de la columna a operar.
    operacion (int): 1 para suma, 2 para resta.

    Retorna:
    int: Resultado de la operación en la columna.
    """
    valores = [matriz[i][columna] for i in range(len(matriz))]
    return sum(valores) if operacion == 1 else valores[0] - sum(valores[1:])

def menu(matriz):
    """
    Muestra el menú interactivo para operar sobre filas o columnas de la matriz.

    Parámetros:
    matriz (list): Matriz de tamaño 3x3.
    """
    while True:
        print("\nMenú de Opciones:")
        print("1) Operar sobre una FILA")
        print("2) Operar sobre una COLUMNA")
        print("3) Salir")
        opcion = input("Elija una opción: ")

        if opcion == "1":
            fila = int(input("Ingrese el número de fila (0-2): "))
            if 0 <= fila < 3:
                operacion = int(input("Elija operación: 1) Suma  2) Resta: "))
                if operacion in [1, 2]:
                    resultado = operar_fila(matriz, fila, operacion)
                    print(f"\nResultado: {resultado}")
                else:
                    print("Operación inválida.")
            else:
                print("Fila fuera de rango.")

        elif opcion == "2":
            columna = int(input("Ingrese el número de columna (0-2): "))
            if 0 <= columna < 3:
                operacion = int(input("Elija operación: 1) Suma  2) Resta: "))
                if operacion in [1, 2]:
                    resultado = operar_columna(matriz, columna, operacion)
                    print(f"\nResultado: {resultado}")
                else:
                    print("Operación inválida.")
            else:
                print("Columna fuera de rango.")

        elif opcion == "3":
            print("Saliendo del programa...")
            break
        else:
            print("Opción inválida. Intente nuevamente.")

# Programa principal
FILAS = 3
COLUMNAS = 3

matriz = cargar_matriz(FILAS, COLUMNAS)
menu(matriz)

```

----------

### **Explicación del código:**

1.  **Función `cargar_matriz(filas, columnas)`**
    
    -   Permite ingresar una **matriz de 3x3** con valores ingresados por el usuario.
2.  **Funciones `operar_fila(matriz, fila, operacion)` y `operar_columna(matriz, columna, operacion)`**
    
    -   Permiten realizar la **suma o resta** sobre una **fila o columna específica**.
    -   **Suma:** Se suman todos los valores de la fila o columna.
    -   **Resta:** Se toma el **primer número** y se **restan** los demás.
3.  **Función `menu(matriz)`**
    
    -   Muestra un **menú interactivo** para que el usuario elija operar sobre una **fila o columna**.
    -   Permite **salir** con la opción `3`.

----------

### **Ejemplo de ejecución:**

#### **Entrada**

```
Ingrese el valor para la posición [0][0]: 1
Ingrese el valor para la posición [0][1]: 1
Ingrese el valor para la posición [0][2]: 3
Ingrese el valor para la posición [1][0]: 2
Ingrese el valor para la posición [1][1]: 3
Ingrese el valor para la posición [1][2]: 2
Ingrese el valor para la posición [2][0]: 3
Ingrese el valor para la posición [2][1]: 5
Ingrese el valor para la posición [2][2]: 1

```

#### **Menú interactivo**

```
Menú de Opciones:
1) Operar sobre una FILA
2) Operar sobre una COLUMNA
3) Salir
Elija una opción: 1

Ingrese el número de fila (0-2): 2
Elija operación: 1) Suma  2) Resta: 1

Resultado: 9

Menú de Opciones:
1) Operar sobre una FILA
2) Operar sobre una COLUMNA
3) Salir
Elija una opción: 2

Ingrese el número de columna (0-2): 0
Elija operación: 2) Resta

Resultado: -4

```

_(Si el usuario ingresa valores incorrectos, el programa le pedirá que intente nuevamente.)_

----------

### **Ejercicio 121**

**Enunciado:**

1.  Desarrollar una **matriz de 3x3** con números enteros ingresados por el usuario.
2.  Solicitar al usuario que **ingrese un número de fila**.
3.  **Obtener y mostrar el número mayor** de esa fila.

----------

Solución en **Python**, con **docstrings**:

```python
def cargar_matriz(filas, columnas):
    """
    Permite al usuario ingresar valores en una matriz de tamaño filas x columnas.

    Parámetros:
    filas (int): Número de filas de la matriz.
    columnas (int): Número de columnas de la matriz.

    Retorna:
    list: Matriz cargada con valores enteros ingresados por el usuario.
    """
    matriz = []
    print("Ingrese los valores de la matriz:")
    for i in range(filas):
        fila = []
        for j in range(columnas):
            valor = int(input(f"Ingrese el valor para la posición [{i}][{j}]: "))
            fila.append(valor)
        matriz.append(fila)
    return matriz

def obtener_mayor_fila(matriz, fila):
    """
    Obtiene el número mayor de una fila específica de la matriz.

    Parámetros:
    matriz (list): Matriz de tamaño 3x3.
    fila (int): Índice de la fila a evaluar.

    Retorna:
    int: Valor máximo en la fila seleccionada.
    """
    return max(matriz[fila])

def mostrar_matriz(matriz):
    """
    Muestra la matriz en pantalla.

    Parámetros:
    matriz (list): Matriz a mostrar.
    """
    print("\nMatriz ingresada:")
    for fila in matriz:
        print(fila)

# Programa principal
FILAS = 3
COLUMNAS = 3

matriz = cargar_matriz(FILAS, COLUMNAS)
mostrar_matriz(matriz)

while True:
    fila_seleccionada = int(input("\nIngrese el número de fila (0-2) para encontrar el mayor: "))
    if 0 <= fila_seleccionada < FILAS:
        mayor = obtener_mayor_fila(matriz, fila_seleccionada)
        print(f"\nEl número mayor en la fila {fila_seleccionada} es: {mayor}")
        break
    else:
        print("Fila fuera de rango. Intente nuevamente.")

```

----------

### **Explicación del código:**

1.  **Función `cargar_matriz(filas, columnas)`**
    
    -   Permite al usuario ingresar valores en una **matriz de 3x3**.
2.  **Función `obtener_mayor_fila(matriz, fila)`**
    
    -   Obtiene el **número mayor** dentro de la fila ingresada.
3.  **Función `mostrar_matriz(matriz)`**
    
    -   Muestra la **matriz completa** para referencia del usuario.
4.  **Lógica del programa principal**
    
    -   Permite al usuario **seleccionar una fila** y encuentra el **mayor número** en esa fila.
    -   Si el usuario ingresa un número **fuera del rango (0-2)**, se le pedirá que lo **intente nuevamente**.

----------

### **Ejemplo de ejecución:**

#### **Entrada**

```
Ingrese el valor para la posición [0][0]: 3
Ingrese el valor para la posición [0][1]: 7
Ingrese el valor para la posición [0][2]: 5
Ingrese el valor para la posición [1][0]: 2
Ingrese el valor para la posición [1][1]: 8
Ingrese el valor para la posición [1][2]: 4
Ingrese el valor para la posición [2][0]: 9
Ingrese el valor para la posición [2][1]: 1
Ingrese el valor para la posición [2][2]: 6

```

#### **Salida**

```
Matriz ingresada:
[3, 7, 5]
[2, 8, 4]
[9, 1, 6]

Ingrese el número de fila (0-2) para encontrar el mayor: 1

El número mayor en la fila 1 es: 8

```

_(Si el usuario ingresa un número de fila fuera de rango, se le pedirá que lo intente nuevamente.)_

----------
### **Ejercicio 122**

**Enunciado:**

1.  Desarrollar una **matriz de 3x4** con números enteros ingresados por el usuario.
2.  Al finalizar, calcular y mostrar:
    -   **La suma de los números positivos** ingresados.
    -   **La suma de los números negativos** ingresados.

----------

Solución en **Python**, con **docstrings**:

```python
def cargar_matriz(filas, columnas):
    """
    Permite al usuario ingresar valores en una matriz de tamaño filas x columnas.

    Parámetros:
    filas (int): Número de filas de la matriz.
    columnas (int): Número de columnas de la matriz.

    Retorna:
    list: Matriz cargada con valores enteros ingresados por el usuario.
    """
    matriz = []
    print("Ingrese los valores de la matriz:")
    for i in range(filas):
        fila = []
        for j in range(columnas):
            valor = int(input(f"Ingrese el valor para la posición [{i}][{j}]: "))
            fila.append(valor)
        matriz.append(fila)
    return matriz

def calcular_sumas(matriz):
    """
    Calcula la suma de los números positivos y negativos de una matriz.

    Parámetros:
    matriz (list): Matriz de tamaño 3x4.

    Retorna:
    tuple: Suma de números positivos y suma de números negativos.
    """
    suma_positivos = 0
    suma_negativos = 0

    for fila in matriz:
        for num in fila:
            if num > 0:
                suma_positivos += num
            elif num < 0:
                suma_negativos += num

    return suma_positivos, suma_negativos

def mostrar_matriz(matriz):
    """
    Muestra la matriz en pantalla.

    Parámetros:
    matriz (list): Matriz a mostrar.
    """
    print("\nMatriz ingresada:")
    for fila in matriz:
        print(fila)

# Programa principal
FILAS = 3
COLUMNAS = 4

matriz = cargar_matriz(FILAS, COLUMNAS)
mostrar_matriz(matriz)

suma_positivos, suma_negativos = calcular_sumas(matriz)

print(f"\nSuma de los números positivos: {suma_positivos}")
print(f"Suma de los números negativos: {suma_negativos}")

```

----------

### **Explicación del código:**

1.  **Función `cargar_matriz(filas, columnas)`**
    
    -   Permite ingresar **valores enteros** en una **matriz de 3x4**.
2.  **Función `calcular_sumas(matriz)`**
    
    -   Recorre la matriz y **suma por separado** los números **positivos** y **negativos**.
3.  **Función `mostrar_matriz(matriz)`**
    
    -   Muestra la matriz en pantalla antes de mostrar los resultados.
4.  **Programa principal**
    
    -   Se carga la matriz, se muestra en pantalla y se calculan las **sumas de positivos y negativos**.

----------

### **Ejemplo de ejecución:**

#### **Entrada**

```
Ingrese el valor para la posición [0][0]: 5
Ingrese el valor para la posición [0][1]: -3
Ingrese el valor para la posición [0][2]: 8
Ingrese el valor para la posición [0][3]: -1
Ingrese el valor para la posición [1][0]: -6
Ingrese el valor para la posición [1][1]: 2
Ingrese el valor para la posición [1][2]: -4
Ingrese el valor para la posición [1][3]: 7
Ingrese el valor para la posición [2][0]: 1
Ingrese el valor para la posición [2][1]: -9
Ingrese el valor para la posición [2][2]: 4
Ingrese el valor para la posición [2][3]: -2

```

#### **Salida**

```
Matriz ingresada:
[5, -3, 8, -1]
[-6, 2, -4, 7]
[1, -9, 4, -2]

Suma de los números positivos: 27
Suma de los números negativos: -25

```

_(Si la matriz solo tiene valores positivos o negativos, la otra suma será 0.)_

----------

### **Ejercicio 123**

**Enunciado:**

1.  Desarrollar una **matriz de 3x3** con números enteros ingresados por el usuario.
2.  Al finalizar, encontrar y mostrar:
    -   **El número mayor ingresado** en la matriz.
    -   **Su posición (fila y columna)** dentro de la matriz.

----------

Solución en **Python**, con **docstrings**:

```python
def cargar_matriz(filas, columnas):
    """
    Permite al usuario ingresar valores en una matriz de tamaño filas x columnas.

    Parámetros:
    filas (int): Número de filas de la matriz.
    columnas (int): Número de columnas de la matriz.

    Retorna:
    list: Matriz cargada con valores enteros ingresados por el usuario.
    """
    matriz = []
    print("Ingrese los valores de la matriz:")
    for i in range(filas):
        fila = []
        for j in range(columnas):
            valor = int(input(f"Ingrese el valor para la posición [{i}][{j}]: "))
            fila.append(valor)
        matriz.append(fila)
    return matriz

def encontrar_mayor(matriz):
    """
    Encuentra el número mayor de la matriz y su posición (fila, columna).

    Parámetros:
    matriz (list): Matriz de tamaño 3x3.

    Retorna:
    tuple: Número mayor y su posición (fila, columna).
    """
    mayor = matriz[0][0]
    fila_mayor = 0
    columna_mayor = 0

    for i in range(len(matriz)):
        for j in range(len(matriz[i])):
            if matriz[i][j] > mayor:
                mayor = matriz[i][j]
                fila_mayor = i
                columna_mayor = j

    return mayor, fila_mayor, columna_mayor

def mostrar_matriz(matriz):
    """
    Muestra la matriz en pantalla.

    Parámetros:
    matriz (list): Matriz a mostrar.
    """
    print("\nMatriz ingresada:")
    for fila in matriz:
        print(fila)

# Programa principal
FILAS = 3
COLUMNAS = 3

matriz = cargar_matriz(FILAS, COLUMNAS)
mostrar_matriz(matriz)

mayor, fila, columna = encontrar_mayor(matriz)

print(f"\nEl número mayor ingresado es: {mayor}")
print(f"Se encuentra en la posición: Fila {fila}, Columna {columna}")

```

----------

### **Explicación del código:**

1.  **Función `cargar_matriz(filas, columnas)`**
    
    -   Permite ingresar **valores enteros** en una **matriz de 3x3**.
2.  **Función `encontrar_mayor(matriz)`**
    
    -   Recorre la matriz y busca el **número mayor**.
    -   Guarda su **posición (fila y columna)** dentro de la matriz.
3.  **Función `mostrar_matriz(matriz)`**
    
    -   Muestra la matriz en pantalla antes de mostrar los resultados.
4.  **Programa principal**
    
    -   Se carga la matriz, se muestra en pantalla y se encuentra el **número mayor y su posición**.

----------

### **Ejemplo de ejecución:**

#### **Entrada**

```
Ingrese el valor para la posición [0][0]: 4
Ingrese el valor para la posición [0][1]: 7
Ingrese el valor para la posición [0][2]: 1
Ingrese el valor para la posición [1][0]: 3
Ingrese el valor para la posición [1][1]: 9
Ingrese el valor para la posición [1][2]: 5
Ingrese el valor para la posición [2][0]: 6
Ingrese el valor para la posición [2][1]: 2
Ingrese el valor para la posición [2][2]: 8

```

#### **Salida**

```
Matriz ingresada:
[4, 7, 1]
[3, 9, 5]
[6, 2, 8]

El número mayor ingresado es: 9
Se encuentra en la posición: Fila 1, Columna 1

```

_(La posición se muestra con índice basado en **0**. Si prefieres mostrarlo basado en **1**, solo suma 1 a `fila` y `columna` en la salida.)_

----------
### **Ejercicio 124**

**Enunciado:**  
Un negocio de electrodomésticos registra las ventas semanales de tres productos: **Televisor, Heladera y Lavarropa**.  
Los datos están organizados en una **matriz de 4x3** donde:

-   **Filas** → Semanas del mes (1 a 4).
-   **Columnas** → Productos (**Televisor, Heladera, Lavarropa**).

El programa debe calcular y mostrar:

1.  **Total de artículos vendidos cada semana.**
2.  **Total de artículos vendidos en el mes.**

----------

Solución en **Python**, con **docstrings**:

```python
def cargar_matriz(filas, columnas, productos):
    """
    Permite al usuario ingresar los datos de ventas en una matriz de tamaño filas x columnas.

    Parámetros:
    filas (int): Número de semanas (filas).
    columnas (int): Número de productos (columnas).
    productos (list): Lista con los nombres de los productos.

    Retorna:
    list: Matriz con las ventas ingresadas por semana y producto.
    """
    matriz = []
    print("Ingrese las ventas semanales por producto:")
    for i in range(filas):
        fila = []
        print(f"\nSemana {i + 1}:")
        for j in range(columnas):
            ventas = int(input(f"Ingrese la cantidad de {productos[j]} vendidos: "))
            fila.append(ventas)
        matriz.append(fila)
    return matriz

def calcular_totales_semanales(matriz):
    """
    Calcula el total de ventas de artículos por semana.

    Parámetros:
    matriz (list): Matriz de ventas.

    Retorna:
    list: Lista con el total de artículos vendidos por semana.
    """
    return [sum(semana) for semana in matriz]

def calcular_total_mensual(matriz):
    """
    Calcula el total de artículos vendidos en el mes.

    Parámetros:
    matriz (list): Matriz de ventas.

    Retorna:
    int: Total de artículos vendidos en todo el mes.
    """
    return sum(sum(semana) for semana in matriz)

def mostrar_resultados(matriz, productos, totales_semanales, total_mensual):
    """
    Muestra la matriz de ventas, los totales semanales y el total mensual.

    Parámetros:
    matriz (list): Matriz de ventas.
    productos (list): Lista con los nombres de los productos.
    totales_semanales (list): Lista con los totales semanales.
    total_mensual (int): Total de artículos vendidos en el mes.
    """
    print("\nVentas semanales por producto:")
    print(f"{'Semana':<10}{productos[0]:<10}{productos[1]:<10}{productos[2]:<10}")
    for i, semana in enumerate(matriz):
        print(f"{i+1:<10}{semana[0]:<10}{semana[1]:<10}{semana[2]:<10}")

    print("\nTotal de artículos vendidos cada semana:")
    for i, total in enumerate(totales_semanales):
        print(f"Semana {i + 1}: {total} artículos")

    print(f"\nTotal de artículos vendidos en el mes: {total_mensual}")

# Programa principal
SEMANAS = 4
PRODUCTOS = ["Televisor", "Heladera", "Lavarropa"]

ventas_matriz = cargar_matriz(SEMANAS, len(PRODUCTOS), PRODUCTOS)
totales_semanales = calcular_totales_semanales(ventas_matriz)
total_mensual = calcular_total_mensual(ventas_matriz)

mostrar_resultados(ventas_matriz, PRODUCTOS, totales_semanales, total_mensual)

```

----------

### **Explicación del código:**

1.  **Función `cargar_matriz(filas, columnas, productos)`**
    
    -   Permite al usuario ingresar las **ventas semanales** para cada **producto**.
2.  **Función `calcular_totales_semanales(matriz)`**
    
    -   Calcula el **total de ventas de artículos por semana**.
3.  **Función `calcular_total_mensual(matriz)`**
    
    -   Calcula el **total de artículos vendidos en todo el mes**.
4.  **Función `mostrar_resultados(matriz, productos, totales_semanales, total_mensual)`**
    
    -   Muestra la **matriz de ventas**.
    -   Imprime los **totales semanales** y el **total mensual**.

----------

### **Ejemplo de ejecución:**

#### **Entrada**

```
Ingrese la cantidad de Televisor vendidos: 3
Ingrese la cantidad de Heladera vendidos: 4
Ingrese la cantidad de Lavarropa vendidos: 3

Ingrese la cantidad de Televisor vendidos: 5
Ingrese la cantidad de Heladera vendidos: 6
Ingrese la cantidad de Lavarropa vendidos: 5

Ingrese la cantidad de Televisor vendidos: 3
Ingrese la cantidad de Heladera vendidos: 2
Ingrese la cantidad de Lavarropa vendidos: 1

Ingrese la cantidad de Televisor vendidos: 6
Ingrese la cantidad de Heladera vendidos: 7
Ingrese la cantidad de Lavarropa vendidos: 8

```

#### **Salida**

```
Ventas semanales por producto:
Semana    Televisor  Heladera   Lavarropa  
1         3         4         3         
2         5         6         5         
3         3         2         1         
4         6         7         8         

Total de artículos vendidos cada semana:
Semana 1: 10 artículos
Semana 2: 16 artículos
Semana 3: 6 artículos
Semana 4: 21 artículos

Total de artículos vendidos en el mes: 53

```

_(Los nombres de los productos pueden ajustarse si se agregan más columnas a la matriz.)_

----------
