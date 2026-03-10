# 🎧 Bone Conduction Voice Simulation

This project investigates how **bone conduction and air conduction contribute to human voice perception**.  
A finite element model of the human head was developed to simulate the propagation of sound through both **air pathways** and **cranial bone structures**.

The goal is to obtain the **transfer function of one's own voice** and reproduce the difference between **self-heard voice and recorded voice**.

---

# 📌 Background

Many people notice that their recorded voice sounds different from how they perceive their own voice.  
This phenomenon occurs because we hear our own speech through two pathways:

• **Air Conduction (AC)** – sound propagates through air into the ear canal  
• **Bone Conduction (BC)** – vibrations travel through the skull to the inner ear

Self-perceived speech is a combination of both pathways, while recordings capture only the air-conducted component.

This project builds a **physics-based model of the human head** to simulate these processes and obtain the frequency response of both transmission paths.

---

# 🧠 Head Model

The simulation uses a **3D head model reconstructed from MRI data**.

The repository includes STL models of:

- skull
- brain
- soft tissue
- cartilage structures

These geometries were reconstructed from real human MRI scans and used to build the finite element model.

---

# 🧪 Bone Conduction Simulation

Bone conduction was simulated using a full head finite element model.

The simulation file can be downloaded here:

https://drive.google.com/file/d/1zkJiAGMR9baPYUQfk0r55uj_lbU5JHf_/view?usp=drive_link

The model includes:

- cranial bone vibration
- soft tissue coupling
- cochlear excitation through skull vibration
- frequency response analysis

The simulation captures how vibrations propagate through the skull and reach the inner ear.

---

# 🌬 Air Conduction Simulation

The air-conducted pathway simulation is based on a COMSOL open model:

https://www.comsol.com/model/head-and-torso-hrtf-computation-75011

This model computes the **Head-Related Transfer Function (HRTF)** of the human head and torso, describing how sound propagates through air into the ear canal.

---

# 📂 Repository Contents

This project includes:

• FEM simulation files  
• STL geometry models of the human head  
• bone conduction simulation results  
• air conduction simulation reference model  
• project poster and demonstration materials

