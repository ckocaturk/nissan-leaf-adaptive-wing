# Nissan Leaf — Adaptive Rear Wing & Electric Vehicle Simulation

A MATLAB/Simulink engineering project investigating how a speed-dependent rear wing affects the longitudinal dynamics and battery energy consumption of a Nissan Leaf electric vehicle model. The project extends an existing EV simulation by integrating an aerodynamic rear-wing subsystem and evaluating three configurations under identical driving conditions.

The objective is to quantify the energy penalty of installing a rear wing and determine whether adapting its angle to vehicle speed can reduce that penalty compared with a conventional fixed-angle wing.

## Vehicle model

The simulation represents a Nissan Leaf battery-electric hatchback using a simplified, one-dimensional longitudinal vehicle model. It combines vehicle dynamics, closed-loop speed control, an electric motor efficiency map, a battery equivalent circuit and regenerative energy recovery. The parameters below are those stored in the Simulink model; they are modeling inputs rather than certified specifications for a particular Nissan Leaf model year or trim.

| Vehicle parameter | Symbol | Model value |
|---|---|---:|
| Vehicle mass | $m$ | 1,500 kg |
| Effective mass (including rotating inertia) | $m_e$ | 1,530 kg |
| Rotating mass factor | | 1.02 |
| Effective wheel radius | $r_w$ | 0.32 m |
| Body aerodynamic drag coefficient | $C_d$ | 0.28 |
| Vehicle frontal area | $A$ | 2.27 m² |
| Rolling resistance coefficient | $f$ | 0.01 |
| Fixed transmission ratio | $i$ | 7.524 |
| Battery energy capacity | | 36 kWh |
| Battery open-circuit voltage | $V_{oc}$ | 350 V |
| Battery internal resistance | $R_{int}$ | 0.1 Ω |
| Battery charge/discharge efficiency factor | $\eta_b$ | 0.92 |
| Constant auxiliary electrical load | $P_{aux}$ | 4 kW |
| Air density | $\rho$ | 1.2 kg/m³ |
| Gravitational acceleration | $g$ | 9.81 m/s² |

## Simulation architecture

```mermaid
flowchart TD
    A["NEDC / WLTP speed reference"] --> B["Speed error"]
    B --> C["PID speed controller"]
    C --> D["Motor torque"]
    D --> E["Transmission & wheel traction"]
    E --> F["Longitudinal vehicle dynamics"]
    F --> G["Actual vehicle speed"]
    G -->|"Feedback"| B
    G --> H["Speed-dependent rear wing"]
    H -->|"Additional aerodynamic drag"| F
    D --> I["Motor power & efficiency map"]
    G --> I
    I --> J["Battery equivalent circuit + auxiliary load"]
    J --> K["Energy consumption & state of charge"]
```

### 1. Longitudinal vehicle dynamics

Vehicle acceleration is calculated from the balance between wheel traction, rolling resistance and aerodynamic drag. The resulting acceleration is integrated to obtain actual vehicle speed and traveled distance.

$$
m_{eff}\dot{v}=F_{traction}-F_{roll}-F_{body}-F_{wing}
$$

The main force and power relationships are:

$$
F_{traction}=\frac{i T_m}{r_w}
$$

$$
F_{roll}=f m_{total}g
$$

$$
F_{body}=\frac{1}{2}\rho C_d A v^2
$$

Here, $T_m$ is motor torque and $v$ is vehicle speed in m/s. When a wing is installed, an assumed additional mass of 5 kg is included in both the rolling resistance and effective inertial mass calculations.

### 2. Closed-loop speed control

A continuous-time PID controller tracks the reference speed from the selected driving cycle. The controller generates a motor torque command based on the difference between the reference speed and the simulated vehicle speed.

$$
e(t)=v_{ref}(t)-v(t)
$$

The configured parallel PID gains are:

