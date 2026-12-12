# soft-contact-km
Mathematical Modeling Capstone Project: a bubble gripper (inflated elastic membrane)
pressed onto a rigid object, building on the kinematic-match (KM) method of
Agüero et al. (2022), *Impact of a rigid sphere onto an elastic membrane*.

## Layout

```
Capstone_Simulation_v1.ipynb   the simulation (temporary notebook, see below)
figures/                       scripts for the write-up figures
plots/                         generated PNGs (same names as the plots/ folder in Overleaf)
```

## Simulation

`Capstone_Simulation_v1.ipynb` is the first running simulation: an axisymmetric
inflated membrane, held at the rim, under a prescribed outside pressure. It is a
temporary notebook and will be split into proper `.py` files later.

Each time step solves the nonlinear system $F(\mathbf{x}) = 0$ for the
displacement $\eta$ and velocity $u$ at the nodes (implicit in time, finite
differences in $\theta_0$), using `scipy.optimize.fsolve` or a hand-written
Newton's method.

| Section | What it does |
|---|---|
| Slope on the grid, the system $F$, solver | discretisation, `step_fsolve` / `step_newton`, and `run` |
| Pressure | `ramp`, `ramp_and_hold`, and a `gaussian` distribution along the membrane |
| Model verification tests | rest sphere stays at rest; constant pressure settles to the Laplace-law sphere |
| Experiment with outside pressure | uniform ramp: `membrane.gif`, `fig_pole_plot.png` |
| Non uniform distribution of pressure | Gaussian ramp: `membrane_gaussian.gif`, `fig_pole_gaussian.png` |
| Choose a solver | `fsolve` against Newton's method (time, calls of $F$, difference) |
| Choose optimal grid | halve $\delta t$ (study 1) and $\delta\theta$ (study 2) |

The parameters and the switches `RUN_STUDY_1` / `RUN_STUDY_2` are in the second
cell. The GIFs and PNGs are saved in the folder the notebook is run from. A full
run takes a while: both studies repeat the simulation several times.

```bash
pip install numpy scipy matplotlib pillow jupyter
jupyter notebook Capstone_Simulation_v1.ipynb
```

## Figures

| Script | Output |
|---|---|
| `figures/fig_variables.py` | `plots/fig_variables.png`: set-up and variables |
| `figures/fig_curvature.py` | `plots/fig_curvature.png`: pressure and curvature (1D piece) |
| `figures/fig_two_curvatures.py` | `plots/fig_two_curvatures.png`: curvature in two directions |
| `figures/fig_deformed_element.py` | `plots/fig_deformed_element.png`: forces on the deformed membrane element |

Run the figure scripts:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install numpy matplotlib
python figures/fig_variables.py
python figures/fig_curvature.py
python figures/fig_two_curvatures.py
python figures/fig_deformed_element.py
```

Scripts can be run from any folder; outputs always go to `plots/`.
