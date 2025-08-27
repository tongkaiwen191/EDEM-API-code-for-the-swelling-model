EDEM API Code for Swelling Model

This repository provides a custom swelling model implemented using the Altair EDEM API. The model dynamically updates particle properties such as radius, mass, and contact parameters during the simulation to capture swelling behavior under different conditions.

Features

Implements a user-defined swelling law based on moisture content, dry density and time.

Automatically updates particle size and related material properties during simulations.

Easily integrates into any EDEM project via a compiled custom model DLL.

Applications

Swelling behavior of bentonite, montmorillonite, and other clay-rich soils.

Coupled moisture-driven or chemical-induced swelling simulations.

Analysis of porosity evolution and stress–strain response in granular assemblies.

Getting Started

Compile the source code into a dynamic library (.dll) using Visual Studio or CMake.

Add the compiled DLL to your EDEM project under Custom Models.
