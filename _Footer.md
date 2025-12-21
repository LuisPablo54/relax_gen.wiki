# 🧬 RelaxGEN: Library of Genetic and Probabilistic Optimization Algorithms

RelaxGEN is a Python library designed to make implementing and experimenting with different optimization models easier:
- Genetic Algorithms (classical and quantum)
- Estimation of Distribution Algorithms (EDA)

Its goal is to provide a set of flexible and fast tools for optimization and machine learning projects.

***

## 🚀 Installation
```
pip install relax-gen
```

## 🎯 Base Parameters

| Parámetro      | Tipo          | Por Defecto | Descripción |
|---------------|---------------|-------------|-------------|
| funtion       | callable      | None        | The objective function (fitness function) to optimize. |
| population    | int           | None        | Size of the initial population of individuals. |
| i_min         | float o list  | None        | Lower bound of the search space for the variables. |
| i_max         | float o list  | None        | Upper bound of the search space for the variables. |
| num_cycles    | int           | 100         | Number of generations or iteration cycles. |
| num_variables | int           | 1           | Number of variables the objective function receives. |
| optimum       | str           | `"max"`     | Type of optimization: `"max"` (maximize) or `"min"` (minimize). |


## ⚙️ Parameters for each function
| Algorithm    | Parameter              | Default | Description|
|-------------|------------------------|-------------|-------------|
| alg_stn_bin | cant_genes             | 8           | Number of bits/genes used to encode each variable. |
| alg_stn_bin | selection_percent      | 0.5         | Percentage of the population selected for reproduction. |
| alg_stn_bin | crossing               | 0.5         | Crossover probability. |
| alg_stn_bin | mutation_percent       | 0.3         | Mutation probability. |
| alg_stn_bin | select_mode            | `'ranking'` | Parent selection mode (e.g. `'ranking'`, `'roulette'`). |
| alg_quantum | num_qubits             | 16          | Number of qubits used in the quantum representation. |
| alg_quantum | mutation_percent       | 0.3         | Rotation or mutation factor in the quantum gate. |
| alg_eda     | datos                  | None        | Input dataset (`pd.DataFrame` or `np.array`). Required for EDA if a generator function is not used. |
| alg_eda     | possibility_selection  | 0.5         | Probability or percentage of selection for the probabilistic model. |
| alg_eda     | metric                 | `"mse"`     | Model evaluation metric (e.g. Mean Squared Error). |
| alg_eda     | model                  | `"polynomial"` | Type of model to estimate (e.g. polynomial, exponential, and sine). |
| alg_gp      | max_depth              | 5           | It indicates the depth of the syntax trees and therefore their complexity.|


***
## Optimization Methods

These are the methods that execute the algorithms defined in the library.

1. **Standard Binary Genetic Algorithm** (`alg_stn_bin`)

Runs the traditional Genetic Algorithm based on binary encoding, using selection, binary crossover and mutation.

```bash
import relax_gen.GEN as rg
import numpy as np 

def funcion_test(x):
    return (np.sin(5*x) + 1.5*np.sin(2*x)) * np.exp(-0.1 * x**2)

print("Start")
menu = rg(funcion_test, 
           population=300, 
           i_min=-2, 
           i_max=2
           )

best_individual = menu.alg_stn_bin()

```

2. **Quantum Genetic Algorithm** (`alg_quantum`)

Implements a Genetic Algorithm with a representation based on qubits (probabilities), using rotation gates for evolution (mutation).

```bash
import relax_gen.GEN as rg
import numpy as np 

def funcion_test(x):
    return (np.sin(5*x) + 1.5*np.sin(2*x)) * np.exp(-0.1 * x**2)

# Initialization with quantum parameters
opt_q = rg(
    funtion=funcion_test,
    population=30,
    num_qubits=16, 
    i_min=-2, 
    i_max=2
)

# Execution
mejor_individuo_q = opt_q.alg_quantum()


```

3. **Estimation of Distribution Algorithm (EDA)** (`alg_eda`)

Uses probabilistic models (based on the best individuals of each generation) to guide the search and generate new individuals. It is ideal for problems where traditional encoding is complex.

```bash
import relax_gen.GEN as rg
import numpy as np 
import pandas as pd

# Example data for estimation
data = pd.DataFrame({'X1': [1, 2, 3], 'Y': [4, 5, 6]}) 

# Initialization with EDA parameters
opt_eda = rg(
    datos=data, 
    population=50,
    num_variables=1, # Variables to estimate
    i_min=0, 
    i_max=10,
    metric="mae",
    model="polynomial"
)

# Execution
resultados_eda = opt_eda.alg_eda()


```

4. **Genetic Programming Algorithm** (`alg_gp`)

We can define genetic programming (GP) as a specific case of genetic algorithms used to induce programs automatically. Genetic programming uses a special evolutionary algorithm where the individuals in the population are computational programs.


```bash
import relax_gen.GEN as rg
import numpy as np
import random

X_train = np.linspace(-5, 5, 50)
Y_train = X_train**2 + 2*X_train + 1 + np.random.normal(0, 0.2, 50)
data = np.column_stack((X_train, Y_train))

model = rg(datos=data, 
            population=200, num_cycles=200, max_depth=5,)

resultado, fitness = model.alg_gp()
```