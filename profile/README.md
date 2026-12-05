<p align="center"><img src="banner.svg" alt="C2k-studio" width="100%"></p>

## C2k-studio

**A language, its compiler, its tools and a simulator of a CPU, all written in one language, on one phone.**

I design **Jex**, a small systems language close to the CPU, and build everything around it from scratch: the compiler that builds itself, the tools, a terminal app for Android, and an operating system of my own.

```
source (.jex)  ->  Jexcmp (own assembler + ELF writer)  ->  native ARM64 or ARM32 program
               no LLVM, no GCC, no ld, no libc
```

### The projects

| | what it is |
|---|---|
| [**Jexcmp**](https://github.com/C2k-studio/Jexcmp) | **Jex** and its self-hosting compiler `jexcmp`: Linux ARM64 and ARM32, many cores, native GPU, libraries for C / Java / Python |
| [**ex-pkg**](https://github.com/C2k-studio/ex-pkg) | the tools, each one program in Jex: shell, package manager (`ex`), editor, build tool, git, music player, web and network tools (`airn`, `airc`), small AI |
| [**Jcmp-libs**](https://github.com/C2k-studio/Jcmp-libs) | the libraries of the language: pixel game engine, OpenGL ES 3.1, Vulkan, compute, deflate, tensors and neural networks (`xtorch`) |
| [**simu86**](https://github.com/C2k-studio/simu86) | run a program on a simulated CPU (ARM64 and x86-64) and look inside: step, registers, memory, what it did |

### Learn

Every lesson of the project is listed in one page, the [learn hub](https://github.com/C2k-studio/Jexcmp/blob/main/docs/LEARN_HUB.md): the language, how a computer works from the bit up, an operating system and a kernel.

### Where it is going

- **Speed:** output as fast as `clang -O2`.
- **More targets:** x86-64 (its compiler apart from the ARM64 one), then WebAssembly or Windows.
- **An operating system of my own**, on a CPU that I can watch: the simulator is the first step.

### Try it on your phone

```
curl -fsSL https://raw.githubusercontent.com/C2k-studio/Jexcmp/main/install.sh | sh
```

<sub>Built with Jex, on a phone.</sub>
