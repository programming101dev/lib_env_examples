# lib_env examples

Small executable examples for `lib_env`.

## Build

```bash
git clone https://github.com/programming101dev/lib_env_examples.git
cd lib_env_examples
cmake -S . -B build -DCMAKE_C_COMPILER=clang -DP101_BUILD_LEVEL=1
cmake --build build
```

Workspace compiler discovery writes other available choices to
`supported_c_compilers.txt`.
