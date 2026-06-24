#Project: Porject Name & Central Library

This repository contains the complete design files for the **Project** and the shared **Central EDA Library** used to build it.

---

## 📂 Repository Structure

 
* **/Library**: The central, shared library for all EDA components (symbols, footprints, and 3D models).
* **/Project_Name**: The specific board design project.

---

## 🚀 Project: /Project_Name

This folder contains the main board design. The project is organized by revision (e.g., `Rev_A`, `Rev_B`), with all source and output files stored in their respective revision folders.

* **/Schematic**: OrCAD schematic source files (`.DSN`).
* **/PCB**: Allegro PCB layout files (`.brd`, `.art`, etc.).
* **/Gerber**: Generated manufacturing Gerber files.
* **/BOM**: Generated Bill of Materials.
* **/Assembly**: Generated assembly drawings and pick-and-place files.
* **/3D**: Exported 3D models of the final populated board.

---

## 📚 Library: /Library

This is the "single source of truth" for all electronic components used in our projects. It is organized into:

* `/3D_MODELS`: Contains `.STEP` files for 3D visualization.
* `/FOOTPRINT`: Contains Allegro `.dra` and `.psm` files.
* `/SCH_SYMBOLS`: Contains OrCAD `.OLB` schematic libraries, categorized as:
    * `CONN` (Connectors)
    * `CUSTOMS` (Custom parts)
    * `DISCRETE` (Resistors, Capacitors, etc.)
    * `IC` (Integrated Circuits)
    * `MISC` (Test points, fuses, etc.)
    * `MODULES` (Pre-built modules)

For detailed information on the library's naming conventions, setup, and how to add new parts, please see the **[Library README](./Library/README.md)**.

---

## 🛠️ Basic Workflow

This project is set up for a simple Git workflow:

1.  **Clone:** `git clone [repository_url]` to get the project.
2.  **Pull:** `git pull` to get the latest updates from other team members.
3.  **Work:** Make your changes to the project or library source files.
4.  **Commit:** `git add .` followed by `git commit -m "Your clear message"`.
5.  **Push:** `git push` to upload your changes.