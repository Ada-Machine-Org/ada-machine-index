# ada_machine_compiler

This crate has no code. It gives a project the compiler for the [runtimes of Ada Machine](https://github.com/Ada-Machine-Org/ada-machine-runtimes). A project does not need to name it: the runtimes depend on it.

| The project names | Alire takes version | The compiler is |
|---|---|---|
| no compiler, or `gnat_llvm` | 2 | `gnat_llvm` |
| `gnat_arm_elf`, `gnat_avr_elf`, `gnat_riscv64_elf` or `gnat_xtensa_esp32_elf` | 1 | the one that the project names |

Version 2 depends on `gnat_llvm`, and does not allow the crates of GNAT with GCC. So Alire takes version 1 if the project names one of them. Version 1 has no dependency.

On a computer for which there is no `gnat_llvm`, Alire also takes version 1. Then the project has to name its compiler.
