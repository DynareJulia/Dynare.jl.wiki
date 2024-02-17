# Sparse grid approximation
 
- Sparse grid approximation is implemented following Brumm and Scheidegger (2017) and Brumm, J., Krause, C., Schaab, A., Scheidegger, S. (2021)
- Sparse grid approximation computation is triggered by DynareJulia function sparsegridapproximation (see [Tasmanian](Tasmanian))
- Sparse grid computations are done using Tasmanian library and the wrapper Tasmanian.jl 
- Currently only local polynomial grids are used
- The user can select different kind of grids via the following options provided by the `sparsegridapproximation` function:
  - `gridOrder`: order of the grid: 1 (linear), 2 (quadratic), 3 (cubic) (default: 1)
  - `gridRule`: see [Tasmanian manual](https://ornl.github.io/TASMANIAN/stable/group__SGEnumerates.html#gga145e27d5ae92acdd5f74149c6d4f2ca2a1c5c4c912fb7bfaa5571c1db7a17646f) (default: "localp")
  - only `gridOrder=1` and `gridRule="localp" have been tested. We need to test more options

## Examples
- [Krueger and Kobler OLG model](OLG_SG)

 