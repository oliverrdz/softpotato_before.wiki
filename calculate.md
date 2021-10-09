# softpotato.calculate.Macro
## softpotato.calculate.Macro(*n=1, A=1, CR=1e-6, DR=1e-5, T=298*)
Calculates typical equations assuming planar diffusion.

Parameters:
* n : *int*, number of electrons
* A : *float*, [cm2], electrode area
* CR : *float* [mol/cm3], bulk concentration of R 
* DR : *float* [cm2/s[, bulk concentration of O 
* T : *float*  [K], temperature 

Example:
```python
import softpotato as sp
macro = sp.calculate.Macro(A=0.01, CR=5e-6)
```

## Cottrell()
Parameters:
* t:    s, time to calculate the current, it can be an array or a single value

## RandlesSevcik

# sp.calculate.Microdisc()
## LSV()
## CA()
## fun()
