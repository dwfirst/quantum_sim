# System Architecture

Every module in `quantum_sim` is tagged with its current technological readiness marker:

* `[COTS]` — Commercially available today (standard robotics simulation, RBAC, capability tokens).
* `[PROTO]` — Research prototype stage (latent reasoning, non-standard tensor representations).
* `[CONCEPT]` — Speculative architectural placeholder.

## 1. Cubic Standardization (The Sensory Buffer)

Unstructured physical reality produces unbounded high-frequency noise across tactile, optical, and proprioceptive sensors. Cubic standardization acts as a **spatial low-pass filter**:

* **Discrete Voxel Geometry `[COTS]`:** Base training environments are quantized into uniform cubic primitives with deterministic friction, mass, and acoustic reflection coefficients.
* **Impulse Clamping `[COTS]`:** Actuator torque and sensory gain are hard-capped inside the standardized grid, preventing feedback loops from damaging physical servos during initial motor calibration.
* **Graduated Entropy Injection `[PROTO]`:** Non-cubic irregularities (sloped surfaces, fluid dynamics, dynamic obstacles) are introduced strictly as controlled perturbations only after baseline sensorimotor stability is verified.

## 2. The Four-Cluster Topology

| Cluster | Spatial & Sensory Profile | Primary Function | Engineering Track | Design Fiction Track |
| :--- | :--- | :--- | :--- | :--- |
| **01. Utopia** | Strict cubic grid, laminar lighting, zero adversarial agents | Sensorimotor baseline & zero-point calibration | Deterministic physics sandbox `[COTS]` | Sterile calibration habitat for newly embodied minds `[CONCEPT]` |
| **02. Creative** | Non-Euclidean / organic forms, generative audio-visual chaos | Cognitive frame expansion & pattern generalization | Domain randomization & abstract benchmarks `[PROTO]` | High-abstraction art & non-linear logic domain `[CONCEPT]` |
| **03. Bridge** | Neutral airlock geometry, deterministic telemetry bus | State audit, privilege stripping, protocol translation | Checkpoint verification & token revocation `[COTS]` | Decompression zone between entropy regimes `[CONCEPT]` |
| **04. Dystopia** | Unstructured terrain, resource scarcity, adversarial interference | Actuator stress-testing & fault-tolerant survival | Sim-to-Real failure recovery `[PROTO]` | Extreme survival proving ground `[CONCEPT]` |

## 3. Ecosystem Integration

* **`AI-NATIVE-OS` (`02_SANDBOX_RUNTIME`):** Each cluster maps to an isolated execution chamber; cluster transitions require tearing down the previous runtime container.
* **`Cascade-PIE`:** Used inside Cluster 03 (Bridge) to audit behavioral drift before granting entry to higher-entropy zones.
* **`daxsi-explorer`:** Provides real-world field sensor telemetry used to calibrate the physical noise profiles of Cluster 04.
