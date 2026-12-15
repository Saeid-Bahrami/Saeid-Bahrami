<div align="center">

  <a href="https://saeidbahrami.com">
    <img src="banner.jpg" alt="Saeid Bahrami - Scientific Machine Learning & Thermo-Fluid Physics Banner" width="100%" style="border-radius: 8px;" />
  </a>

  <br />
  <br />

  [![Research - BSC](https://img.shields.io/badge/Research-BSC%20%7C%20Barcelona%20Supercomputing%20Center-0054A6?style=for-the-badge&logo=cpu-filled&logoColor=white)](https://www.bsc.es)
  [![Education - Grenoble INP](https://img.shields.io/badge/M.Sc.-Fluid%20Mechanics%20%7C%20Grenoble%20INP-009A44?style=for-the-badge&logo=education&logoColor=white)](https://www.grenoble-inp.fr)
  [![Patent - US11124953B2](https://img.shields.io/badge/US%20Patent-US11124953B2-D2691E?style=for-the-badge&logo=lighthouse&logoColor=white)](https://patents.google.com/patent/US11124953B2/en)
  [![Numerical Verification](https://github.com/Saeid-Bahrami/SciML-Thermo-Fluid/actions/workflows/verify.yml/badge.svg)](https://github.com/Saeid-Bahrami/SciML-Thermo-Fluid/actions/workflows/verify.yml)

</div>

<div align="center">
  <h3>Scientific Machine Learning (SciML), Neural Operators &amp; Thermo-Fluid Physics</h3>
</div>

My research combines Computational Fluid Dynamics (CFD) with Scientific Machine Learning (SciML). I develop verified classical PDE baselines alongside **Fourier Neural Operators (FNO)** and explicit physical residual audits for **2D buoyancy-coupled thermal-fluid transport** in energy-efficient thermal systems.

<br />

> **Research Focus &amp; Methodology**
>
> Classical PDE solvers enforce discrete conservation laws to machine precision but incur iterative per-query costs during multi-query parametric sweeps and inverse design.
>
> I pair verified finite-difference Navier-Stokes/energy solvers with **2D Fourier Neural Operator (FNO-2D)** surrogates that amortize offline simulation and training costs across fast CPU forward passes, while auditing predicted velocity and temperature fields against continuity and no-slip boundary residuals.

Both the physics-audited neural operator and the verified classical numerical solver are available as zero-install interactive web tools:

* **Neural Operator CFD Lab (FNO-2D):** [saeidbahrami.com/AI-CFDLab](https://saeidbahrami.com/AI-CFDLab)
* **Classical Numerical CFD Lab (Spectral IMEX-AB3 / Pyodide):** [saeidbahrami.com/cfd-lab](https://saeidbahrami.com/cfd-lab)
* **Interactive CFD &amp; SciML Notes:** [saeidbahrami.com/cfd-sciml-notes](https://saeidbahrami.com/cfd-sciml-notes)

---

### Background &amp; Credentials

* **Research Engineer (CFD &amp; HPC Workflows)**, Barcelona Supercomputing Center (BSC), 2024
* **M.Sc. in Fluid Mechanics &amp; Energetics**, Grenoble INP - ENSE3, France
* **Inventor**, [US Patent 11,124,953 B2](https://patents.google.com/patent/US11124953B2/en) (Anti-leak system for sanitary appliances)

---

### Software Architecture

Numerical solvers, automated verification tests, physical diagnostics, and offline FNO-2D training are decoupled from cloud inference serving so every experiment remains reproducible:

```text
github.com/Saeid-Bahrami/
├── SciML-Thermo-Fluid/                                 # Verified Solvers, Diagnostics & FNO Training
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
└── HVAC_Surrogate_Project/                             # Cloud Inference Microservice
    ├── app.py                                          # FastAPI REST endpoint for CPU FNO-2D inference
    ├── Dockerfile                                      # CPU-optimized container specification
    ├── requirements.txt                                # Pinned microservice runtime dependencies
    ├── weights_real_v2.npz                             # Compressed NumPy weight archive (pickle-free)
    └── README.md                                       # Deployment setup & Docker verification
```

* Offline PDE simulation, CI-verified numerical invariants, and PyTorch model training stay isolated in `SciML-Thermo-Fluid`, exporting weights to a pickle-free NumPy archive (`.npz`).
* The companion FastAPI microservice (`HVAC_Surrogate_Project`) caches weights in RAM on startup and returns predicted `(Vx, Vy, T)` fields to the browser frontend for interactive inspection and post-hoc physical residual auditing.

---

<div align="center">
  <h3>Academic Collaborations &amp; Research</h3>
</div>

<div align="center">
  <p>I combine numerical CFD with Scientific Machine Learning to build verified, physics-audited surrogates for sustainable thermal-fluid systems, and I welcome open-science discussions.</p>
  <p>
    &bull; <a href="https://saeidbahrami.com"><b>Explore My Portfolio &amp; Web Labs</b></a>
    &bull; <a href="mailto:mail@saeidbahrami.com"><b>Email Me</b></a>
  </p>
</div>
