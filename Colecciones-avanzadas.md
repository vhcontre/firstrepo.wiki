### **Ejercicio 130: Carga y listado de datos de 5 alumnos**

#### **Explicación del enunciado:**

Se debe desarrollar un programa que permita ingresar los datos de 5 alumnos, almacenándolos en una estructura que contenga:

-   `Codigo_Alumno` (Número entero que identifica al alumno).
-   `Apellido y Nombre` (Cadena de hasta 50 caracteres).
-   `Telefono` (Cadena de hasta 12 caracteres).
-   `Edad` (Número entero).

Una vez ingresados los datos, el programa deberá listar la información de los alumnos cargados.

----------

#### **Código en Python:**

```python
def cargar_alumnos():
    """
    Función para cargar los datos de 5 alumnos en una lista de diccionarios.
    Luego, muestra la lista con los datos ingresados.
    """
    alumnos = []  # Lista para almacenar los datos

    for i in range(5):
        print(f"\nIngresando datos del alumno {i+1}:")
        codigo = int(input("Código del Alumno: "))
        nombre = input("Apellido y Nombre: ")
        telefono = input("Teléfono: ")
        edad = int(input("Edad: "))

        alumno = {
            "Codigo_Alumno": codigo,
            "Apellido y Nombre": nombre[:50],  # Limita a 50 caracteres
            "Telefono": telefono[:12],  # Limita a 12 caracteres
            "Edad": edad
        }

        alumnos.append(alumno)  # Agregar alumno a la lista
    
    return alumnos


def listar_alumnos(alumnos):
    """Función para mostrar la lista de alumnos cargados"""
    print("\nLista de alumnos:")
    for alumno in alumnos:
        print(f"{alumno['Codigo_Alumno']} - {alumno['Apellido y Nombre']} - {alumno['Telefono']} - {alumno['Edad']} años")


# Ejecutar la carga y mostrar los datos
lista_alumnos = cargar_alumnos()
listar_alumnos(lista_alumnos)

```

----------

### **Ejercicio 131: Notas de examen, cálculo del promedio y alumnos por debajo del mismo**

#### **Explicación del enunciado:**

El programa debe permitir ingresar los datos de **15 alumnos**, registrando la siguiente información:

-   `Matricula` (Número único de identificación del alumno).
-   `Apellido` (Cadena de caracteres).
-   `Nombre` (Cadena de caracteres).
-   `Edad` (Número entero).
-   `Nota` (Número entero que representa la calificación del alumno en el examen).

Luego, el programa debe:

1.  **Calcular el promedio de las notas** del grupo.
2.  **Listar los nombres de los alumnos** que obtuvieron una nota por debajo del promedio.

----------

#### **Código en Python:**

```python
def cargar_notas():
    """
    Función para cargar los datos de 15 alumnos, incluyendo la nota del examen.
    Retorna una lista con la información ingresada.
    """
    alumnos = []  # Lista para almacenar los datos

    for i in range(15):
        print(f"\nIngresando datos del alumno {i+1}:")
        matricula = int(input("Matrícula: "))
        apellido = input("Apellido: ")
        nombre = input("Nombre: ")
        edad = int(input("Edad: "))
        nota = int(input("Nota: "))

        alumno = {
            "Matricula": matricula,
            "Apellido": apellido,
            "Nombre": nombre,
            "Edad": edad,
            "Nota": nota
        }

        alumnos.append(alumno)  # Agregar alumno a la lista
    
    return alumnos


def calcular_promedio(alumnos):
    """Función que calcula el promedio de notas del grupo"""
    total_notas = sum(alumno["Nota"] for alumno in alumnos)
    promedio = total_notas / len(alumnos)
    return promedio


def alumnos_bajo_promedio(alumnos, promedio):
    """Función que muestra los alumnos con notas por debajo del promedio"""
    print(f"\nPromedio del grupo: {promedio:.2f}")
    print("Alumnos con nota por debajo del promedio:")
    
    for alumno in alumnos:
        if alumno["Nota"] < promedio:
            print(f"{alumno['Matricula']} - {alumno['Apellido']}, {alumno['Nombre']} - Nota: {alumno['Nota']}")


# Ejecutar la carga de notas
lista_alumnos = cargar_notas()

# Calcular el promedio
promedio_notas = calcular_promedio(lista_alumnos)

# Mostrar alumnos con notas por debajo del promedio
alumnos_bajo_promedio(lista_alumnos, promedio_notas)

```
----------

## **Ejercicio 132: Cálculo del importe de una venta en un supermercado**

### **Explicación del enunciado:**

El programa debe manejar la venta de hasta **40 productos distintos** en un supermercado. Se deben seguir estos pasos:

1.  **Cargar un vector con los 40 productos permitidos** y sus precios.
2.  **Ingresar la venta de productos**, especificando:
    -   Nombre del producto
    -   Precio por unidad
    -   Cantidad vendida
3.  **Mostrar la información ordenada alfabéticamente por nombre de producto**, incluyendo:
    -   Nombre del producto
    -   Cantidad vendida
    -   Subtotal (precio * cantidad)
4.  **Mostrar el total de toda la venta**.

----------

### **Código en Python:**

```python
def cargar_productos():
    """
    Función para cargar los 40 productos disponibles en el supermercado con su precio.
    Retorna un diccionario con los productos y sus precios.
    """
    productos_disponibles = {}
    
    print("Carga de productos disponibles en el supermercado:")
    for _ in range(40):
        nombre = input("Nombre del producto: ").strip().lower()
        precio = float(input(f"Precio de {nombre}: "))
        productos_disponibles[nombre] = precio  # Guardar en el diccionario
    
    return productos_disponibles


def realizar_venta(productos_disponibles):
    """
    Función para registrar las ventas de los productos.
    Retorna una lista con los productos vendidos, sus cantidades y subtotales.
    """
    ventas = []

    while True:
        nombre = input("\nIngrese el nombre del producto vendido (o 'fin' para terminar): ").strip().lower()
        if nombre == "fin":
            break

        if nombre not in productos_disponibles:
            print("Producto no disponible. Intente nuevamente.")
            continue
        
        cantidad = int(input(f"Ingrese la cantidad de unidades vendidas de {nombre}: "))
        precio = productos_disponibles[nombre]
        subtotal = precio * cantidad

        ventas.append((nombre, cantidad, subtotal))

    return ventas


def mostrar_resultados(ventas):
    """Función para ordenar y mostrar los resultados de la venta"""
    print("\nResumen de ventas ordenado alfabéticamente:")
    ventas.sort()  # Ordenar por nombre del producto
    
    total_general = 0
    for nombre, cantidad, subtotal in ventas:
        print(f"{nombre.capitalize()} - Unidades: {cantidad} - Subtotal: ${subtotal:.2f}")
        total_general += subtotal

    print(f"\nTotal general de la venta: ${total_general:.2f}")


# Programa principal
productos_disponibles = cargar_productos()
ventas = realizar_venta(productos_disponibles)
mostrar_resultados(ventas)

```

----------

## **Ejercicio 133: Ingreso de 100 personas y listado ordenado alfabéticamente**

### **Explicación del enunciado:**

-   Se ingresan **100 personas**, cada una con:
    -   `Nombre`
    -   `Edad`
-   Se debe **mostrar la lista ordenada alfabéticamente** por nombre.

----------

### **Código en Python:**

```python
def cargar_personas():
    """Función para ingresar los datos de 100 personas."""
    personas = []

    for _ in range(100):
        nombre = input("Ingrese el nombre: ").strip().capitalize()
        edad = int(input(f"Ingrese la edad de {nombre}: "))

        personas.append((nombre, edad))  # Guardar en una tupla dentro de la lista

    return personas


def mostrar_listado_alfabetico(personas):
    """Función para ordenar y mostrar las personas alfabéticamente por nombre."""
    print("\nListado de personas ordenado alfabéticamente:")
    personas.sort()  # Ordenar por nombre
    for nombre, edad in personas:
        print(f"{nombre} - {edad} años")


# Programa principal
personas = cargar_personas()
mostrar_listado_alfabetico(personas)

```

----------

## **Ejercicio 134: Listado de personas mayores a 25 años ordenado alfabéticamente**

### **Explicación del enunciado:**

-   Se ingresan **100 personas**, cada una con:
    -   `Nombre`
    -   `Edad`
-   Se debe mostrar solo **las personas mayores a 25 años**, ordenadas alfabéticamente.

----------

### **Código en Python:**

```python
def cargar_personas():
    """Función para ingresar los datos de 100 personas."""
    personas = []

    for _ in range(100):
        nombre = input("Ingrese el nombre: ").strip().capitalize()
        edad = int(input(f"Ingrese la edad de {nombre}: "))

        personas.append((nombre, edad))  

    return personas


def mostrar_mayores_a_25(personas):
    """Función que filtra y muestra las personas mayores a 25 años ordenadas alfabéticamente."""
    mayores_25 = [p for p in personas if p[1] > 25]  # Filtrar mayores de 25
    mayores_25.sort()  # Ordenar por nombre

    print("\nPersonas mayores a 25 años ordenadas alfabéticamente:")
    for nombre, edad in mayores_25:
        print(f"{nombre} - {edad} años")


# Programa principal
personas = cargar_personas()
mostrar_mayores_a_25(personas)

```

----------

## **Ejercicio 135: Carga de fecha de nacimiento y ordenamiento por edad**

### **Explicación del enunciado:**

-   Se ingresan **10 personas** con:
    -   `Nombre`
    -   `Fecha de nacimiento (Día, Mes, Año)`
-   Se debe validar que la fecha sea correcta y no sea posterior a la fecha actual.
-   Luego, permitir **modificar la fecha de nacimiento** a partir del nombre.
-   Finalmente, mostrar el listado **ordenado por edad** (de mayor a menor).

----------

### **Código en Python:**

