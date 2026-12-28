# Spherical Harmonics Visualizer

An interactive, browser-based 3D visualization of the spherical harmonics $Y_\ell^m(\theta, \phi)$, built as a standalone single-file web application with a dark, Manim-inspired mathematical aesthetic.

**Live Demo:** [maciaspablo.github.io/spherical-harmonics](https://maciaspablo.github.io/spherical-harmonics/)

---

## Features

* **Quantum Number Controls:** Adjust orbital angular momentum ($\ell = 0$ to $6$) and magnetic quantum number ($m = -\ell$ to $+\ell$) with smooth 3D morphing between eigenstates.
* **Visualization Modes:**
  * Probability density $|Y_\ell^m(\theta, \phi)|^2$
  * Amplitude magnitude $|Y_\ell^m(\theta, \phi)|$
  * Real and imaginary tesseral harmonics $\text{Re}(Y_\ell^m)$ and $\text{Im}(Y_\ell^m)$
  * **Superposition Mode:** Combine eigenstates with adjustable complex coefficients and live time evolution $e^{-iE_\ell t/\hbar}$.
* **Live Analytical Notation:** Dynamic rendering of exact normalized formulas, associated Legendre polynomials $P_\ell^m(\cos\theta)$, and phase factors using **KaTeX**.
* **Color Mapping:** Switch between complex phase HSV, Manim Indigo–Magenta gradients, and classic positive/negative sign coloring.
* **3D Visual Aids:** Interactive `OrbitControls`, toggleable nodal planes/cones, unit sphere reference, and a 2D polar cross-section.
* **Manim Export:** Generate and copy a runnable Python `ThreeDScene` script to render the current surface in Manim.

---

## Tech Stack & Deployment

* **Single-file architecture:** Pure HTML, CSS, and JavaScript (`index.html`) with no build step or bundler required.
* **Libraries (via CDN):** [Three.js](https://threejs.org/) (`OrbitControls`) and [KaTeX](https://katex.org/).

### Running Locally
Clone the repository and open `index.html` directly in any modern web browser:

```bash
git clone https://github.com/maciaspablo/spherical-harmonics.git
cd spherical-harmonics
```

---

## Attribution

This project is an independent recreation inspired by the classic [École Polytechnique Quantum Physics Spherical Harmonics applet](https://www.quantum-physics.polytechnique.fr/sphericalHarmonics.php?lang=1), modernized as a standalone interactive web visualization using Three.js and KaTeX.

---

## Related Visualizations

* **Spin-1/2 & $SU(2)$ Bloch Sphere Simulator:** [maciaspablo.github.io/spin_sphere](https://maciaspablo.github.io/spin_sphere/)
* **Matrix Mechanics & Quantum Harmonic Oscillator:** [maciaspablo.github.io/matrix_qho](https://maciaspablo.github.io/matrix_qho/)

---

**Author:** Pablo Macías López  
Yale University — B.Sc. Physics (Intensive) & B.A. Film and Media Studies