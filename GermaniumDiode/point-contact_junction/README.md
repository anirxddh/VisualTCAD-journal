# Germanium Diode (Point Contact)

## AIM

To construct a **Germanium Point Contact Diode** using Visual TCAD and analyze its **I-V characteristics under forward and reverse bias**, along with calculation of **static resistance**.

---

## THEORY

A **PN Junction Diode** is a two-terminal semiconductor device formed by joining **P-type** and **N-type** semiconductor materials.

- In **forward bias** (P → +ve, N → -ve), the depletion region narrows and current increases exponentially due to carrier diffusion.
- In **reverse bias** (P → -ve, N → +ve), the depletion region widens and only a small reverse saturation current flows.

A **Point Contact Diode** is formed by creating a highly localized junction between a metal contact and semiconductor material.

- Junction area is extremely small.
- Electric field becomes concentrated near the contact region.
- Junction capacitance remains low.
- Carrier transport becomes faster.

Germanium diodes differ from Silicon diodes because:

- Germanium has lower band gap energy (~0.66 eV).
- Forward conduction starts earlier.
- Leakage current is comparatively higher.
- Cut-off voltage is lower (~0.2V – 0.3V theoretically).

Compared to uniform PN junction structures:

- Current conduction is sharper.
- Switching response becomes faster.
- Localized junction creates stronger carrier injection.

---

## DEVICE STRUCTURE

<p align="center">
  <img src="diode-structure.png" width="500">
</p>

- Substrate: Germanium (Ge).
- Anode: Aluminium (Al).
- Cathode: Aluminium (Al).
- Point contact junction formed near the top contact region.
- Gaussian doping profile applied near junction region.

---

## DEVICE PARAMETERS

### Geometrical Dimensions

- Substrate: 2 µm × 2 µm.
- Anode Contact: 1 µm × 0.1 µm.
- Cathode Contact: 1 µm × 0.1 µm.

---

### Materials Used

- Substrate: Germanium (Ge).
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

3. **Heavily Doped P-type Point Contact Region**:
   - Doping Type: P-type.
   - Dopant Species: Acceptor.
   - Peak Concentration: \(2 \times 10^{18} \, cm^{-3}\).
   - Profile: Gaussian.
   - Y-characteristic Length: 0.25 µm.
   - X-Y Ratio: 1.

---

### Mesh Parameters

- Maximum mesh size in substrate region: ~0.4 µm.
- Metal contact mesh size: ~0.1 µm.
- Junction region refined multiple times for better accuracy.

---

### Simulation Parameters

- Voltage Sweep (Anode): 0 V → 1 V.
- Step Voltage: 0.05 V.
- Cathode Voltage: 0 V (Ground).

---

## PROCEDURE / SETUP

1. Open **Visual TCAD → Device Drawing**.
2. Create regions:
   - Germanium substrate.
   - Anode contact.
   - Cathode contact.
3. Assign region labels.
4. Apply doping profiles:
   - Uniform N-type substrate.
   - Gaussian P-type point contact region.
5. Save the drawing file as **.drw format**.
6. Perform mesh refinement with dense meshing near junction.
7. Save the mesh file in **.tif format**.
8. Open **Device Simulation**.
9. Load the generated mesh structure.
10. Apply bias conditions:

- Anode: Voltage sweep (0 → 1V, step 0.05V).
- Cathode: Ground (0V).

11. Run simulation and export the results.

---

## MESH ANALYSIS

<p align="center">
  <img src="mesh-analysis-simulation.png" width="500">
</p>

- Fine mesh density is observed near the junction region.
- Sparse mesh is maintained in bulk region to reduce computational complexity.
- Accurate meshing improves carrier transport calculations and electric field distribution analysis.

---

## RESULTS

### Forward Bias Characteristics

<p align="center">
  <img src="forward_bias_graph.png" width="500">
</p>

- Current increases rapidly after threshold region.
- Germanium diode conducts earlier compared to Silicon diode.
- Higher carrier mobility results in stronger current conduction.

---

### Reverse Bias Characteristics

<p align="center">
  <img src="reverse bias graph.PNG" width="500">
</p>

- Reverse current remains comparatively small.
- Slight increase in reverse leakage current is observed due to lower band gap of Germanium.

---

### Observation Table

<p align="center">
  <img src="observation_table.png" width="500">
</p>

- Forward Bias → P (Anode to Substrate) and I(e) (Anode to Substrate).  
  <br>
  Where I(e) → electron current dominates during forward conduction.

- Reverse Bias → P (Anode to Substrate) and I(h) (Anode to Substrate).  
  <br>
  Where I(h) → hole current dominates in reverse bias due to minority carrier behavior.

---

## CALCULATION

### Static Resistance (Rf)

Static resistance is given by:

Rf = (V2 - V1) / (I2 - I1)

Where:

- V = Voltage across diode.
- I = Current through diode.

Selecting two points from forward bias region:

V1 = 0.9 V.  
I1 = 0.002857 A.

V2 = 1.0 V.  
I2 = 0.003481 A.

Substituting:

Rf = (1.0 - 0.9) / (0.003481 - 0.002857).  
Rf = 0.1 / 0.000624.

Rf ≈ 160 Ω.

---

## OBSERVATION / INFERENCE

- Germanium diode shows earlier conduction compared to Silicon diode.
- Point contact structure creates highly localized carrier injection.
- Lower band gap of Germanium increases carrier mobility.
- Reverse leakage current is higher compared to Silicon structures.
- Static resistance is low due to strong forward conduction.

---

## RESULT

- Germanium Point Contact Diode successfully simulated using Visual TCAD.
- I-V characteristics obtained for forward and reverse bias conditions.
- Cut-off voltage observed lower than Silicon diode characteristics.
- Static resistance calculated ≈ **160 Ω**.

---