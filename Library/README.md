# Project EDA Libraries

This repository contains the central Electronic Design Automation (EDA) libraries for all projects. It is designed to be the "single source of truth" for all custom and commonly used components.

---

## 📂 Repository Structure

The library is organized into the three main parts of an electronic component:

* **/3D\_MODELS**: Contains 3D models (like `.STEP` or `.STP` files) for mechanical integration and 3D visualization of the PCB.
* **/FOOTPRINT**: Contains the PCB footprint files (like `.dra` and `.psm` files) used by Allegro for board layout.
* **/SCH\_SYMBOLS**: Contains the logical schematic symbols (OrCAD `.OLB` library files) used in OrCAD Capture.

---

## Schematic Library Details (`/SCH_SYMBOLS`)

The schematic symbol libraries are categorized by component type for easier management.
Each folder contains the `.OLB` file (the library), the `.opj` file (the OrCAD project to manage the library)

* **`CONN`**: Connectors (e.g., headers, USB, JST, FFC)
* **`CUSTOMS`**: Custom-made parts specific to a project that aren't standard.
* **`DISCRITE`**: Discrete components (e.g., resistors, capacitors, inductors, diodes, transistors).
* **`IC`**: Integrated Circuits (e.g., microcontrollers, op-amps, regulators, logic gates).
* **`MISC`**: Miscellaneous parts that don't fit other categories (e.g., test points, fuses, crystals, mounting holes).
* **`MODULES`**: Pre-built modules treated as single components (e.g., WiFi/BLE modules, power supply modules).

## Contributing

When adding or updating a component, please:
1.  **Pull** the latest changes from the `main` branch.
2.  **Add** your new part to the correct library (e.g., add a new connector to `CONN_LIB.OLB`).
3.  **Ensure** you have created the schematic symbol, the PCB footprint, and added the 3D model in the corresponding folders.
4.  **Commit** your changes with a clear message (e.g., "Added 2x10 header to CONN").
5.  **Push** your changes.