```python
from datetime import datetime

def validar_fecha(dia, mes, año):
    """Verifica que la fecha ingresada sea válida y no futura."""
    try:
        fecha_nac = datetime(año, mes, dia)
        fecha_actual = datetime.now()

        if fecha_nac > fecha_actual:
            print("Error: La fecha ingresada es futura.")
            return None
        return fecha_nac
    except ValueError:
        print("Error: Fecha inválida.")
        return None


def cargar_personas():
    """Función para ingresar los datos de 10 personas con validación de fecha."""
    personas = []

    for _ in range(10):
        nombre = input("Ingrese el nombre: ").strip().capitalize()

        while True:
            try:
                dia = int(input("Día de nacimiento: "))
                mes = int(input("Mes de nacimiento: "))
                año = int(input("Año de nacimiento: "))

                fecha_nac = validar_fecha(dia, mes, año)
                if fecha_nac:
                    break
            except ValueError:
                print("Ingrese valores numéricos válidos.")

        personas.append((nombre, fecha_nac))

    return personas


def calcular_edad(fecha_nac):
    """Función que calcula la edad a partir de la fecha de nacimiento."""
    fecha_actual = datetime.now()
    edad = fecha_actual.year - fecha_nac.year - ((fecha_actual.month, fecha_actual.day) < (fecha_nac.month, fecha_nac.day))
    return edad


def mostrar_personas_ordenadas(personas):
    """Muestra las personas ordenadas por edad (de mayor a menor)."""
    personas.sort(key=lambda p: calcular_edad(p[1]), reverse=True)

    print("\nListado ordenado por edad:")
    for nombre, fecha_nac in personas:
        print(f"{nombre} - {calcular_edad(fecha_nac)} años")


# Programa principal
personas = cargar_personas()
mostrar_personas_ordenadas(personas)

```


----------

## **Ejercicio 136: Gestión de cuentas bancarias**

### **Explicación del enunciado:**

El programa debe gestionar **50 cuentas bancarias** con las siguientes opciones:

1.  **ALTA**: Permitir el ingreso de datos de cada cuenta:
    -   `Número de cuenta` (entero)
    -   `Tipo de cuenta` (`C`: Cuenta Corriente, `A`: Caja de Ahorro)
    -   `Saldo` (flotante)
2.  **MODIFICACIÓN**: Permitir cambiar el saldo de una cuenta.
3.  **CONSULTA**: Mostrar los datos de una cuenta específica.

----------

### **Código en Python:**

```python
def alta_cuentas():
    """Función para ingresar los datos de 50 cuentas bancarias."""
    cuentas = {}

    for _ in range(50):
        num_cuenta = int(input("Número de cuenta: "))
        tipo = input("Tipo de cuenta (C: Cuenta Corriente, A: Caja de Ahorro): ").strip().upper()
        saldo = float(input("Saldo inicial: "))

        cuentas[num_cuenta] = {"tipo": tipo, "saldo": saldo}

    return cuentas


def modificar_saldo(cuentas):
    """Función para modificar el saldo de una cuenta."""
    num_cuenta = int(input("Ingrese el número de cuenta a modificar: "))

    if num_cuenta in cuentas:
        nuevo_saldo = float(input("Nuevo saldo: "))
        cuentas[num_cuenta]["saldo"] = nuevo_saldo
        print("Saldo actualizado correctamente.")
    else:
        print("Cuenta no encontrada.")


def consultar_cuenta(cuentas):
    """Función para consultar los datos de una cuenta específica."""
    num_cuenta = int(input("Ingrese el número de cuenta a consultar: "))

    if num_cuenta in cuentas:
        datos = cuentas[num_cuenta]
        print(f"Número de cuenta: {num_cuenta} - Tipo: {datos['tipo']} - Saldo: ${datos['saldo']:.2f}")
    else:
        print("Cuenta no encontrada.")


# Programa principal
cuentas = alta_cuentas()

while True:
    print("\nOpciones: 1. Modificar saldo  2. Consultar cuenta  3. Salir")
    opcion = input("Seleccione una opción: ")

    if opcion == "1":
        modificar_saldo(cuentas)
    elif opcion == "2":
        consultar_cuenta(cuentas)
    elif opcion == "3":
        break
    else:
        print("Opción inválida.")

```

----------

## **Ejercicio 137: Cuentas con saldo superior a $500**

### **Explicación del enunciado:**

-   Usando el ejercicio anterior, se deben **listar solo las cuentas con saldo mayor a $500**.
-   **Ordenarlas en forma creciente** según el saldo.

----------

### **Código en Python:**

```python
def mostrar_cuentas_con_saldo_alto(cuentas):
    """Muestra cuentas con saldo superior a $500, ordenadas en forma creciente."""
    cuentas_filtradas = [(num, datos) for num, datos in cuentas.items() if datos["saldo"] > 500]

    cuentas_filtradas.sort(key=lambda x: x[1]["saldo"])  # Ordenar por saldo

    print("\nCuentas con saldo mayor a $500:")
    for num_cuenta, datos in cuentas_filtradas:
        print(f"Número: {num_cuenta} - Tipo: {datos['tipo']} - Saldo: ${datos['saldo']:.2f}")


# Programa principal (continuando desde el ejercicio 136)
mostrar_cuentas_con_saldo_alto(cuentas)

```

----------

## **Ejercicio 138: Conteo de personas según género y edad**

### **Explicación del enunciado:**

-   Se ingresan **100 personas** con:
    -   `Nombre`
    -   `Sexo` (`M` o `F`)
    -   `Edad`
-   Contar:
    1.  **Cantidad de mujeres** entre **20 y 30 años**.
    2.  **Cantidad de hombres** menores a **37 años**.

----------

### **Código en Python:**

```python
def cargar_personas():
    """Carga datos de 100 personas y cuenta mujeres 20-30 años y hombres menores de 37."""
    mujeres_20_30 = 0
    hombres_menores_37 = 0

    for _ in range(100):
        nombre = input("Ingrese el nombre: ").strip()
        sexo = input("Ingrese el sexo (M/F): ").strip().upper()
        edad = int(input(f"Ingrese la edad de {nombre}: "))

        if sexo == "F" and 20 <= edad <= 30:
            mujeres_20_30 += 1
        elif sexo == "M" and edad < 37:
            hombres_menores_37 += 1

    print(f"\nCantidad de mujeres entre 20 y 30 años: {mujeres_20_30}")
    print(f"Cantidad de hombres menores de 37 años: {hombres_menores_37}")


# Programa principal
cargar_personas()

```

----------

## **Ejercicio 139: Gestión de piezas en un depósito**

### **Explicación del enunciado:**

-   Se almacenan **10 tipos de piezas** en un vector con:
    -   `Código de pieza` (1 a 10)
    -   `Cantidad inicial`
-   Luego, se ingresan los pedidos, y si hay stock suficiente, se entregan.
-   Se muestra un **listado ordenado por saldo final**.

----------

### **Código en Python:**

```python
def cargar_piezas():
    """Carga las 10 piezas con su cantidad inicial."""
    piezas = {}

    for codigo in range(1, 11):
        cantidad = int(input(f"Ingrese la cantidad inicial de la pieza {codigo}: "))
        piezas[codigo] = {"cantidad": cantidad, "entregada": 0, "rechazada": 0}

    return piezas


def procesar_pedidos(piezas):
    """Procesa los pedidos verificando el stock."""
    while True:
        codigo = int(input("\nIngrese código de pieza (1-10) o 0 para finalizar: "))
        if codigo == 0:
            break
        if codigo not in piezas:
            print("Código inválido.")
            continue

        cantidad_pedida = int(input(f"Ingrese la cantidad pedida para la pieza {codigo}: "))

        if piezas[codigo]["cantidad"] >= cantidad_pedida:
            piezas[codigo]["cantidad"] -= cantidad_pedida
            piezas[codigo]["entregada"] += cantidad_pedida
        else:
            piezas[codigo]["rechazada"] += cantidad_pedida


def mostrar_reporte(piezas):
    """Muestra el listado ordenado por saldo final."""
    piezas_ordenadas = sorted(piezas.items(), key=lambda x: x[1]["cantidad"])

    print("\nCódigo | Inicial | Entregada | Rechazada | Saldo Final")
    for codigo, datos in piezas_ordenadas:
        print(f"{codigo:>6} | {datos['cantidad']+datos['entregada']:<7} | {datos['entregada']:<9} | {datos['rechazada']:<9} | {datos['cantidad']:<10}")


# Programa principal
piezas = cargar_piezas()
procesar_pedidos(piezas)
mostrar_reporte(piezas)

```
----
## **Ejercicio 140: Gestión de stock en una empresa**

### **Explicación del enunciado:**

Una empresa vende **5 artículos** en **3 sucursales**. Se debe permitir:

1.  **Carga de datos**: Se ingresa la existencia en depósito informando:
    
    -   `Número de sucursal` (1-3)
    -   `Número de artículo` (1-5)
    -   `Cantidad disponible`
2.  **Venta de artículos**:
    
    -   Se ingresa la sucursal, el artículo y la cantidad vendida.
    -   Si hay suficiente stock, se descuenta.
    -   Si no hay stock suficiente, se informa que la venta no se puede realizar.
3.  **Existencia de mercaderías**:
    
    -   Listar el saldo existente de cada artículo por sucursal.
4.  **Salir del programa**.
    

----------

### **Código en Python:**

```python
def inicializar_stock():
    """Inicializa el stock de los 5 artículos en las 3 sucursales."""
    stock = {}

    for sucursal in range(1, 4):
        stock[sucursal] = {}
        for articulo in range(1, 6):
            cantidad = int(input(f"Ingrese la cantidad de stock del artículo {articulo} en sucursal {sucursal}: "))
            stock[sucursal][articulo] = cantidad

    return stock


def vender_articulo(stock):
    """Permite registrar la venta de un artículo."""
    sucursal = int(input("Ingrese número de sucursal (1-3): "))
    articulo = int(input("Ingrese número de artículo (1-5): "))

    if sucursal not in stock or articulo not in stock[sucursal]:
        print("Sucursal o artículo no válido.")
        return

    cantidad = int(input(f"Ingrese cantidad a vender de artículo {articulo}: "))

    if stock[sucursal][articulo] >= cantidad:
        stock[sucursal][articulo] -= cantidad
        print("Venta realizada con éxito.")
    else:
        print("Stock insuficiente. Venta no realizada.")


def mostrar_existencia(stock):
    """Muestra el stock actual de cada artículo en cada sucursal."""
    print("\nExistencia de mercaderías:")
    for sucursal, articulos in stock.items():
        print(f"\nSucursal {sucursal}:")
        for articulo, cantidad in articulos.items():
            print(f"  Artículo {articulo}: {cantidad} unidades")


# Programa principal
stock = inicializar_stock()

while True:
    print("\nMenú:")
    print("1. Carga de datos")
    print("2. Venta de artículos")
    print("3. Existencia de mercaderías")
    print("4. Salir")
    
    opcion = input("Seleccione una opción: ")

    if opcion == "1":
        stock = inicializar_stock()
    elif opcion == "2":
        vender_articulo(stock)
    elif opcion == "3":
        mostrar_existencia(stock)
    elif opcion == "4":
        print("Saliendo del programa...")
        break
    else:
        print("Opción inválida. Intente de nuevo.")

```
------
## **Ejercicio 141: Cálculo de sueldos en una fábrica**

