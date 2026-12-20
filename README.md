# POD · Autoencoders · LSTM

**Reduced-order modeling and data-driven prediction of convection-dominated flows**

A scientific computing reference implementation for the two-dimensional Marsigli flow problem, combining a full-order Boussinesq solver, proper orthogonal decomposition (POD), Galerkin projection, neural compression and recurrent temporal prediction.

## Scientific workflow

```mermaid
flowchart TD
 F["2D Boussinesq solver"] --> S["Temperature and vorticity snapshots"]
 S --> P["POD / SVD"]
 P --> G["Galerkin POD"]
 P --> A["Dense autoencoder: 74 to 2"]
 S --> C["Convolutional autoencoder: 512 × 64 to 2"]
 A --> L["Latent LSTM + Euler rollout"]
 C --> M["Latent LSTM + Euler rollout"]
 G --> R["Field reconstruction and comparison"]
 L --> R
 M --> R
```

The diagram illustrates the algorithm, not measured results.

## Repository structure

| Script | Purpose |
| --- | --- |
| [01_full_order_solver.py](01_full_order_solver.py) | Generate reference snapshots using finite differences, Arakawa Jacobian, discrete sine transforms and third-order Runge–Kutta integration. |
| [02_pod_decomposition.py](02_pod_decomposition.py) | Center snapshots, compute SVD bases and modal coefficients. |
| [03_galerkin_pod.py](03_galerkin_pod.py) | Project governing equations onto POD modes and integrate reduced dynamics. |
| [04_pod_autoencoder_lstm.py](04_pod_autoencoder_lstm.py) | Compress POD coefficients with a dense autoencoder and forecast latent dynamics. |
| [05_convolutional_autoencoder_lstm.py](05_convolutional_autoencoder_lstm.py) | Learn a nonlinear representation directly from temperature fields. |
| [06_visualization.py](06_visualization.py) | Compare reference and reconstructed fields, modal energy and mean squared errors. |

## Numerical configuration

| Parameter | Value in source |
| --- | --- |
| Domain | 8 × 1 |
| Grid intervals | 512 × 64 |
| Reynolds numbers | 700, 900, 1000, 1100, 1300 |
| Training Reynolds numbers | 700, 900, 1100, 1300 |
| Held-out Reynolds number | 1000 |
| Richardson / Prandtl numbers | 4 / 1 |
| Final time / time step | 8 / 0.0005 |
| Snapshots per trajectory | 201 (including initial state) |
| POD basis stored / NLPOD modes | 100 / 74 |
| Latent dimension / LSTM lookback | 2 / 3 |
| LSTM architecture | 3 layers, 20 hidden units |
| Ensemble size / epochs / batch size | 10 / 250 / 32 |

## Methods

POD approximates a centered field by a linear combination of orthonormal spatial modes. NLPOD further compresses the modal coefficients into a two-dimensional latent space with a dense autoencoder. The convolutional autoencoder instead operates directly on cropped temperature fields. Both neural approaches use a parameter-conditioned LSTM to estimate latent time derivatives and advance them using Euler integration. Decoders reconstruct the temperature fields.

## Running the reference implementation

Clone the repository and work from its root:

```bash
git clone https://github.com/YassinAJANIF/POD-AEs-LSTM.git
cd POD-AEs-LSTM
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python 01_full_order_solver.py
python 02_pod_decomposition.py
```

The subsequent stages are described in [reproducibility notes](docs/reproducibility.md). The original scripts use legacy NumPy and Keras APIs and require compatibility fixes before a complete run. The dependency list is indicative, not a validated lockfile.

## Results and validation

The visualization script is designed to compare temperature contours, cumulative POD energy, and ensemble reconstruction/prediction MSE. Generated datasets, trained weights and numerical figures are not included. No new benchmark or accuracy claim is made here.

## Reference and attribution

The scientific scripts originate from **Shady E. Ahmed, Omer San, Adil Rasheed and Traian Iliescu**, *Nonlinear proper orthogonal decomposition for convection-dominated flows*, Physics of Fluids. [arXiv:2110.08295](https://arxiv.org/abs/2110.08295).

This repository reorganizes and documents the reference implementation; the original author headers are preserved. See [original README](docs/original-README.md). No new license is asserted for the original code.
