<div align="center">

  <a href="https://saeidbahrami.com">
    <img src="banner.jpg" alt="Saeid Bahrami - Interactive SciML & CFD Dashboard Banner" width="100%" style="border-radius: 8px;" />
  </a>

  <br />
  <br />

  [![Research - BSC](https://img.shields.io/badge/Research-BSC%20%7C%20Barcelona%20Supercomputing%20Center-0054A6?style=for-the-badge&logo=cpu-filled&logoColor=white)](https://www.bsc.es)
  [![Education - Grenoble INP](https://img.shields.io/badge/M.Sc.-Fluid%20Mechanics%20%7C%20Grenoble%20INP-009A44?style=for-the-badge&logo=education&logoColor=white)](https://www.grenoble-inp.fr)
  [![Patent - US11124953](https://img.shields.io/badge/US%20Patent-11%2C124%2C953-D2691E?style=for-the-badge&logo=lighthouse&logoColor=white)](https://patents.google.com/patent/US11124953B2/en)

</div>

<div align="center"> 
  <h3>Scientific Machine Learning (SciML) & Applied Physics</h3>
</div>
My research connects Computational Fluid Dynamics (CFD) with Scientific Machine Learning (SciML). I build fast, AI-based surrogate models (such as Fourier Neural Operator). These models are designed for Model Predictive Control (MPC) and energy-saving systems.
<br />
 <br />

>**The Challenge & The Solution**
>
> Traditional CFD solvers are highly accurate but too slow for real-time decisions. To save energy, a smart MPC (Model Predictive Control) system must predict dozens of future HVAC scenarios in a fraction of a second to find the best setting. 
> 
> By replacing the traditional solver with a **Fourier Neural Operator (FNO)**, I reduced the CFD simulation time from hours to milliseconds. This extreme speed turns the AI into a perfect "brain" for real-time smart building control.

To make my research easy to reproduce, I turn complex AI models into lightweight, web-based tools. Anyone can test these models directly in their web browser without installing any software or needing a powerful computer.

---


### Core Credentials
 
* **CFD Researcher** @ BSC (Barcelona Supercomputing Center)
* **M.Sc. Fluid Mechanics** (Grenoble INP)
* **Inventor** (US Patent 11,124,953: Thermal/Fluid Systems)

---

 
  ### Clean & Modular Software Architecture

Academic code can often be difficult to read and reuse. To solve this, I keep my code highly organized. I separate the complex mathematical equations from the web deployment files. This makes the software easy to understand, scale, and use for future research:
```text
Saeid-Bahrami/ (Profile Anchor & Reproducibility Hub)
│
├── ⚙️ SciML-Thermo-Fluid/            # THE ENGINE: Single Source of Truth
│   ├── generate_parametric_cfd.py 
│   └── README.md 
│   
├── 📂 Archetypes/       # THE DELIVERABLES: Micro-Projects & Live Deployments
│   │
│   ├──  HVAC_Surrogate_Project/    # Archetype: Neural surrogate for building energy MPC
│   │   ├── app.py                  # Server-Side Inference: FastAPI REST endpoint 
│   │   ├── Dockerfile              # Cloud Deployment: CPU-optimized Docker container
│   │   ├── requirements.txt        # Production dependencies 
│   │   ├── weights_real_v2.npz     # Pre-trained lightweight FNO weights
│   │   └── README.md               # Architecture documentation & Live API link
│   │   
│   └──  Digital_Twin_Project/      # Archetype: Sensor fusion & data assimilation framework
│       └── ...
│
└── ...
```
Fast CPU Inference: Heavy model training is done separately. The final web projects use pre-trained weights to make fast predictions on standard CPUs. You do not need expensive GPUs or supercomputers to test the results.

Zero-Install Testing: I connect Python code with cloud microservices (FastAPI). This means researchers and reviewers anywhere in the world can run my fluid simulations instantly in their web browsers.

---

<div align="center">
  <h3>📬 Academic Collaborations & Full-Time Research Roles</h3>
  </div>
  <div>
  <p>My objective is to bridge advanced Computational Fluid Dynamics with strong engineering intuition, delivering creative and reproducible solutions for complex physical challenges.
    
 I am actively open to full-time academic research positions and collaborative roles within high-impact grant projects.</p>
</div>
    <div align="center">
  <p>
   • <a href="https://saeidbahrami.com"><b> Explore My CFD Portfolio & Lab </b></a> • <a href="mailto:mail@saeidbahrami.com"><b> Email Me </b></a>  
  </p>
</div>