### **Explicación del enunciado:**

Tenemos **30 obreros**, identificados con un número de **legajo del 1 al 30**.  
Por cada obrero, se registran:

-   **Sueldo básico**
-   **Bonificación por antigüedad**

Para calcular el **sueldo neto**, se aplican los siguientes descuentos:  
✅ **16% por jubilación** sobre el sueldo básico.  
✅ **4,5% por obra social** sobre el sueldo básico.

El programa debe mostrar:  
1️⃣ Un listado con:

-   **Legajo, Sueldo Básico, Jubilación, Obra Social, Bonificación por Antigüedad y Sueldo Neto.**  
    2️⃣ Los legajos con **mayor bonificación por antigüedad** y el monto de dicha bonificación.  
    3️⃣ Listado de todos los obreros **ordenado por sueldo neto (de menor a mayor).**

----------

## **Código en Python:**

```python
def calcular_sueldo_neto(sueldo_basico, bonificacion):
    """Calcula el sueldo neto considerando descuentos y bonificación por antigüedad."""
    jubilacion = sueldo_basico * 0.16
    obra_social = sueldo_basico * 0.045
    sueldo_neto = sueldo_basico - jubilacion - obra_social + bonificacion
    return jubilacion, obra_social, sueldo_neto


def cargar_datos():
    """Permite ingresar los datos de los 30 obreros."""
    obreros = []
    
    for i in range(1, 31):
        print(f"\nObrero {i}:")
        sueldo_basico = float(input("Ingrese sueldo básico: "))
        bonificacion = float(input("Ingrese bonificación por antigüedad: "))
        jubilacion, obra_social, sueldo_neto = calcular_sueldo_neto(sueldo_basico, bonificacion)
        
        obrero = {
            "legajo": i,
            "sueldo_basico": sueldo_basico,
            "jubilacion": jubilacion,
            "obra_social": obra_social,
            "bonificacion": bonificacion,
            "sueldo_neto": sueldo_neto
        }
        
        obreros.append(obrero)
    
    return obreros


def mostrar_listado(obreros):
    """Muestra el listado de obreros con sus sueldos y descuentos."""
    print("\nListado de sueldos:")
    print("Legajo | Sueldo Básico | Jubilación | Obra Social | Antigüedad | Sueldo Neto")
    for obrero in obreros:
        print(f"{obrero['legajo']:6} | {obrero['sueldo_basico']:13.2f} | {obrero['jubilacion']:9.2f} | {obrero['obra_social']:11.2f} | {obrero['bonificacion']:9.2f} | {obrero['sueldo_neto']:11.2f}")


def mostrar_mayor_antiguedad(obreros):
    """Muestra los obreros con la mayor bonificación por antigüedad."""
    max_bonificacion = max(obreros, key=lambda o: o["bonificacion"])["bonificacion"]
    print("\nObreros con mayor bonificación por antigüedad:")
    for obrero in obreros:
        if obrero["bonificacion"] == max_bonificacion:
            print(f"Legajo {obrero['legajo']} - Bonificación: {obrero['bonificacion']:.2f}")


def mostrar_ordenado_sueldo_neto(obreros):
    """Muestra los obreros ordenados por sueldo neto."""
    obreros_ordenados = sorted(obreros, key=lambda o: o["sueldo_neto"])
    print("\nListado ordenado por sueldo neto:")
    for obrero in obreros_ordenados:
        print(f"Legajo {obrero['legajo']} - Sueldo Neto: {obrero['sueldo_neto']:.2f}")


# Programa principal
obreros = cargar_datos()
mostrar_listado(obreros)
mostrar_mayor_antiguedad(obreros)
mostrar_ordenado_sueldo_neto(obreros)

```
----------

## **¿Qué hace este programa?**

✅ **Carga los datos** de los 30 obreros.  
✅ **Calcula el sueldo neto** considerando los descuentos.  
✅ **Muestra el listado** con toda la información.  
✅ **Identifica el legajo con mayor bonificación** por antigüedad.  
✅ **Ordena a los obreros por sueldo neto** y los muestra en pantalla.

----------


## **Ejercicio 142: Recaudación de una empresa de colectivos**

### **Explicación del enunciado:**

-   La empresa tiene **3 líneas de colectivos**, cada una con **12 coches**.
-   Por cada **viaje**, el **chofer** entrega una planilla con los datos:  
    ✅ **Número de coche** (de **1 a 12**).  
    ✅ **Número de línea** (de **1 a 3**).  
    ✅ **Recaudación del viaje**.

Los datos se ingresan sin ningún orden, y se debe calcular:  
1️⃣ **Recaudación total por línea de colectivo**.  
2️⃣ **Recaudación total por coche**.  
3️⃣ **Recaudación total general**.

----------

## **Código en Python:**

```python
def cargar_recaudaciones():
    """Permite ingresar los datos de los viajes y guarda la recaudación por línea y coche."""
    recaudacion_lineas = [0] * 3  # Recaudación total por línea (3 líneas)
    recaudacion_coches = [0] * 12  # Recaudación total por coche (12 coches)
    recaudacion_total = 0

    while True:
        print("\nRegistro de un nuevo viaje:")
        linea = int(input("Ingrese número de línea (1-3) o 0 para finalizar: "))
        if linea == 0:
            break  # Finaliza la carga de datos
        if linea < 1 or linea > 3:
            print("Número de línea inválido. Intente nuevamente.")
            continue

        coche = int(input("Ingrese número de coche (1-12): "))
        if coche < 1 or coche > 12:
            print("Número de coche inválido. Intente nuevamente.")
            continue

        recaudacion = float(input("Ingrese la recaudación del viaje: "))
        
        # Guardamos los valores en las estructuras
        recaudacion_lineas[linea - 1] += recaudacion
        recaudacion_coches[coche - 1] += recaudacion
        recaudacion_total += recaudacion

    return recaudacion_lineas, recaudacion_coches, recaudacion_total


def mostrar_resultados(recaudacion_lineas, recaudacion_coches, recaudacion_total):
    """Muestra la recaudación total por línea, por coche y general."""
    
    print("\n🔹 Recaudación total por línea:")
    for i, total in enumerate(recaudacion_lineas):
        print(f"Línea {i + 1}: ${total:.2f}")
    
    print("\n🔹 Recaudación total por coche:")
    for i, total in enumerate(recaudacion_coches):
        print(f"Coche {i + 1}: ${total:.2f}")

    print(f"\n🔹 Recaudación total general: ${recaudacion_total:.2f}")


# Programa principal
recaudacion_lineas, recaudacion_coches, recaudacion_total = cargar_recaudaciones()
mostrar_resultados(recaudacion_lineas, recaudacion_coches, recaudacion_total)

```

----------

## **¿Cómo funciona este código?**

✅ **Registra los viajes** y almacena las recaudaciones.  
✅ **Permite ingresar múltiples viajes** hasta que el usuario decida finalizar.  
✅ **Controla que los números de línea y coche sean válidos**.  
✅ **Calcula la recaudación total por línea, por coche y general**.  
✅ **Muestra todos los resultados** en pantalla.

----------
### **Ejercicio 146: Interrogación de operador para consultas de alumnos**
----------
### **Explicación del enunciado:**

El problema es una extensión del ejercicio anterior. Se debe agregar la posibilidad de hacer consultas sobre los alumnos ingresados. El operador debe ser capaz de ingresar el número de legajo de un alumno y mostrar sus datos.

**Pasos a realizar**:

1.  Se cargan los datos de los alumnos (nombre, nota, etc.)
2.  El programa pregunta si se desea realizar consultas.
3.  Si el operador responde "sí", el programa solicita el **número de legajo** y muestra los datos del alumno correspondiente.
4.  Si el operador responde "no", el programa finaliza.

----------

### **Código en Python:**

```python
def cargar_alumnos():
    """Carga los datos de los alumnos: nombre, legajo, y otros detalles."""
    alumnos = []
    
    for i in range(5):  # Asumimos que son 5 alumnos para este ejemplo
        print(f"\nIngresando datos del alumno {i + 1}:")
        legajo = int(input("Ingrese número de legajo: "))
        nombre = input("Ingrese nombre completo: ")
        nota = float(input("Ingrese nota: "))
        alumnos.append({'legajo': legajo, 'nombre': nombre, 'nota': nota})

    return alumnos


def consultar_alumno(alumnos):
    """Permite al operador consultar los datos de un alumno por su legajo."""
    while True:
        consulta = input("\n¿Desea realizar una consulta? (si/no): ").strip().lower()
        if consulta == 'no':
            print("Finalizando consultas.")
            break
        elif consulta == 'si':
            legajo = int(input("Ingrese el número de legajo del alumno a consultar: "))
            alumno_encontrado = next((alumno for alumno in alumnos if alumno['legajo'] == legajo), None)
            if alumno_encontrado:
                print(f"\nDatos del Alumno {legajo}:")
                print(f"Nombre: {alumno_encontrado['nombre']}")
                print(f"Nota: {alumno_encontrado['nota']}")
            else:
                print("Alumno no encontrado.")
        else:
            print("Respuesta no válida. Por favor, ingrese 'si' o 'no'.")


# Programa principal
alumnos = cargar_alumnos()
consultar_alumno(alumnos)

```

----------

### **¿Cómo funciona este código?**

-   **`cargar_alumnos()`**: Permite al operador ingresar los datos de los alumnos, como el número de legajo, nombre y nota. Los datos se almacenan en una lista de diccionarios.
-   **`consultar_alumno()`**: El operador puede realizar consultas de los alumnos. Al responder "si", el programa busca al alumno por el número de legajo y muestra sus datos. Si no lo encuentra, indica que el alumno no existe.
-   El operador puede continuar consultando hasta que responda "no", momento en el cual finaliza el programa.

----------

### **Ejercicio 147: Mostrar personas con más de 30 años**

### **Explicación del enunciado:**

Se deben cargar los datos de 10 personas, que incluyen nombre y fecha de nacimiento. Luego, el programa debe mostrar por pantalla las personas que tengan más de 30 años.

----------

### **Código en Python:**

