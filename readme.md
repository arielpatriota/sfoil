# SFOIL 🚀

SFOIL is an advanced 64-bit aerodynamic analysis and design system for airfoils, built upon the prestigious foundation of Mark Drela's original XFOIL (V6.996). Optimized for modern desktop architectures, SFOIL introduces critical enhancements to numerical performance, multi-resolution asset delivery, and computational robustness.

## ✨ Key Features & Enhancements

*   **64-Bit Native Architecture:** Fully optimized for Windows 11 (x64) via the MSYS2 UCRT64 toolchain, offering faster convergence times and eliminating legacy memory constraints.
*   **Compiler Optimization:** Built using high-performance compiler flags (`-O3 -march=native`), unlocking advanced instruction sets specific to your CPU.
*   **Professional Deployment:** Includes a fully custom Windows Installer (`.msi`) generated via WiX Toolset, embedding automated environmental variable settings (`PATH`) for global terminal execution.
*   **Self-Contained Portability:** Bundles all required runtime dependencies (`libgfortran`, `libquadmath`), ensuring out-of-the-box functionality on clean Windows machines.
*   **Isolated Workspace:** Defaults installation to `C:\xfoil\` to circumvent restrictive Windows User Account Control (UAC) permissions, allowing researchers to smoothly import and export custom `.dat` geometry coordinates and polar data.

## 📦 Installation

1. Go to the **Releases** section on the right side of this repository.
2. Download the latest `sfoil_installer.msi`.
3. Run the installer and follow the graphical setup wizard.
4. *(Optional)* Check the **"Launch SFOIL now"** checkbox at the end of the installation to run it instantly.

> 💡 **Global Execution:** Since the installer registers the program into the Windows `PATH`, you can open any standard Command Prompt (`cmd`) or PowerShell window from any directory and simply type `sfoil` to start the program.

## 🛠️ Compilation from Source

If you wish to compile or modify SFOIL yourself using **Code::Blocks** or **MSYS2 (UCRT64)**:

```bash
# Clone the repository
git clone https://github.com
cd sfoil/bin

# Clean previous binaries and compile the entire suite + installer
make clean
make msi
```

### Project Structure
*   `/src`: Fortran core source codes, asset icons (`sfoil.ico`), Windows metadata resources (`resources.rc`), and WiX deployment scripts (`sfoil.wxs`).
*   `/src/doc`: Dynamic workspace for agnostically distributed manuals, notes, and documentation text files.
*   `/bin`: Automated compilation workspace containing the consolidated `Makefile`.

## 📄 License

SFOIL is open-source software licensed under the **GNU General Public License v3 (GPLv3)**. Please check the `doc/license.rtf` file inside the installation directory for full terms and conditions.

---
*Developed by Ariel Patriota (2026).*
