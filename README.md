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

My work sits at the intersection of Computational Fluid Dynamics (CFD) and Scientific Machine Learning (SciML), focusing on neural operator architectures—such as **Fourier Neural Operators (FNO)**—for fast, physics-aware surrogate modeling of coupled fluid-thermal systems.

<br />

> **The Challenge & The Approach**
>
> High-fidelity numerical PDE solvers provide rigorous physical accuracy, yet remain computationally expensive for multi-query parametric sweeps, inverse design, and rapid sensitivity analysis.
>
> By pairing a vectorized finite-difference Navier–Stokes/energy solver with a **2D Fourier Neural Operator (FNO)** surrogate, this workflow achieves **orders-of-magnitude faster surrogate inference for coupled fluid-thermal analysis**—predicting steady-state velocity and temperature fields across varying boundary conditions in a lightweight CPU environment.

Both the neural surrogate and classical numerical benchmarks are available as zero-install interactive web tools:

* **Neural Operator CFD Lab (FNO-2D):** [saeidbahrami.com/AI-CFDLab](https://saeidbahrami.com/AI-CFDLab)
* **Classical Numerical CFD Lab (Pyodide):** [saeidbahrami.com/cfd-lab](https://saeidbahrami.com/cfd-lab)
* **Interactive CFD & SciML Notes:** [saeidbahrami.com/cfd-book](https://saeidbahrami.com/cfd-book)

---

### Background & Credentials

* **Junior Research Engineer (CFD & HPC Workflows)** — Barcelona Supercomputing Center (BSC), 2024
* **M.Sc. in Fluid Mechanics & Energetics** — Grenoble INP – ENSE3, France
* **Inventor** — [US Patent 11,124,953 B2](https://patents.google.com/patent/US11124953B2/en) (Anti-leak system for sanitary appliances)

---

### Software Architecture

To keep numerical experiments maintainable and reproducible, data generation, diagnostics, and model training are decoupled from web inference deployment:

```text
github.com/Saeid-Bahrami/
├── SciML-Thermo-Fluid/                 # Numerical Solvers, Diagnostics & FNO Training Pipeline
│   ├── generate_parametric_cfd.py      # 2D Navier-Stokes/energy solver & LHS generator
│   ├── train_fno.py                    # PyTorch FNO-2D training script & NumPy weight exporter
│   ├── physics_audit.py                # Continuity and boundary-condition residual diagnostics
│   ├── lid_driven_cavity_solver.py     # 2D Lid-Driven Cavity solver (Chorin projection)
│   ├── notebooks/                      # Interactive CFD & SciML Notes Colab notebooks
│   └── README.md                       # Governing equations, numerical setup & training documentation
│
└── HVAC_Surrogate_Project/             # Cloud Inference Microservice
    ├── app.py                          # FastAPI REST endpoint for real-time FNO inference
    ├── Dockerfile                      # CPU-optimized container specification
    ├── requirements.txt                # Pinned runtime dependencies
    ├── weights_real_v2.npz             # Compressed NumPy weight archive (pickle-free)
    └── README.md                       # Deployment setup & live web interface link                       # Deployment setup & live web interface link
```

* **Decoupled CPU Inference:** Training is separated from serving; trained operator weights are exported into compressed, pickle-free NumPy archives (`.npz`) for portable CPU inference without specialized accelerators.
* **Interactive Browser Evaluation:** The FastAPI backend serves predictions directly to a lightweight web frontend, enabling researchers and engineers to inspect parametric fluid-thermal fields interactively without local installation.

---

<div align="center">
  <h3>Academic Collaborations & Research Roles</h3>
</div>

<div>
  <p>My objective is to combine rigorous Computational Fluid Dynamics with Scientific Machine Learning to build reproducible, physically grounded surrogate models for complex thermo-fluid systems. I am open to academic collaborations and research positions.</p>
</div>

<div align="center">
  <p>
    • <a href="https://saeidbahrami.com"><b>Explore My Portfolio & Web Labs</b></a>
    • <a href="mailto:mail@saeidbahrami.com"><b>Email Me</b></a>
  </p>
</div>
