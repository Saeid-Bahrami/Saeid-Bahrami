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

My research bridges Computational Fluid Dynamics (CFD) and Scientific Machine Learning (SciML), focusing on operator learning architectures—such as **Fourier Neural Operators (FNO)**—to deliver **orders-of-magnitude faster surrogate inference for coupled fluid-thermal analysis**.

<br />

> **The Challenge & The Approach**
>
> High-fidelity numerical PDE solvers provide rigorous physical accuracy, yet remain computationally prohibitive for multi-query parametric sweeps, inverse design, and rapid sensitivity analysis.
>
> By pairing a reproducible, vectorized finite-difference Navier-Stokes/energy solver with a **2D Fourier Neural Operator (FNO)** surrogate, this workflow enables **orders-of-magnitude faster surrogate inference for coupled fluid-thermal analysis**—predicting steady-state velocity and temperature fields across varying boundary conditions directly in a lightweight CPU environment.

To ensure transparency and reproducibility, both the neural surrogate and classical numerical benchmarks are exposed as zero-install interactive web tools:
* **Neural Surrogate Lab (FNO-2D):** [saeidbahrami.com/AI-CFDLab](https://saeidbahrami.com/AI-CFDLab)
* **Classical Numerical CFD Lab:** [saeidbahrami.com/cfd-lab](https://saeidbahrami.com/cfd-lab)

---

### Core Credentials

* **Research Engineer (CFD & HPC Workflows)** — Barcelona Supercomputing Center (BSC)
* **M.Sc. in Fluid Mechanics (CFD)** — Grenoble INP
* **Inventor** — [US11124953B2 (Anti-leak system for sanitary appliances)](https://patents.google.com/patent/US11124953B2/en)

---

### Clean & Modular Software Architecture

To maintain auditability and software engineering rigor, physics generation and operator training are decoupled from cloud inference deployment:

```text
Saeid-Bahrami/                        # Profile Anchor & Reproducibility Hub
│
├── SciML-Thermo-Fluid/               # THE ENGINE: Physics Solver & FNO Training Pipeline
│   ├── generate_parametric_cfd.py    # Vectorized 2D Boussinesq Navier-Stokes/Energy LHS dataset generator
│   ├── train_fno.py                  # Leak-free PyTorch FNO-2D training & NumPy weight export
│   └── README.md                     # Governing equations, numerical methods & SciML documentation
│
└── HVAC_Surrogate_Project/           # THE DEPLOYMENT: Live Cloud Inference Microservice
    ├── app.py                        # Server-side FastAPI REST endpoint for FNO evaluation
    ├── Dockerfile                    # CPU-optimized container specification
    ├── requirements.txt              # Reproducible production dependencies
    ├── weights_real_v2.npz           # Pre-trained lightweight FNO weights (zero-pickle archive)
    └── README.md                     # Deployment documentation & live inference link
```

* **Lightweight CPU Inference:** Training is decoupled from deployment. Pre-trained operator weights are exported into compressed NumPy archives (`.npz`) for portable, low-overhead CPU evaluation without specialized accelerators.
* **Zero-Install Verification:** FastAPI microservices expose the trained surrogate directly to standard web browsers, allowing reviewers and researchers to evaluate parametric flow-thermal responses interactively.

---

<div align="center">
  <h3>Academic Collaborations & Research Roles</h3>
</div>

<div>
  <p>My objective is to combine rigorous Computational Fluid Dynamics with Scientific Machine Learning to build reproducible, physically grounded surrogate models for complex thermo-fluid systems. I am open to academic collaborations and research positions.</p>
</div>

<div align="center">
  <p>
    • <a href="https://saeidbahrami.com"><b>Explore My CFD Portfolio & Lab</b></a>
    • <a href="mailto:mail@saeidbahrami.com"><b>Email Me</b></a>
  </p>
</div>
