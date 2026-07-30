# IHTA Software Overview



<img src="ihta_software_overview.png" alt="ihta_software_overview" style="zoom:33%;" />





## Virtual Acoustics

Virtual Acoustics (VA) is designed to simulate and render spatial audio in virtual environments. 



#### Key Functions

- Real-time room acoustics simulation
- Spatial audio rendering
- Integration with VR/AR systems
- Dynamic interaction



#### Significance

- For room acoustic design
- For immersive experiences
- For research







## RAVEN

RAVEN is a core component of the VA framework, specializing in calculating room impulse responses (RIRs) in real time to simulate sound propagation within virtual environments. its simulation core utilizes a hybrid geometric acoustics (GA) model that combines the image source method and a ray-tracing algorithm. 



#### Key Functions

- Real-time RIR calculation
- Hybrid GA simulation
- BRIR filter synthesis



#### Significance

- Enables real-time binaural auralization
- Core engine for VA







## ITA-Toolbox

ITA-Toolbox is a MATLAB Toolbox. It is used for acoustic signal processing, room acoustics analysis, and related applications. It provides the MATLAB interface for RAVEN, enabling integration with VA.



#### Key Functions

- Acoustic signal processing
- Room acoustic analysis
- Acoustic filter design
- Measurement and data analysis tools
- Integration with other frameworks



#### Significance

- Enabling Research and Development
- Support projects







## Pynamic

Pynamic is a Python-based tool designed for offline auralization. it generates spatial audio by combining three key modules: Pigeon (for sound path finding), Pelican (for propagation parameter calculation), and Dovelet (for signal convolution). This toolchain not only calculates direct sound paths and reflection paths, but also diffraction paths. It is often used in scientific research and acoustic visualization. It complements VA by handling complex diffraction phenomena.



#### Key Functions

- Sound path finding including diffraction path
- Propagation parameter calculation
- Signal convolution
- Acoustic Visualization



#### Significance

- High-fidelity offline simulation
- Complement to real-time frameworks
- Flexibility of using Python







FIX

- ## RAVEN

  RAVEN (Room Acoustics for Virtual ENvironments) is a room acoustic simulation environment implemented in C++, serving as a core component for real-time sound propagation simulation within virtual environments[cite: 1]. Its simulation core utilizes a highly efficient hybrid geometric acoustics (GA) model that combines the image source method and a ray-tracing algorithm[cite: 1]. Notably, the ray-tracing algorithm is extended with a "diffuse rain technique" (a first-order radiosity implementation) that calculates the amount of scattered energy projected to the receiver for each wall reflection.

  A major advantage of RAVEN is its efficiency and filter synthesis capabilities. While it specializes in real-time calculation of Room Impulse Responses (RIRs) and Binaural Room Impulse Responses (BRIRs) for convincing binaural auralization[cite: 1], it can also generate RIRs for other reproduction techniques, including Vector Based Amplitude Panning (VBAP) and Higher-Order Ambisonics (HOA).

  RAVEN is highly versatile, operating both within VA and as a standalone tool equipped with multiple dedicated interfaces:
  *   **SketchUp Interface:** A comprehensive CAD plug-in that allows users to easily design and modify room acoustic scenarios. It includes a real-time Visualiser, an Auralizer (for real-time auralization of one active sound source), and the ability to export or run the current scene directly via the RavenConsole application.
  *   **MATLAB Interface:** Integrated into the ITA-Toolbox, it enables script-based configuration, systematic simulation runs, and automatic adjustment of room simulations to target parameters directly from the command line.
  *   **Python Interface:** Currently listed as "coming soon."
  *   **Acoustic Animation Tool:** Enables the definition of acoustic trajectories for moving sound sources and receivers to render dynamic acoustic scenes.

  **Access and Integration:**
  Simulated RIRs from RAVEN can be applied seamlessly in the Virtual Acoustics (VA) framework (e.g., through dynamic binaural synthesis or by loading RAVEN-generated RIRs into VA's generic path renderer). However, **RAVEN is not included in the standard open-source VA download.** It operates under a separate academic licensing model. A software installer is freely available for academic research and education, but users must explicitly contact the development team (`raven@akustik.rwth-aachen.de`) to request access.

  #### Key Functions

  - Real-time calculation of RIRs and BRIRs[cite: 1]
  - Hybrid GA simulation combining image source and ray-tracing algorithms (featuring the diffuse rain technique)[cite: 1]
  - Support for multiple spatial reproduction formats (Binaural, VBAP, HOA)
  - Multi-interface support for script-based automation (MATLAB/ITA-Toolbox) and visual CAD manipulation (SketchUp plug-in)
  - Dynamic trajectory rendering via the Acoustic Animation tool

  #### Significance

  - Enables highly efficient, real-time binaural auralization and full-sphere simulation[cite: 1]
  - Core indoor acoustic engine for the VA framework[cite: 1]
  - Acts as a powerful standalone environment for architectural acoustic design, visualization, and evaluation
  - Distributed separately for academic and educational purposes; distinct from the default VA open-source repository





