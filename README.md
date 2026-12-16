# Java and Donuts (JADE)

A C++17 / gtkmm 3 desktop application for a small coffee and donut shop. Create products (coffee with darkness and shots, donuts with frosting and filling), create customers, place orders, and then fill, pay for or discard each order. Lists of customers, products and orders are available from the View menu and toolbar.

![JADE logo](assets/logo.png)

## Layout

- `product.*`, `java.*`, `donut.*`, `frosting.h`, `filling.h`, `shot.h` - products
- `customer.*`, `order.*`, `store.*` - shop model
- `mainwin.*`, `main.cpp` - gtkmm GUI
- `assets/` - toolbar icons and logo (loaded at run time)
- `Scrum_JADE_sprint_2.ods` - sprint planning spreadsheet

## Dependencies

- C++17 compiler and `make`
- gtkmm 3.0 development files and `pkg-config`:
  - Debian/Ubuntu: `sudo apt install build-essential libgtkmm-3.0-dev pkg-config`
  - Fedora: `sudo dnf install gcc-c++ gtkmm30-devel`
  - macOS: `brew install gtkmm3 pkg-config`

## Build and run

```
make
./main        # run from the repository root: images load from assets/ relative to the working directory
make clean
```
