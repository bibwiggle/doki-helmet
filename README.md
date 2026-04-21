# Doki Helmet

A fully mechanical helmet inspired by the Dokkaebi of Korean folklore, filtered through the design language of Iron Man, Power Rangers, and Titanfall. The goal is armor that feels dynamic and alive — not just worn, but animated.

![Doki Helmet](https://dokidesigns.com/dokihelmet)

## Concept

The Dokkaebi is a creature from Korean mythology — mischievous, powerful, and otherworldly. This helmet interprets that spirit through a modern mechanical lens:

- The **creature's mouth** serves as the primary visor window, following Power Rangers design philosophy where the face mask becomes the viewing port
- **Layered panel articulation** draws from Iron Man's suit assembly and Titanfall's visor mechanics to make the helmet feel alive when it opens and closes
- The result is a wearable piece that tells a story through movement, not just shape

## Mechanical Systems

### Cheek Mechanism
A **four-bar linkage** system controls the cheek panels, opening and closing them in a precise, dramatic arc. The linkage constrains the motion to a clean sweep — functional clearance and visual flair at the same time.

### Chin Mechanism
A **bevel gear** system drives the lower jaw, translating rotational input into articulation of the chin panels.

## Tools & Components

| Tool / Component | Role |
|---|---|
| Autodesk Fusion 360 | CAD modeling and assembly |
| 3D Printing | Prototyping and fabrication |
| Arduino | Electronics and servo control |
| SG90 Micro Servo (Tower Pro) | Actuating the mechanical panels |

## Repository Structure

```
doki-helmet/
└── fusion360/
    └── Dokaebi helmet.f3z   # Main Fusion 360 project file
```

The `.f3z` file contains the full Fusion 360 assembly, including:
- The primary Dokaebi helmet design
- Referenced Deathstroke helmet geometry
- SG90 servo motor component

## Status

Proof-of-concept prototype complete — 3D-printed lower half and mechanical subsystems validated.

## Creator

**Junu Lee** — [dokidesigns.com](https://dokidesigns.com)
