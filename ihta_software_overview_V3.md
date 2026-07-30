# IHTA Software Overview



![ihta_software_overview_V3](./ihta_software_overview_V3.assets/ihta_software_overview_V3.png)



## Virtual Acoustics (VA)

Virtual Acoustics (VA) is an open-source, real-time auralization framework developed by the IHTA at RWTH Aachen University. It is designed for scientific research, providing modules and interfaces for listening experiments, demonstrations, and Virtual Reality applications.

The core of VA is to create dynamic, audible sound fields from virtual situations by using digital input data. 



#### Core Auralization Concept

The auralization pipeline in VA operates as a three-step process:
1. **Scene Setup:** Setting up a dynamic virtual scene composed of audio objects, specifically sources and environmental geometry.
2. **Audio Rendering:** Calculation of a virtual audio based on the scene. It accounts for complex propagation effects such as spreading loss, reflection, diffraction, scattering, and Doppler effect.
3. **Audio Reproduction:** Converting the rendered results into the audio suitable for physical playback hardware configurations. This supports setups ranging from headphones to complex loudspeaker arrays.



#### Key Functions

- **Real-time & Offline Processing:** Focuses on real-time rendering for interactive VR applications with head-tracking, while also supporting offline rendering modes for highly complex sound field simulations requiring precise, physics-based processing.
- **Acoustic Phenomena Simulation:** Provides "auralization modes" to isolate and investigate specific acoustic effects, such as atmospheric medium absorption, transmission, near-field effects, and diffuse decay.
- **Server/Client Architecture:** Operates as a centralized application that can be controlled remotely over a network. It offers extensive control interfaces via MATLAB, Python, C++, and game engines like Unity.



#### Significance
- **Reproducible Research:** Its open-source, fully controllable architecture allows researchers to execute strictly defined and reproducible experiments.
- **State-of-the-Art Spatial Audio:** Integrates modern standards for audio rendering and spatial reproduction.
- **Flexible Deployment:** Primarily built for Windows systems with ASIO audio driver support, its remote control capabilities allow the main server to run on a dedicated machine while being controlled from other operating systems or web browsers.





## RAVEN

RAVEN is a room acoustic simulation environment, serving as a component for real-time sound propagation simulation within virtual environments. Its simulation core uses Geometric Acoustics model that combines the image source method and a ray-tracing algorithm. 

A major advantage of RAVEN is its efficiency and filter synthesis capabilities. It specializes in real-time calculation of Room Impulse Responses (RIRs) and Binaural RIRs (BRIRs) for binaural auralization. It also generate RIRs for other reproduction techniques, including Vector Based Amplitude Panning (VBAP) and Higher-Order Ambisonics (HOA).

RAVEN operates both within VA and as a standalone tool equipped with multiple dedicated interfaces:

- SketchUp Interface: A comprehensive CAD plug-in that allows users to easily design and modify room acoustic scenarios. It includes a real-time Visualizer, an Auralizer, and the ability to export or run the current scene directly via the RavenConsole application.
- MATLAB Interface: Integrated into the ITA-Toolbox, it enables script-based configuration, systematic simulations, and automatic adjustment of room simulations to target parameters directly from the command line.
- Python Interface: Currently listed as "coming soon."
- Acoustic Animation Tool: Enables the definition of acoustic trajectories for moving sound sources and receivers to render dynamic acoustic scenes.

Simulated RIRs from RAVEN can be applied seamlessly in the VA framework. However, RAVEN is not included in the standard open-source VA download. It operates under a seperate academic licensing model. A software installer is available for academic research and education, but users must explicitly contact raven@akustik.rwth-aachen.de to request access.





## ITA-Toolbox

The ITA-Toolbox is an open-source MATLAB toolbox designed for acoustic measurements and signal processing. 



#### Key Functions

- **Acoustic Measurement and Data Handling:** Provides core functions to create, read, manipulate, and save various formats of recorded or simulated acoustic data.
- **Hardware Communication:** Utilizes Playrec and PortAudio to interface with ASIO-compatible audio hardware for signal acquisition and generation.
- **Room Acoustics Analysis:** Includes applications for analyzing and modeling room impulse responses, allowing the calculation of parameters such as reverberation time and clarity.
- **Simulation Interfaces:** Features a user-friendly class structure to interface directly with COMSOL Multiphysics, enabling the evaluation of FEM and BEM simulation results without needing to write the data to a hard disk.
- **Visualization:** Includes graphical user interfaces and various plot routines to graphically output relevant acoustic data.





## PIGEON

PIGEON is a propagation path finder application. It is based on the image edge model. It is designed to determine sound paths in complex environments, particularly urban areas, by taking reflections and diffractions into account.



#### Key Functions

- Calculates propagation paths connecting a sound source with a receiver in a virtual scene.
- Provides a Python interface to define virtual scenes and run calculations.
- Features an installation option to read 3D scene directly from Blender files.
- Allows acoustic propagation filters to be derived from the resulting sound paths when used in combination with MATLAB and the ITA-Toolbox.



