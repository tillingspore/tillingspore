<div align="center">

<h1>Mário Lucena</h1>

**Physics Graduate · Systems & Scientific Software Developer**

<sub>Building numerical simulations, low-level systems, and local-first tools across Python, Rust, C++/CUDA, and Kotlin · Recife, Brazil</sub>

<br/>

[![Repositories](https://img.shields.io/badge/Repositories-tillingspore-24292f?style=for-the-badge&logo=github&logoColor=white)](https://github.com/tillingspore?tab=repositories)
[![Academic CV](https://img.shields.io/badge/Academic_CV-Lattes-1f6feb?style=for-the-badge&logo=googlescholar&logoColor=white)](https://lattes.cnpq.br/4689127452390035)
[![Contact](https://img.shields.io/badge/Contact-Email-2da44e?style=for-the-badge&logo=gmail&logoColor=white)](mailto:joaomariolucena@gmail.com)

</div>

---

### About

Physics graduate from the **Federal Rural University of Pernambuco (UFRPE), Brazil**, with five years of CNPq/PIBIC undergraduate research in computational physics, numerical modeling, and behavioral simulation (2021–2026).

I like taking mathematical models and systems ideas all the way to self-contained, tested software — from GPU-accelerated lattice simulations and reinforcement learning agents to passive network security monitors, native desktop/mobile apps, and browser-based 3D geometry tools.

- **Focus:** scientific computing, systems & security tooling, backend engineering, and local-first software.
- **Interests:** numerical methods, complex systems, reinforcement learning, computer graphics, and cybersecurity.
- **Open to:** software engineering, backend, systems, and scientific computing opportunities.

---

### GitHub Overview

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=tillingspore&theme=github_dark">
    <source media="(prefers-color-scheme: light)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=tillingspore&theme=github">
    <img alt="Mário Lucena — GitHub profile summary and yearly contribution graph" src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=tillingspore&theme=github_dark" width="700">
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=tillingspore&theme=github_dark">
    <source media="(prefers-color-scheme: light)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=tillingspore&theme=github">
    <img alt="Top languages by commit" src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=tillingspore&theme=github_dark" width="344">
  </picture>
  &nbsp;
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/productive-time?username=tillingspore&theme=github_dark&utcOffset=-3">
    <source media="(prefers-color-scheme: light)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/productive-time?username=tillingspore&theme=github&utcOffset=-3">
    <img alt="Commits per hour of day (UTC-3)" src="https://github-profile-summary-cards.vercel.app/api/cards/productive-time?username=tillingspore&theme=github_dark&utcOffset=-3" width="344">
  </picture>
</p>

---

### Selected Projects

#### Scientific Computing & Simulation

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/tillingspore/fishai-aquarium"><b>fishai-aquarium</b></a>
      &nbsp;<img alt="Work in Progress" src="https://img.shields.io/badge/Work_in_Progress-d97706?style=flat-square" height="18"/><br/><br/>
      TD3 reinforcement-learning agent modeling zebrafish (<em>Danio rerio</em>) behavior from experimental trajectories, with fixed-timestep physics, dual-channel raycasting perception, empirical rewards, and a Pygame debug HUD. <em>Not yet formally finalized.</em><br/><br/>
      <code>Python</code> <code>PyTorch</code> <code>NumPy</code> <code>Pygame</code>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/tillingspore/presa-predador-migracao-mutacao"><b>presa-predador-migracao-mutacao</b></a><br/><br/>
      Spatial prey–predator lattice simulator over fractional Brownian motion resource landscapes with explicit migration, multi-resource mutation, and SQLite genealogy tracking on CPU and GPU.<br/><br/>
      <code>C++17</code> <code>CUDA</code> <code>OpenMP</code> <code>Python</code> <code>SQLite</code>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/tillingspore/threebody"><b>threebody</b></a><br/><br/>
      Native desktop laboratory for the gravitational three-body problem with a decoupled adaptive RK4 engine, parallel 2D parameter-space atlas (up to 64 threads), and searchable SQLite catalog.<br/><br/>
      <code>C++20</code> <code>Qt 6</code> <code>pthread</code> <code>SQLite</code>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/tillingspore/demoflow"><b>demoflow</b></a>
      &nbsp;<img alt="In Development" src="https://img.shields.io/badge/In_Development-d97706?style=flat-square" height="18"/><br/><br/>
      Composable Python library for deterministic and stochastic population-dynamics models (ODEs, Leslie/Lefkovitch matrices, Gillespie/tau-leaping, IPMs) with CLI, data export, and CI. <em>Under active development.</em><br/><br/>
      <code>Python</code> <code>NumPy</code> <code>SciPy</code> <code>Pytest</code>
    </td>
  </tr>
</table>

#### Systems, Local-First & 3D Graphics

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/tillingspore/artha"><b>artha</b></a>
      &nbsp;<img alt="In Development" src="https://img.shields.io/badge/In_Development-d97706?style=flat-square" height="18"/><br/><br/>
      Passive real-time device security and multi-node LAN monitor using a Rust Hub + Linux Agent architecture (procfs, ARP, journalctl, optional <code>AF_PACKET</code>), deterministic IDS correlation, SQLite WAL, and a SOC-style web dashboard. <em>Under active development.</em><br/><br/>
      <code>Rust</code> <code>React</code> <code>TypeScript</code> <code>SQLite</code> <code>Linux</code>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/tillingspore/narrador"><b>narrador</b></a><br/><br/>
      Offline-first book-to-audiobook platform with local TTS inference (Piper, Kokoro, quantized Chatterbox pt-BR via ONNX Runtime), shared Python/Kotlin core, TOFU HTTPS + mDNS LAN streaming, and Web/Android/Android TV/PC clients.<br/><br/>
      <code>Kotlin</code> <code>Python</code> <code>FastAPI</code> <code>Compose</code> <code>ONNX</code>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/tillingspore/ar-lidar-scanner"><b>ar-lidar-scanner</b></a><br/><br/>
      Real-time Android 3D scanner powered by ARCore Depth API, a native C++17/JNI voxel fusion and meshing engine, OpenGL ES 2.0 renderer, live UDP streaming to Blender 4.0+ Geometry Nodes, binary PLY export, and VTK ICP alignment.<br/><br/>
      <code>Kotlin</code> <code>C++17 / JNI</code> <code>OpenGL ES</code> <code>Blender</code>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/tillingspore/litholab"><b>litholab</b></a>
      &nbsp;<a href="https://tillingspore.github.io/litholab/"><img alt="Live Demo" src="https://img.shields.io/badge/Live_Demo-2da44e?style=flat-square&logo=githubpages&logoColor=white" height="18"/></a><br/><br/>
      Zero-dependency, 100% offline browser 3D lithophane generator exporting watertight binary STL meshes for 3D printing, with Web Workers, WebGL2 preview, and BVH ray-casting light simulation.<br/><br/>
      <code>JavaScript</code> <code>WebGL2</code> <code>Web Workers</code>
    </td>
  </tr>
</table>

---

### Research Background

Undergraduate researcher at **UFRPE** (CNPq/PIBIC, 2021–2026), working on computational models of biological and ecological systems:

- ![2024–2026](https://img.shields.io/badge/2024--2026-1f6feb?style=flat-square) **Zebrafish behavioral simulation** — sensory modeling, neural networks, and TD3 reinforcement learning applied to experimental *Danio rerio* trajectories → [`fishai-aquarium`](https://github.com/tillingspore/fishai-aquarium) *(ongoing; not yet formally finalized)*.
- ![2023–2024](https://img.shields.io/badge/2023--2024-334155?style=flat-square) **Jaguar movement patterns** — statistical analysis of *Panthera onca* trajectories and the Lévy-walk hypothesis across spatial and temporal scales.
- ![2021–2023](https://img.shields.io/badge/2021--2023-334155?style=flat-square) **Spatial prey–predator & evolutionary dynamics** — complex-network neighborhoods, spatial migration, and trait evolution in CPU/GPU lattice models → [`presa-predador-migracao-mutacao`](https://github.com/tillingspore/presa-predador-migracao-mutacao).

> [!NOTE]
> **Recognition:** Honorable Mention for a poster in Statistical Physics, Brazilian Physical Society (SBF, 2023).

---

### Tech Stack

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=py,rust,c,cpp,kotlin,js,ts,pytorch,qt,blender,linux,fastapi,flask,react,sqlite,mysql,redis,docker,git,githubactions,cmake,androidstudio&perline=11&theme=dark">
    <source media="(prefers-color-scheme: light)" srcset="https://skillicons.dev/icons?i=py,rust,c,cpp,kotlin,js,ts,pytorch,qt,blender,linux,fastapi,flask,react,sqlite,mysql,redis,docker,git,githubactions,cmake,androidstudio&perline=11&theme=light">
    <img alt="Tech stack icons" src="https://skillicons.dev/icons?i=py,rust,c,cpp,kotlin,js,ts,pytorch,qt,blender,linux,fastapi,flask,react,sqlite,mysql,redis,docker,git,githubactions,cmake,androidstudio&perline=11&theme=dark">
  </picture>
</p>

<p align="center">
  <sub><b>Also working with:</b> NumPy · SciPy · CUDA · OpenMP · ONNX Runtime · Jetpack Compose · OpenGL ES / GLSL · WebGL2 · ARCore · PyVista / VTK · Pytest · Ruff</sub>
</p>

---

<p align="center">
  <sub>Interested in scientific computing, systems programming, or open-source collaboration? <a href="mailto:joaomariolucena@gmail.com">Get in touch</a>.</sub>
</p>
