# **Ejercicio**: Análisis completo combinando filtrado, agrupación y merge

Ejercicio práctico para aplicar los conceptos aprendidos.
| Autor            | Fecha        | Día |
|------------------|--------------|----------|
| **Carlos Vásquez** |17 Noviembre 2025 | 4|

## Crear entorno Virtual
```sh
python -m venv analisis_datos_env
```
## Activar entorno Virtual
```sh
analisis_datos_env\Scripts\activate
```
## Instalar bibliotecas esenciales:

##  Instalar NumPy,Pandas,Matplotlib,Jupyter,Tabulate 
```sh
pip install numpy pandas matplotlib jupyter tabulate
```

## Guardar dependencias 
```sh
pip freeze > requeriments.txt
```

## Crear datasets relacionados:
```python
import pandas as pd
import numpy as np
from tabulate import tabulate

print("\n=== CREACIÓN DE DATASETS ===")

# Dataset de ventas
ventas = pd.DataFrame({
    'id_venta': range(1, 11),
    'id_cliente': np.random.choice([1, 2, 3, 4, 5], 10),
    'id_producto': np.random.choice([101, 102, 103, 104], 10),
    'cantidad': np.random.randint(1, 5, 10),
    'fecha': pd.date_range('2024-01-01', periods=10, freq='D')
})

# Dataset de clientes
clientes = pd.DataFrame({
    'id_cliente': [1, 2, 3, 4, 5],
    'nombre': ['Ana', 'Carlos', 'María', 'Juan', 'Luis'],
    'ciudad': ['Madrid', 'Barcelona', 'Madrid', 'Valencia', 'Sevilla']
})

# Dataset de productos
productos = pd.DataFrame({
    'id_producto': [101, 102, 103, 104],
    'nombre': ['Laptop', 'Mouse', 'Teclado', 'Monitor'],
    'precio': [1200, 25, 80, 300],
    'categoria': ['Electrónica', 'Accesorios', 'Accesorios', 'Electrónica']
})
# Imprimir los datasets creados
print("Datasets creados:")
print(f"Ventas: {ventas.shape}")
print(f"Clientes: {clientes.shape}")
print(f"Productos: {productos.shape}")
# Mostrar los datasets con tabulatex|
print(tabulate(ventas, headers="keys", tablefmt="rounded_outline"))
print(tabulate(clientes, headers="keys", tablefmt="rounded_outline"))
print(tabulate(productos, headers="keys", tablefmt="rounded_outline"))
```
![Resultados](img/dataset.png)

## Filtrado avanzado con query():
```python
# =============================================================
# FILTRADO AVANZADO
# =============================================================
print("\n=== FILTRADO CON QUERY ===")
# Ventas del mes actual con query
ventas_recientes = ventas.query('fecha >= "2024-01-05"')
print(f"\nVentas recientes: {len(ventas_recientes)}")
print(tabulate(ventas_recientes, headers="keys", tablefmt="rounded_outline"))

# Productos caros usando variable externa
precio_limite = 100
productos_caros = productos.query('precio >= @precio_limite')
print(f"Productos caros (>= {precio_limite}): {productos_caros['nombre'].tolist()}")
print(tabulate(productos_caros, headers="keys", tablefmt="rounded_outline"))

```

## Agrupación y agregación:

```python

# =============================================================
# AGRUPACIONES
# =============================================================
print("\n=== AGRUPACIONES Y AGREGACIONES ===")

# Ventas por producto
ventas_por_producto = ventas.groupby('id_producto')['cantidad'].sum().reset_index()
print(f"\nVentas por producto:\n{ventas_por_producto}")
print(tabulate(ventas_por_producto, headers="keys", tablefmt="rounded_outline"))

# Estadísticas por cliente
stats_por_cliente = ventas.groupby('id_cliente').agg({
    'cantidad': ['sum', 'mean'],
    'id_venta': 'count'
})
print(f"\nEstadísticas por cliente:\n{stats_por_cliente}")
print(tabulate(stats_por_cliente, headers="keys", tablefmt="rounded_outline"))
```

## Merge para análisis completo:
```python
# =============================================================
# MERGE COMPLETO
# =============================================================
print("\n=== MERGE PARA ANÁLISIS COMPLETO ===")

# Unir ventas con productos
ventas_prod = pd.merge(ventas, productos, on='id_producto')

# Calcular totales
ventas_prod['total'] = ventas_prod['cantidad'] * ventas_prod['precio']

# Unir con clientes
analisis_completo = pd.merge(ventas_prod, clientes, on='id_cliente')
print(f"\nAnálisis completo (primeras 5 filas):\n{analisis_completo.head()}")   

analisis_completo = analisis_completo.rename(columns={"nombre": "nombre_cliente"})
print(tabulate(analisis_completo.head(), headers="keys", tablefmt="rounded_outline"))

# =============================================================
# ANÁLISIS POR CIUDAD
# =============================================================
print("\n=== VENTAS TOTALES POR CIUDAD ===")
# Análisis por ciudad
ventas_por_ciudad = analisis_completo.groupby('ciudad')['total'].sum().reset_index()
print(tabulate(ventas_por_ciudad, headers="keys", tablefmt="rounded_outline"))

```

## Filtrado Final
```python
# =============================================================
# CLIENTES TOP
# =============================================================
# Clientes con compras > 1000
print("\n=== Clientes con compras > 1000 ===")
clientes_top = (analisis_completo
                .groupby('id_cliente', as_index=False)['total']
                .sum())
print(tabulate(clientes_top[clientes_top['total'] > 1000], headers="keys", tablefmt="rounded_outline"))

```
## Ejecutar el Archivo
```sh
python analisisDatos.py
```

## Si no tienes el entorno analisis_datos_env, puedes instalar las dependencias desde el respaldo
```sh
pip install -r requirements.txt
```

## Evidencia de la Prueba(quiz)

![Evidencia Quiz](img/quizMerge.png)

