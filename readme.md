# Centrifugal Pump CFD

A preliminary COMSOL study of a self-designed centrifugal pump. The model uses water and a rigid, open impeller.

> **Status:** Preliminary. Mesh independence and experimental validation remain open. CAD and COMSOL files are private.

## Model

| Parameter | Setting |
|---|---|
| Study | Frozen rotor with initialization |
| Turbulence model | SST |
| Fluid | Water at 293.15 K |
| Impeller material | Stainless steel 316, assumed |
| Speed | 1,000 rpm, assumed |
| Rotation axis | Global y-axis through the origin |
| Inlet | 1 m/s normal velocity, boundary 37 |
| Outlet | 0 Pa gauge static pressure, boundary 76 |
| Walls | No slip; automatic from frame |
| Gravity | Disabled |

## Boundary Conditions

### Inlet

![Inlet boundary](01_inlet_boundary.png)

### Outlet

![Outlet boundary](02_outlet_boundary.png)

### Rotating Fluid Region

![Rotating domain](03_rotating_domain.png)

### Default Wall Setting

![Default wall condition](04_wall_default.png)

## Results

| Quantity | Result |
|---|---:|
| Inlet mass flow | −0.16845 kg/s |
| Outlet mass flow | +0.16845 kg/s |
| Approximate flow rate | 0.61 m³/h |
| Inlet average gauge pressure | −1,150.1 Pa |
| Outlet average gauge pressure | +1.3538 Pa |
| Static-pressure rise | 1,151.45 Pa |
| Inlet average normal velocity | −1.0000 m/s |
| Outlet average normal velocity | +0.25049 m/s |
| Selected-surface torque | −0.24939 N·m, provisional |
| Torque magnitude × speed | 26.1 W, provisional |

Mass flows agree to the displayed precision. The torque selection and sign remain unverified. The power is not yet verified shaft input.

### Mass Balance

![Inlet and outlet mass flow](06_mass_balance.png)

### Pressure Rise

![Inlet and outlet pressures](07_pressure_rise.png)

### Provisional Torque

![Provisional impeller torque](05_provisional_impeller_torque.png)

### Velocity Magnitude

![Velocity magnitude](09_velocity_magnitude.png)

### Pressure Distribution

![Pressure distribution](10_pressure_distribution.png)

### Wall Resolution

![Wall resolution](11_wall_resolution.png)

## Mesh and Convergence

| Metric | Result |
|---|---:|
| Domain elements | 370,798 |
| Minimum element quality | 0.02052 |
| Segregated iterations | 113 |
| Frozen-rotor solve time | 44 min 4 s |

The mesher locally reduced layer thickness to 15% of its target. The final solution-error estimates were approximately 1.7 × 10⁻⁴ for velocity–pressure and 2.2 × 10⁻⁴ for turbulence.

![Solver convergence](08_solver_convergence.png)

## Outstanding Checks

- Confirm the physical inlet and fluid connectivity.
- Inspect the 1 mm clearance and its mesh.
- Verify stationary casing and rotating impeller wall conditions.
- Confirm the rotation direction.
- Review low-quality elements and blade wall resolution.
- Repeat on a refined mesh and compare pressure rise and torque.
- Verify all wetted torque surfaces and the sign convention.
- Calculate total head and evaluate additional flow rates.
- Compare against measurements or a suitable benchmark.

## Files and reuse

The CAD geometry and COMSOL model files are private.
Figures are provided for viewing; reuse requires permission.
