# Silicon Diode (50-50 Equal Diffusion Layer)

## AIM

To construct a **Silicon PN Junction Diode with 50-50 equal diffusion layers** using Visual TCAD and analyze its **I-V characteristics under forward and reverse bias**, along with calculation of **static resistance**.

---

## THEORY

A **PN Junction Diode** is a two-terminal semiconductor device formed by joining **P-type** and **N-type** materials.

- In **forward bias** (P → +ve, N → -ve), the depletion region narrows and current increases exponentially due to carrier diffusion.
- In **reverse bias** (P → -ve, N → +ve), the depletion region widens and only a small **reverse saturation current** flows.

For a **symmetrical (50-50) junction**:

- Doping is evenly distributed
- Depletion region forms approximately at the center
- Electric field distribution remains balanced

---

## DEVICE STRUCTURE

<p align="center">
  <img src="diode-structure.png" width="500">
</p>

- Substrate: Silicon (Si).
- Anode: Aluminium (Al).
- Cathode: Aluminium (Al).
- Symmetrical PN junction.
- Defined Anode and Cathode contacts.
- Uniform + Uniform doping profiles.

---

## DEVICE PARAMETERS

### Geometrical Dimensions

- Substrate: 2 µm × 2 µm.
- Anode Contact: 1 µm × 0.1 µm.
- Cathode Contact: 1 µm × 0.1 µm.
- Junction: Centrally aligned (50-50 equal diffusion across substrate).

---

### Materials Used

- Substrate: Silicon (Si).
- Anode: Aluminium (Al).
- Cathode: Aluminium (Al).

---

### Doping Profiles

1. **Uniform N-type Region**:
   - Doping Type: N-type.
   - Dopant Species: Donor.
   - Concentration: \(1 \times 10^{16} \, cm^{-3}\).
   - Profile: Uniform.

2. **Uniform P-type Region**:
   - Doping Type: P-type.
   - Dopant Species: Acceptor.
   - Concentration: \(1 \times 10^{18} \, cm^{-3}\).
   - Profile: Uniform.

- The PN junction is formed at the interface of these two uniformly doped regions.
- Equal diffusion results in a symmetrical junction formation.

---

### Mesh Parameters

- Maximum mesh size (substrate): ~0.4 µm.
- Metal regions mesh size: ~0.1 µm.
- Junction region: Refined multiple times to achieve dense mesh.

---

### Simulation Parameters

- Voltage Sweep (Anode): 0 V → 1 V.
- Step Size: 0.05 V.
- Cathode Voltage: 0 V (Ground).

---

## PROCEDURE / SETUP

1. Open **Visual TCAD → Device Drawing**
2. Create regions:
   - Substrate (Silicon)
   - Anode (Aluminium)
   - Cathode (Aluminium)
3. Assign region labels
4. Apply doping:
   - N-type (Uniform)
   - P-type (Uniforn)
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
  <img src="mesh_analysis_simulation.png" width="500">
</p>

- Dense mesh near junction improves accuracy.
- Sparse mesh elsewhere reduces computation load.
- The more mesh you do the better finer tuning occurs inside TCAD.

---

## RESULTS

### Forward Bias Characteristics

<p align="center">
  <img src="forward-bias-graph.png" width="500">
</p>

- Current increases exponentially after ~0.6V.
- Confirms diode conduction behavior.

---

### Reverse Bias Characteristics

<p align="center">
  <img src="reverse-bias-graph.jpeg" width="500">
</p>

- Current remains very small and nearly constant.
- Represents reverse saturation current.

---

### Observation Tables

#### Forward Bias

<p align="center">
  <img src="obs-table-forwardbias.png" width="500">
</p>

- Forward Bias → P (Anode to Body) and I(e) (Anode to Body).
  <br>
  Where I(e) → electron current dominates in forward bias working.

#### Reverse Bias

<p align="center">
  <img src="obs-table-reversebias.jpeg" width="500">
</p>

- Reverse bias → P (Anode to Body) and I(h) (Anode to Body).  
  <br>
  Where I(h) - hole current dominates in reverse bias working (minority behavior).

---

## CALCULATION

### Static Resistance (Rf):

Static resistance is given by:

Rf = (V2 - V1) / (I2 - I1)

Where:

- V = Voltage across diode
- I = Current through diode

Selecting two points from forward bias region:

V1 = 0.8 V  
I1 = 1.0 × 10⁻¹⁴ A

V2 = 1.0 V  
I2 = 5.2 × 10⁻¹⁴ A

Substituting:

Rf = (1.0 - 0.8) / (5.2×10⁻¹⁴ - 1.0×10⁻¹⁴)  
Rf = 0.2 / (4.2×10⁻¹⁴)

Rf ≈ 4.76 × 10¹² Ω

---

### Final Value:

Rf ≈ 4.7 T Ω

Why such a high value? Basically, TCAD here behaves like a ideal/low-current diode model, moreover our Ampere values are in e^-14 ranges. This means we are calculating slop in a low conduction range.

(P.S - I was scared when I calculated Rf as well for the first time.)

---

## OBSERVATION / INFERENCE

- Forward bias shows **exponential increase in current**.
- Reverse bias current remains **negligibly small**.
- Symmetrical diffusion results in **centered depletion region**.
- Mesh refinement improves simulation accuracy.
- Carrier transport dominated by **diffusion mechanism**.

---

## RESULT

- Silicon diode successfully simulated using TCAD.
- I-V characteristics obtained for both biasing conditions.
- Cut-off voltage ≈ **0.6 – 0.7 V**.
- Static resistance evaluated from forward bias region.
