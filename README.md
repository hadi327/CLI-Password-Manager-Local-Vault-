# CLI-Password-Manager-Local-Vault-
A lightweight, terminal-based password manager written in C++17. Uses stream encryption to secure your credentials locally without external dependencies.

## ✨ Features
- **Master Password Protection**: Access control derived via hashing & verification headers.
- **Local Storage Encryption**: Keeps stored passwords encrypted on disk (`vault.bin`).
- **Built-in Password Generator**: Secure pseudo-random generator with customizable parameters.
- **Zero External Dependencies**: Standard C++ Library only.

## 🚀 Building & Running
### Prerequisites
- GCC / Clang with C++17 support
- CMake (>= 3.15)

### Build Commands
```bash
# Clone repository
git clone [https://github.com/hadi327/cli-password-vault.git](https://github.com/hadi327/cli-password-vault.git)
cd cli-password-vault

# Build project
mkdir build && cd build
cmake ..
make

# Run application
./vault
