# Tasmanian library
- Project website [https://ornl.github.io/TASMANIAN/rolling/group__TasmanianSG.html](https://ornl.github.io/TASMANIAN/rolling/group__TasmanianSG.html)
- Github project: [https://github.com/ORNL/TASMANIAN](https://github.com/ORNL/TASMANIAN)
- The Tasmanian library is made available in Julia via the artifacts [Tasmanian_jll.jl](https://github.com/JuliaBinaryWrappers/Tasmanian_jll.jl)
- This artifact is produced by a build recipe stored in [Yggdrasil](https://github.com/JuliaPackaging/Yggdrasil/tree/master/T/Tasmanian)
- The [Tasmanian.jl](https://github.com/floswald/Tasmanian.jl) leverage the C interface of Tasmanian library to provide equivalent Julia wrapper functions. Currently contains only a few Julia functions to access the library
- The Julia package [Clang.jl](https://github.com/floswald/Tasmanian.jl) would permit to generate all the Julia necessary wrapper function at once.
- A first attempt to use `Clang.jl` can be found [here](https://github.com/MichelJuillard/Tasmanian.jl/tree/v8/gen). It still needs fine tuning, in particular, to set up the Julia `struct` storing the grid.
- Using `Clang.jl` will facilitate the update of the wrappers when the upstream Tasmanian library changes version.
- The low level Julia wrappers of the C functions will not replace higher level Julia of the sort already implemented 