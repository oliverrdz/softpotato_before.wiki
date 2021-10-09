# softpotato.calculate.Macro(*n=1, A=1, CR=1e-6, DR=1e-5, T=298*)
Calculates typical equations assuming planar diffusion.

Parameters:
* n : *int*, number of electrons
* A : *float*, [cm2], electrode area
* CR : *float*, [mol/cm3], bulk concentration of R 
* DR : *float*, [cm2/s], bulk concentration of O 
* T : *float*,  [K], temperature 

Example:
```python
import softpotato as sp
macro = sp.calculate.Macro(A=0.01, CR=5e-6)
```

## macro.Cottrell(t)
Parameters:
* t : *numpy_array*, [s], time to calculate the current
Returns:
* out: *numpy_array*, [A], cottrellian current calculated over t

Example:
```python
import numpy as np
t = np.linspace(0.01,1)
i_cottrell = macro.Cottrell(t)
```

## macro.RandlesSevcik(sr)
Parameters:
* sr : *numpy_array*, [V/s], scan rates
Returns:
* out: *numpy_array*, [A], current calculated at each scan rate

Example:
```python
i_RS = macro.RandlesSevcik(sr)
```

# sp.calculate.Microdisc()
## LSV()
## CA()
## fun()