```python
from datetime import datetime

def cargar_personas():
    """Carga los datos de las personas: nombre y fecha de nacimiento."""
    personas = []
    
    for i in range(10):  # Se ingresan 10 personas
        print(f"\nIngresando datos de la persona {i + 1}:")
        nombre = input("Ingrese el nombre: ")
        fecha_nacimiento = input("Ingrese fecha de nacimiento (dd/mm/yyyy): ")
        personas.append({'nombre': nombre, 'fecha_nacimiento': fecha_nacimiento})
    
    return personas


def calcular_edad(fecha_nacimiento):
    """Calcula la edad a partir de la fecha de nacimiento."""
    fecha_nacimiento = datetime.strptime(fecha_nacimiento, '%d/%m/%Y')
    hoy = datetime.today()
    edad = hoy.year - fecha_nacimiento.year
    if hoy.month < fecha_nacimiento.month or (hoy.month == fecha_nacimiento.month and hoy.day < fecha_nacimiento.day):
        edad -= 1
    return edad


def mostrar_mayores_de_30(personas):
    """Muestra las personas que tienen más de 30 años."""
    print("\nPersonas mayores de 30 años:")
    for persona in personas:
        edad = calcular_edad(persona['fecha_nacimiento'])
        if edad > 30:
            print(f"{persona['nombre']} ({edad} años)")


# Programa principal
personas = cargar_personas()
mostrar_mayores_de_30(personas)

```

----------

### **¿Cómo funciona este código?**

-   **`cargar_personas()`**: Permite ingresar el nombre y la fecha de nacimiento de 10 personas, almacenándolos en una lista.
-   **`calcular_edad()`**: Calcula la edad de una persona comparando su fecha de nacimiento con la fecha actual.
-   **`mostrar_mayores_de_30()`**: Muestra por pantalla los nombres de las personas que tienen más de 30 años.

----------

### **Ejercicio 148: Modificación de fecha de nacimiento y listado de personas que cumplen años hoy**
----------
### **Explicación del enunciado:**

Después de cargar los datos de las personas, el programa debe permitir modificaciones a las fechas de nacimiento y, al final, mostrar las personas que cumplen años hoy, ordenadas alfabéticamente.

----------

### **Código en Python:**

```python
def modificar_fecha_nacimiento(personas):
    """Permite modificar la fecha de nacimiento de una persona."""
    nombre = input("\nIngrese el nombre de la persona a modificar: ")
    persona_encontrada = next((persona for persona in personas if persona['nombre'].lower() == nombre.lower()), None)
    if persona_encontrada:
        nueva_fecha = input("Ingrese la nueva fecha de nacimiento (dd/mm/yyyy): ")
        persona_encontrada['fecha_nacimiento'] = nueva_fecha
        print("Fecha modificada correctamente.")
    else:
        print("Persona no encontrada.")


def mostrar_cumpleaños_hoy(personas):
    """Muestra las personas que cumplen años hoy."""
    hoy = datetime.today().strftime('%d/%m')
    print("\nPersonas que cumplen años hoy:")
    for persona in personas:
        fecha_nacimiento = datetime.strptime(persona['fecha_nacimiento'], '%d/%m/%Y')
        if fecha_nacimiento.strftime('%d/%m') == hoy:
            print(f"{persona['nombre']} (Cumpleaños hoy)")


# Programa principal
personas = cargar_personas()

# Permitir modificaciones
modificar_fecha_nacimiento(personas)

# Mostrar cumpleaños de hoy
mostrar_cumpleaños_hoy(personas)

```

----------

### **¿Cómo funciona este código?**

-   **`modificar_fecha_nacimiento()`**: Permite modificar la fecha de nacimiento de una persona buscando por nombre.
-   **`mostrar_cumpleaños_hoy()`**: Muestra las personas que cumplen años hoy comparando su fecha de nacimiento con la fecha actual.

----------

### **Ejercicio 149: Listado ordenado de alumnos por nombre**
----------
### **Explicación del enunciado:**

Se debe cargar el nombre y la nota de 30 alumnos, validando los datos. Luego, se debe mostrar el listado de alumnos ordenado alfabéticamente por nombre.

----------

### **Código en Python:**

```python
def cargar_alumnos():
    """Carga los datos de 30 alumnos: nombre y nota."""
    alumnos = []
    
    for i in range(30):
        print(f"\nIngresando datos del alumno {i + 1}:")
        nombre = input("Ingrese nombre completo: ")
        while True:
            try:
                nota = float(input("Ingrese nota: "))
                if 0 <= nota <= 10:
                    break
                else:
                    print("Nota debe estar entre 0 y 10.")
            except ValueError:
                print("Por favor ingrese una nota válida.")
        alumnos.append({'nombre': nombre, 'nota': nota})
    
    return alumnos


def ordenar_por_nombre(alumnos):
    """Ordena los alumnos por nombre alfabéticamente."""
    alumnos.sort(key=lambda x: x['nombre'])
    return alumnos


# Programa principal
alumnos = cargar_alumnos()
alumnos_ordenados = ordenar_por_nombre(alumnos)

print("\nListado de alumnos ordenado por nombre:")
for alumno in alumnos_ordenados:
    print(f"{alumno['nombre']} - Nota: {alumno['nota']}")

```

----------

### **¿Cómo funciona este código?**

-   **`cargar_alumnos()`**: Permite ingresar nombre y nota de los 30 alumnos, asegurándose de que la nota esté en el rango de 0 a 10.
-   **`ordenar_por_nombre()`**: Ordena los alumnos por su nombre en orden alfabético.

----------

### **Ejercicio 150: Gestión de productos con altas y bajas**
----------
### **Explicación del enunciado:**

El programa permite gestionar hasta 30 productos, realizando altas y bajas. Se valida que el código no se repita y que la descripción no exceda los 15 caracteres.

----------

### **Código en Python:**

```python
def cargar_producto(productos):
    """Carga un nuevo producto si el código no existe y la descripción es válida."""
    if len(productos) >= 30:
        print("No se pueden agregar más de 30 productos.")
        return
    
    codigo = input("\nIngrese el código del producto (5 dígitos): ")
    if any(prod['codigo'] == codigo for prod in productos):
        print("El código ya existe. No se puede ingresar el producto.")
        return
    
    descripcion = input("Ingrese la descripción (máximo 15 caracteres): ")
    if len(descripcion) > 15:
        print("La descripción no puede exceder los 15 caracteres.")
        return
    
    precio = float(input("Ingrese el precio del producto: "))
    cantidad = int(input("Ingrese la cantidad disponible: "))
    
    productos.append({'codigo': codigo, 'descripcion': descripcion, 'precio': precio, 'cantidad': cantidad})
    print("Producto ingresado correctamente.")


# Programa principal
productos = []
while True:
    print("\n1. Alta de producto")
    print("2. Salir")
    opcion = input("Seleccione una opción: ")
    
    if opcion == '1':
        cargar_producto(productos)
    elif opcion == '2':
        break
    else:
        print("Opción no válida.")

```

----------

### **¿Cómo funciona este código?**

-   **`cargar_producto()`**: Permite ingresar productos si el código no se repite y la descripción no excede los 15 caracteres. Además, valida que no se superen los 30 productos.
-   El programa muestra un menú para dar de alta productos o salir.

----------

### **Ejercicio 151: Gestión de empleados en una empresa**
----------
### **Explicación del enunciado:**

El programa permite cargar los datos de 10 empleados, con nombre, dirección, edad y sexo. Luego, ofrece diferentes opciones para listar los empleados según ciertos criterios, como los empleados menores de 25 años, los que viven en Avellaneda, etc. También se puede ordenar la lista por nombre.

----------

### **Código en Python:**

```python
def cargar_empleados():
    """Carga los datos de los empleados."""
    empleados = []
    
    for i in range(10):  # Se ingresan 10 empleados
        print(f"\nIngresando datos del empleado {i + 1}:")
        nombre = input("Ingrese el nombre: ")
        direccion = input("Ingrese la dirección (calle, número, localidad): ")
        edad = int(input("Ingrese la edad: "))
        sexo = input("Ingrese el sexo (M/F): ").upper()
        empleados.append({'nombre': nombre, 'direccion': direccion, 'edad': edad, 'sexo': sexo})
    
    return empleados


def listar_menores_25(empleados):
    """Muestra los empleados menores de 25 años."""
    print("\nEmpleados menores de 25 años:")
    for empleado in empleados:
        if empleado['edad'] < 25:
            print(f"{empleado['nombre']} - Edad: {empleado['edad']}")


def listar_avellaneda(empleados):
    """Muestra los empleados que viven en Avellaneda."""
    print("\nEmpleados que viven en Avellaneda:")
    for empleado in empleados:
        if "Avellaneda" in empleado['direccion']:
            print(f"{empleado['nombre']} - Dirección: {empleado['direccion']}")


def listar_avellaneda_menores_25(empleados):
    """Muestra los empleados menores de 25 años que viven en Avellaneda."""
    print("\nEmpleados menores de 25 años que viven en Avellaneda:")
    for empleado in empleados:
        if "Avellaneda" in empleado['direccion'] and empleado['edad'] < 25:
            print(f"{empleado['nombre']} - Edad: {empleado['edad']} - Dirección: {empleado['direccion']}")


def ordenar_por_nombre(empleados):
    """Ordena los empleados por nombre alfabéticamente."""
    empleados.sort(key=lambda x: x['nombre'])
    return empleados


# Programa principal
empleados = cargar_empleados()

while True:
    print("\nMenú de opciones:")
    print("I) Listar empleados menores de 25 años")
    print("J) Listar empleados que viven en Avellaneda")
    print("K) Listar empleados menores de 25 años y que viven en Avellaneda")
    print("L) Ordenar empleados por nombre y listar")
    print("S) Salir")

    opcion = input("Seleccione una opción: ").upper()
    
    if opcion == 'I':
        listar_menores_25(empleados)
    elif opcion == 'J':
        listar_avellaneda(empleados)
    elif opcion == 'K':
        listar_avellaneda_menores_25(empleados)
    elif opcion == 'L':
        empleados_ordenados = ordenar_por_nombre(empleados)
        print("\nListado de empleados ordenado por nombre:")
        for empleado in empleados_ordenados:
            print(f"{empleado['nombre']} - Edad: {empleado['edad']} - Dirección: {empleado['direccion']}")
    elif opcion == 'S':
        break
    else:
        print("Opción no válida.")

```

----------

### **¿Cómo funciona este código?**

-   **`cargar_empleados()`**: Permite ingresar los datos de 10 empleados (nombre, dirección, edad y sexo).
-   **`listar_menores_25()`**: Muestra los empleados menores de 25 años.
-   **`listar_avellaneda()`**: Muestra los empleados que viven en Avellaneda.
-   **`listar_avellaneda_menores_25()`**: Muestra los empleados menores de 25 años que viven en Avellaneda.
-   **`ordenar_por_nombre()`**: Ordena la lista de empleados por nombre alfabéticamente.
-   El programa tiene un menú con opciones para que el usuario elija qué operación realizar (listar, ordenar, o salir).

----------

