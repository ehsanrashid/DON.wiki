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
profile-build           > Standard build with profile-guided optimization
build                   > Skip profile-guided optimization
macos-lipo              > Build macOS x86-64 + Apple silicon universal binary
net                     > Download the default nnue net
strip                   > Strip executable
install                 > Install executable
clean                   > Clean build artifacts
universal-clean         > Clean universal build artifacts
```

### ARCHS

```
native                  > select the best architecture for the host processor (default)
x86-64-universal        > x86 64-bit with automatic runtime selection of the best architecture
x86-64-avx512icl        > x86 64-bit with minimum AVX512 support of Intel Ice Lake or AMD Zen 4
x86-64-vnni512          > x86 64-bit with VNNI support, operands 512-bit wide
x86-64-vnni256          > x86 64-bit with VNNI support, operands limited to 256-bit wide
x86-64-avx512           > x86 64-bit with AVX512 support
x86-64-avxvnni          > x86 64-bit with VNNI 256bit support
x86-64-bmi2             > x86 64-bit with BMI2 support
x86-64-avx2             > x86 64-bit with AVX2 support
x86-64-sse41-bmi2-cmp   > x86 64-bit with SSE4.1 and BMI2 compressed support
x86-64-sse41-bmi2       > x86 64-bit with SSE4.1 and BMI2 support
x86-64-sse41-popcnt     > x86 64-bit with SSE4.1 and POPCNT support
x86-64-modern           > deprecated, currently x86-64-sse41-popcnt
x86-64-sse41            > x86 64-bit with SSE4.1 support
x86-64-ssse3-popcnt     > x86 64-bit with SSSE3 and POPCNT support
x86-64-ssse3            > x86 64-bit with SSSE3 support
x86-64                  > x86 64-bit generic with SSE2 support
general-64              > unspecified 64-bit
x86-32-sse41-popcnt     > x86 32-bit with SSE4.1 and POPCNT support
x86-32-sse41            > x86 32-bit with SSE4.1 support
x86-32-ssse3            > x86 32-bit with SSSE3 support
x86-32-sse2             > x86 32-bit with SSE2 support
x86-32                  > x86 32-bit generic with MMX support
general-32              > unspecified 32-bit
loongarch64-lasx        > LoongArch 64-bit with LASX (Advanced SIMD eXtension) support
loongarch64-lsx         > LoongArch 64-bit with LSX (SIMD eXtension) support
loongarch64             > LoongArch 64-bit
ppc-64-vsx              > PPC 64-bit with VSX support
ppc-64-altivec          > PPC 64-bit with AltiVec support
ppc-64                  > PPC 64-bit
ppc-32                  > PPC 32-bit
e2k                     > Elbrus 2000
arm64-universal         > ARMv8 64-bit with automatic runtime selection of the best architecture
armv8-dotprod           > ARMv8 64-bit with NEON, DOT-PRODUCT and POPCNT support
armv8                   > ARMv8 64-bit with NEON and POPCNT support
armv7-neon              > ARMv7 32-bit with NEON and POPCNT support
armv7                   > ARMv7 32-bit
apple-silicon           > Apple silicon ARM64
riscv64-universal       > RISC-V 64-bit with automatic runtime selection of the best architecture
riscv64-rva23           > RISC-V 64-bit RVA23 profile
riscv64                 > RISC-V 64-bit
```

### Compilers

```
gcc                     > GNU compiler (default)
mingw                   > GNU compiler with MinGW under Windows
clang                   > LLVM Clang compiler
icx                     > Intel oneAPI DPC++/C++ compiler
ndk                     > Android NDK for cross-compiling to Android
```

### Examples

```bash
# Basic usage
make build

# Build using multiple jobs to speed up the process
make -j8 build

# Build with profile-guided optimizations for better performance
make -j8 profile-build

# Build for a specific architecture (e.g., x86-64 with BMI2 support)
make -j8 build ARCH=x86-64-bmi2

# Build with a specific compiler (e.g., GCC and G++ version 14)
make -j build COMP=gcc COMPCXX=g++-14

make -j profile-build ARCH=x86-64-avxvnni COMP=gcc CXX=g++-12

make -j profile-build ARCH=x86-64-universal RUN_PREFIX="/path/to/sde -future --" CXX=g++-15

# Build with NNUE embedding disabled
# You will have to load them at runtime.
# DON will try to load the default NNUE files from the current working directory.
make -j8 build CXXFLAGS="-DNO_NNUE_EMBEDDING"
```

