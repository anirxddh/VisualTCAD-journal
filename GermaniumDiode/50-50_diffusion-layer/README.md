# Germanium Diode (50-50 Equal Diffusion Layer)

## AIM

To construct a **Germanium PN Junction Diode with 50-50 equal diffusion layers** using Visual TCAD and analyze its **I-V characteristics under forward and reverse bias**, along with calculation of **static resistance**.

---

## THEORY

A **PN Junction Diode** is a two-terminal semiconductor device formed by joining **P-type** and **N-type** semiconductor materials.

- In **forward bias** (P → +ve, N → -ve), the depletion region narrows and current increases exponentially due to carrier diffusion.
- In **reverse bias** (P → -ve, N → +ve), the depletion region widens and only a small reverse saturation current flows.

For a **symmetrical 50-50 diffusion junction**:

- Doping is distributed equally on both sides of the junction.
- The depletion region forms approximately at the center.
- Electric field distribution becomes balanced.
- Carrier diffusion occurs more uniformly compared to point contact structures.

Germanium differs from Silicon because:

- Germanium has lower band gap energy (~0.66 eV).
- Carrier mobility is higher.
- Forward conduction begins earlier.
- Reverse leakage current is comparatively higher.

Compared to point contact structures:

- Current flow is smoother and more distributed.
- Electric field concentration is lower.
- Device behavior becomes more stable and symmetric.

---

## DEVICE STRUCTURE

<p align="center">
  <img src="diodesimulationstructure.PNG" width="500">
</p>

- Substrate: Germanium (Ge).
- Anode: Aluminium (Al).
- Cathode: Aluminium (Al).
- Symmetrical 50-50 PN junction formed across substrate.
- Uniform diffusion profile used.

---

## DEVICE PARAMETERS

### Geometrical Dimensions

- Substrate: 2 µm × 2 µm.
- Anode Contact: 2 µm × 0.1 µm.
- Cathode Contact: 2 µm × 0.1 µm.

---

### Materials Used

- Substrate: Germanium (Ge).
- Anode: Aluminium (Al).
- Cathode: Aluminium (Al).

---

### Doping Profiles

1. **Upper P-type Region**:
   - Doping Type: P-type.
   - Dopant Species: Acceptor.
   - Concentration: \(1 \times 10^{18} \, cm^{-3}\).
   - Profile: Uniform.

2. **Lower N-type Region**:
   - Doping Type: N-type.
   - Dopant Species: Donor.
   - Concentration: \(1 \times 10^{18} \, cm^{-3}\).
   - Profile: Uniform.

3. **Junction Type**:
   - Equal diffusion layer junction.
   - Symmetrical doping distribution.

---

### Mesh Parameters

- Uniform mesh used throughout substrate region.
- Higher mesh refinement applied near junction interface.
- Average mesh size: ~0.1 µm near depletion region.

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
   - Top Anode contact.
   - Bottom Cathode contact.
3. Assign region labels.
4. Apply doping:
   - Upper region → P-type.
   - Lower region → N-type.
5. Save drawing file in **.drw format**.
6. Perform mesh refinement near junction.
7. Save mesh file in **.tif format**.
8. Open **Device Simulation**.
9. Load the generated mesh structure.
10. Apply bias conditions:

- Anode: Voltage sweep (0 → 1V, step 0.05V).
- Cathode: Ground (0V).

11. Run simulation and export results.

---

## MESH ANALYSIS

<p align="center">
  <img src="diodemeshimage.PNG" width="500">
</p>

- Fine mesh density is concentrated near the PN junction.
- Uniform meshing ensures balanced carrier transport analysis.
- Mesh refinement improves electric field and depletion region calculations.

---

## RESULTS

### Forward Bias Characteristics

<p align="center">
  <img src="forward bias graph.PNG" width="500">
</p>

- Current increases exponentially after threshold region.
- Germanium diode conducts at lower voltage compared to Silicon diode.
- Smooth current increase indicates balanced junction formation.

---

### Reverse Bias Characteristics

<p align="center">
  <img src="reverse bias graph.PNG" width="500">
</p>

- Reverse current remains relatively small.
- Slightly larger leakage current is observed due to Germanium material properties.

---

### Observation Tables

#### Forward Bias Data

<p align="center">
  <img src="forwardbiasdata.PNG" width="500">
</p>

- Forward Bias → P (Anode to Substrate) and I(e) (Anode to Substrate).  
  <br>
  Where I(e) → electron current dominates during forward conduction.

---

#### Reverse Bias Data

<p align="center">
  <img src="reversebiasdata.PNG" width="500">
</p>

- Reverse Bias → P (Anode to Substrate) and I(h) (Anode to Substrate).  
  <br>
  Where I(h) → hole current dominates during reverse bias minority carrier conduction.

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
I1 = 0.004597 A.

V2 = 1.0 V.  
I2 = 0.006705 A.

Substituting:

Rf = (1.0 - 0.9) / (0.006705 - 0.004597).  
Rf = 0.1 / 0.002108.

Rf ≈ 47.4 Ω.

---

## OBSERVATION / INFERENCE

- Germanium diode conducts earlier due to lower band gap energy.
- Symmetrical diffusion creates balanced electric field distribution.
- Current increases smoothly because of uniform junction area.
- Reverse leakage current is comparatively higher than Silicon structures.
- Static resistance is lower because Germanium offers higher carrier mobility.

---

## RESULT

- Germanium 50-50 diffusion diode successfully simulated using Visual TCAD.
- I-V characteristics obtained for both forward and reverse bias conditions.
- Lower threshold voltage observed compared to Silicon diode structures.
- Static resistance calculated ≈ **47.4 Ω**.