### **Ejercicio 152: Cálculo del importe de la estadía en una playa de estacionamiento**
----------
**Enunciado:** Una playa de estacionamiento registra la patente y la hora de llegada de un vehículo. Cuando el vehículo sale, se debe calcular el importe de la estadía. La playa tiene espacio para 40 coches.

### **Suposiciones:**

-   El programa debe registrar la hora de llegada (hora y minuto).
-   El precio por hora es de, por ejemplo, 50 pesos.
-   Se calcula el importe según las horas completas de estadía.

### **Código en Python:**

```python
from datetime import datetime

# Definimos el precio por hora de estadía
PRECIO_POR_HORA = 50

def registrar_llegada():
    """Registrar la llegada de un vehículo."""
    patente = input("Ingrese la patente del vehículo: ")
    hora_llegada = input("Ingrese la hora de llegada (HH:MM): ")
    hora_llegada = datetime.strptime(hora_llegada, "%H:%M")
    
    return patente, hora_llegada

def calcular_importe(hora_llegada):
    """Calcular el importe de la estadía."""
    hora_salida = input("Ingrese la hora de salida (HH:MM): ")
    hora_salida = datetime.strptime(hora_salida, "%H:%M")
    
    # Calcular la diferencia en horas
    duracion = hora_salida - hora_llegada
    horas_estadia = duracion.total_seconds() / 3600  # Convertimos a horas
    
    if horas_estadia <= 1:
        return PRECIO_POR_HORA  # Si es menos de 1 hora, cobramos la tarifa mínima
    return int(horas_estadia) * PRECIO_POR_HORA

# Lista para almacenar la información de los vehículos
vehiculos = {}

# Registrar vehículos
for _ in range(40):
    patente, hora_llegada = registrar_llegada()
    vehiculos[patente] = hora_llegada

# Calcular el importe de la estadía
for patente, hora_llegada in vehiculos.items():
    print(f"\nVehículo con patente {patente}:")
    importe = calcular_importe(hora_llegada)
    print(f"Importe de la estadía: {importe} pesos")

```

----------

### **Ejercicio 153: Inventario de medicamentos en un comercio**
----------
**Enunciado:** En un comercio se cargan los datos de 50 medicamentos: nombre, precio y cantidad. Se pide mostrar los artículos que tienen menos de 10 unidades en stock, ordenados por nombre.

### **Código en Python:**

```python
def cargar_medicamentos():
    """Cargar los datos de los medicamentos."""
    medicamentos = []
    
    for i in range(50):
        print(f"\nIngresando datos del medicamento {i + 1}:")
        nombre = input("Ingrese el nombre del medicamento: ")
        precio = float(input("Ingrese el precio del medicamento: "))
        cantidad = int(input("Ingrese la cantidad disponible en stock: "))
        medicamentos.append({'nombre': nombre, 'precio': precio, 'cantidad': cantidad})
    
    return medicamentos

def listar_medicamentos_bajos_stock(medicamentos):
    """Mostrar los medicamentos con menos de 10 unidades en stock, ordenados alfabéticamente."""
    medicamentos_bajos = [medicamento for medicamento in medicamentos if medicamento['cantidad'] < 10]
    medicamentos_bajos.sort(key=lambda x: x['nombre'])
    
    print("\nMedicamentos con menos de 10 unidades en stock:")
    for medicamento in medicamentos_bajos:
        print(f"Nombre: {medicamento['nombre']}, Precio: {medicamento['precio']}, Cantidad: {medicamento['cantidad']}")

# Cargar medicamentos
medicamentos = cargar_medicamentos()

# Listar los que tienen menos de 10 unidades en stock
listar_medicamentos_bajos_stock(medicamentos)

```

----------

### **Ejercicio 154: Publicación de revistas de una empresa periodística**
----------
**Enunciado:** Una empresa periodística publica 8 tipos de revistas. Se registra la siguiente información para cada revista: número de revista, cantidad de ejemplares vendidos, valor de venta, monto cobrado por publicidad y gastos de edición. Se debe calcular la ganancia y mostrar un listado ordenado por ganancia.

### **Código en Python:**

```python
def cargar_revistas():
    """Cargar los datos de las revistas."""
    revistas = []
    
    for i in range(8):
        print(f"\nIngresando datos de la revista {i + 1}:")
        numero = int(input("Ingrese el número de la revista: "))
        ejemplares_vendidos = int(input("Ingrese la cantidad de ejemplares vendidos: "))
        valor_venta = float(input("Ingrese el valor de venta por ejemplar: "))
        monto_publicidad = float(input("Ingrese el monto cobrado por publicidad: "))
        gastos_edition = float(input("Ingrese los gastos de edición: "))
        ganancia = (ejemplares_vendidos * valor_venta) + monto_publicidad - gastos_edition
        revistas.append({
            'numero': numero,
            'ejemplares_vendidos': ejemplares_vendidos,
            'valor_venta': valor_venta,
            'monto_publicidad': monto_publicidad,
            'gastos_edition': gastos_edition,
            'ganancia': ganancia
        })
    
    return revistas

def listar_revistas_por_ganancia(revistas):
    """Mostrar las revistas ordenadas por ganancia, de mayor a menor."""
    revistas.sort(key=lambda x: x['ganancia'], reverse=True)
    
    print("\nListado de revistas ordenadas por ganancia (mayor a menor):")
    for revista in revistas:
        print(f"N°: {revista['numero']}, Ejemplares vendidos: {revista['ejemplares_vendidos']}, "
              f"Recaudado por ventas: {revista['ejemplares_vendidos'] * revista['valor_venta']}, "
              f"Cobrado por publicidad: {revista['monto_publicidad']}, Gastos de edición: {revista['gastos_edition']}, "
              f"Ganancia: {revista['ganancia']}")

# Cargar datos de las revistas
revistas = cargar_revistas()

# Listar las revistas por ganancia
listar_revistas_por_ganancia(revistas)

```
----------

### 155. **Estructura de Jugadores de Fútbol**

**Enunciado:** Crear una estructura para almacenar los datos de jugadores de fútbol. Cada jugador tendrá:

-   Nombre del jugador
-   Nombre del equipo
-   Cantidad de partidos jugados
-   Cantidad de goles convertidos
-   Promedio de goles por partido

El programa debe permitir cargar los datos de 100 jugadores y luego mostrar la información con el promedio de goles por partido calculado.

**Solución en Python:**

```python
# Estructura de datos para jugadores
jugadores = []

# Cargar los datos de los jugadores
for i in range(3):  # Cambiar a 100 para más jugadores
    nombre = input("Ingrese el nombre del jugador: ")
    equipo = input("Ingrese el nombre del equipo: ")
    partidos = int(input("Ingrese la cantidad de partidos jugados: "))
    goles = int(input("Ingrese la cantidad de goles convertidos: "))
    
    # Calcular promedio de goles
    if partidos > 0:
        promedio_goles = goles / partidos
    else:
        promedio_goles = 0
    
    # Almacenar el jugador en la lista
    jugadores.append({
        'nombre': nombre,
        'equipo': equipo,
        'partidos': partidos,
        'goles': goles,
        'promedio_goles': promedio_goles
    })

# Mostrar la información de los jugadores
print("\nInformación de los jugadores:")
for jugador in jugadores:
    print(f"Nombre: {jugador['nombre']}, Equipo: {jugador['equipo']}, "
          f"Partidos: {jugador['partidos']}, Goles: {jugador['goles']}, "
          f"Promedio de goles: {jugador['promedio_goles']:.2f}")

```

----------

### 156. **Estructura de Productos y Clientes**

**Enunciado:** Crear dos estructuras:

1.  **Productos**: Contiene código, precio unitario, descripción y stock.
2.  **Clientes**: Contiene código, nombre y monto acumulado de la compra.

El programa debe permitir cargar productos y clientes, realizar facturación y mostrar un listado de clientes cuyo monto acumulado supere los $1000.

**Solución en Python:**

```python
# Estructura de datos para productos y clientes
productos = []
clientes = []

# Función para cargar productos
def cargar_producto():
    codigo = input("Ingrese el código del producto: ")
    precio = float(input("Ingrese el precio del producto: "))
    descripcion = input("Ingrese la descripción del producto: ")
    stock = int(input("Ingrese el stock disponible: "))
    
    # Verificar que el código no se repita
    for producto in productos:
        if producto['codigo'] == codigo:
            print("El código del producto ya existe.")
            return
    
    # Almacenar el producto
    productos.append({
        'codigo': codigo,
        'precio': precio,
        'descripcion': descripcion,
        'stock': stock
    })
    print("Producto cargado exitosamente.")

# Función para cargar clientes
def cargar_cliente():
    codigo = input("Ingrese el código del cliente: ")
    nombre = input("Ingrese el nombre del cliente: ")
    
    # Verificar que el código no se repita
    for cliente in clientes:
        if cliente['codigo'] == codigo:
            print("El código del cliente ya existe.")
            return
    
    # Almacenar el cliente
    clientes.append({
        'codigo': codigo,
        'nombre': nombre,
        'monto_acumulado': 0
    })
    print("Cliente cargado exitosamente.")

# Función para facturación
def facturar():
    cliente_codigo = input("Ingrese el código del cliente: ")
    producto_codigo = input("Ingrese el código del producto: ")
    cantidad = int(input("Ingrese la cantidad vendida: "))
    
    cliente = None
    producto = None
    
    # Buscar cliente
    for c in clientes:
        if c['codigo'] == cliente_codigo:
            cliente = c
            break
    
    # Buscar producto
    for p in productos:
        if p['codigo'] == producto_codigo:
            producto = p
            break
    
    if not cliente:
        print("Cliente no encontrado.")
        return
    
    if not producto:
        print("Producto no encontrado.")
        return
    
    if producto['stock'] < cantidad:
        print("No hay suficiente stock.")
        return
    
    # Realizar la venta
    total = producto['precio'] * cantidad
    cliente['monto_acumulado'] += total
    producto['stock'] -= cantidad
    
    # Mostrar factura
    print("\nFactura:")
    print(f"Cliente: {cliente['nombre']}")
    print(f"Producto: {producto['descripcion']}")
    print(f"Cantidad: {cantidad}")
    print(f"Total: ${total:.2f}")
    
# Función para listar clientes con monto acumulado mayor a 1000
def listar_clientes():
    print("\nClientes con monto acumulado mayor a $1000:")
    for cliente in clientes:
        if cliente['monto_acumulado'] > 1000:
            print(f"Nombre: {cliente['nombre']}, Monto acumulado: ${cliente['monto_acumulado']:.2f}")

# Menú de opciones
def menu():
    while True:
        print("\nMenú:")
        print("1. Cargar productos")
        print("2. Cargar clientes")
        print("3. Facturación")
        print("4. Listar clientes con monto acumulado > 1000")
        print("5. Salir")
        
        opcion = input("Seleccione una opción: ")
        
        if opcion == "1":
            cargar_producto()
        elif opcion == "2":
            cargar_cliente()
        elif opcion == "3":
            facturar()
        elif opcion == "4":
            listar_clientes()
        elif opcion == "5":
            break
        else:
            print("Opción no válida.")

# Ejecutar el programa
menu()

```

