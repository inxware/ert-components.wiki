The ert-component library includes all basic toolboxes and most of the components contained in the advanced toolboxes.
The platform independe code associated with components is contained in 

`./Common/Components/`
and the target specific code is arranged according to how limited to code is for different targets:

`./target/Component-HAL/` contains middleware specific implementations, which may work across multiple targets but not all. The code in hear may call out to middleware specific libraries built in `./ert-contrin-middleware`.

`./target/os-arch/` contains target specific implementations of the HAL for both components and the core inxware kernel. Where there is common code across multiple achitectures or operating systems you will find `*_BASE` directories for system -essential code that is similar across muultpiple operating systems.
