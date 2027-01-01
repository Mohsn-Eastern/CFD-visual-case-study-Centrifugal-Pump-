# Centrifugal Pump CFD

A preliminary COMSOL study of a self-designed centrifugal pump. The model uses water and a rigid, open impeller.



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

## Second Attempt: Modified Geometry

The second simulation removes an additional spiral-shaped feature from the pump geometry. It uses a frozen-rotor study with wall-distance initialization and the SST turbulence model.

The rotating domain was set to 1,000 rpm about the global y-axis through the origin. The reference temperature was 293.15 K, and gravity was disabled.

### Results

| Quantity | Second attempt |
|---|---:|
| Inlet mass flow | −0.16845 kg/s |
| Outlet mass flow | +0.16845 kg/s |
| Combined inlet and outlet mass flow | −1.4180 × 10⁻⁶ kg/s |
| Inlet average pressure | −3,692.2 Pa |
| Outlet average pressure | −174.57 Pa |
| Difference in average static pressure, outlet − inlet | 3,517.63 Pa |
| Inlet average normal velocity | −1.0000 m/s |
| Outlet average normal velocity | +0.25049 m/s |
| Selected-surface torque | −0.19738 N·m, provisional |

The mass-flow values use the outward normal convention. The combined
inlet-and-outlet value is the integrated net flux. The pressure difference
is calculated from the displayed, rounded surface averages.

The torque is provisional. The selected wetted surfaces and the stress
and sign conventions require verification before interpreting the result
as impeller shaft torque or calculating shaft power.

### Velocity Magnitude

![Velocity magnitude, second attempt](12_velocity_magnitude_second_attempt.png)

### Pressure Distribution

![Pressure distribution, second attempt](13_pressure_distribution_second_attempt.png)

### Wall Resolution

![Wall resolution, second attempt](14_wall_resolution_second_attempt.png)

### Mass Balance

![Inlet and outlet mass flow, second attempt](15_mass_balance_inlet_and_outlet_second_attempt.png)

### Provisional Torque

![Provisional impeller torque, second attempt](16_provisional_impeller_torque_second_attempt.png)

### Inlet and Outlet Pressure

![Inlet and outlet pressure, second attempt](17_inlet_and_outlet_pressure_second_attempt.png)

### Inlet and Outlet Normal Velocity

![Inlet and outlet normal velocity, second attempt](18_inlet_and_outlet_normal_velocity_second_attempt.png)

### Mesh and Solution

| Metric | Second attempt |
|---|---:|
| Mesh size preset | Coarser |
| Domain elements | 371,912 |
| Boundary elements | 38,091 |
| Edge elements | 2,368 |
| Reported study solution time | 4,255 s (1 h 10 min 55 s) |

The reported time is for the study and its configured steps. Minimum
element quality, boundary-layer warnings, and final convergence estimates
remain to be documented.


### Solver Convergence — Second Attempt

| Metric | Result |
|---|---:|
| Domain elements | 371,912 |
| Minimum element quality | 0.03874 |
| Average element quality | 0.6357 |
| Element quality measure | Skewness |
| Segregated iterations | Approximately 127 |
| Study solution time | 1 h 10 min 55 s |
| Final velocity–pressure error estimate | Approximately 7 × 10⁻⁴ |
| Final turbulence error estimate | Approximately 4 × 10⁻⁴ |

The iteration count and final error estimates are read from the plot.
The reported solution time is for the study and its configured steps.
The mesher locally reduced layer thickness to 16% of its target.

![Second attempt solver convergence](19_solver_convergence_second_attempt.png)


### Preliminary Performance Comparison

The following metrics use the reported flow rates, average static
pressures, provisional torque magnitudes, and a rotational speed of
1,000 rpm.

| Metric | First attempt | Second attempt |
|---|---:|---:|
| Volumetric flow rate | Approximately 0.61 m³/h | 0.6075 m³/h |
| Static-pressure rise | 1,151.45 Pa | 3,517.63 Pa |
| Selected-surface torque magnitude | 0.24939 N·m | 0.19738 N·m |
| Torque magnitude × angular speed | 26.12 W | 20.67 W |
| Static-pressure rise × flow rate | 0.195 W | 0.594 W |
| Static-pressure performance ratio | 0.75% | 2.87% |
| Estimated total-pressure rise | 683.6 Pa | 3,049.8 Pa |
| Estimated specific hydraulic energy | 0.685 J/kg | 3.055 J/kg |
| Equivalent total head | 0.070 m | 0.311 m |
| Provisional shaft power per unit flow rate | 154 kJ/m³ | 122 kJ/m³ |
| Estimated hydraulic power | 0.116 W | 0.515 W |
| Estimated hydraulic efficiency | 0.44% | 2.49% |

The static-pressure performance ratio is calculated as
`(static-pressure rise × volumetric flow rate) / (torque magnitude × angular speed)`.

At approximately the same reported flow rate, the second attempt
produced a static-pressure rise approximately 3.05 times that of the
first attempt. Its selected-surface torque magnitude was approximately
21% lower, giving a calculated static-pressure performance ratio
approximately 3.8 times higher.

The estimated total-pressure rise was approximately 346% higher in the
second attempt. Provisional shaft power was approximately 21% lower,
while estimated hydraulic power was approximately 345% higher. The
estimated hydraulic efficiency increased by approximately 2.05
percentage points, from 0.44% to 2.49%.

The second geometry minimizes an additional spiral-shaped feature,
which may have contributed to the change in the simulated flow field.
The present results do not establish that this geometry change alone
caused the difference.

The total-pressure estimates include an approximate velocity
contribution calculated from the average inlet and outlet normal
velocities. A density of approximately 998.2 kg/m³ was calculated
from the second attempt's reported mass and volumetric flow rates and
assumed for the first attempt. The first attempt's flow rate is rounded.

Equivalent total head is calculated as `total-pressure rise / (density × g)`,
using `g = 9.81 m/s²`. This expresses pressure energy as an equivalent
water-column height; it does not mean gravity was enabled in the simulations.

Gravity was disabled, so elevation effects are excluded from the simulated energy
balance.


## Files and reuse

The CAD geometry and COMSOL model files are private.
Figures are provided for viewing; reuse requires permission.