#### Significance

- Provides critical simulation capabilities for urban acoustics where sound interactions with structures such as buildings and walls are necessary.
- Bridges the gap between C++ geometrical computations and accessible Python workflows.





## PELICAN

PELICAN is an application primarily responsible for running geometrical acoustics propagation models to calculate physical propagation parameters based on known propagation paths, such as those computed by PIGEON. In the overall workflow of dynamic acoustic simulations, particularly for urban environments, it serves as the critical intermediate link that connects the "path-finding" stage with the "signal processing" stage.



#### Key Functions

- **Propagation Parameter Calculation:** Calculates specific physical parameters such as air attenuation, propagation delay, and diffraction effects for given acoustic paths.
- **Complex Path Interpretation:** Capable of processing and interpreting lists of complex combination paths that include both reflections and diffractions.
- **System Integration:** Integrates deeply with upper-level simulation engines such as Egret and Pynamic through dedicated configuration classes to automate the execution of propagation simulations.



#### Significance

- Connecting the path-finding application (PIGEON) with the digital signal processing application (DOVELET).





## DOVELET

DOVELET functions as the final signal processing component in a complete auralization pipeline, succeeding the path-finding of PIGEON and the propagation parameter calculation of PELICAN. 



#### Key Functions

- **Signal Processing:** Applies physical propagation effects to the source signal, such as air attenuation, to create the final auralization.
- **Configuration:** Utilizes the `dovelet-app` command-line application to run auralization experiments based on specific configuration files.
- **Final Processing:** It serves as the final step in the Pynamic toolchain by transforming geometric and physical propagation data into the final processed sound signal.



#### Significance

- DOVELET makes it much easier to test and evaluate DSP for urban auralizations directly in Python rather than C++.
- Allows for quicker iterations in research and provides the flexibility to use other Python libraries to enhance the DSP pipeline.





## Pynamic

Pynamic (short for Pynamic-Pigeon-Auralization) is a Python package designed to streamline the entire dynamic auralization process into a single pipeline. It acts as the  framework that explicitly unites the three core "bird" modules: it integrates the geometrical path-finding of PIGEON, the propagation parameter calculations of PELICAN, and the final digital signal processing of DOVELET. 



#### Key Functions

- **Full Auralization Pipeline:** Automates the complete workflow from extracting 3D scene geometry (often defined in Blender projects) to generating the final spatial audio output.
- **Seamless Component Integration:** Automatically handles the data: passing the path geometry from PIGEON, to the physical attenuation and delay data from PELICAN, and finally to the variable delay lines and filters in DOVELET.
- **Acoustic Visualization & Animation:** Goes beyond purely generating audio by offering tools to create animations that visually represent sound propagation paths within a scene, as well as functions to plot specific propagation parameters.



#### Significance

- **Unified Workflow:** Eliminates the need to manually script and transfer data between the various C++ backends and the final DSP framework, simplifying the dynamic urban auralization.
- **Visualization:** By offering both acoustic rendering and visual animation tools, researchers can simultaneously listen to and see the complex acoustic interactions like diffractions and reflections.
- **Accessibility:** By wrapping complex C++ computations into a convenient Python package accessible via the IHTA registry, making it easier to generate urban simulations.





## EGRET

EGRET is a simulation engine designed to coordinate acoustic pathfinding and sound propagation simulations. It serves as a central framework that combines the capabilities of the PIGEON library (for path simulation) and the PELICAN library (for propagation simulation). 





## Pyfar

Pyfar is an open-source Python package developed specifically for acoustics research. It serves as an ecosystem that supplies functions for the acquisition, storage, processing, and inspection of audio signals and acoustic data. 



#### Key Functions

- **Data Storage and Management:** Provides fundamental classes to store and manage audio data across time and frequency domains, as well as spatial properties like `Coordinates`, `Orientations`, and `TransmissionMatrix`.
- **Signal Processing:** Features DSP modules including FFT and various filter structures.
- **Visualization:** Includes dedicated plotting modules (`pyfar.plot`) to graphically analyze and inspect audio signals and structural acoustic data directly within Python.



#### Significance

- **Standardization:** It standardizes how researchers handle acoustic data, improving code reliability and reproducibility across projects.



### sofar

sofar is a Python package designed for reading, writing, and validating SOFA (Spatially Oriented Format for Acoustics) files against the AES69 standard. It integrates with the `pyfar` ecosystem to standardize the storage and extraction of spatial audio data, streamlining the post-processing of simulated outputs like BRIRs.



### spharpy

spharpy (Spherical Array Processing in Python) is a library dedicated to spherical microphone array signal processing and spherical harmonics computations. It provides accessible Python tools for beamforming, spatial sampling, and 3D visualization, which are essential for rendering and analyzing Higher-Order Ambisonics (HOA).



### pyrato

pyrato (Python Room Acoustics Tools) is a package focused on evaluating standard room acoustic parameters. It enables a pure-Python workflow by processing measured or simulated room impulse responses (RIRs) to calculate key metrics such as reverberation time and clarity.
