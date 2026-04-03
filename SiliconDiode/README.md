# Silicon Diode

<br>

## FOLDER STRUCTURE

```
SiliconDiode/
│
├── 50-50_diffusion_layer/
│ ├── diode-structure.png
│ ├── forward-bias-graph.png
│ ├── reverse-bias-graph.jpeg
│ ├── mesh_analysis_simulation.png
│ ├── obs-table-forwardbias.png
│ ├── obs-table-reversebias.jpeg
│ └── README.md
│
├── point_contact_junction/
│ ├── diode-structure.jpeg
│ ├── forward-bias-graph.jpeg
│ ├── reverse-bias-graph.jpeg
│ ├── mesh-analysis-simulation.jpeg
│ ├── obs-table.jpeg
│ └── README.md
│
└── README.md (You are Here!)
```

---

<br>

## ABOUT PN JUNCTION

A **PN Junction Diode** is formed by joining **P-type** and **N-type** semiconductor materials.

- In forward bias, the depletion region reduces and current increases exponentially.
- In reverse bias, the depletion region widens and only a small leakage current flows.

The behavior of a diode is heavily dependent on:

- Doping profile.
- Junction geometry.
- Electric field distribution.

---

<br>

## TYPES OF DIODES STUDIED

### 1. 50-50 Equal Diffusion Diode

- Symmetrical doping on both sides.
- Uniform PN junction formation.
- Balanced electric field distribution.
- Represents an ideal textbook diode.

---

### 2. Point Contact Diode

- Extremely small junction area.
- Highly localized doping region.
- Strong electric field concentration.
- Faster and sharper conduction behavior.

---

<br>

## THEORY COMPARISON

### 50-50 Diffusion Diode

- Uniform doping results in gradual carrier diffusion.
- Depletion region forms symmetrically.
- Current increases smoothly.
- Lower carrier injection efficiency at low voltages.

---

### Point Contact Diode

- Gaussian localized doping creates sharp junction.
- Electric field is concentrated at a point.
- Carrier injection is rapid and intense.
- Current rises sharply after threshold.

---

<br>

## EXPERIMENTAL RESULTS

### 50-50 Diffusion Diode

<p align="center">
  <img src="50-50_diffusion_layer/forward-bias-graph.png" width="500">
</p>

<p align="center">
  <img src="50-50_diffusion_layer/reverse-bias-graph.jpeg" width="500">
</p>

- Forward current is extremely small (~10⁻¹⁴ A).
- Smooth exponential rise.
- Reverse current is nearly constant.

---

### Point Contact Diode

<p align="center">
  <img src="point_contact_junction/forward-bias-graph.jpeg" width="500">
</p>

<p align="center">
  <img src="point_contact_junction/reverse-bias-graph.jpeg" width="500">
</p>

- Forward current is significantly higher (~10⁻³ A).
- Sharp turn-on behavior.
- Strong conduction after threshold voltage.

---

<br>

## COMPARISON OF PARAMETERS

| Parameter              | 50-50 Diode | Point Contact Diode  |
| ---------------------- | ----------- | -------------------- |
| Junction Type          | Uniform     | Localized            |
| Doping Profile         | Uniform     | Gaussian (localized) |
| Current Range          | ~10⁻¹⁴ A    | ~10⁻³ A              |
| Turn-on Behavior       | Smooth      | Sharp                |
| Electric Field         | Distributed | Concentrated         |
| Static Resistance (Rf) | ~4.7 TΩ     | ~232 Ω               |

---

<br>

## WHY SUCH A HUGE DIFFERENCE IN Rf?

This is where things get a bit interesting :O

### 50-50 Diode (Rf ≈ 4.7 TΩ)

- Current is extremely low.
- Carrier diffusion is gradual.
- Junction area is large and uniform.
- Voltage change produces very small current change.

→ Result: Very high resistance.

---

### Point Contact Diode (Rf ≈ 232 Ω)

- Current is significantly higher.
- Carrier injection is localized and intense.
- Electric field is highly concentrated.
- Small voltage change produces large current change.

→ Result: Very low resistance.

---

### Core Insight

Both devices use:

- Same material (Silicon).
- Same voltage sweep.
- Same simulation tool.

But:

> Geometry + Doping Distribution = Completely Different Physics.

---

<br>

## THRESHOLD VOLTAGE COMPARISON

- Both diodes show cut-off voltage ≈ **0.6 – 0.7 V**.
- This is because threshold voltage depends primarily on **material (Silicon)**, not structure.
- However, current behavior after threshold differs significantly.

---

<br>

## REAL WORLD APPLICATIONS

### 50-50 Diffusion Diode

- Rectifiers.
- Power electronics.
- General purpose diode circuits.
- Situations requiring stable and predictable behavior.

---

### Point Contact Diode

- High-speed switching circuits.
- RF applications.
- Detection circuits.
- Low capacitance requirements.

---

<br>

## CONCLUSION

Both diodes are fundamentally the same device in terms of material and biasing conditions.

However:

- The **50-50 diffusion diode** behaves like an ideal, stable, textbook diode.
- The **point contact diode** behaves like a high-speed, high-response device.

The key takeaway is:

> Device behavior is not just about material, but how that material is structured and doped while it is manufactured.

A small change in geometry can result in several orders of magnitude difference in current and resistance.

(P.S - The above line actually is actually true, I had to redo the complete process from start to finish everytime there was a error in graph due to poor mesh refining or wrong parameter entered :/ ).
