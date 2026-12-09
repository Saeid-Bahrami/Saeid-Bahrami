<div align="center">

  <a href="https://saeidbahrami.com">
    <img src="banner.jpg" alt="Saeid Bahrami - Scientific Machine Learning & Thermo-Fluid Physics Banner" width="100%" style="border-radius: 8px;" />
  </a>

  <br />
  <br />

  [![Research - BSC](https://img.shields.io/badge/Research-BSC%20%7C%20Barcelona%20Supercomputing%20Center-0054A6?style=for-the-badge&logo=cpu-filled&logoColor=white)](https://www.bsc.es)
  [![Education - Grenoble INP](https://img.shields.io/badge/M.Sc.-Fluid%20Mechanics%20%7C%20Grenoble%20INP-009A44?style=for-the-badge&logo=education&logoColor=white)](https://www.grenoble-inp.fr)
  [![Patent - US11124953B2](https://img.shields.io/badge/US%20Patent-US11124953B2-D2691E?style=for-the-badge&logo=lighthouse&logoColor=white)](https://patents.google.com/patent/US11124953B2/en)

</div>

<div align="center">
  <h3>Scientific Machine Learning (SciML), Neural Operators & Thermo-Fluid Physics</h3>
</div>

My work combines Computational Fluid Dynamics (CFD) and Scientific Machine Learning (SciML). I build neural operators such as **Fourier Neural Operators (FNO)** as fast surrogates for coupled fluid-thermal systems.

<br />

> **The Challenge & The Approach**
>
> Numerical PDE solvers are accurate, but they are too slow for multi-query sweeps and inverse design.
>
> I pair a vectorized finite-difference Navier–Stokes/energy solver with a **2D Fourier Neural Operator (FNO)** surrogate. The trained model predicts steady-state velocity and temperature fields across different boundary conditions **orders of magnitude faster** on standard CPUs.

Both the neural surrogate and classical numerical benchmarks are available as zero-install interactive web tools:

* **Neural Operator CFD Lab (FNO-2D):** [saeidbahrami.com/AI-CFDLab](https://saeidbahrami.com/AI-CFDLab)
* **Classical Numerical CFD Lab (Pyodide):** [saeidbahrami.com/cfd-lab](https://saeidbahrami.com/cfd-lab)
* **Interactive CFD & SciML Notes:** [saeidbahrami.com/cfd-book](https://saeidbahrami.com/cfd-book)

---

### Background & Credentials

* **Junior Research Engineer (CFD & HPC Workflows)**, Barcelona Supercomputing Center (BSC), 2024
* **M.Sc. in Fluid Mechanics & Energetics**, Grenoble INP – ENSE3, France
* **Inventor**, [US Patent 11,124,953 B2](https://patents.google.com/patent/US11124953B2/en) (Anti-leak system for sanitary appliances)

---

### Software Architecture

Data generation, diagnostics, and model training run separately from web deployment so experiments stay reproducible:

```text
github.com/Saeid-Bahrami/
├── SciML-Thermo-Fluid/              # Solvers, Diagnostics & FNO Training Pipeline
│   ├── notebooks/                   # Interactive CFD & SciML Notes (Colab notebooks)
│   ├── generate_parametric_cfd.py   # 2D Navier-Stokes/energy solver & LHS generator
│   ├── train_fno.py                 # PyTorch FNO-2D training & NumPy weight exporter
│   ├── physics_audit.py             # Continuity & boundary-condition residual audit
│   ├── lid_driven_cavity_solver.py  # 2D Lid-Driven Cavity solver (Chorin projection)
│   └── README.md                    # Governing equations, setup & training docs
│
└── HVAC_Surrogate_Project/          # Cloud Inference Microservice
    ├── app.py                       # FastAPI REST endpoint for real-time FNO inference
    ├── Dockerfile                   # CPU-optimized container specification
    ├── requirements.txt             # Pinned runtime dependencies
    ├── weights_real_v2.npz          # Compressed NumPy weight archive (pickle-free)
    └── README.md                    # Deployment setup & live web interface link
```

* Training runs separately from serving. Exported weights sit in compressed, pickle-free NumPy archives (`.npz`) for CPU inference without GPU hardware.
* The FastAPI backend sends predictions directly to a browser frontend so users can inspect parametric fluid-thermal fields with no local setup.

---

<div align="center">
  <h3>Academic Collaborations & Research Roles</h3>
</div>

<div>
  <p>I combine numerical CFD with Scientific Machine Learning to build physics-audited surrogates for thermo-fluid systems. I welcome academic collaborations and research roles.</p>
</div>

<div align="center">
  <p>
    • <a href="https://saeidbahrami.com"><b>Explore My Portfolio & Web Labs</b></a>
    • <a href="mailto:mail@saeidbahrami.com"><b>Email Me</b></a>
  </p>
</div>
