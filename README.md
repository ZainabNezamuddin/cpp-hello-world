# C++ Hello World

A minimal C++17 program that prints `Hello, World!` to the terminal.

## Project files

- `main.cpp` - program source code
- `BUILDING.md` - cross-platform build instructions
- `.gitignore` - excludes compiled files

## Quick start

```sh
c++ -std=c++17 main.cpp -o hello_world
./hello_world
```

Expected output:

```text
Hello, World!
```

## Troubleshooting

If the compiler is not found, install the platform's C++ development tools and restart the terminal. If execution is denied on macOS or Linux, verify that the compiled file exists in the current directory.
