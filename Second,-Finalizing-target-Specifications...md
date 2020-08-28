### Finalising the host car and Target specifications.

In our case, we are going to focus on the conversion of an urban hatchback with an internal combustion engine into a fully electric vehicle. The model of choice will be the **Hyundai i10**, with the main parameters defined in the table below:

| Engine                              | G4HG Epsilon 1.1L 4 cylinder inline |
|-------------------------------------|-------------------------------------|
| Maximum torque [Nm]                 | 98 Nm                               |
| Engine speed @ maximum torque [rpm] | 4500                                |
| Maximum power [HP]                  | 67                                  |
| Engine speed @ maximum power [rpm]  | 6500                                |
| Transmission type                   | manual, 5 speed                     |
| tyre symbol                         | 165/60 R 14                         |
| Vehicle mass (kerb) [kg]            | 1,025                               |
| Aerodynamic drag, Cd [-]            | 0.36 (Assumed)                      |
| Frontal area, A [m2]                | 2.42                                |
| Top speed [kph]                     | 152                                 |
| Acceleration time 0-100 kph [s]     | 15.20 s                             |

Data Collected from [www.carinf.com](https://www.carinf.com/en/2fd0425572.html)

**The high-level requirements of the electric vehicle are to have the same (or better) dynamic performance compared with the internal combustion engine version.**

Based on the analysis of the current EV market and the performance parameters of the base vehicle (internal combustion engine, Hyundai i10), 

We are now going to summarise the high-level requirements of our electric vehicle conversion.

### Battery

- **Nominal voltage [V]** : 400,
- **Chemistry** : Lithium-ion,

### Powertrain	

- **Electric motor type** : Permanent magner/Synchronous (BLDC motor),
- **VehicleRange [km]** : 250,
- **Top speed [kph]** : 260,
- **Time 0-100 kph [s]** : 5.3,
- **Kerb weight [kg]** : 1741,


In order to achieve the required performance similar to the internal combustion engine version, the electric vehicle will be front-wheel drive (FWD), with a drive unit on the front axle. The drive unit will contain the power electronics (inverter), electric motor, transmission (fixed gear) and differential.

---
## Next step is to calculate the Traction Force

**One key requirement of our battery electric vehicle conversion is to reach 100 kph from standstill in 15.2 seconds.** (in order to compete with the ICE version)

From this requirement, knowing the vehicle weight, we can calculate what is the total traction force and torque. Also, we can check if the wheel (tire) friction can sustain the required traction force.

**The input data in our calculation is:**

| Parameters                                                               | Value      |
|--------------------------------------------------------------------------|------------|
| Vehicle total weight (vehicle kerb weight x mass factor + driver weight) | 1908 kg    |
| Vehicle initial speed                                                    | 0 kph      |
| Vehicle final speed                                                      | 100 kph    |
| Vehicle initial time                                                     | 0 s        |
| Vehicle final time                                                       | 15 s       |
| Tire radius*                                                              | 0.277 m    |
| Tire friction coefficient                                                | 1.0        |
| Gravitational acceleration                                               | 9.81 m/s^2 |

*Visit [tiresize.com](https://tiresize.com/tyre-size-calculator/) to get the Tyre Radius. All you need to do is visit the website and enter the Tyre symbol that we found out in the above table.

Note: Make sure you calculate in mm and convert it to meters for calculation.