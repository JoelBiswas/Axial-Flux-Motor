# Axial-Flux-Motor
This repo contains all of the documentation for a custom Axial Flux Motor that I designed and optimized through simulation. In a traditional induction motor, a circular rotor is surrounded by a concentric stator. This geometry leads to bulky motors, as the stator must, by definition, have a larger diameter than the rotor. An axial-flux motor provides the same amount of power but in a much more compact form factor. The motor designed here features one disc-shaped stator sandwiched between two disc-like rotors, all with the same diameter.

<img width="956" height="588" alt="afm1" src="https://github.com/user-attachments/assets/d4f33264-9ef4-4cd5-9946-5f5133bea6db" />

<img width="917" height="557" alt="afm2" src="https://github.com/user-attachments/assets/d54d8f7b-4c1e-4fe9-b40e-c02149f8fff6" />

## Bill of Materials
View the Bill of Materials [here](https://docs.google.com/spreadsheets/d/1um99Q8psWdzyrdWxXy8ZlloyDOSwwiJQVUL59ZLKdTk/edit?gid=1649894266#gid=1649894266)

<img width="1475" height="397" alt="image" src="https://github.com/user-attachments/assets/ce51a5e5-0d25-4eee-bb3c-140d02ce827d" />

## About the Motor
The motor uses a dual-rotor, single-stator configuration, with the stator positioned between two rotating magnet discs. Each rotor contains 12 permanent magnets, while the stator consists of 9 copper coils arranged in a three-phase configuration. Placing magnets on both sides of the stator allows the magnetic field to interact with the coils from both directions while keeping the motor compact.

Key Specifications
Motor Type: Axial Flux Permanent Magnet (AFPM)
Configuration: Dual rotor, single stator
Nominal Voltage: 12 V
Phases: 3
Permanent Magnets: 12 per rotor (24 total)
Stator Coils: 9
Coil Wire: 18 AWG copper
Turns per Coil: ~70
Rotor Diameter: ~6 in (152 mm)
Stator Thickness: ~0.5 in (12.7 mm)
Construction: Primarily custom-designed and 3D-printed components

The project was built as an exploration of electric motor design, electromagnetism, and mechanical design. The motor's geometry was designed in Onshape, with considerations including magnet placement, coil geometry, rotor-to-stator air gap, bearing and shaft alignment, structural loading, and manufacturability.

## Overview of this Repo
CAD - Contains all CAD files for the motor, as well as a link to the public Onshape document

Simulation - Contains images of mechanical simulations performed on the motor in Fusion 360

STLs - Contains the STLs for all 3D printable parts

Print - Contains sliced files for the FlashForge Adventurer 5M

JOURNAL.md - Contains an overview of my process while designing this project

BOM.csv - A bill of materials in CSV format