| Controller parameter | Value |
|---|---:|
| Proportional gain ($K_p$) | 620.6568 |
| Integral gain ($K_i$) | 1096.2674 |
| Derivative gain ($K_d$) | 11.7870 |
| Derivative filter coefficient ($N$) | 36.4682 |

This speed-control loop is separate from the rear-wing angle schedule. The wing does not have its own PID controller.

### 3. Electric powertrain

The vehicle speed and motor torque determine the motor's rotational speed and mechanical power through the fixed transmission ratio:

$$
\omega_m=\frac{i v}{r_w},\qquad P_{mech}=T_m\omega_m
$$

A two-dimensional efficiency lookup table uses motor speed and torque to estimate the electrical power during motoring and energy recovery during regenerative braking. Positive mechanical power is divided by motor efficiency, while negative mechanical power is multiplied by motor efficiency.

### 4. Battery and regenerative energy

The battery is represented by a simplified open-circuit-voltage and internal-resistance equivalent circuit. The motor electrical demand and constant auxiliary load are combined, and the model estimates battery current and power from the circuit equations.

The state-of-charge subsystem separates discharge and regenerative charging power, applies the battery efficiency factor, integrates energy over time and calculates the remaining state of charge from the configured 36 kWh capacity. Net battery energy includes the contribution from regeneration.

## Adaptive rear wing

The added aerodynamic subsystem represents a NACA 0012 symmetric airfoil. It evaluates the effect of wing angle on drag and feeds the additional aerodynamic resistance into the longitudinal vehicle model.

Three configurations are implemented:

| Mode | Configuration | Wing angle | Added mass |
|---:|---|---|---:|
| 0 | No-wing baseline | Not installed | 0 kg |
| 1 | Fixed rear wing | 10° | 5 kg |
| 2 | Adaptive rear wing | 0–20°, depending on speed | 5 kg |

Both installed-wing configurations use a reference area of 0.30 m². In adaptive mode, the angle decreases linearly from 20° at standstill to 0° at 120 km/h, and remains at 0° at higher speeds.

$$
\alpha(v_{km/h})=\max\left(0,20\left(1-\frac{v_{km/h}}{120}\right)\right)
$$

| Vehicle speed | Adaptive wing angle |
|---:|---:|
| 0 km/h | 20° |
| 30 km/h | 15° |
| 60 km/h | 10° |
| 90 km/h | 5° |
| 120 km/h and above | 0° |

The extra aerodynamic drag is calculated as:

$$
F_{wing}=\frac{1}{2}\rho A_{wing}C_{d,wing}(\alpha)v^2
$$

The wing drag coefficient is determined by a one-dimensional lookup table using the following angle and drag pairs embedded in the model:

| Wing angle | Drag coefficient |
|---:|---:|
| 0° | 0.010 |
| 5° | 0.016 |
| 10° | 0.049 |
| 15° | 0.251 |
| 20° | 0.251 (assumed constant beyond measured range) |

The underlying airfoil data covers angles through 15°. The drag coefficient at 20° is held at the last measured value rather than extrapolated. A wing at 0° still contributes drag; only mode 0 removes the wing drag entirely.

## Driving cycles and evaluation method

The model uses two prescribed speed-time profiles, stored directly in the model workspace:

- **NEDC — New European Driving Cycle:** 1,180 samples, with timestamps from 0 to 1,179 s.
- **WLTP — Worldwide Harmonised Light Vehicles Test Procedure:** 1,801 samples, with timestamps from 0 to 1,800 s.

For each driving cycle, all three wing modes are compared using the same vehicle, controller, motor and battery parameters. The primary metric is net battery energy consumed over the complete cycle, including regeneration.

The model also logs vehicle speed, distance, body drag, wing angle, wing drag, net battery energy and battery state of charge.

## Simulation results

Six runs of the R2023b-format model were previously completed in Simulink Online (R2026b runtime). The reported net battery energy values are:

