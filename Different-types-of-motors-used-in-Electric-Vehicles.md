### --------- Pending Video Introduction for motors ---------

In the massive world of Petrol-powered or diesel-powered vehicles, no engines are alike! there are multiple configurations, different number of cylinders different powerbands, different ratios and so on! 

one might have thought that, years ago, someone would have figured out which was best. That would have ended all the choices and thereafter only the one best engine type would be in production. Not so! There is no one best engine type, rather there are different types of engines to suit personal requirements, such as price and performance. This is also true for electric vehicle drives.

Even though it's true for electric vehicles! the choice is much simpler! there are only two main motor technologies and each of these have their applications! One is a DC motor and the other is Induction motor! there are many different motor configurations under these two types of motors. but for Electric vehicles, we will be focussing on Brushless DC motors and AC induction motors! 

Dont worry, we will dig deep into all the motor types and their uses in EV 201, after you finish this course.

### Lets have a closer look.

So what are these two technologies? How do they work? What differentiates them? And what do they have in common? Let’s start with DC brushless drives also known as BLDC motors!


![BLDC-Motor.gif](https://demo.pflms.com/markdown_attachments/1709/K6qGY28WogcbsS0aYrP0mA)


With brushless motors, the rotor includes two or more permanent magnets that generate a DC magnetic field (as seen from the vantage point of the rotor). In turn, this magnetic field enters the stator core (a core made up of thin, stacked laminations) and interacts with currents flowing within the windings to produce a torque interaction between the rotor and stator. As the rotor rotates, it is necessary that the magnitude and polarity of the stator currents be continuously varied – and in just the right way - such that the torque remains constant and the conversion of electrical to mechanical energy is optimally efficient. The device that provides this current control is called an **inverter**. Without it, brushless motors are useless motors.

Now that we have learnt a bit about DC brushless motors! The next type is called an induction motor.

### A closer look at induction motor drives. 

A forerunner of the 3-phase induction motor was invented by Nikola Tesla sometime before 1889. Curiously, the stators for the 3-phase induction motor and the DC brushless motor are virtually identical. Both have three sets of “distributed windings” that are inserted within the stator core. The essential difference between the two machines is with the rotor.


![SimplisticLastingEsok-size_restricted.gif](https://demo.pflms.com/markdown_attachments/1710/rSmNLt-P3PhY33NS2uFTzg)


Unlike the DC brushless rotor, the induction rotor has no magnets – just stacked steel laminations with buried peripheral conductors that form a “shorted structure.” Currents flowing in the stator windings produce a rotating magnetic field that enters the rotor. In turn, the frequency of this magnetic field as “seen” by the rotor is equal to the difference between the applied electrical frequency and the rotational “frequency” of the rotor itself. Accordingly, an induced voltage exists across the shorted structure that is proportionate to this speed difference between the rotor and electrical frequency. In response to this voltage, currents are produced within the rotor conductors that are approximately proportionate to the voltage, hence the speed difference. Finally, these currents interact with the original magnetic field to produce forces – a component of which is the desired rotor torque.

When a 3-phase induction motor is connected to utility type 3-phase power, torque is produced at the outset; 

The motor can start under load. No inverter is needed. The fact that induction motors are directly compatible with conventional utility power is the main reason for their success. In contrast, a brushless DC motor produces no starting torque when directly connected to fixed frequency utility power. They need the aid of an inverter whose “phase” is maintained in step with the angular position of the rotor.

### Disadvantages of an AC induction motor,
While 3-phase induction motors have great utility, they also have some severe limitations. They cannot operate from DC; AC is a must. Shaft speed is proportionate to line frequency. Hence, when used with utility power, they are constant speed machines. Finally, when operated from utility power, they have limited starting torque and somewhat limited running peak torque capabilities, when compared to DC type machines.

Add an inverter (without any feedback control) and it becomes possible to power an induction machine from a battery or other DC source; variable speed also becomes possible simply by adjusting the inverter frequency. Still, torque performance is low compared with DC machines. Add some feedback loops such that the inverter produces the exact frequency that the motor “desires,” and the induction motor is now capable of competing with DC and DC brushless for vehicle applications.

### Brushless or Induction?

Both DC brushless and induction drives use motors having similar stators. Both drives use 3-phase modulating inverters. The only differences are the rotors and the inverter controls. And with digital controllers, the only control differences are with control code. (DC brushless drives require an absolute position sensor, while induction drives require only a speed sensor; these differences are relatively small.)

One of the main differences is that much less rotor heat is generated with the DC brushless drive. Rotor cooling is easier and peak point efficiency is generally higher for this drive. The DC brushless drive can also operate at unity power factor, whereas the best power factor for the induction drive is about 85 per cent. This means that the peak point energy efficiency for a DC brushless drive will typically be a few percentage points higher than for an induction drive.

**In an ideal brushless drive**, 

The strength of the magnetic field produced by the permanent magnets would be adjustable. When maximum torque is required, especially at low speeds, the magnetic field strength (B) should be maximum – so that inverter and motor currents are maintained at their lowest possible values. This minimizes the I² R (current² resistance) losses and thereby optimizes efficiency. Likewise, when torque levels are low, the B field should be reduced such that eddy and hysteresis losses due to B are also reduced. Ideally, B should be adjusted such that the sum of the eddy, hysteresis, and I² losses is minimized. 

Unfortunately, there is no easy way of changing "B" with permanent magnets.

In contrast, induction machines have no magnets and B fields are “adjustable,” since B is proportionate to V/f (voltage to frequency). This means that at light loads the inverter can reduce voltage such that magnetic losses are reduced and efficiency is maximized. Thus, the induction machine when operated with a smart inverter has an advantage over a DC brushless machine – magnetic and conduction losses can be traded such that efficiency is optimized. This advantage becomes increasingly important as performance is increased. With DC brushless, as machine size grows, the magnetic losses increase proportionately and part load efficiency drops. With induction, as machine size grows, losses do not necessarily grow. Thus, induction drives may be the favoured approach where high-performance is desired; peak efficiency will be a little less than with DC brushless, but average efficiency may be better.

Permanent magnets are expensive. Permanent magnet (PM) rotors are also difficult to handle due to very large forces that come into play when anything ferromagnetic gets close to them. This means that induction motors will likely retain a cost advantage over PM machines. Also, due to the field weakening capabilities of induction machines, inverter ratings and costs appear to be lower, especially for high-performance drives. Since spinning induction machines produce little or no voltage when de-excited, they are easier to protect.

**I almost forgot:** Induction machines are more difficult to control. The control laws are more complex and difficult to understand. Achieving stability over the entire torque-speed range and over temperature is more difficult with induction than with DC brushless. This means added development costs, but likely little or no recurring costs.

## Lets Recap

### 1. BLDC Motors:

#### Advantages:

- BLDC motors generate much less heat as compared to Induction Motors. 
- More powerful, with higher speed ranges, and higher dynamic responses. 
- These BLDC motors are therefore suitable for high-speed applications (10,000 rpm or above)
- Are known for their excellent speed control.

#### Disadvantages:

- For bigger loads (industrial scale) an induction motor with inverter control will have better efficiency 
- Inverter electronics can be complicated and difficult to maintain in varied climatic conditions in India.


### 2. Induction Motors:

#### Advantages :
- Induction motors are robust and can operate in any environmental conditions be it highly polluted or explosive environments.

- They are cheaper and nearly maintenance-free in cost due to the absence of brushes, slip rings, etc. In a non-inverter controlled induction motor, there are no electronics to worry about.

- If speed variation is not required then induction motors can give better efficiency at peak load.

#### Disadvantages:
- Less efficient as compared to BLDC motors on an average.
- Lower power factor and can at best give a power factor of 85% (or 0.85).
- Motion generates heat that can reduce the efficiency of the motor.

## Quiz

1. Synchronous DC motors and BLDC motors are the same
- True/false

2.The speed of synchronous motor will ____ from no load to full load:
- increase/remains the same/decreases?

3. In synchronous motors the windings are provided with ___ power supply
- AC or DC or Pulse Or no supply

4. 3-Phase Induction Motor (Without an inverter) is a self-starting machine
- True/false

5. 3-Phase Induction Motor has the advantage of Low Cost, Less Maintenance and Rugged Construction:
- True/false


