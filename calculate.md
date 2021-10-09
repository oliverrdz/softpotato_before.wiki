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

# softpotato.calculate.Microdisc(a=5e-4, n=1, DO=1e-5, DR=1e-5, CR=1e-5, E0=0, k0=1e8, alpha=0.5, T=298, noise=0)
Calculates typical equations assuming hemispherical diffusion.

Parameters:
* a : *float*, [cm], electrode radius
* n : *int*, number of electrons
* DO : *float*, [cm2/s], diffusion coefficient of O
* DR : *float*, [cm2/s], diffusion coefficient of R
* CR : *float*, [mol/cm3], bulk concentration of R
* E0 : *float*, [V], formal potential
* k0 : *float*, [cm/s], standard rate constant
* alpha : *float*, transfer coefficient
* T : *float*, [K], temperature
* noise : *float*, [A], magnitude of random normal noise
Returns:
* iLim : instance, *float*, [A], limiting current

Example:
```python
import softpotato as sp
ume = sp.calculate.MicroDisc
iLim = ume.iLim
```

## LSV()
## CA()
## fun()
