# Silicon Diode (Point Contact)

---

## AIM

To construct a **Silicon Point Contact Diode** using Visual TCAD and analyze its **I-V characteristics under forward and reverse bias**, along with calculation of **static resistance**.

---

## THEORY

A **PN Junction Diode** is a two-terminal semiconductor device formed by joining **P-type** and **N-type** materials.

- In **forward bias** (P → +ve, N → -ve), the depletion region narrows and current increases exponentially due to carrier diffusion.
- In **reverse bias** (P → -ve, N → +ve), the depletion region widens and only a small **reverse saturation current** flows.

A **Point Contact Diode** is formed by creating a very small contact between a metal and a semiconductor, resulting in a highly localized PN junction.

- The junction area is extremely small.
- Junction capacitance is low.
- Switching speed is high.
- Electric field is highly concentrated near the contact region.

Compared to a conventional PN junction diode:

- Current conduction is sharper.
- Turn-on behavior is more abrupt.

---

## DEVICE STRUCTURE

<p align="center">
  <img src="diode-structure.jpeg" width="500">
</p>

- Substrate: Silicon (Body).
- Anode: Aluminium (Al).
- Cathode: Aluminium (Al).
- Highly non-uniform junction is formed at the contact point.
- Gaussian doping applied near the contact region.

---

## DEVICE PARAMETERS

### Geometrical Dimensions

- Substrate (Body): 2 µm × 2 µm.
- Anode Contact: 1 µm × 0.1 µm.
- Cathode Contact: 1 µm × 0.2 µm.

---

### Materials Used

- Substrate: Silicon (Si).
- Anode: Aluminium (Al).
- Cathode: Aluminium (Al).

---

### Doping Profiles

1. **Lightly Doped N-type Substrate**:
   - Doping Type: N-type.
   - Dopant Species: Donor.
   - Concentration: \(1 \times 10^{16} \, cm^{-3}\).
   - Profile: Uniform.

2. **Heavily Doped N-type Region**:
   - Doping Type: N-type.
   - Dopant Species: Donor.
   - Concentration: \(1 \times 10^{18} \, cm^{-3}\).
   - Profile: Uniform.

3. **Heavily Doped P-type Region (Point Contact Region)**:
   - Doping Type: P-type.
   - Dopant Species: Acceptor.
   - Peak Concentration: \(2 \times 10^{18} \, cm^{-3}\).
   - Profile: Gaussian.
   - Y-characteristic Length: 0.25 µm.
   - X-Y Ratio: 1.

---

### Mesh Parameters

- Maximum mesh size (substrate): ~0.4 µm.
- Metal regions mesh size: ~0.1 µm.
- Junction region: Refined multiple times for high density mesh.

---

### Simulation Parameters

- Voltage Sweep (Anode): 0 V → 1 V.
- Step Size: 0.05 V.
- Cathode Voltage: 0 V (Ground).

---

## PROCEDURE / SETUP

1. Open **Visual TCAD → Device Drawing**.
2. Create regions:
   - Body (Silicon).
   - Anode (localized top contact).
   - Cathode (bottom contact).
3. Assign region labels.
4. Apply doping:
   - N-type (uniform substrate).
   - P-type (Gaussian near anode region).
5. Save the drawing file as **.drw format**.
6. Perform mesh refinement with higher density near the junction.
7. Save the mesh file in **.tif format**.
8. Open **Device Simulation**.
9. Load the saved mesh with **.tif format** file.
10. Apply bias:

- Anode: Voltage sweep (0 → 1V, step 0.05V).
- Cathode: Ground (0V).

11. Run the simulation and export results.

---

## MESH ANALYSIS

<p align="center">
  <img src="mesh-analysis-simulation.jpeg" width="500">
</p>

- Extremely dense mesh is observed near the point contact region.
- Sparse mesh is used in the bulk region to reduce computation time.
- Fine meshing improves accuracy in carrier transport calculations.

---

## RESULTS

### Forward Bias Characteristics

<p align="center">
  <img src="forward-bias-graph.jpeg" width="500">
</p>

- Current increases sharply after threshold voltage.
- Much higher current is observed compared to uniform junction diode.
- Indicates strong carrier injection at localized junction.

---

### Reverse Bias Characteristics

<p align="center">
  <img src="reverse-bias-graph.jpeg" width="500">
</p>

- Reverse current remains very small.
- Slight variation occurs due to strong localized electric field.

---

### Observation Table

<p align="center">
  <img src="obs-table.jpeg" width="500">
</p>

- Forward Bias → P (Anode to Body) and I(e) (Anode to Body).  
  <br>
  Where I(e) → electron current dominates in forward conduction.

- Reverse bias → P (Anode to Body) and I(h) (Anode to Body).  
  <br>
  Where I(h) - hole current dominates in reverse bias working (minority behavior).

(P.S - I forgor about highlighting each table respectively and taking the screenshot :P)

---

## CALCULATION

### Static Resistance (Rf)

Static resistance is given by:

Rf = (V2 - V1) / (I2 - I1)

Where:

- V = Voltage across diode
- I = Current through diode

Selecting two points from forward bias region:

V1 = 0.9 V.  
I1 = 1.5 × 10⁻⁴ A.

V2 = 1.0 V.  
I2 = 5.8 × 10⁻⁴ A.

Substituting:

Rf = (1.0 - 0.9) / (5.8×10⁻⁴ - 1.5×10⁻⁴).  
Rf = 0.1 / (4.3×10⁻⁴).

Rf ≈ 232 Ω.

---

## OBSERVATION / INFERENCE

- Forward current increases sharply due to localized junction formation.
- Point contact creates high electric field concentration.
- Static resistance is significantly lower than uniform junction diode.
- Carrier transport is faster due to reduced junction area.
- Device shows characteristics suitable for high-speed applications.

---

## RESULT

- Point contact diode successfully simulated using TCAD.
- I-V characteristics obtained for forward and reverse bias.
- Cut-off voltage observed ≈ **0.6 – 0.7 V**.
- Static resistance calculated ≈ **232 Ω**.