| Driving cycle | No wing (kWh) | Fixed 10° (kWh) | Adaptive 0–20° (kWh) | Adaptive savings vs. fixed |
|---|---:|---:|---:|---:|
| NEDC | 2.7159 | 2.7305 | 2.7289 | 1.58 Wh (0.058%) |
| WLTP | 5.4116 | 5.4533 | 5.4368 | 16.46 Wh (0.302%) |

Savings are calculated relative to the fixed-wing configuration; small differences from calculations using the rounded energy values are due to rounding.

### Results interpretation

- The adaptive wing consumed less energy than the fixed 10° wing in both driving cycles.
- The adaptive strategy achieved a larger energy saving on the WLTP profile than on the NEDC profile.
- The no-wing baseline remained the most energy-efficient configuration in both tests.
- The results therefore demonstrate a reduction in the energy penalty relative to a fixed rear wing, not an improvement over the original vehicle without a wing.

Simulink reported unconnected-line warnings during the previous tests but completed all six runs.

## Running the simulation

### Requirements

- MATLAB and Simulink (model saved in R2023b format).
- The Simulink model includes the driving cycles, motor efficiency map and vehicle parameters in its model workspace. External spreadsheets are not required for this model.

### Using the Simulink model

1. Open `Nissan_Leaf_Adaptive_Wing_Final_R2023b.slx` in Simulink.
2. Open **Model Explorer → Model Workspace**.
3. Set `wing_mode` to `0`, `1` or `2` as described above.
4. Select the driving cycle by assigning `nedc_cycle` or `wltp_cycle` to `drive_reference`.
5. Set `drive_time` to the final timestamp of the chosen cycle (1179 for NEDC, 1800 for WLTP).
6. Run the simulation and inspect the logged signals or the built-in scopes and energy displays.

The saved configuration defaults to WLTP with the adaptive rear wing enabled.

### Logged outputs

| Signal | Logged variable | Unit |
|---|---|---|
| Vehicle speed | `speed_kmh_log` | km/h |
| Traveled distance | `distance_km_log` | km |
| Vehicle body drag | `body_drag_n_log` | N |
| Rear-wing angle | `wing_angle_deg_log` | ° |
| Rear-wing drag | `wing_drag_n_log` | N |
| Net battery energy | `net_energy_kwh_log` | kWh |
| Battery state of charge | `soc_pct_log` | % |

## Repository contents

| File | Description |
|---|---|
| `Nissan_Leaf_Adaptive_Wing_Final_R2023b.slx` | Self-contained Simulink model with EV dynamics, speed controller, motor, battery, driving cycles and rear-wing subsystem. |
| `electric_vehicle_edit.m` | Original MATLAB initialization script for the baseline EV model, included as a reference. It expects external spreadsheets and a separate baseline Simulink model, so it is not the entry point for the adaptive-wing simulation. |
| `README.md` | Engineering documentation, model assumptions, simulation instructions and comparative results. |

## Assumptions and limitations

- The vehicle is represented by a simplified longitudinal model; lateral dynamics, tire behavior and handling are not evaluated.
- The wing angle is commanded directly by a speed-based schedule. Actuator dynamics, response time and actuator energy consumption are not included.
- The body drag coefficient is constant; aerodynamic interactions between the wing, vehicle body and wake are not modeled.
- Downforce and its potential effects on stability, tire loading or rolling resistance are not included.
- The airfoil drag data is limited to the specified lookup table; the high-angle region is simplified.
- The battery equivalent circuit uses constant model parameters and does not model temperature-dependent behavior, cell aging or detailed charging limits.
- These results are simulation-based and are not validated against real-world Nissan Leaf measurements.

## Reference

Airfoil drag coefficients are based on Verhun, Haight and Mahank (2015), [*Aerodynamic Modification of CFR Formula SAE Race Car*, Table II](https://asee-ncs.org/proceedings/2015/Paper%20files/Student_Papers/2015_ASEE_NCS_Conference_submission_30.pdf#page=5).
