# Mário Lucena

**Physics graduate · Systems & scientific software developer**  
Building numerical simulations, low-level systems, and local-first tools across Python, Rust, C++/CUDA, and Kotlin.

[Repositories](https://github.com/tillingspore?tab=repositories) · [Academic CV (Lattes)](https://lattes.cnpq.br/4689127452390035) · [Email](mailto:joaomariolucena@gmail.com) · Recife, Brazil

---

### About

I'm a Physics graduate from the **Federal Rural University of Pernambuco (UFRPE), Brazil**, with five years of undergraduate research in computational physics, numerical modeling, and behavioral simulation (2021–2026).

I like taking mathematical models and systems ideas all the way to self-contained, tested software — from GPU-accelerated lattice simulations and reinforcement learning agents to passive network security monitors, native desktop/mobile apps, and browser-based 3D geometry tools.

- **Focus:** scientific computing, systems & security tooling, backend engineering, and local-first software.
- **Interests:** numerical methods, complex systems, reinforcement learning, computer graphics, and cybersecurity.
- **Open to:** software engineering, backend, systems, and scientific computing opportunities.

---

### Selected Projects

#### Scientific Computing & Simulation

| Project | Summary | Stack |
| --- | --- | --- |
| [**fishai-aquarium**](https://github.com/tillingspore/fishai-aquarium) *(work in progress)* | TD3 reinforcement-learning agent modeling zebrafish (*Danio rerio*) behavior from experimental trajectories, with fixed-timestep physics, dual-channel raycasting perception, empirical rewards, and a Pygame debug HUD. Not yet formally finalized. | Python · PyTorch · NumPy · Pygame |
| [**presa-predador-migracao-mutacao**](https://github.com/tillingspore/presa-predador-migracao-mutacao) | Spatial prey–predator lattice simulator over fractional Brownian motion resource landscapes with explicit migration, multi-resource mutation, and SQLite genealogy tracking on CPU and GPU. | C++17 · CUDA · OpenMP · Python · SQLite |
| [**threebody**](https://github.com/tillingspore/threebody) | Native desktop laboratory for the gravitational three-body problem with a decoupled adaptive RK4 engine, parallel 2D parameter-space atlas (up to 64 threads), and searchable SQLite catalog. | C++20 · Qt 6 · pthread · SQLite |
| [**demoflow**](https://github.com/tillingspore/demoflow) | Composable Python library for deterministic and stochastic population-dynamics models (ODEs, Leslie/Lefkovitch matrices, Gillespie/tau-leaping, IPMs) with CLI, data export, and CI. | Python · NumPy · SciPy · Pytest |

#### Systems, Security & Local-First Software

| Project | Summary | Stack |
| --- | --- | --- |
| [**artha**](https://github.com/tillingspore/artha) | Passive real-time device security and multi-node LAN monitor using a Rust Hub + Linux Agent architecture (procfs, ARP, journalctl, optional `AF_PACKET`), deterministic IDS correlation, SQLite WAL, and a SOC-style web dashboard. | Rust · React · TypeScript · SQLite · Linux |
| [**narrador**](https://github.com/tillingspore/narrador) | Offline-first book-to-audiobook platform with local TTS inference (Piper, Kokoro, quantized Chatterbox pt-BR via ONNX Runtime), shared Python/Kotlin core, TOFU HTTPS + mDNS LAN streaming, and Web/Android/Android TV/PC clients. | Kotlin · Python · FastAPI · Compose · ONNX |

#### 3D Graphics, Vision & Creative Tools

| Project | Summary | Stack |
| --- | --- | --- |
| [**ar-lidar-scanner**](https://github.com/tillingspore/ar-lidar-scanner) | Real-time Android 3D scanner powered by ARCore Depth API, a native C++17/JNI voxel fusion and meshing engine, OpenGL ES 2.0 renderer, live UDP streaming to Blender 4.0+ Geometry Nodes, binary PLY export, and VTK ICP alignment. | Kotlin · C++17 / JNI · OpenGL ES · Blender |
| [**litholab**](https://github.com/tillingspore/litholab) ([live demo](https://tillingspore.github.io/litholab/)) | Zero-dependency, 100% offline browser 3D lithophane generator exporting watertight binary STL meshes for 3D printing, with Web Workers, WebGL2 preview, and BVH ray-casting light simulation. | JavaScript · WebGL2 · Web Workers |

---

### Research Background

Undergraduate researcher at **UFRPE** (CNPq/PIBIC, 2021–2026), working on computational models of biological and ecological systems:

- **Zebrafish behavioral simulation (2024–2026):** sensory modeling, neural networks, and TD3 reinforcement learning applied to experimental *Danio rerio* trajectories → [`fishai-aquarium`](https://github.com/tillingspore/fishai-aquarium) *(ongoing; not yet formally finalized)*.
- **Jaguar movement patterns (2023–2024):** statistical analysis of *Panthera onca* trajectories and the Lévy-walk hypothesis across spatial and temporal scales.
- **Spatial prey–predator & evolutionary dynamics (2021–2023):** complex-network neighborhoods, spatial migration, and trait evolution in CPU/GPU lattice models → [`presa-predador-migracao-mutacao`](https://github.com/tillingspore/presa-predador-migracao-mutacao).

**Recognition:** Honorable Mention for a poster in Statistical Physics, Brazilian Physical Society (SBF, 2023).

---

### Tech Stack

| Area | Tools |
| --- | --- |
| **Languages** | Python · Rust · C / C++20 · Kotlin · JavaScript / TypeScript · SQL |
| **Scientific & ML** | NumPy · SciPy · PyTorch · ONNX Runtime · CUDA · OpenMP |
| **Backend, Desktop & Mobile** | FastAPI · Flask · React · Qt 6 · Jetpack Compose · Linux · SQLite · MySQL · Redis |
| **Graphics & 3D** | OpenGL ES / GLSL · WebGL2 · ARCore · Blender (Python) · PyVista / VTK |
| **Tooling & Testing** | Git · Docker · GitHub Actions · CMake · Pytest · Ruff |

---

Interested in scientific computing, systems programming, or open-source collaboration? Feel free to [get in touch](mailto:joaomariolucena@gmail.com).
