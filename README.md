<!-- Language switch: lets visitors jump to the other version of this file. -->
**English** · [Español](README.es.md)

<!-- Name and one-sentence pitch: what the project does and who it is for. -->
# Computational Physics Lab

An interactive Streamlit web app that solves four classic physics problems with numerical methods written from scratch, checks three of them against the exact analytical answer, and animates the results for students.

<!-- Live demo: lets visitors try the app without installing anything. -->
**[▶ Live demo](https://fisica-cc-6320-2026-1-grupo-9.streamlit.app/)**: opens without an account. It runs on Streamlit Community Cloud and may take a few seconds to wake up.

<!-- Problem and solution: the context a recruiter needs in a few seconds. -->
## Problem and solution

- **Problem:** many physics problems have no simple closed-form answer and must be solved numerically. Static textbook pages do not show how a numerical method works or how close it gets to the true answer.
- **Solution:** one web app, built as a team project for a university course (*Física para Ciencias de la Computación*), with four simulations. Each one solves its problem with a numerical method and lets the user move sliders and watch the plots and animations update; three of them also compare the result with the analytical solution. The pages are labeled DDA to DDD, the course's codes for its four graded assignments.
- **Methods covered:** trapezoidal rule (two problems), second-order finite differences for the wave equation, and fourth-order Runge-Kutta (RK4) for a system of differential equations.

> The app interface is in Spanish.

<!-- Highlights: up to five strengths, each one visible in the code. -->
## Highlights

- **Numerical methods implemented by hand:** the trapezoidal rule, an explicit finite-difference scheme and RK4 are coded directly with Python and NumPy, not taken from a solver library.
- **Validated against exact solutions:** three simulations show the numerical value, the analytical value and the percentage error side by side (0.032 % for the dam force and 0.071 % for the field at 2 m, with default inputs); the wave simulation starts from the exact solution and sets its time step to keep the Courant number at 0.90, below the stability limit of 1.
- **Interactive:** sliders change the inputs (dam length and height, number of trapezoids, distance to the charged rod, position along the light ray, vibration mode in a preview) and the results and plots are redrawn after each change.
- **Custom animations:** three pages embed HTML5 Canvas animations written in JavaScript and fed with values computed in Python.
- **Code linked to the physics:** each page has a table that maps each formula to the function or line of code that implements it, plus a sidebar with the key code for a class presentation.

<!-- Screenshots: real captures from the app, stored in assets/. -->
## Screenshots

### Home

![Home page with the four simulations](assets/home.png)

### Simulations

| Hydraulic Force | Electric Field |
|-----------------|----------------|
| ![Animated pressure on the dam and conclusions](assets/hydraulic-force.png) | ![Animated field of the charged rod and results table](assets/electric-field.png) |

| Standing Waves | Optical Mirage |
|----------------|----------------|
| ![Antinode amplitude over time and string animation](assets/standing-waves.png) | ![Light ray path with local angle and observer](assets/optical-mirage.png) |

<!-- Architecture: how the parts connect and where each technology comes in. -->
## Architecture

```mermaid
flowchart LR
    U[User in the browser] --> A["app.py<br/>Streamlit: sidebar menu + routing"]
    A --> H["inicio.py<br/>home page"]
    A --> S1["hydraulic_force.py<br/>trapezoidal rule"]
    A --> S2["electric_field.py<br/>trapezoidal rule"]
    A --> S3["standing_waves.py<br/>finite differences"]
    A --> S4["optical_mirage.py<br/>RK4"]
    S1 & S2 & S3 & S4 --> N["NumPy<br/>numerical computation"]
    S1 & S2 & S3 & S4 --> M["Matplotlib<br/>static plots"]
    S1 & S2 & S3 --> C["HTML5 Canvas + JavaScript<br/>animations via components.html"]
    S2 --> P["pandas<br/>results table"]
    S3 --> SC["SciPy find_peaks<br/>peaks of the oscillation"]
```

<!-- Technology table: each tool, where it is used and what for. -->
## Technologies

| Technology | Where | What for |
|---|---|---|
| Python 3.12 | Whole project | Language for the models and the app |
| Streamlit | `app.py`, `inicio.py`, all files in `simulations/` | Web interface, sliders, metrics, LaTeX formulas, navigation with `session_state` |
| NumPy | All four files in `simulations/` | Arrays, vectorized finite-difference update, RK4 state vector |
| Matplotlib | All four files in `simulations/` | Plots of numerical vs analytical results, trapezoids, ray path |
| HTML5 Canvas + JavaScript | `hydraulic_force.py`, `electric_field.py`, `standing_waves.py` | Animations embedded with `streamlit.components.v1.html` |
| SciPy | `standing_waves.py` | `find_peaks` to mark the maxima of the antinode oscillation |
| pandas | `electric_field.py` | Results table shown with `st.dataframe` |

<!-- Folded sections below: detail for interviewers and for the owner. -->

<details>
<summary><b>How the core works: numerical method vs exact solution</b></summary>

Each simulation lives in its own file under `simulations/`. Three of them (hydraulic force, electric field, optical mirage) follow the same pattern:

1. **Model:** the physics is written as an integral or a differential equation (shown on the page with LaTeX).
2. **Numerical solution:** a hand-written method computes the answer.
3. **Exact solution:** the analytical formula is computed too.
4. **Comparison:** the page shows both values and the percentage error; the two integration pages also plot both curves together.

The standing-waves page uses the exact solution only as its starting state and does not compute an error figure.

| Simulation | Problem | Method | Checked against |
|---|---|---|---|
| Hydraulic force (`hydraulic_force.py`) | Total force of a fluid with variable density on a dam | Trapezoidal rule, `n` from 1 to 1000 | Closed-form integral |
| Electric field (`electric_field.py`) | Field of an infinite charged rod at distance `x` | Trapezoidal rule, Δy = 0.01 m over a 100 m half-rod (10,000 intervals per point, 200 points) | E = λ / (2πε₀x) |
| Standing waves (`standing_waves.py`) | String fixed at both ends, mode n = 7 | Explicit 2nd-order finite differences, 251 nodes, Courant number 0.90 | Exact standing wave used only as the starting state |
| Optical mirage (`optical_mirage.py`) | Light ray bending in air with refractive index n(y) = n₀ + αy | RK4 on the coupled system dy/dx = tan θ, dθ/dx = α/n(y), 12,000 steps | Minimum height from Snell's invariant |

**Why it was built this way:** the exact solution is only used as a reference. The pages explain that a numerical method is needed when the density, geometry or medium is too complex for a closed formula, and the error figure shows how far the method can be trusted.

Figures checked by running the numerical code outside the app (with the default inputs):

- Hydraulic force: error 0.032 % with n = 6 at L = 2 m, H = 3 m; at most 0.74 % with n = 6 over the whole slider range.
- Electric field: error 0.071 % at x = 2 m, growing to 21.8 % at x = 80 m, because a 200 m rod (±100 m) no longer behaves like an infinite one at that distance.
- Optical mirage: y_min ≈ 0.720 m at x ≈ 30.2 m, matching the theoretical value to about 10⁻⁷ %.
- Standing waves: v ≈ 136.9 m/s, f ≈ 191.7 Hz, about 28,000 time steps per run.

</details>

<details>
<summary><b>Standing waves: finite differences and stability</b></summary>

File: `simulations/standing_waves.py`

- The string is split into 251 points (Δx = 0.01 m). Each time step updates all inner points at once with NumPy slicing:
  `u_next[1:-1] = 2*u_curr[1:-1] - u_prev[1:-1] + a**2 * (u_curr[2:] - 2*u_curr[1:-1] + u_curr[:-2])`
- Both ends are kept at zero (fixed ends).
- The time step is Δt = 0.90·Δx/v, so the Courant number is 0.90 by construction. The page displays it next to the stability limit of 1.
- The first two time levels come from the exact solution y = 2A·sin(kₙx)·sin(ωt), so the run starts in the right mode.
- Five snapshots a quarter period apart are captured, and the motion of one antinode is tracked over two periods. `scipy.signal.find_peaks` marks its maxima so the period can be read off the plot.
- A canvas animation steps through the five snapshots, and a separate slider shows nodes and antinodes for modes 1 to 10.

**Why:** a fixed 10 % margin under the Courant limit keeps the explicit scheme stable without needing a smaller step.

</details>

<details>
<summary><b>Optical mirage: RK4 on a system of equations</b></summary>

File: `simulations/optical_mirage.py`

- The state is the vector u = (y, θ): height and angle of the ray.
- `sistema_ecuaciones` returns (tan θ, α/n(y)); `rk4` advances it from x = 0 to 60 m with step 5 mm using the four slopes k₁…k₄ and weights (1, 2, 2, 1)/6.
- The page checks the condition for a mirage to exist (α greater than a minimum value) and compares the simulated lowest point with the value from Snell's invariant n(y)·cos θ = constant.
- A slider moves along the path and draws the local angle and the apparent direction seen by an observer.

**Why:** RK4 gives fourth-order accuracy using only evaluations of the right-hand side, so a simple loop is enough to match the theory closely.

</details>

<details>
<summary><b>App structure and animations</b></summary>

- `app.py` sets up the page, builds the sidebar menu and calls the `mostrar()` function of the chosen module. Buttons on the home page (`inicio.py`) store the target page in `st.session_state` and rerun the app, so the menu and the buttons stay in sync.
- Each simulation module exposes one `mostrar()` function and keeps its model functions in the same file.
- The animations are HTML strings with a `<canvas>` and JavaScript, built in Python with f-strings so the computed values (pressures, field strength, string profiles as JSON) go straight into the script. They are rendered with `components.html`.
  - Hydraulic force: arrows whose length and speed follow the pressure at each depth.
  - Electric field: particles and arrows that move faster where the field is stronger, plus a measuring line at the chosen `x`.
  - Standing waves: play, pause, previous and next buttons over the five captured snapshots.

</details>

<details>
<summary><b>Skills shown in this project</b></summary>

- **Scientific computing / numerical methods:** numerical integration (trapezoidal rule), finite-difference methods for PDEs, Runge-Kutta (RK4) for ODE systems, stability analysis (CFL/Courant condition), error analysis against analytical solutions.
- **Python and data:** NumPy vectorization, Matplotlib data visualization, pandas tables, SciPy signal processing (peak detection).
- **Frontend / interactive apps:** Streamlit web apps, state management with `session_state`, HTML5 Canvas animations in JavaScript, embedding custom components.
- **Physics modeling:** hydrostatics, electrostatics, wave mechanics, geometric optics; turning physical laws into code.
- **Communication:** explaining models step by step with LaTeX formulas and mapping each formula to its code.

</details>

<details>
<summary><b>Design decisions, limits and next steps</b></summary>

**Design decisions**

- One module per simulation, each with a single entry point (`mostrar()`), so a new simulation needs a new file plus an import and a menu entry in `app.py`.
- Numerical methods are written as plain loops or NumPy slices so the code can be read next to the formula.
- Each page ends with conclusions: whether the goal was met, why the error is what it is, the method's limits and its advantages.

**Limits**

- There are no automated tests.
- Most physical parameters are fixed in the code; only the hydraulic force page lets the user change the model inputs (L, H, n). The other pages let the user move the measuring distance, move along the light ray, or preview other vibration modes without rerunning the simulation.
- The electric field page recomputes 200 × 10,000 trapezoids in a pure Python loop on every interaction, which makes it slower to respond.
- The interface text is in Spanish only.

**Next steps**

- Add more computational physics simulations.
- Incorporate additional numerical methods.
- Improve parameter validation and error handling.
- Export simulation results.
- Add automated tests.
- Enhance documentation for each simulation.
- Vectorize or cache the electric field computation.
- Measure the finite-difference error against the exact standing wave.

</details>

<details>
<summary><b>How to run it</b></summary>

**Requirements:** Python 3.12 and the packages in `requirements.txt` (the pinned NumPy 1.26.4 does not support newer Python versions).

```bash
git clone https://github.com/LuisLazaroMachado/computational-physics-lab.git
cd computational-physics-lab
pip install -r requirements.txt
```

```bash
streamlit run app.py
```

or

```bash
python -m streamlit run app.py
```

**Project structure**

```text
computational-physics-lab/
│
├── assets/                  # screenshots used in this README
├── simulations/
│   ├── hydraulic_force.py   # trapezoidal rule: force on a dam
│   ├── electric_field.py    # trapezoidal rule: field of a charged rod
│   ├── standing_waves.py    # finite differences: string modes
│   └── optical_mirage.py    # RK4: light ray in a mirage
├── app.py                   # entry point, menu and routing
├── inicio.py                # home page
├── requirements.txt
├── LICENSE
├── README.md
└── README.es.md
```

</details>

<!-- License: tells visitors how they may reuse the code. -->
## License

This project is distributed under the MIT License. See the [`LICENSE`](LICENSE) file for more information.
