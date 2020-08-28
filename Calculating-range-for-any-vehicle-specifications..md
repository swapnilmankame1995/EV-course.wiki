An important parameter for putting an electric vehicle on the road is the range estimation. Certification tests require disclosure of approximate range under various circumstances, and more significantly, vehicle users make everyday driving decisions based on the amount of range left as the vehicle itself calculates. 

Many parameters may be considered to increase the precision of the range estimate, but let's begin simple and move to more complex equations. 
The equation below is 
 


![CodeCogsEqn (2).png](https://demo.pflms.com/markdown_attachments/1699/o845GwrwXflgIHrmvq_-WQ) - (1)

### Now let's calculate the range of an example 4 wheeled vehicle.

#### Specifications of the Vehicle
- Battery Capacity in Kwh :100
- Weight of vehicle in kg :1000
- Motor controller efficiency (0-100%) : 85%
- Transmission Efficiency (0-100%) : 70%
- Motor power rating(kW) : 100
- Auxilary loads (kW) : 10KW

Applying the above values into the equation (1) we get



![CodeCogsEqn (6).png](https://demo.pflms.com/markdown_attachments/1703/yFinb49WjLnUcRmuBmJXkA)


![CodeCogsEqn (5).png](https://demo.pflms.com/markdown_attachments/1704/Du50ALZXLdUD3atnl6yn9g)


In the default setup above, we get a runtime of 0.595 or 0.6 hours for a 100kWh battery connected to a 100kW motor using the formula above. Here are a few things to note 

- **A question that might arise is**, 100kWh pack, connected to a 100kW motor; is this not supposed to run for 1 hour? You need to take motor and transmission efficiency into account, which means all the energy from your battery pack doesn't make it to the motor, some get lost along the way, often as heat.

- **An important point to consider** is that the calculation for runtime is done for maximum motor power output. For example, the graph below shows the power curve for a BLDC motor with maximum power achieved around 300 RPM. So while the runtime at max power output number gives us an estimate of the least amount of time the vehicle will operate, the actual runtime will likely be more than that.


![power-curves-bldc.jpg](https://demo.pflms.com/markdown_attachments/1700/KbMO1aYDbmwdrYodlk7JsA)*Image credit: Brushless DC Motors , Construction
and Operating Principles, Cypress Semiconductor*

Another thing that we haven’t considered in the equation above is auxiliary power. This is the power that is consumed by the auxiliary loads on the battery including the air conditioning, instrument clusters, dashboard electronics, headlights, and much more. Depending on the type of vehicle, these loads could be considerable.

everything we have discussed above is regarding runtime estimation, the next step would be range estimation in kilometres. To get an accurate range estimation many things need to be considered. Some of these are the battery SOC, the voltage ranges of the cells in the battery pack, motor power draw, auxiliary load power draw, temperature, wheel diameter, power transfer efficiency, Speed,  Pack KWh rating, driving conditions, aerodynamics, vehicle weight, hills, temperature, driving styles and several other factors play into the range question.

### The basic formula for determining Range is: 

( KWh of pack / wh/km ) = Total Range or Distance

***note: there are adjustments that have to be made to this formula, see usable pack size below***

Watt-Hour per Kilometer (Wh/km):
The basic rule of thumb for a vehicle is:
- For Small 4 Wheeled Vehicle:   **155-186 wh/km**


**The calculation is**: Volts x (Amp Draw / kph) = Wh/km

**Battery Pack Size (KWH)**: Pack Voltage x Amp-Hour rating of battery = KWH

### Usable Battery Pack Size:
Unfortunately, we can not use all of our battery Pack or we will kill our batteries extremely fast. To extend the life of the battery pack, we
do not want to discharge the batteries more than 80%.

In addition, because an EV will discharge the batteries faster than the manufacturer tested and rated, we get an effect called “Peukerts”.
Therefore, we will need to correct our calculations for this effect. LiFePO4 Batteries are only marginally affected and we can ignore
Peukerts effect. However, if we use Lead-Acid batteries the Peukerts effect is considerable, where we only get to use about 55% of the
power in the Battery.

**Usable Pack size**: KWh x 0.80 x Peukerts = Usable KWh

**Peukerts numbers:**
- Lead-Acid = 0.55
- LiFePO4 = 1.0

Lead-acid batteries are generally cheaper to use than Li-ion, liFePO4 batteries

### Now! lets calculate the range of a vehicle using Lead-acid batteries for simplicity sake!

Considering the following parameters

Putting all this together - Example:

| Parameter     | Value                                                                   |
|---------------|-------------------------------------------------------------------------|
| Vehicle       | Hyundai i10                                                             |
| Batteries     | 12 - 12V Lead-Acid, rated at 100 ah                                     |
| Pack Voltage: | 144V (12 batteries x 12V each = 144V)                                   |
| Pack Size:    | 14.4 Kwh (144V x 100 ah = 14.4 Kwh - Remember, we can not use all this) |
| Usable Pack:  | 6.336Kwh  (14.4 x 0.8 x 0.55 = 6.336 Kwh usable (6336 Wh) )                        |

To keep everything simple! let's assume that an i10 using a 144V system will draw a maximum 90amps at 80KPH. 

**(the current draw is not easy to calculate virtually as there are many factors like weight, aerodynamics, coeff of friction and speed that affect the current draw from a motor)**

Here for the sake of a simplifying the calculation, we will limit the maximum power of the vehicle to 90 amperes! and the maximum speed of 80 kph

**So, 144 volts and 90A makes the Maximum power of the vehicle at around  12,960 watts or 13 Kilowatts!**

Therefore! the Watt-hour/Km usage is :  **144 x (90 Amps / 80kmph) = 162 Wh/Km**

**The distance our electric i10 will travel on this setup is :**

**Usable pack / Wh per km = total distance**

>**6336 wh / 162Wh/Km = 39.11 kilometers at 80Kph**