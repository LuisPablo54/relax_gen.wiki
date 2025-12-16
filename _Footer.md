# 🧬 RelaxGEN: Librería de Algoritmos de Optimización Genética y Probabilística

RelaxGEN es una librería Python diseñada para facilitar la implementación y experimentación con diferentes modelos de optimización:
- Algoritmos Genéticos (clásicos y cuánticos) 
- Algoritmos de Estimación de Distribución (EDA)

Su objetivo es ofrecer un conjunto de herramientas flexibles y rápidas para proyectos de optimización y aprendizaje automático.

***

## 🚀 Instalación
```
pip install relax-gen
```

## 🎯 Parámetros base

| Parámetro      | Tipo          | Por Defecto | Descripción |
|---------------|---------------|-------------|-------------|
| funtion       | callable      | None        | La función objetivo (fitness function) a optimizar. |
| population    | int           | None        | Tamaño de la población inicial de individuos. |
| i_min         | float o list  | None        | Límite inferior del espacio de búsqueda para las variables. |
| i_max         | float o list  | None        | Límite superior del espacio de búsqueda para las variables. |
| num_cycles    | int           | 100         | Número de generaciones o ciclos de iteración. |
| num_variables | int           | 1           | Número de variables que recibe la función objetivo. |
| optimum       | str           | `"max"`     | Tipo de optimización: `"max"` (maximizar) o `"min"` (minimizar). |


## ⚙️ Parámetros para cada función
| Algoritmo    | Parámetro              | Por Defecto | Descripción |
|-------------|------------------------|-------------|-------------|
| alg_stn_bin | cant_genes             | 8           | Cantidad de bits/genes usados para codificar cada variable. |
| alg_stn_bin | selection_percent      | 0.5         | Porcentaje de la población seleccionada para la reproducción. |
| alg_stn_bin | crossing               | 0.5         | Probabilidad de cruzamiento (crossover). |
| alg_stn_bin | mutation_percent       | 0.3         | Probabilidad de mutación. |
| alg_stn_bin | select_mode            | `'ranking'` | Modo de selección de padres (ej. `'ranking'`, `'roulette'`). |
| alg_quantum | num_qubits             | 16          | Número de Qubits utilizados en la representación cuántica. |
| alg_quantum | mutation_percent       | 0.3         | Factor de rotación o mutación en la compuerta cuántica. |
| alg_eda     | datos                  | None        | Conjunto de datos de entrada (`pd.DataFrame` o `np.array`). Obligatorio para EDA si no se usa una función generadora. |
| alg_eda     | possibility_selection  | 0.5         | Probabilidad o porcentaje de selección para el modelo probabilístico. |
| alg_eda     | metric                 | `"mse"`     | Métrica de evaluación del modelo (ej. Mean Squared Error). |
| alg_eda     | model                  | `"polynomial"` | Tipo de modelo a estimar (ej. polynomial, exponential y sine). |


***

## Métodos de Optimización

Estos son los métodos que ejecutan los algoritmos definidos en la librería.

1. **Algoritmo Genético Binario Estándar** (`alg_stn_bin`)

Ejecuta el Algoritmo Genético tradicional basado en la codificación binaria, utilizando selección, cruce binario y mutación.

```bash
import relax_gen.GEN as rg
import numpy as np 

def funcion_test(x):
    return (np.sin(5*x) + 1.5*np.sin(2*x)) * np.exp(-0.1 * x**2)

print("Inicio")
menu = rg(funcion_test, 
           population=300, 
           i_min=-2, 
           i_max=2
           )

best_individual = menu.alg_stn_bin()

```

2. **Algoritmo Genético Cuántico** (`alg_quantum`)

Implementa un Algoritmo Genético con una representación basada en Qubits (probabilidades), utilizando compuertas de rotación para la evolución (mutación).

```bash
import relax_gen.GEN as rg
import numpy as np 

def funcion_test(x):
    return (np.sin(5*x) + 1.5*np.sin(2*x)) * np.exp(-0.1 * x**2)

# Inicialización con parámetros cuánticos
opt_q = rg(
    funtion=funcion_test,
    population=30,
    num_qubits=16, 
    i_min=-2, 
    i_max=2
)

# Ejecución
mejor_individuo_q = opt_q.alg_quantum()

```

3. **Algoritmo de Estimación de Distribución (EDA)** (`alg_eda`)

Utiliza modelos probabilísticos (basados en los mejores individuos de cada generación) para guiar la búsqueda y generar nuevos individuos. Es ideal para problemas donde la codificación tradicional es compleja.

```bash
import relax_gen.GEN as rg
import numpy as np 
import pandas as pd

# Datos de ejemplo para estimación
datos_historicos = pd.DataFrame({'X1': [1, 2, 3], 'Y': [4, 5, 6]}) 

# Inicialización con parámetros de EDA
opt_eda = rg(
    datos=datos_historicos, 
    population=50,
    num_variables=1, # Variables a estimar
    i_min=0, 
    i_max=10,
    metric="mae",
    model="polynomial"
)

# Ejecución
resultados_eda = opt_eda.alg_eda()

```

