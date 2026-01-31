# XinanjiangModel-cpp

A modern C++ (gcc-compatible) object-oriented implementation of the
three-source Xinanjiang hydrological rainfall–runoff model.

This project is a major refactoring and redesign based on the original work:

https://github.com/lujiabo98/XinanjiangModel

The original project is licensed under the MIT License.

---

## ✨ Features

- Object-oriented design (OOP)
- Three-source runoff generation:
  - Surface runoff
  - Interflow
  - Groundwater runoff
- Modular routing components (Muskingum, linear reservoir, etc.)
- Multi-subbasin support
- CMake-based build system
- gcc / clang compatible
- Designed for research and engineering applications
- Easily extensible for calibration and parallel computation

---

## 📁 Repository Structure

```

XinanjiangModel-cpp/
├── include/        # Public headers
├── src/            # Implementation
├── app/            # Command-line interface
├── data/           # Example inputs/outputs
├── tests/          # Unit tests
├── docs/           # Model equations and architecture
├── LICENSE
├── NOTICE
└── README.md

````

---

## 🛠 Build Instructions

### Requirements

- gcc >= 9
- CMake >= 3.15

### Build

```bash
git clone https://github.com/<yourname>/XinanjiangModel-cpp.git
cd XinanjiangModel-cpp
mkdir build && cd build
cmake ..
make -j
````

---

## ▶ Run Example

```bash
./app/xinanjiang_run ../data/input/params.json
```

Outputs will be written to:

```
data/output/discharge.csv
```

---

## 📚 Scientific Background

The Xinanjiang model is a conceptual rainfall–runoff model widely used in
hydrological studies in China.

This implementation focuses on the **three-source runoff generation scheme**:

* Saturation excess runoff
* Soil moisture accounting
* Runoff separation into surface, subsurface, and groundwater components

Detailed equations are provided in:

```
docs/equations.md
```

---

## 📜 License

This project is distributed under the MIT License.

It includes code derived from:

* lujiabo98/XinanjiangModel (Copyright © 2021)

See LICENSE and NOTICE files for details.

---

## 🤝 Citation

If you use this code in academic research, please cite:

* The original Xinanjiang model literature
* lujiabo98/XinanjiangModel repository
* This refactored implementation

---

## 👤 Maintainer

Refactored and maintained by:

