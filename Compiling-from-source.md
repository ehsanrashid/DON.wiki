# How to compile DON from source code

- [General](#general)
- [Linux](#linux)
- [Windows](#windows)
- [macOS](#macos)
- [Android](#android)
- [Cross compilation](#cross-compilation)
- [Lower compilation time](#lower-compilation-time)
- [Optimize for your CPU](#optimize-for-your-cpu)

## General

`make target [ARCH=arch] [COMP=compiler] [COMPCXX=cxx]`

### Targets

```
help                    > Display architecture details
profile-build           > standard build with profile-guided optimization
build                   > skip profile-guided optimization
net                     > Download the default nnue nets
strip                   > Strip executable
install                 > Install executable
clean                   > Clean up
```

### ARCHS

```
native                  > select the best architecture for the host processor (default)
x86-64-avx512icl        > x86 64-bit with minimum avx512 support of Intel Ice Lake or AMD Zen 4
x86-64-vnni512          > x86 64-bit with vnni 512bit support
x86-64-vnni256          > x86 64-bit with vnni 512bit support, limit operands to 256bit wide
x86-64-avx512           > x86 64-bit with avx512 support
x86-64-avxvnni          > x86 64-bit with vnni 256bit support
x86-64-bmi2             > x86 64-bit with bmi2 support
x86-64-avx2             > x86 64-bit with avx2 support
x86-64-sse41-popcnt     > x86 64-bit with sse41 and popcnt support
x86-64-modern           > deprecated, currently x86-64-sse41-popcnt
x86-64-sse41            > x86 64-bit with sse41 support
x86-64-ssse3-popcnt     > x86 64-bit with ssse3 and popcnt support
x86-64-ssse3            > x86 64-bit with ssse3 support
x86-64                  > x86 64-bit generic (with sse2 support)
general-64              > unspecified 64-bit
x86-32-sse41-popcnt     > x86 32-bit with sse41 and popcnt support
x86-32-sse41            > x86 32-bit with sse41 support
x86-32-sse2-popcnt      > x86 32-bit with sse2 and popcnt support
x86-32-sse2             > x86 32-bit with sse2 support
x86-32-popcnt           > x86 32-bit with popcnt support
x86-32                  > x86 32-bit generic (with mmx compile support)
general-32              > unspecified 32-bit
ppc-64-altivec          > PPC 64-bit with altivec support
ppc-64-vsx              > PPC 64-bit with vsx support
ppc-64                  > PPC 64-bit
ppc-32                  > PPC 32-bit
e2k                     > Elbrus 2000
armv7                   > ARMv7 32-bit
armv7-neon              > ARMv7 32-bit with popcnt and neon
armv8                   > ARMv8 64-bit with popcnt and neon
armv8-dotprod           > ARMv8 64-bit with popcnt, neon and dot product support
apple-silicon           > Apple silicon ARM64
riscv64                 > RISC-V 64-bit
loongarch64             > LoongArch 64-bit
loongarch64-lsx         > LoongArch 64-bit with SIMD eXtension
loongarch64-lasx        > LoongArch 64-bit with Advanced SIMD eXtension
```

### Compilers

```
gcc                     > GNU compiler (default)
mingw                   > GNU compiler with MinGW under Windows
clang                   > LLVM Clang compiler
icx                     > Intel oneAPI DPC++/C++ Compiler
ndk                     > Google NDK to cross-compile for Android
```

### Examples

```bash
# Basic usage
make build

# Build using multiple jobs to speed up the process
make -j build

# Build with profile-guided optimizations for better performance
make -j profile-build

# Build for a specific architecture (e.g., x86-64 with BMI2 support)
make -j build ARCH=x86-64-bmi2

# Build with a specific compiler (e.g., GCC and G++ version 14.0)
make -j build COMP=gcc COMPCXX=g++-14.0

# Build with NNUE embedding disabled
# You will have to load them at runtime.
# Stockfish will try to load the default NNUE files from the current working directory.
make -j build CXXFLAGS="-DNNUE_EMBEDDING_OFF"
```