----------

### 157. **Agenda de Personas**

**Enunciado:** Crear una agenda para guardar los datos de hasta 200 personas. Los datos son:

-   Nombre
-   Apellido
-   Dirección
-   Localidad
-   Código Postal
-   Fecha de nacimiento (Día, Mes y Año)

Una vez cargados los datos, se debe permitir realizar las siguientes consultas:

1.  Consulta por apellido
2.  Consulta por localidad
3.  Consulta por año de nacimiento
4.  Consulta por cumpleaños

**Solución en Python:**

```python
# Estructura de datos para personas
personas = []

# Función para cargar personas
def cargar_persona():
    nombre = input("Ingrese el nombre: ")
    apellido = input("Ingrese el apellido: ")
    direccion = input("Ingrese la dirección: ")
    localidad = input("Ingrese la localidad: ")
    codigo_postal = input("Ingrese el código postal: ")
    dia = int(input("Ingrese el día de nacimiento: "))
    mes = int(input("Ingrese el mes de nacimiento: "))
    año = int(input("Ingrese el año de nacimiento: "))
    
    personas.append({
        'nombre': nombre,
        'apellido': apellido,
        'direccion': direccion,
        'localidad': localidad,
        'codigo_postal': codigo_postal,
        'fecha_nacimiento': {'dia': dia, 'mes': mes, 'año': año}
    })

# Funciones para las consultas
def consulta_por_apellido():
    apellido = input("Ingrese el apellido para la consulta: ")
    for persona in personas:
        if persona['apellido'].lower() == apellido.lower():
            print(persona)

def consulta_por_localidad():
    localidad = input("Ingrese la localidad para la consulta: ")
    for persona in personas:
        if persona['localidad'].lower() == localidad.lower():
            print(persona)

def consulta_por_año():
    año = int(input("Ingrese el año de nacimiento para la consulta: "))
    for persona in personas:
        if persona['fecha_nacimiento']['año'] == año:
            print(persona)

def consulta_por_cumpleaños():
    dia = int(input("Ingrese el día de cumpleaños para la consulta: "))
    mes = int(input("Ingrese el mes de cumpleaños para la consulta: "))
    for persona in personas:
        if persona['fecha_nacimiento']['dia'] == dia and persona['fecha_nacimiento']['mes'] == mes:
            print(persona)

# Menú de opciones
def menu():
    while True:
        print("\nMenú:")
        print("1. Cargar persona")
        print("2. Consulta por apellido")
        print("3. Consulta por localidad")
        print("4. Consulta por año de nacimiento")
        print("5. Consulta por cumpleaños")
        print("6. Salir")
        
        opcion = input("Seleccione una opción: ")
        
        if opcion == "1":
            cargar_persona()
        elif opcion == "2":
            consulta_por_apellido()
        elif opcion == "3":
            consulta_por_localidad()
        elif opcion == "4":
            consulta_por_año()
        elif opcion == "5":
            consulta_por_cumpleaños()
        elif opcion == "6":
            break
        else:
            print("Opción no válida.")

# Ejecutar el programa
menu()

```
-----------------
### 158. **Electrodomésticos**

**Enunciado:** El programa debe permitir ingresar los datos de 50 electrodomésticos. Los datos son:

-   Código del electrodoméstico (número entero de 5 caracteres)
-   Descripción (texto de 20 caracteres)
-   Modelo (texto de 10 caracteres)
-   Precio

El programa debe tener una función que valide la no repetición del código del electrodoméstico. Luego de cargar los productos, debe permitir al usuario modificar el precio de algún producto. Si el código no existe, el programa debe mostrar un mensaje de error y un listado de los códigos y descripciones existentes. Finalmente, deben implementarse varias funciones para mostrar la información de los electrodomésticos de acuerdo a ciertos criterios.

**Solución en Python:**

```python
# Estructura de datos para electrodomésticos
electrodomesticos = []

# Función para cargar electrodomésticos
def cargar_electrodomestico():
    codigo = input("Ingrese el código del electrodoméstico (5 dígitos): ")
    
    # Verificar que el código no se repita
    for electro in electrodomesticos:
        if electro['codigo'] == codigo:
            print("El código ya está registrado.")
            return
    
    descripcion = input("Ingrese la descripción (20 caracteres): ")
    modelo = input("Ingrese el modelo (10 caracteres): ")
    precio = float(input("Ingrese el precio: "))
    
    electrodomesticos.append({
        'codigo': codigo,
        'descripcion': descripcion,
        'modelo': modelo,
        'precio': precio
    })
    print("Electrodoméstico cargado exitosamente.")

# Función para modificar el precio de un electrodoméstico
def modificar_precio():
    codigo = input("Ingrese el código del electrodoméstico: ")
    descripcion = input("Ingrese la descripción del electrodoméstico: ")
    
    # Buscar electrodoméstico
    for electro in electrodomesticos:
        if electro['codigo'] == codigo and electro['descripcion'].lower() == descripcion.lower():
            nuevo_precio = float(input("Ingrese el nuevo precio: "))
            electro['precio'] = nuevo_precio
            print(f"Precio del producto {descripcion} modificado exitosamente.")
            return
    
    # Si no se encuentra el producto
    print("No se encontró el producto.")
    print("Listado de productos:")
    for electro in electrodomesticos:
        print(f"Código: {electro['codigo']}, Descripción: {electro['descripcion']}")

# Función para ordenar por código
def ordenar_por_codigo():
    electrodomesticos.sort(key=lambda x: x['codigo'])
    print("\nElectrodomésticos ordenados por código:")
    for electro in electrodomesticos:
        print(f"Código: {electro['codigo']}, Descripción: {electro['descripcion']}, Modelo: {electro['modelo']}, Precio: ${electro['precio']:.2f}")

# Función para ordenar por modelo
def ordenar_por_modelo():
    electrodomesticos.sort(key=lambda x: x['modelo'])
    print("\nElectrodomésticos ordenados por modelo:")
    for electro in electrodomesticos:
        print(f"Código: {electro['codigo']}, Descripción: {electro['descripcion']}, Modelo: {electro['modelo']}, Precio: ${electro['precio']:.2f}")

# Función para buscar por las primeras 2 letras del modelo
def buscar_por_modelo_inicial():
    inicial = input("Ingrese las 2 primeras letras del modelo: ")
    print("\nElectrodomésticos que coinciden con las 2 primeras letras del modelo:")
    for electro in electrodomesticos:
        if electro['modelo'].lower().startswith(inicial.lower()):
            print(f"Código: {electro['codigo']}, Modelo: {electro['modelo']}")

# Función para buscar por descripción y modelo
def buscar_por_descripcion_y_modelo():
    descripcion = input("Ingrese la descripción: ")
    modelo = input("Ingrese el modelo: ")
    
    print("\nElectrodomésticos que coinciden con la descripción y el modelo:")
    for electro in electrodomesticos:
        if electro['descripcion'].lower() == descripcion.lower() and electro['modelo'].lower() == modelo.lower():
            print(f"Código: {electro['codigo']}, Descripción: {electro['descripcion']}, Modelo: {electro['modelo']}, Precio: ${electro['precio']:.2f}")

# Menú de opciones
def menu():
    while True:
        print("\nMenú:")
        print("1. Cargar electrodoméstico")
        print("2. Modificar precio de electrodoméstico")
        print("3. Ordenar por código")
        print("4. Ordenar por modelo")
        print("5. Buscar por las 2 primeras letras del modelo")
        print("6. Buscar por descripción y modelo")
        print("7. Salir")
        
        opcion = input("Seleccione una opción: ")
        
        if opcion == "1":
            cargar_electrodomestico()
        elif opcion == "2":
            modificar_precio()
        elif opcion == "3":
            ordenar_por_codigo()
        elif opcion == "4":
            ordenar_por_modelo()
        elif opcion == "5":
            buscar_por_modelo_inicial()
        elif opcion == "6":
            buscar_por_descripcion_y_modelo()
        elif opcion == "7":
            break
        else:
            print("Opción no válida.")

# Ejecutar el programa
menu()

```

----------
### **Ejercicio 159: Programa de ventas de productos**

**Enunciado:** El programa tiene que gestionar los productos disponibles para la venta y las ventas realizadas en un día. Para ello, se requiere:

1.  **Cargar productos**: Se ingresan hasta 10 productos con los siguientes datos:
    
    -   Código de artículo (6 caracteres, comenzando con 'X').
    -   Descripción del producto (máximo 20 caracteres).
    -   Precio del producto.
    -   Cantidad en existencia.
2.  **Registrar ventas**: Se ingresan ventas de productos con los siguientes datos:
    
    -   Código del producto.
    -   Cantidad vendida.
    -   Fecha de venta.
    
    El sistema debe verificar que haya suficiente cantidad disponible para la venta, y si no, mostrar un mensaje de error. Además, se debe actualizar la cantidad disponible de cada producto.
    
3.  **Menú de opciones**:
    
    -   **Q**: Cargar productos.
    -   **R**: Realizar ventas.
    -   **Salir**: Mostrar un resumen con el total de ventas y productos vendidos, ordenados por código de producto, y el promedio de cantidad vendida por producto.

**Solución en Python:**

