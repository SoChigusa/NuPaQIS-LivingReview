# Classification corrections

This proposal builds on [the original computing proposal](https://github.com/SoChigusa/NuPaQIS-LivingReview/tree/537267eb9c2698634d683885408bf249ac7bb394). It updates 30 records and sets aside 10 for review, leaving 1,008 papers. The original preview remains available. Links in the tables open the relevant PDF page.

The changes address documented physics targets, measured quantities and methods. Secondary-only disagreements and open questions about the scope of precision instruments or quantum-inspired solvers remain for discussion. When the old secondary already names the measured coupling, it becomes the primary without a duplicate.

## Updated records

| Paper | Change | Evidence |
|---|---|---|
| [2309.09160](https://arxiv.org/pdf/2309.09160#page=22) | NuPa · Axion-Electron Coupling → Axion-Nucleon and EDM Coupling<br>QIS · Superconducting and Solid-State Platforms → Atomic, Molecular, and Nuclear Platforms | Figure 5 gives a neutron-coupling limit derived from nuclear-spin excitations in superfluid helium-3. |
| [2001.08940](https://arxiv.org/pdf/2001.08940#page=1) | NuPa · Axion-Photon Coupling → Axion-Electron Coupling | The measured coupling is to electronic spins. The photon–magnon system transduces the signal. |
| [2504.20398](https://arxiv.org/pdf/2504.20398#page=1) | NuPa · Dark Photons and Hidden Sectors → Axion-Photon Coupling | The concrete readout design is motivated by the DMRadio axion search. Hidden photons are mentioned as a possible application. |
| [2107.10260](https://arxiv.org/pdf/2107.10260#page=4) | NuPa · Scalar Dark Matter → Axion-Nucleon and EDM Coupling<br>QIS · Open Quantum Systems and Decoherence → Atomic, Molecular, and Nuclear Platforms | The axion-gradient response is expressed in terms of a neutron gyromagnetic ratio and a nuclear spin coupling. Stochastic field fluctuations drive the measurement model. |
| [2109.08822](https://arxiv.org/pdf/2109.08822#page=1) | NuPa · Scalar Dark Matter → Dark Photons and Hidden Sectors | The authors explicitly constrain a B−L vector field. The introduction distinguishes this from earlier scalar searches. |
| [2506.07763](https://arxiv.org/pdf/2506.07763#page=4) | NuPa · Scalar Dark Matter → Particle-like Dark Matter | The reported constraint is on a dark-matter–nucleon scattering cross section from repeated momentum transfers. |
| [2506.09862](https://arxiv.org/pdf/2506.09862#page=4) | NuPa · Event Classification → Jet Reconstruction | The learned representation is tested by tagging individual jets. |
| [2111.07806](https://arxiv.org/pdf/2111.07806#page=6) | NuPa · Jet Reconstruction → Event Classification<br>Add Noise Mitigation | The algorithm assigns already reconstructed jets to decay branches to classify the event topology (page 2). The appendix reports ten spin-reversal transforms to reduce systematic annealer bias. |
| [2203.08805](https://arxiv.org/pdf/2203.08805#page=9) | Add Variational Quantum Algorithms (VQA) | Section IV.B reviews variational classifiers and their training in particle physics. |
| [2208.06750](https://arxiv.org/pdf/2208.06750#page=7) | NuPa · Jet Reconstruction → Jets and Hadronization | The simulation follows the transverse broadening of a jet propagating through a medium. |
| [2008.03647](https://arxiv.org/pdf/2008.03647#page=1) | NuPa · Effective Field Theories → Scalar and Fermion Theories | The numerical calculation concerns a free scalar field on a spatial lattice. Nuclear effective theories are discussed as possible applications. |
| [2405.08056](https://arxiv.org/pdf/2405.08056#page=3) | QIS · Entanglement and Bell Nonlocality → Entanglement Entropy and Complexity | The central result is a relation between scattering cross sections and entanglement entropy. |
| [2007.15029](https://arxiv.org/pdf/2007.15029#page=1) | NuPa · Gravitational Wave Detection → Tests of Gravity and Equivalence Principle | The experiment tests gravity-mediated entanglement between two masses. The noise calculation concerns a matter-wave interferometer. |
| [2506.05757](https://arxiv.org/pdf/2506.05757#page=3) | NuPa · Gauge Theories → Mass and Double Beta Decay | The observable is neutrinoless double beta decay enabled by a Majorana mass term in a lattice QCD simulation. |
| [1911.03505](https://arxiv.org/pdf/1911.03505#page=2) | Add Amplitude Amplification, Tensor Networks | Lemma 2 and Theorem 1 use fixed-point amplitude amplification to transfer between ground states. Page 4 describes the DMRG calculation of matrix product states used for the numerical test. |
| [2505.03111](https://arxiv.org/pdf/2505.03111#page=4) | NuPa primary · Scalar and Fermion Theories<br>Retain Schwinger Model as NuPa secondary<br>Add Noise Mitigation, Tensor Networks, Variational Quantum Algorithms (VQA) | The authors simulate inelastic scattering on a one-dimensional Ising chain (Sec. III, Eq. 5). In the Schwinger model, they find that wavepacket fidelity largely plateaus after two ADAPT-VQE steps (Fig. 10, p. 18). They optimize preparation circuits with ADAPT-VQE on a classical matrix product state simulator and use it to simulate the collision (Methods D, p. 21). They correct the hardware measurements using operator decoherence renormalization (p. 7, Fig. 17 on p. 27). |
| [2407.19022](https://arxiv.org/pdf/2407.19022#page=14) | Add Noise Mitigation | The authors report applying error mitigation and suppression routines to the IBM Brisbane simulation. Figure 4 compares the hardware result with direct evolution. |
| [2104.03273](https://arxiv.org/pdf/2104.03273#page=6) | QIS · Real-Time Dynamics → Equilibrium Properties and Spectra<br>Add Noise Mitigation | The quantum Lanczos calculation returns energy levels. The hardware analysis applies readout mitigation and Richardson extrapolation. |
| [2407.13914](https://arxiv.org/pdf/2407.13914#page=7) | Add Noise Mitigation | The hardware analysis uses decoherence renormalization and postselection to mitigate errors in flavor probabilities. Appendix C also reports the procedure for four neutrinos. |
| [2411.04203](https://arxiv.org/pdf/2411.04203#page=4) | QIS · Entanglement and Bell Nonlocality → Magic and Nonstabilizerness | Figure 4 tracks magic per neutrino, a non-stabilizer resource. |
| [2508.20520](https://arxiv.org/pdf/2508.20520#page=7) | NuPa · Collective Flavor Dynamics → Detector Technologies | The collective effect occurs in the detector spins. Axions, dark photons and background neutrinos provide incident signals. |
| [2205.09384](https://arxiv.org/pdf/2205.09384#page=5) | NuPa · Oscillations and Propagation → Collective Flavor Dynamics<br>QIS · Entanglement and Bell Nonlocality → Entanglement Entropy and Complexity | Two interacting neutrino beams undergo collective flavor evolution. Equation 17 measures subsystem von Neumann entropy. |
| [2410.09137](https://arxiv.org/pdf/2410.09137#page=7) | QIS · Entanglement and Bell Nonlocality → Entanglement Entropy and Complexity | Equations 12 and 13 compute the von Neumann entropy of a flavor mode in vacuum and matter. Figure 3 compares these entropies. |
| [2102.12260](https://arxiv.org/pdf/2102.12260#page=5) | QIS · Equilibrium Properties and Spectra → State Preparation Protocols<br>Add Amplitude Amplification | The algorithm prepares a state by imaginary-time propagation. Figure 4 evaluates amplitude amplification of the successful ancilla outcome. |
| [2510.23426](https://arxiv.org/pdf/2510.23426#page=1) | NuPa · Nuclear Reactions and Response → General Methods<br>QIS · State Tomography and Characterization → Magic and Nonstabilizerness | The same non-stabilizer measure is examined in nucleon scattering and Møller scattering. |
| [2405.10268](https://arxiv.org/pdf/2405.10268#page=5) | QIS · State Tomography and Characterization → Magic and Nonstabilizerness | The principal quantity is the magic power of scattering matrices. The authors also study magic in the deuteron. |
| [2506.18966](https://arxiv.org/pdf/2506.18966#page=1) | NuPa · Hadron Structure and Deep Inelastic Scattering → Gauge Theories | The explicit algorithm treats lattice gauge Hamiltonians with dynamical fermions, including orbifold lattice QCD. |
| [2608.16783](https://arxiv.org/pdf/2608.16783#page=1) | NuPa · Hadron Structure and Deep Inelastic Scattering → Gauge Theories | The paper constructs time evolution for an SU(3) lattice Hamiltonian in axial gauge and bounds the resource cost. |
| [2507.07194](https://arxiv.org/pdf/2507.07194#page=5) | NuPa · Jets and Hadronization → Scattering Amplitudes | The circuits evaluate color factors and interference terms of perturbative scattering amplitudes. |
| [2603.15621](https://arxiv.org/pdf/2603.15621#page=1) | NuPa · Jets and Hadronization → Scalar and Fermion Theories<br>QIS · Quantum Circuits and Subroutines → Real-Time Dynamics | Schmidt decompositions of a time-evolved Ising field theory state separate outgoing collision channels. The simulation uses matrix product states. |

## Omitted from this preview

Each entry below lacks a substantive connection between a nuclear or particle physics problem and a quantum information contribution in the study itself. The papers remain in the original proposal.

| Paper | Evidence |
|---|---|
| [2511.04856](https://arxiv.org/pdf/2511.04856#page=5) | The authors identify an application to CERN beam control as future work. The present result is a general reinforcement learning model. |
| [1904.05414](https://arxiv.org/pdf/1904.05414#page=7) | The calculation uses conventional Monte Carlo sampling. The authors propose a future tensor-network study. |
| [1905.04386](https://arxiv.org/pdf/1905.04386#page=9) | The authors solve the Bethe equations for energy levels and eigenstates. They explicitly defer a study of entanglement to future work. |
| [2412.12268](https://arxiv.org/pdf/2412.12268#page=2) | The calculation addresses Pauli blocking and linear flavor stability. No entanglement entropy, information measure or quantum simulation method is reported. |
| [2409.13322](https://arxiv.org/pdf/2409.13322#page=3) | The qubit is formed from molecular spin isomers in a rovibrational state. The paper does not study isomeric levels of a nucleus or a particle-physics observable. |
| [2302.10219](https://arxiv.org/pdf/2302.10219#page=6) | The quantum algorithm is demonstrated on a charge-density-wave material. The study contains no nuclear response application. |
| [2404.01454](https://arxiv.org/pdf/2404.01454#page=1) | The target is electronic response in molecular and condensed-phase spectroscopy. The nuclei enter as fixed charges. |
| [2603.15608](https://arxiv.org/pdf/2603.15608#page=3) | Neutrons probe magnetic excitations of a condensed-matter spin system. The extracted response is that of the material. |
| [1401.8033](https://arxiv.org/pdf/1401.8033#page=1) | Nuclear magic numbers follow from shell closure and pairing energy. The calculation does not measure entanglement entropy or non-stabilizerness. |
| [1103.3654](https://arxiv.org/pdf/1103.3654#page=6) | The entropy follows from thermodynamic relations for produced gluons. The analysis does not establish a quantum information measure. |
