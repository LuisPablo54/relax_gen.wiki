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
| alg_eda     | model                  | `"polynomial"` | Tipo de modelo a estimar (ej. polinomial, etc.). |


***

## Métodos de Optimización

Estos son los métodos que ejecutan los algoritmos definidos en la librería.

1. Algoritmo Genético Binario Estándar (alg_stn_bin)

Ejecuta el Algoritmo Genético tradicional basado en la codificación binaria, utilizando selección, cruce binario y mutación.

```
def funcion_test(x):
    return (np.sin(5*x) + 1.5*np.sin(2*x)) * np.exp(-0.1 * x**2)

print("Inicio")
menu = rg.GEN(funcion_test, 
           population=300, 
           i_min=-2, 
           i_max=2
           )

best_individual = menu.alg_stn_bin()

```
