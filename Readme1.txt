# Cosmological Constraints on a K-essence Field Using MCMC

Complete Bayesian analysis of a K-essence cosmological model using modern cosmological datasets.

## Features

- **Multi-dataset constraints**: Planck CMB + Pantheon+ SNIa + BAO + DES weak lensing
- **Parallel MCMC**: Efficient sampling with emcee
- **K-essence physics**: Non-canonical kinetic terms, sound speed evolution
- **Hubble tension analysis**: Quantifies reduction in H₀ tension
- **Reproducible**: Fixed random seeds and complete documentation

## Model Description

This code implements a K-essence scalar field model with:
- Potential: V(φ) = V₀[1 - exp(-φ²/(2φ₀²))]
- Kinetic term: K(X) = X + λX²/Mpl⁴ where X = (1/2)∂μφ∂μφ
- Sound speed: c_s² = K_X/(K_X + 2XK_XX)

## Quick Start

```bash
pip install -r requirements.txt
python kessence_mcmc_analysis.py