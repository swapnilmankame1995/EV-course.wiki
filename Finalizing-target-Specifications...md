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

- **Nominal voltage [V]** : 144,
- **Chemistry** : Lithium-ion,

### Powertrain	

- **Electric motor type** : Permanent magner/Synchronous (BLDC motor),
- **VehicleRange [km]** : 250,
- **Top speed [kph]** : 152,
- **Time 0-100 kph [s]** : 5.3,
- **Kerb weight [kg]** : 1025,

>The Above specs will also act as our final motor specs, all the battery calculation and energy consumption will be based on this.

In order to achieve the required performance similar to the internal combustion engine version, the electric vehicle will be front-wheel drive (FWD), with a drive unit on the front axle. The drive unit will contain the power electronics (inverter), electric motor, transmission (fixed gear) and differential.

---
## Next step is to calculate the Traction Force

**One key requirement of our battery electric vehicle conversion is to reach 100 kph from standstill in 15.2 seconds.** (in order to compete with the ICE version)

From this requirement, knowing the vehicle weight, we can calculate what is the total traction force and torque. Also, we can check if the wheel (tire) friction can sustain the required traction force.

**The input data in our calculation is:**

| Parameters                                                               | Value      |
|--------------------------------------------------------------------------|------------|
| Vehicle total weight (vehicle kerb weight x mass factor + driver weight) | 1025 kg    |
| Vehicle initial speed                                                    | 0 kph      |
| Vehicle final speed                                                      | 100 kph    |
| Vehicle initial time                                                     | 0 s        |
| Vehicle final time                                                       | 15 s       |
| Tire radius*                                                             | 0.277 m    |
| Tire friction coefficient                                                | 1.0        |
| Gravitational acceleration                                               | 9.81 m/s^2 |

*Visit [tiresize.com](https://tiresize.com/tyre-size-calculator/) to get the Tyre Radius. All you need to do is visit the website and enter the Tyre symbol that we found out in the above table.

Note: Make sure you calculate in mm and convert it to meters for calculation.

According to Newton’s second law of motion:

![CodeCogsEqn (12).png](https://demo.pflms.com/markdown_attachments/1802/sqQyH7YK-htHXQthJ9uOPg)*(1)*

From (1) we can write the equation of the required traction force as:


![CodeCogsEqn (13).png](https://demo.pflms.com/markdown_attachments/1803/I9M8wIyFBHVLE4Hc4mX1sg)*(2)*

where:

- Ft [N] – total traction force
- mv [kg] – total vehicle mass
- vf [m/s] – final speed
- vi [m/s]– initial speed
- tf [s] – final time
- ti [s] – initial time

Replacing the input data into equation (2), gives the total traction force required to achieve 0-100 kph in 15 s:


![CodeCogsEqn (14).png](https://demo.pflms.com/markdown_attachments/1804/lhcGkRb8HUOgife_7T_8lw)

The total required traction torque can be calculated as:

![CodeCogsEqn (15).png](https://demo.pflms.com/markdown_attachments/1805/vWDZjoC8fs53o21DaqvKGA)*(3)*

where:

- Tt [N] – total traction torque
- rw [m] – wheel radius

Replacing the input data into equation (3), gives the total traction torque required to achieve 0-100 kph in 15 s:


![CodeCogsEqn (16).png](https://demo.pflms.com/markdown_attachments/1806/CEIlSKLVskwd8BYcU_lLTw)

In terms of friction, we can calculate the available friction force as:


![CodeCogsEqn (17).png](https://demo.pflms.com/markdown_attachments/1807/IumR6UmX8DCZHjUCZO9r5w)*(4)*

where:

- Ff [N] – friction force
- Gv [N] – vehicle weight
- g [m/s2] – gravitational acceleration
- μf [-] – friction coefficient (wheel-road)

Replacing the input data into equation (4), gives the available friction force:


![CodeCogsEqn (18).png](https://demo.pflms.com/markdown_attachments/1808/mwhXjt2LDHhfVoCTqSsdFw)

Since the available friction force is bigger than the total traction force, assuming that there is no slip between the wheels and road, the total traction force can be applied at the wheels in order to achieve the 0-100 kph acceleration time.

>In the next chapter, we are going to focus on the energy consumption of the vehicle over a standard homologation cycle. This will serve as a basis for the design of the battery.