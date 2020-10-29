bootloader/test harness

speaks multiboot2

on mach, spawns a task, loads executables into it, generally acts as a bootloader would but using mach facilities to govern a child task instead of direct access to physical RAM to govern a (virtual) machine


let's introduce _bootscripts_, which list the executables (and their parameters) which should be preloaded

* basic conditionals for platform switches
* variable substitution
* invoked _after_ a user says "boot!"; these are not for UI, they're to script the bootstrapping of a microkernel