```python
from datetime import datetime

# Estructura de datos para productos
productos = []
ventas = []

# Función para cargar productos
def cargar_productos():
    for i in range(10):
        print(f"Ingrese los datos del producto {i + 1}:")
        codigo = input("Código de artículo (6 caracteres, empieza con 'X'): ")
        
        # Verificar que el código cumpla con el formato
        if codigo == '0':  # Si se ingresa 0, se finaliza la carga de productos
            break
        
        if len(codigo) != 6 or codigo[0] != 'X':
            print("Código inválido, debe ser de 6 caracteres y empezar con 'X'.")
            continue
        
        descripcion = input("Descripción (máximo 20 caracteres): ")
        if len(descripcion) > 20:
            print("Descripción demasiado larga, limite de 20 caracteres.")
            continue
        
        precio = float(input("Precio del producto: "))
        cantidad = int(input("Cantidad en existencia: "))
        
        # Guardar producto
        productos.append({
            'codigo': codigo,
            'descripcion': descripcion,
            'precio': precio,
            'cantidad': cantidad
        })
        
        if len(productos) == 10:
            break

# Función para realizar una venta
def realizar_venta():
    if len(productos) == 0:
        print("No hay productos cargados para vender.")
        return
    
    for i in range(100):
        print(f"Ingrese los datos de la venta {i + 1}:")
        codigo_producto = input("Código de producto (o '0' para terminar): ")
        
        if codigo_producto == '0':
            break
        
        # Buscar el producto en el catálogo
        producto_encontrado = None
        for producto in productos:
            if producto['codigo'] == codigo_producto:
                producto_encontrado = producto
                break
        
        if producto_encontrado is None:
            print("Producto no encontrado.")
            continue
        
        cantidad_vendida = int(input(f"Cantidad a vender (quedan {producto_encontrado['cantidad']} en existencia): "))
        
        # Verificar si hay suficiente cantidad
        if cantidad_vendida > producto_encontrado['cantidad']:
            print("No hay suficiente stock para esta venta.")
            continue
        
        # Guardar venta
        fecha_venta = datetime.now().strftime('%Y-%m-%d %H:%M:%S')
        ventas.append({
            'codigo_producto': codigo_producto,
            'cantidad_vendida': cantidad_vendida,
            'fecha_venta': fecha_venta
        })
        
        # Actualizar cantidad en existencia
        producto_encontrado['cantidad'] -= cantidad_vendida
        
        print(f"Venta realizada. Producto {producto_encontrado['descripcion']} - {cantidad_vendida} unidades.")

# Función para mostrar el resumen de ventas
def mostrar_resumen():
    if len(ventas) == 0:
        print("No se han realizado ventas.")
        return
    
    # Calcular el total de ventas por producto
    total_ventas = {}
    total_cantidad_vendida = {}
    
    for venta in ventas:
        codigo_producto = venta['codigo_producto']
        cantidad_vendida = venta['cantidad_vendida']
        
        if codigo_producto not in total_ventas:
            total_ventas[codigo_producto] = 0
            total_cantidad_vendida[codigo_producto] = 0
        
        total_ventas[codigo_producto] += cantidad_vendida * next(p['precio'] for p in productos if p['codigo'] == codigo_producto)
        total_cantidad_vendida[codigo_producto] += cantidad_vendida
    
    # Mostrar ventas totales por producto
    print("\nResumen de ventas por producto:")
    for producto in productos:
        codigo = producto['codigo']
        if codigo in total_ventas:
            print(f"Código: {codigo}, Total vendido: ${total_ventas[codigo]:.2f}, Total cantidad vendida: {total_cantidad_vendida[codigo]} unidades")
    
    # Calcular promedio de ventas por producto
    total_promedio_vendido = sum(total_cantidad_vendida[codigo] for codigo in total_cantidad_vendida) / len(total_cantidad_vendida)
    print(f"\nPromedio de cantidad vendida por producto: {total_promedio_vendido:.2f} unidades.")

# Menú principal
def menu():
    while True:
        print("\nMenú:")
        print("Q) Cargar productos")
        print("R) Venta de productos")
        print("S) Salir del programa")
        
        opcion = input("Seleccione una opción: ").upper()
        
        if opcion == "Q":
            cargar_productos()
        elif opcion == "R":
            realizar_venta()
        elif opcion == "S":
            mostrar_resumen()
            break
        else:
            print("Opción no válida.")

# Ejecutar el programa
menu()

```

### Explicación del código:

1.  **Carga de productos**:
    
    -   El programa permite cargar hasta 10 productos, cada uno con un código (que empieza con 'X'), descripción, precio y cantidad disponible.
    -   Si se ingresa un código con un formato incorrecto, el programa pide nuevamente el dato.
2.  **Venta de productos**:
    
    -   Se verifica que el producto exista en el catálogo y que haya suficiente cantidad en existencia.
    -   Si la venta es válida, se actualiza la cantidad disponible del producto y se guarda la venta con la fecha y cantidad vendida.
3.  **Resumen de ventas**:
    
    -   Al salir, el programa muestra el total de ventas por producto (precio * cantidad vendida) y la cantidad total vendida.
    -   Se calcula el promedio de cantidad vendida por producto.
4.  **Menú**:
    
    -   El menú permite seleccionar entre cargar productos, registrar ventas o salir, mostrando el resumen al final.

-------
### **Ejercicio 160: Gestión de productos y operaciones**

**Enunciado:**

El programa debe gestionar productos con las siguientes características:

1.  **Carga de productos**: El programa debe permitir cargar hasta 20 productos. Cada producto tiene:
    
    -   **Código** (se genera automáticamente).
    -   **Modelo** (máximo 10 caracteres).
    -   **Cantidad** de unidades disponibles.
    -   **Precio**.
2.  **Opciones del menú**:
    
    1.  **Carga de productos**: Cargar los productos (el código se genera automáticamente).
    2.  **Venta de productos**: Permitir la venta de productos, descontando la cantidad vendida.
    3.  **Modificación del precio**: Permitir modificar el precio de un producto.
    4.  **Modificar el modelo**: Permitir modificar el modelo de un producto.
    5.  **Listar ordenado por código**: Mostrar todos los productos ordenados por su código.
    6.  **Listar productos con menos de 3 unidades**: Mostrar productos con menos de 3 unidades disponibles, ordenados por código.

**Solución en Python:**

```python
# Estructura para almacenar productos
productos = []

# Función para generar el código de los productos automáticamente
def generar_codigo(indice):
    return f"P{indice:03d}"

# Función para cargar los productos
def cargar_productos():
    for i in range(20):
        print(f"Ingrese los datos del producto {i + 1}:")
        codigo = generar_codigo(i + 1)  # Generar el código automático
        modelo = input("Modelo (máximo 10 caracteres): ")
        if len(modelo) > 10:
            print("Modelo demasiado largo, limite de 10 caracteres.")
            continue
        
        cantidad = int(input("Cantidad disponible: "))
        precio = float(input("Precio del producto: "))
        
        productos.append({
            'codigo': codigo,
            'modelo': modelo,
            'cantidad': cantidad,
            'precio': precio
        })
        
        print(f"Producto {codigo} cargado exitosamente.")

# Función para realizar la venta de productos
def vender_producto():
    codigo_producto = input("Ingrese el código del producto a vender: ")
    cantidad_vendida = int(input("Ingrese la cantidad a vender: "))
    
    for producto in productos:
        if producto['codigo'] == codigo_producto:
            if producto['cantidad'] >= cantidad_vendida:
                producto['cantidad'] -= cantidad_vendida
                print(f"Venta realizada: {cantidad_vendida} unidades de {producto['modelo']} vendidas.")
                return
            else:
                print("No hay suficiente stock.")
                return
    
    print("Producto no encontrado.")

# Función para modificar el precio de un producto
def modificar_precio():
    codigo_producto = input("Ingrese el código del producto a modificar: ")
    nuevo_precio = float(input("Ingrese el nuevo precio: "))
    
    for producto in productos:
        if producto['codigo'] == codigo_producto:
            producto['precio'] = nuevo_precio
            print(f"Precio de {producto['modelo']} actualizado a ${nuevo_precio}.")
            return
    
    print("Producto no encontrado.")

# Función para modificar el modelo de un producto
def modificar_modelo():
    codigo_producto = input("Ingrese el código del producto a modificar: ")
    nuevo_modelo = input("Ingrese el nuevo modelo: ")
    
    if len(nuevo_modelo) > 10:
        print("Modelo demasiado largo, limite de 10 caracteres.")
        return
    
    for producto in productos:
        if producto['codigo'] == codigo_producto:
            producto['modelo'] = nuevo_modelo
            print(f"Modelo de {producto['codigo']} actualizado a {nuevo_modelo}.")
            return
    
    print("Producto no encontrado.")

# Función para listar productos ordenados por código
def listar_productos():
    productos_ordenados = sorted(productos, key=lambda p: p['codigo'])
    print("\nProductos ordenados por código:")
    for producto in productos_ordenados:
        print(f"{producto['codigo']} - {producto['modelo']} - {producto['cantidad']} unidades - ${producto['precio']}")

# Función para listar productos con menos de 3 unidades
def listar_productos_bajo_stock():
    productos_bajo_stock = [producto for producto in productos if producto['cantidad'] < 3]
    productos_bajo_stock_ordenados = sorted(productos_bajo_stock, key=lambda p: p['codigo'])
    print("\nProductos con menos de 3 unidades:")
    for producto in productos_bajo_stock_ordenados:
        print(f"{producto['codigo']} - {producto['modelo']} - {producto['cantidad']} unidades - ${producto['precio']}")

# Menú principal
def menu():
    while True:
        print("\nMenú de opciones:")
        print("1) Carga de productos")
        print("2) Venta de productos")
        print("3) Modificación del precio")
        print("4) Modificar el modelo")
        print("5) Listar ordenado por código")
        print("6) Listar productos con menos de 3 unidades")
        print("S) Salir")
        
        opcion = input("Seleccione una opción: ").upper()
        
        if opcion == "1":
            cargar_productos()
        elif opcion == "2":
            vender_producto()
        elif opcion == "3":
            modificar_precio()
        elif opcion == "4":
            modificar_modelo()
        elif opcion == "5":
            listar_productos()
        elif opcion == "6":
            listar_productos_bajo_stock()
        elif opcion == "S":
            break
        else:
            print("Opción no válida.")

# Ejecutar el programa
menu()

```

### **Explicación del código:**

1.  **Generación de código automático**:
    
    -   El código de cada producto se genera automáticamente con la función `generar_codigo`, que crea un código de producto único y secuencial (por ejemplo, P001, P002, etc.).
2.  **Carga de productos**:
    
    -   Los productos se cargan con los datos solicitados: código, modelo, cantidad y precio.
    -   La carga se detiene cuando se cargan 20 productos o el usuario decide finalizarla.
3.  **Venta de productos**:
    
    -   El programa verifica si hay suficiente stock disponible para realizar la venta. Si el producto no se encuentra o la cantidad solicitada es mayor que la disponible, se muestra un mensaje de error.
4.  **Modificación del precio y modelo**:
    
    -   Se permite modificar el precio y el modelo de un producto, validando que el modelo no exceda los 10 caracteres.
5.  **Listar productos**:
    
    -   Se pueden listar todos los productos ordenados por código y los productos con menos de 3 unidades disponibles, también ordenados por código.
6.  **Menú**:
    
    -   El menú permite al usuario seleccionar las opciones correspondientes para cada operación.

----------------

### **Ejercicio 161: Operaciones de un cajero**

**Enunciado:**

El programa debe permitir cargar las operaciones realizadas en un cajero con los siguientes datos:

-   **Nombre** del cliente.
-   **Monto** de la operación (cantidad de dinero).
-   **Operación**: puede ser un depósito o una extracción.
-   **Fecha y hora** de la operación (se generan automáticamente).

Una vez ingresadas las operaciones (máximo 100 por día), el programa debe mostrar el detalle de las operaciones ordenado alfabéticamente por el nombre del cliente y el **saldo total** de todas las operaciones. Además, si se desea, puede mostrar el detalle de las operaciones de un cliente en un mes específico.

**Solución en Python:**

```python
from datetime import datetime

# Estructura para almacenar las operaciones
operaciones = []

# Función para cargar las operaciones realizadas en el cajero
def cargar_operaciones():
    while len(operaciones) < 100:
        nombre_cliente = input("Ingrese el nombre del cliente (o '0' para salir): ")
        if nombre_cliente == '0':
            break
        
        monto = float(input("Ingrese el monto de la operación: "))
        tipo_operacion = input("Ingrese el tipo de operación (depósito/extracción): ").lower()
        
        if tipo_operacion not in ['depósito', 'extracción']:
            print("Tipo de operación no válido. Intente de nuevo.")
            continue
        
        # Fecha y hora automática
        fecha = datetime.now().strftime("%Y-%m-%d")
        hora = datetime.now().strftime("%H:%M:%S")
        
        # Guardar la operación
        operaciones.append({
            'nombre': nombre_cliente,
            'monto': monto,
            'tipo': tipo_operacion,
            'fecha': fecha,
            'hora': hora
        })
        print(f"Operación registrada: {nombre_cliente} - {tipo_operacion.capitalize()} de ${monto}")

# Función para mostrar el detalle de las operaciones ordenado alfabéticamente
def mostrar_detalle_operaciones():
    operaciones_ordenadas = sorted(operaciones, key=lambda x: x['nombre'])
    print("\nDetalle de operaciones ordenado por nombre del cliente:")
    for operacion in operaciones_ordenadas:
        print(f"Nombre: {operacion['nombre']}, Monto: ${operacion['monto']}, Tipo: {operacion['tipo'].capitalize()}, Fecha: {operacion['fecha']}, Hora: {operacion['hora']}")

# Función para calcular el saldo total
def calcular_saldo_total():
    saldo = 0
    for operacion in operaciones:
        if operacion['tipo'] == 'depósito':
            saldo += operacion['monto']
        elif operacion['tipo'] == 'extracción':
            saldo -= operacion['monto']
    print(f"\nSaldo total: ${saldo}")

# Función para mostrar operaciones de un cliente en un mes específico
def operaciones_por_cliente_y_mes():
    cliente_buscar = input("Ingrese el nombre del cliente a buscar: ")
    mes_buscar = input("Ingrese el mes a buscar (formato MM): ")
    
    operaciones_cliente = [operacion for operacion in operaciones if operacion['nombre'] == cliente_buscar and operacion['fecha'][5:7] == mes_buscar]
    
    if operaciones_cliente:
        print(f"\nOperaciones de {cliente_buscar} en el mes {mes_buscar}:")
        for operacion in operaciones_cliente:
            print(f"Fecha: {operacion['fecha']}, Monto: ${operacion['monto']}, Tipo: {operacion['tipo'].capitalize()}")
    else:
        print(f"No se encontraron operaciones para {cliente_buscar} en el mes {mes_buscar}.")

# Menú principal
def menu():
    while True:
        print("\nMenú de opciones:")
        print("1) Cargar operaciones")
        print("2) Mostrar detalle de operaciones")
        print("3) Calcular saldo total")
        print("4) Ver operaciones de un cliente en un mes")
        print("S) Salir")
        
        opcion = input("Seleccione una opción: ").upper()
        
        if opcion == "1":
            cargar_operaciones()
        elif opcion == "2":
            mostrar_detalle_operaciones()
        elif opcion == "3":
            calcular_saldo_total()
        elif opcion == "4":
            operaciones_por_cliente_y_mes()
        elif opcion == "S":
            break
        else:
            print("Opción no válida.")

# Ejecutar el programa
menu()

```

### **Explicación del código:**

1.  **Estructura de las operaciones**:
    
    -   Las operaciones son almacenadas como un diccionario que contiene el nombre del cliente, monto, tipo de operación, fecha y hora.
2.  **Carga de operaciones**:
    
    -   El usuario ingresa el nombre del cliente, monto, tipo de operación (depósito o extracción) y se generan automáticamente la fecha y hora de la operación usando `datetime.now()`.
    -   Si el tipo de operación no es válido, se solicita al usuario que ingrese una nueva operación.
3.  **Mostrar detalle de operaciones**:
    
    -   Las operaciones se ordenan alfabéticamente por el nombre del cliente y se muestran con los detalles (nombre, monto, tipo, fecha y hora).
4.  **Calcular saldo total**:
    
    -   El saldo total se calcula sumando los montos de los depósitos y restando los montos de las extracciones.
5.  **Mostrar operaciones de un cliente en un mes específico**:
    
    -   El programa permite al usuario buscar las operaciones de un cliente específico en un mes determinado. Si el cliente tiene operaciones en ese mes, se muestran todos los detalles.
6.  **Menú interactivo**:
    
    -   El menú ofrece las opciones para cargar operaciones, mostrar detalles, calcular saldo y ver operaciones por cliente y mes.

----------------

### **Ejercicio 162: Control de mercadería**
----------------
**Enunciado:**

Este ejercicio simula un sistema de control de mercadería para un depósito, donde se debe gestionar el stock de artículos, realizar compras y ventas, y consultar información sobre los productos. Los usuarios pueden interactuar con el programa a través de un menú con las siguientes opciones:

1.  **Registrar Compras y Ventas**: Los usuarios pueden registrar compras y ventas de productos. El sistema verifica que el código del artículo esté dentro del rango permitido (1 a 30) y que la cantidad de productos disponibles sea suficiente en caso de una venta.
2.  **Consultar Precio Unitario**: Permite consultar el precio unitario de un artículo dado su código.
3.  **Consultar Existencia en Stock**: Permite consultar la cantidad en existencia de un artículo dado su código.
4.  **Finalizar Ejecución**: Termina el programa.

Para hacer todo esto, el programa debe gestionar un inventario de hasta 30 artículos, donde cada artículo tiene: un código (del 1 al 30), descripción, cantidad en stock y precio unitario.

----------

**Programa en Python**:

```python
# Crear una estructura de datos para almacenar los artículos
productos = [
    {"codigo": i+1, "descripcion": "", "stock": 0, "precio": 0.0} for i in range(30)
]

def cargar_producto(codigo):
    """Carga la descripción, stock y precio de un producto."""
    descripcion = input("Ingrese la descripción del producto: ")
    stock = int(input("Ingrese la cantidad en stock: "))
    precio = float(input("Ingrese el precio unitario: "))
    
    productos[codigo-1]["descripcion"] = descripcion
    productos[codigo-1]["stock"] = stock
    productos[codigo-1]["precio"] = precio
    print("Producto cargado correctamente.")

def registrar_movimiento():
    """Registra un movimiento de compra o venta de un producto."""
    codigo = int(input("Ingrese el código del producto (1 a 30): "))
    if codigo < 1 or codigo > 30:
        print("Código incorrecto. Debe ser entre 1 y 30.")
        return
    
    movimiento = int(input("Ingrese el código de movimiento (1 para venta, 2 para compra): "))
    if movimiento not in [1, 2]:
        print("Código de movimiento incorrecto. Debe ser 1 (venta) o 2 (compra).")
        return
    
    cantidad = int(input("Ingrese la cantidad: "))
    if movimiento == 1:  # Venta
        if cantidad > productos[codigo-1]["stock"]:
            print("No hay suficiente stock para realizar la venta.")
        else:
            productos[codigo-1]["stock"] -= cantidad
            print(f"Venta registrada: {cantidad} unidades vendidas de {productos[codigo-1]['descripcion']}.")
    elif movimiento == 2:  # Compra
        productos[codigo-1]["stock"] += cantidad
        print(f"Compra registrada: {cantidad} unidades compradas de {productos[codigo-1]['descripcion']}.")

def consultar_precio():
    """Consulta el precio unitario de un producto."""
    codigo = int(input("Ingrese el código del producto (1 a 30): "))
    if codigo < 1 or codigo > 30:
        print("Código incorrecto. Debe ser entre 1 y 30.")
        return
    print(f"Descripción: {productos[codigo-1]['descripcion']}, Precio unitario: {productos[codigo-1]['precio']}")

def consultar_stock():
    """Consulta la cantidad en stock de un producto."""
    codigo = int(input("Ingrese el código del producto (1 a 30): "))
    if codigo < 1 or codigo > 30:
        print("Código incorrecto. Debe ser entre 1 y 30.")
        return
    print(f"Descripción: {productos[codigo-1]['descripcion']}, Stock disponible: {productos[codigo-1]['stock']}")

def menu():
    """Muestra el menú de opciones y gestiona las elecciones del usuario."""
    while True:
        print("\nMenú de opciones:")
        print("A) Registrar compras y ventas")
        print("B) Consultar precio unitario de un artículo")
        print("C) Consultar existencia en stock de un artículo")
        print("D) Finalizar el programa")
        
        opcion = input("Seleccione una opción (A, B, C, D): ").upper()
        
        if opcion == "A":
            registrar_movimiento()
        elif opcion == "B":
            consultar_precio()
        elif opcion == "C":
            consultar_stock()
        elif opcion == "D":
            print("Finalizando el programa.")
            break
        else:
            print("Opción no válida. Por favor, elija una opción válida.")
        
# Inicio del programa
print("Bienvenido al sistema de control de mercadería.")
menu()

```

----------

**Explicación del programa:**

1.  **Estructura de Productos**: Creamos un array llamado `productos` que contiene 30 elementos, cada uno representando un artículo. Cada artículo es un diccionario con las claves `codigo`, `descripcion`, `stock`, y `precio`.
    
2.  **Funciones**:
    
    -   `cargar_producto`: Permite cargar un nuevo producto (descripción, stock y precio).
    -   `registrar_movimiento`: Permite registrar un movimiento de compra o venta. Verifica que el código de producto esté en el rango válido, y que haya suficiente stock para realizar una venta.
    -   `consultar_precio`: Muestra el precio de un producto.
    -   `consultar_stock`: Muestra la cantidad en stock de un producto.
3.  **Menú de Opciones**: Un bucle `while` muestra el menú al usuario, quien puede elegir entre las opciones de registrar ventas/compras, consultar precios, consultar stock, o finalizar el programa.