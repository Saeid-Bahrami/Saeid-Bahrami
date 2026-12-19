<div align="center">

  <a href="https://saeidbahrami.com">
    <img src="banner.jpg" alt="Saeid Bahrami - Scientific Machine Learning & Thermo-Fluid Physics Banner" width="100%" style="border-radius: 8px;" />
  </a>

  <br />
  <br />

  [![Research - BSC](https://img.shields.io/badge/Research-BSC%20%7C%20Barcelona%20Supercomputing%20Center-0054A6?style=for-the-badge&logo=cpu-filled&logoColor=white)](https://www.bsc.es)
  [![Education - Grenoble INP](https://img.shields.io/badge/M.Sc.-Fluid%20Mechanics%20%7C%20Grenoble%20INP-009A44?style=for-the-badge&logo=education&logoColor=white)](https://www.grenoble-inp.fr)
  [![Patent - US11124953B2](https://img.shields.io/badge/US%20Patent-US11124953B2-D2691E?style=for-the-badge&logo=lighthouse&logoColor=white)](https://patents.google.com/patent/US11124953B2/en)

  <br />

  [![Numerical Verification](https://github.com/Saeid-Bahrami/SciML-Thermo-Fluid/actions/workflows/verify.yml/badge.svg)](https://github.com/Saeid-Bahrami/SciML-Thermo-Fluid/actions/workflows/verify.yml)
  [![Neuro-Symbolic Verification CI](https://github.com/Saeid-Bahrami/NeuroSymbolic-Constrained-RL/actions/workflows/verify.yml/badge.svg)](https://github.com/Saeid-Bahrami/NeuroSymbolic-Constrained-RL/actions/workflows/verify.yml)

</div>

<div align="center">
  <h3>Scientific Machine Learning (SciML), Neural Operators & Constraint-Checked RL for Sustainable Energy Systems</h3>
</div>

My work combines computational fluid dynamics (CFD), scientific machine learning (SciML), and safe sequential decision-making for sustainable thermal-energy systems and the green transition. I develop verified classical PDE baselines alongside **Fourier Neural Operators (FNO)**, **explicit physical residual audits**, and **W3C SHACL constraint-checked reinforcement learning** in pure PyTorch.

<br />

> **Research Focus & Methodology**
>
> **1. Physics-Audited Neural Operators:** Classical PDE solvers enforce discrete conservation laws to machine precision but incur iterative per-query costs during parametric sweeps and inverse design. I pair verified finite-difference Navier-Stokes/energy baselines with **FNO-2D** surrogates that amortize offline training costs across fast CPU forward passes, while auditing predicted velocity and temperature fields against continuity and no-slip boundary residuals.
>
> **2. Constraint-Checked Reinforcement Learning:** Standard RL agents violate hard physical and operational rules during online exploration. I couple pure-PyTorch **Action-Masked PPO** with **Brick v1.3 / BOT RDF knowledge graphs** and **W3C SHACL** action masks to achieve zero hard-constraint violations during both training and held-out evaluation under partial observability.

Interactive web tools (no local installation required):

* **Neural Operator CFD Lab (FNO-2D):** [saeidbahrami.com/AI-CFDLab](https://saeidbahrami.com/AI-CFDLab)
* **Classical Numerical CFD Lab (Spectral IMEX-AB3 / Pyodide):** [saeidbahrami.com/cfd-lab](https://saeidbahrami.com/cfd-lab)
* **Interactive CFD & SciML Notes:** [saeidbahrami.com/cfd-sciml-notes](https://saeidbahrami.com/cfd-sciml-notes)

---

### Background & Credentials

* **Research Engineer (CFD & HPC Workflows)**, Barcelona Supercomputing Center (BSC), 2024
* **M.Sc. in Fluid Mechanics & Energetics**, Grenoble INP - ENSE3, France
* **Inventor**, [US Patent 11,124,953 B2](https://patents.google.com/patent/US11124953B2/en) (Anti-leak system for sanitary appliances)

---

### Software Architecture

Numerical solvers, automated verification tests, physical diagnostics, constrained RL experiments, and cloud inference serving are decoupled across three reproducible, CI-verified repositories:

```text
[github.com/Saeid-Bahrami/](https://github.com/Saeid-Bahrami/)
├── SciML-Thermo-Fluid/                                 # Verified PDE Solvers, Diagnostics & FNO Training
│   ├── .github/
│   │   └── workflows/
│   │       └── verify.yml                              # GitHub Actions CI (pytest invariants + CLI smoke)
│   ├── tests/
│   │   └── test_cavity_solver.py                       # Mass conservation, WALE, refinement & Ghia 1982 tests
│   ├── notebooks/                                      # Interactive CFD & SciML notebooks
│   │   ├── phase3_1_autodiff_stretched_grid.ipynb      # 1D AD, stretched grids & PINNs
│   │   └── phase3_2_pinns_to_fno.ipynb                 # PINNs to FNO-1D (Burgers benchmark)
│   ├── lid_driven_cavity_solver.py                     # Spectral IMEX-AB3, WALE LES & Ghia 1982 benchmark
│   ├── generate_parametric_cfd.py                      # 2D Boussinesq NS/energy solver & LHS generator
│   ├── train_fno.py                                    # PyTorch FNO-2D training & pickle-free exporter
│   ├── physics_audit.py                                # Continuity & wall no-slip residual diagnostics
│   ├── requirements.txt                                # Pinned lightweight solver & CI dependencies
│   ├── requirements-train.txt                          # Pinned offline PyTorch/FNO-2D training dependencies
│   └── README.md                                       # Formulation, CI verification & trade-off analysis
│
├── NeuroSymbolic-Constrained-RL/                       # SHACL-Masked PPO & Semantic Knowledge Graph Control
│   ├── .github/
│   │   └── workflows/
│   │       └── verify.yml                              # GitHub Actions CI (7 pytest invariants + JSON audit)
│   ├── ontology/
│   │   ├── building_kg.ttl                             # Brick v1.3 + BOT topology (3.2m x 3.2m x 3.0m zone)
│   │   └── safety_constraints.ttl                      # 3 formal W3C SHACL-SPARQL safety/IAQ/energy shapes
│   ├── src/
│   │   ├── building_env.py                             # 24h RC thermal + CO2 Gymnasium env & partial sensing
│   │   ├── kg_shield.py                                # rdflib + pyshacl + SPARQL trace & bit-exact fast mask
│   │   ├── masked_ppo.py                               # Pure-PyTorch Action-Masked PPO, Unconstrained PPO & A2C
│   │   ├── proposal_engine.py                          # Domain critics, proposal JSON & override projection
│   │   └── fno_bridge.py                               # Offline schema/tensor bridge to AI-CFDLab FNO-2D
│   ├── experiments/
│   │   ├── run_benchmark.py                            # Deterministic seed=42 4-way benchmark & plot generator
│   │   └── results/                                    # demo_scenarios.json (18.55 KB) & benchmark PNG plots
│   ├── tests/
│   │   └── test_neurosymbolic_twin.py                  # RDF, 100-state pyshacl equivalence, physics & PPO tests
│   ├── requirements.txt                                # Lightweight CPU dependencies (torch, rdflib, pyshacl)
│   └── README.md                                       # Equations, 4-way benchmark results & limitations
│
└── HVAC_Surrogate_Project/                             # Cloud FNO-2D CPU Inference Microservice
    ├── app.py                                          # FastAPI REST endpoint for CPU FNO-2D inference
    ├── Dockerfile                                      # CPU-optimized container specification
    ├── requirements.txt                                # Pinned microservice runtime dependencies
    ├── weights_real_v2.npz                             # Compressed NumPy weight archive (pickle-free)
    └── README.md                                       # Deployment setup & Docker verification
```

* Offline PDE simulation, CI-verified numerical invariants, and PyTorch model training stay isolated in `SciML-Thermo-Fluid`, exporting weights to a pickle-free NumPy archive (`.npz`).
* `NeuroSymbolic-Constrained-RL` builds a Brick v1.3 / BOT and W3C SHACL constraint-checked RL layer over the same $3.2\text{ m} \times 3.2\text{ m}$ thermal enclosure, connecting offline to the FNO-2D input schema via `src/fno_bridge.py`.
* The companion FastAPI microservice (`HVAC_Surrogate_Project`) caches weights in RAM on startup and returns predicted `(Vx, Vy, T)` fields to the browser frontend for interactive inspection and post-hoc physical residual auditing.

---

<div align="center">
  <h3>Academic Collaborations & Research</h3>
</div>

<div align="center">
  <p>I combine verified numerical PDE solvers with physics-audited neural operators and constraint-checked reinforcement learning for sustainable thermal-fluid and energy systems, and I welcome open-science discussions.</p>
  <p>
    • <a href="https://saeidbahrami.com"><b>Explore My Portfolio & Web Labs</b></a>
      •  
    <a href="mailto:mail@saeidbahrami.com"><b>Email Me</b></a>
  </p>
</div>
