---
title: "Predicting NMR relaxation of phosphonium ionic liquids from first principles"
date: 2023-02-22
summary: "Master's thesis, University of Rostock. Polarizable molecular dynamics simulations that predict how nuclear spins in ionic liquids relax, from the motion of every atom."
math: true
---

<figure class="wide">
  <img src="coupling-field.jpg" alt="Magnetic field lines of two coupled nuclear spins" width="1600" height="1051">
  <figcaption>Two nuclear spins, each a tiny magnet. The field of one reaches the other, so they are coupled.</figcaption>
</figure>

## In plain words

Every hydrogen and fluorine nucleus is a tiny magnet. In an NMR experiment a strong magnetic field lines these magnets up, a radio pulse knocks them over, and they then drift back to equilibrium. How fast they come back, the relaxation rate, depends on how the molecules around them move: how quickly they rotate, how fast they diffuse past each other, and how close their neighbours sit. Measured over many field strengths, this gives an NMR dispersion (NMRD) profile, a fingerprint of the dynamics of the liquid.

The difficulty is reading that fingerprint. Experiments give one number per field strength, averaged over all nuclei and all motions. In my thesis I computed the profiles instead, directly from molecular dynamics simulations, so every contribution can be traced back to a specific pair of atoms and a specific motion.

The liquids were three phosphonium ionic liquids: the triethylphosphonium cation, [P<sub>222</sub>H]<sup>+</sup>, combined with the anions NTf<sub>2</sub><sup>−</sup>, OTf<sup>−</sup> and OMs<sup>−</sup>. Ionic liquids are salts that are liquid near room temperature. Phosphonium ionic liquids are used as lubricants and electrolytes, and they behave differently from their more common nitrogen analogues.

## A bit of theory

Two spins couple through their magnetic dipoles. The strength of the coupling falls off with the third power of their distance $r$ and depends on the angle $\gamma$ between their connecting vector and the magnetic field.

<figure>
  <img src="coupling-geometry.jpg" alt="Dipolar coupling geometry: distance r and angle gamma between two spins" width="1400" height="919" loading="lazy">
  <figcaption>The coupling depends on the distance (as $1/r^3$) and on the angle $\gamma(t)$, and both change all the time as the molecules move.</figcaption>
</figure>

Because molecules move, $r$ and $\gamma$ fluctuate. These fluctuations are captured by the dipole-dipole correlation function, summed over all partner spins $j$:

$$G(t) = \left\langle \sum_j \frac{P_2\left[\cos\gamma_{ij}(t)\right]}{r_{ij}^3(0)\, r_{ij}^3(t)} \right\rangle$$

Its Fourier transform, the spectral density $J(\omega)$, says how much of the motion happens at a given frequency. The relaxation rate at the Larmor frequency $\omega$ then follows as

$$R_1(\omega) \propto J(\omega) + 4J(2\omega).$$

The sum splits naturally into an intramolecular part (spins in the same molecule, driven mainly by rotation) and an intermolecular part (spins in different molecules, driven mainly by diffusion): $R_1 = R_{1,\text{intra}} + R_{1,\text{inter}}$. How to compute the intermolecular part reliably from finite simulation boxes is described in our paper (Paschek et al., 2024, see below).

## The approach

<figure class="narrow">
  <img src="drude.jpg" alt="Drude oscillator: a charged particle attached to an atom by a spring" width="1000" height="482" loading="lazy">
  <figcaption>A Drude oscillator. A small charged particle on a spring lets each atom's electron cloud respond to the electric field of its neighbours.</figcaption>
</figure>

1. **A polarizable force field.** Ions in a liquid polarize each other strongly, and a model with fixed charges misses this. I combined two existing force fields and added atomic polarizabilities with Drude oscillators, parametrized from quantum chemistry. For two of the three liquids, the model reproduced the measured self-diffusion coefficients and viscosities well.
2. **Long simulations at several temperatures.** From the trajectories I computed every intra- and intermolecular H–H, H–F, F–F and H–P correlation function.
3. **From correlation functions to profiles.** Fourier transforms of the correlation functions give the spectral densities and, from those, the full frequency-dependent relaxation rates for <sup>1</sup>H and <sup>19</sup>F.

<video class="wide" autoplay loop muted playsinline width="720" height="720" aria-label="Animation of the dipolar couplings inside a rotating triethylphosphonium cation">
  <source src="coupling-animation.mp4" type="video/mp4">
</video>
<p class="caption">The couplings inside one triethylphosphonium cation. Each line is one spin pair whose distance and orientation change as the ion moves.</p>

<div class="figure-row">
<figure>
  <img src="coupling-network-inter.jpg" alt="Network of intramolecular dipolar couplings in the cation" width="1000" height="1000" loading="lazy">
  <figcaption>Intramolecular couplings: every hydrogen pair inside the cation.</figcaption>
</figure>
<figure>
  <img src="coupling-network-neighbours.jpg" alt="Couplings from one nucleus to the surrounding ions" width="1000" height="1000" loading="lazy">
  <figcaption>Intermolecular couplings: one nucleus and its neighbours in the liquid.</figcaption>
</figure>
</div>

## What came out

<figure>
  <img src="nmrd-profile.jpg" alt="Computed 1H NMR dispersion profile split into intra- and intermolecular contributions" width="916" height="535" loading="lazy">
  <figcaption>A computed <sup>1</sup>H dispersion profile, split into its intra- and intermolecular contributions.</figcaption>
</figure>

- For [P<sub>222</sub>H][NTf<sub>2</sub>], cation and anion rotate isotropically, and the internal rotations of the CF<sub>3</sub> and CH<sub>3</sub> groups matter for the dynamics of the ions.
- The intermolecular H–F and the intramolecular F–F contributions to relaxation are of similar size.
- The H–F cross-correlation contributes identically to the <sup>1</sup>H and the <sup>19</sup>F relaxation over the whole temperature range. In liquids with two kinds of nuclei, the <sup>1</sup>H and <sup>19</sup>F rates therefore have to be decomposed together, not one at a time.
- The contribution of the phosphorus nucleus is small, which confirms a common assumption.
- Shifting the correlation functions with the viscosity gives a master curve. From one long simulation at a single temperature, profiles at other temperatures can be predicted.

The overall message: with a sufficiently accurate force field, NMR dispersion profiles of complex liquids can be computed at moderate cost, and the simulations can test the decomposition models that are often used to interpret experiments.

## References

- E. Mock, *Predicting NMR Relaxation Properties of Phosphonium Ionic Liquids: A "First Principles" based Approach*, Master's thesis, University of Rostock, 2023. Reviewers: Prof. Dr. Ralf Ludwig, Dr. Dietmar Paschek.
- D. Paschek, J. Busch, **E. Mock**, R. Ludwig, A. Strate, Computing the frequency-dependent NMR relaxation of <sup>1</sup>H nuclei in liquid water, *J. Chem. Phys.* **160**, 074102 (2024). [doi:10.1063/5.0191052](https://doi.org/10.1063/5.0191052)
- L.-P. Hwang, J. H. Freed, Dynamic effects of pair correlation functions on spin relaxation by translational diffusion in liquids, *J. Chem. Phys.* **63**, 4017 (1975).
