# ANSYS FEM Labs — Yacht Mast Rig Buckling & Chladni Violin Plate Modal Analysis

![FEA & Simulation](https://img.shields.io/badge/Domain-FEA%20%26%20Simulation-0EA5E9?style=for-the-badge)
![ANSYS Mechanical](https://img.shields.io/badge/FEA-ANSYS%20Mechanical%202026%20R1-FFB71B?style=for-the-badge)
![Python Automation](https://img.shields.io/badge/Automation-Python%20%2B%201920x1080%20Visual%20QA-10B981?style=for-the-badge)

> **Executive Summary** — Automated structural, eigenvalue buckling, and modal vibration Finite Element Analysis studies completed at **HAW Hamburg** using **ANSYS Workbench / Mechanical (2026 R1)** and Python post-processing:
> 1. **FEM Lab 4 — Yacht Mast Rig:** Combined bending, axial compression, shroud preload optimization, and eigenvalue buckling under operational sailing loads.
> 2. **FEM Lab 5 — Chladni Violin Plate:** Free-free modal vibration analysis (`SHELL281`) comparing isotropic Glass vs. orthotropic Spruce natural frequencies and Chladni nodal patterns (`Fig01–Fig13`).

---

## 1. FEM Lab 4 — Yacht Mast Rig Structural FEA & Buckling

Evaluated combined bending + axial compression stress distribution, shroud cable slack/taut preload windows, force balance, and Mode 1 eigenvalue buckling of a yacht mast rig (`yacht_mast_rig.step`).

<table>
  <tr>
    <td width="50%" align="center">
      <img src="assets/lab4_yacht_mast/01_rig_geometry_and_bcs.png" alt="Rig Geometry and BCs" /><br/>
      <sub><b>01</b> — Rig Geometry & Boundary Conditions.</sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/lab4_yacht_mast/03_deformed_shape_optimal_preload.png" alt="Deformed Shape Optimal Preload" /><br/>
      <sub><b>03</b> — Deformed Shape under Optimal Shroud Preload.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="assets/lab4_yacht_mast/05a_mast_combined_stress_opt.png" alt="Mast Combined Stress Optimal" /><br/>
      <sub><b>05a</b> — Mast Combined Stress (Optimal Preload).</sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/lab4_yacht_mast/05b_mast_combined_stress_max.png" alt="Mast Combined Stress Max" /><br/>
      <sub><b>05b</b> — Mast Combined Stress (Peak Sailing Load).</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="assets/lab4_yacht_mast/06b_eigenvalue_buckling_mode1_iso.png" alt="Eigenvalue Buckling Mode 1" /><br/>
      <sub><b>06b</b> — Eigenvalue Buckling Mode 1 (Isometric).</sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/lab4_yacht_mast/Lab4_Force_Balance_and_Buckling.png" alt="Force Balance and Buckling" /><br/>
      <sub><b>Summary</b> — Force Balance & Buckling Verification.</sub>
    </td>
  </tr>
</table>

---

## 2. FEM Lab 5 — Chladni Violin Plate Modal Analysis (`SHELL281`)

Executed automated modal analysis on a sculpted violin plate (`violin_chladni_surface.step`) with quadratic `SHELL281` elements, comparing isotropic **Glass** vs. orthotropic **Spruce** eigenmodes and Chladni nodal lines across 13 standardized `1920×1080` figures.

<table>
  <tr>
    <td width="50%" align="center">
      <img src="assets/lab5_chladni_violin/Fig01_FEA_Mesh_SHELL281.png" alt="SHELL281 Mesh" /><br/>
      <sub><b>Fig. 01</b> — Quadratic <code>SHELL281</code> FEA Mesh.</sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/lab5_chladni_violin/Fig02_Glass_Mode07_Nodal.png" alt="Glass Mode 07" /><br/>
      <sub><b>Fig. 02</b> — Isotropic Glass — Mode 07 Chladni Nodal Pattern.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="assets/lab5_chladni_violin/Fig04_Glass_Mode09_Nodal.png" alt="Glass Mode 09" /><br/>
      <sub><b>Fig. 04</b> — Isotropic Glass — Mode 09 Chladni Nodal Pattern.</sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/lab5_chladni_violin/Fig08_Spruce_Mode07_Nodal.png" alt="Spruce Mode 07" /><br/>
      <sub><b>Fig. 08</b> — Orthotropic Spruce — Mode 07 Chladni Nodal Pattern.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="assets/lab5_chladni_violin/Fig10_Spruce_Mode09_Nodal.png" alt="Spruce Mode 09" /><br/>
      <sub><b>Fig. 10</b> — Orthotropic Spruce — Mode 09 Chladni Nodal Pattern.</sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/lab5_chladni_violin/Fig13_Spruce_Mode12_Nodal.png" alt="Spruce Mode 12" /><br/>
      <sub><b>Fig. 13</b> — Orthotropic Spruce — Mode 12 Chladni Nodal Pattern.</sub>
    </td>
  </tr>
</table>

---

<p align="center">
  <a href="https://github.com/TalalAhmed-not">← Back to Talal Ahmed's Engineering Portfolio</a> ·
  <a href="https://www.linkedin.com/in/talal-ahmed3135/">LinkedIn</a>
</p>
