# STL Shape Generator (C Project)
![Screenshot]<img width="981" height="492" alt="Screenshot 2025-06-15 175910" src="https://github.com/user-attachments/assets/a40f3028-2536-450f-8a1f-4ea761aae2a6" />



This project generates a 3D **STL file** using pure C code.  
It builds various geometric objects like cubes, cylinders, circles, rectangles, stars, trees, rockets, and human figures, then assembles them into a multi-floor structure.

## ✨ Features
- Generate **cubes, cylinders, triangles, rectangles, and circles** in STL format
- Create composite objects:
  - Trees
  - Stars and sky background
  - A rocket
  - A simplified human figure
- Build a **multi-floor house** with:
  - Floors
  - Walls
  - Roofs
  - Stairs between floors
- Automatically writes the result into `funnypicture.stl`

## 📁 File Overview
### `main.c`
Main C program that:
- Defines geometry helper functions (triangle, cube, cylinder, etc.)
- Generates an STL scene
- Writes to `apartments_house.stl`

### `outputs/apartments_house.stl`
Generated 3D model.

## 🛠 How to Compile and Run
Use GCC:

```bash
gcc main.c -o stl_generator -lm
./stl_generator

