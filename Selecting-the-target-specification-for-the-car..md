## Step 1: Market analysis.

The entry point in the electric vehicle design is the performance parameters. In our case we are going to focus on:

- Top speed
- 0-100 kph acceleration time
- Range

In order to come up with suitable parameters, we need to study the current market of electric vehicles and also some statistical data, in the table below you can find a list of some electric vehicles in India and abroad and their main parameters.

**Why is this needed?** This makes it easier and quicker to identify trends in proven technologies in similar vehicle segments, thus helping us make decisions faster and is cost-effective.

| Vehicle           | Range [km] | Battery Type | Battery capacity [kWh] | Battery Voltage [V] | Motor Max Power [kW] | Motor Max Torque [Nm] | Motor Type | Top Speed [kph] | 0-100 kph [s] |
|-------------------|------------|--------------|------------------------|---------------------|----------------------|-----------------------|------------|-----------------|--------------------|
| BMW i3            | 257        | Li-ion       | 42.2                   | 360                 | 127                  | 250                   | PM Sync.   | 150             | 7.3                |
| Mitsubishi I-miev | 160        | Li-ion       | 16                     | 330                 | 49                   | 196                   | PM Sync.   | 130             | 12.1               |
| Kia Soul EV       | 249        | Li-ion       | 30                     | 375                 | 81.4                 | 285                   | PM Sync.   | 145             | 11                 |
| Nissan Leaf       | 273        | Li-ion       | 40                     | 350                 | 110                  | 320                   | AC Sync.   | 146             | 7.9                |
| Renault Zoe       | 303        | Li-ion       | 41                     | 400                 | 80                   | 225                   | AC Sync.   | 137             | 11.4               |
| Tata Nexon Ev     | 312        | Li-ion       | 30.2                   | -                   | 95                   | 245                   | PM Sync.   | 228             | 9.9                |
| Mahindra E-Verito | 181        | Li-ion       | 21.2                   | 72                  | 31                   | 91                    | AC Sync.   | 80              | -                  |

*Sync. (Synchronous) 

**Note**: The table data might not be up to date since vehicle manufacturers release new models with different parameters

From the vehicle models summarised in the table we can extract some trends for our electric vehicle design:

| Parameter           | Value                          |
|---------------------|--------------------------------|
| Battery chemistry   | Lithium-ion                    |
| Electric Motor type | PM or AC/induction Synchronous |
| Range               | Above 200 km                   |

Electric vehicle conversion
In our case, we are going to focus on the conversion of an urban hatchback with an internal combustion engine into a fully electric vehicle. The model of choice will be a Hyundai i10, with the main parameters defined in the table below:
