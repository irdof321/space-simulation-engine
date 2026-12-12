# Space Simulation Engine

**A modular N-body gravitational simulation engine in C#, with numerical benchmarks and interactive orbital visualization.**

![C#](https://img.shields.io/badge/C%23-512BD4?logo=dotnet&logoColor=white)
![.NET Standard](https://img.shields.io/badge/.NET_Standard-2.1-512BD4)
![WinForms](https://img.shields.io/badge/WinForms-.NET_10-512BD4)
![License](https://img.shields.io/badge/License-LGPL_2.1-blue)

## Overview

Space Simulation Engine is a personal scientific computing project exploring the numerical simulation of gravitational systems, orbital mechanics and reusable software architecture.

The objective is to develop a standalone physics library that can simulate systems ranging from a simple two-body problem to hierarchical planetary systems with moons, eccentric orbits and multiple stars. The numerical engine is independent of the rendering framework, allowing the same physics code to be used by different applications.

A separate [Unity project](https://github.com/irdof321/Space-simulation) explores visualization using the physics engine.

## Features

- **N-body gravity:** three-dimensional Newtonian gravitational interactions between bodies, computed using double-precision arithmetic.
- **Interchangeable numerical integrators:** explicit Euler, fourth-order Runge–Kutta (RK4) and Velocity Verlet.
- **Orbital mechanics:** conversion of Keplerian orbital elements into Cartesian positions and velocities, including orbital inclination, eccentricity and orientation.
- **Hierarchical initialization:** recursive initialization of planetary systems and subsystems with barycentric position and velocity corrections.
- **Axial rotation:** quaternion-based body orientation as a function of time.
- **Numerical validation:** convergence experiments, energy conservation, linear and angular momentum diagnostics, and dedicated test scenarios.
- **Interactive visualization:** orbital trajectories, multiple reference-centered views, configurable playback and axial rotation previews.
- **Performance monitoring:** counters for live simulation and rendering, with independently configurable physics update and display refresh rates.

## Architecture

The solution separates the physics library from the applications that consume it.

```mermaid
flowchart TD
    A[Orbital scene / initial conditions] --> B[Orbital initializer]
    B --> C[Physics simulation]
    C --> D[Integrator abstraction]
    D --> E[Euler]
    D --> F[RK4]
    D --> G[Velocity Verlet]
    C --> H[Simulation state and diagnostics]
    H --> I[WinForms visualization]
    H --> J[Numerical benchmarks]
```

### Physics library

`PhysicsSimulation` targets **.NET Standard 2.1** and has no dependency on Unity, WinForms or ScottPlot.

The engine separates the equations of motion from the numerical integration algorithm. The `ISimulatable` interface exposes an object's state, while a `DynamicsFunction` delegate supplies the derivatives required by the integrator. The integrator is injected into the simulation, making it possible to compare numerical methods without changing the gravitational model.

The orbital hierarchy is used to construct initial conditions. During simulation, all celestial bodies are evaluated together by the N-body solver, rather than evolving each subsystem independently along a predefined Keplerian trajectory.

### Desktop application

`SimulationBenchmark` targets **.NET 10 for Windows** and uses WinForms and ScottPlot.

The application separates scene configuration, simulation state, performance counters, benchmark execution and visualization. Physics updates and rendering have separately configurable rates, although the current WinForms timer-based implementation shares the UI thread.

## Numerical methods

| Method | Order | Purpose |
| --- | --- | --- |
| Explicit Euler | 1 | Simple baseline for numerical experiments |
| Runge–Kutta (RK4) | 4 | High-accuracy integration over finite time intervals |
| Velocity Verlet | 2 | Long-term integration of gravitational systems, with favorable energy behavior |

All three methods implement a common integrator abstraction. The integration step can be configured, and the engine limits the final substep to the requested simulation duration.

The gravitational model uses pairwise Newtonian forces:

$$
\mathbf{a}_i = G\sum_{j\ne i} m_j\frac{\mathbf{r}_j-\mathbf{r}_i}{\|\mathbf{r}_j-\mathbf{r}_i\|^3}
$$

The current direct pairwise implementation has quadratic computational complexity, O(N²), making it suitable for relatively small systems.

## Numerical validation and benchmarks

The benchmark application compares integrators using configurable time steps and reference orbital periods. The objective is to examine numerical behavior rather than judge accuracy from visual trajectories alone.

| Experiment | Metric |
| --- | --- |
| Convergence | Normalized position error relative to a fine-step RK4 reference |
| Energy convergence | Relative total energy error across integration step sizes |
| Long-term stability | Energy drift over 1,000 reference orbital periods |
| Momentum conservation | Normalized linear and angular momentum drift over 100 reference periods |

The reference solution is numerical, not an exact analytical solution. The configured experiments and integration methods can be changed in `SimulationBenchmark/Configuration/AppSettings.cs`.

The desktop application also contains dedicated test suites for:

- Keplerian orbital element conversion;
- orbital system properties and hierarchy;
- recursive and multi-body initialization;
- axial rotation and quaternion-based orientation.

## Interactive simulation

The live application provides two configurable scene presets:

- A solar-system-like configuration with planets, an Earth–Moon subsystem and a high-eccentricity comet.
- Two distant planetary systems, initialized recursively and evolved together by the same gravitational solver.

The visualization supports multiple orbital views, trajectory trails, distance readouts, adjustable playback, energy and momentum diagnostics, performance counters and a separate axial rotation preview. The rotation preview can follow simulated time or display a slowed-down illustrative rotation.

## Repository structure

```text
PhysicsSimulation/
├── Bodies/           # Celestial bodies and axial rotation
├── Common/           # Constants and shared utilities
├── Dynamics/         # Simulation state and numerical integrators
├── Mathematics/      # Double-precision vectors and quaternions
└── Orbits/           # Orbital elements, hierarchy and initialization

SimulationBenchmark/
├── Benchmarks/       # Numerical experiments
├── Configuration/    # Run settings and scene presets
├── Core/             # Scene definitions and rotation metadata
├── Live/             # Simulation sessions and performance monitoring
├── Tests/            # Numerical and orbital test suites
├── UI/               # WinForms visualization and rotation preview
└── Program.cs        # Application entry point
```

## Getting started

### Requirements

- .NET 10 SDK
- Windows for the desktop application
- Visual Studio with .NET desktop development support (optional)

### Build and run

```bash
git clone https://github.com/irdof321/space-simulation-engine.git
cd space-simulation-engine

dotnet build PhysicsSimulation/PhysicsSimulation.csproj
dotnet run --project SimulationBenchmark/SimulationBenchmark.csproj
```

Alternatively, open `PhysicsSimulation.slnx` in a compatible version of Visual Studio and select `SimulationBenchmark` as the startup project.

### Select a run mode

Edit `SimulationBenchmark/Configuration/AppSettings.cs` before running the application:

```csharp
public const RunMode Mode = RunMode.LiveOrbits;
```

| Mode | Description |
| --- | --- |
| `LiveOrbits` | Interactive orbital simulation |
| `LegacyBenchmark` | Integrator convergence and conservation experiments |
| `AllTests` | Run all dedicated test suites |

Individual test suites can also be selected using the corresponding `RunMode` values. The tests currently run through the desktop application's entry point, rather than through a separate `dotnet test` project.

For live simulation, `AppSettings.cs` also controls the scene preset, integration method, physical time step, simulated duration and update rates.


## License

Licensed under the GNU Lesser General Public License v2.1. See [LICENSE](LICENSE) for details.

## Author

David Forgione — [GitHub](https://github.com/irdof321)
