**Working:**
![Schematic Design](https://user-images.githubusercontent.com/37892206/172308432-70731564-71ab-4154-8375-137867ceafcf.png)


**i. Power Supply:** This block provides the voltage needed for the comparison, processing, switching and the output. 
**ii. Sensor:** The sensor is a component that responds to light, in this case a light dependent resistor. It senses both the presence and absence of light at different intensities which changes the values of its resistance. 
**iii. Comparator:** The comparator is the resistor arrangement which serves as a potential divider that control the gate current to the transistor. 
**iv. Switching Unit:** This is the block that performs the switching function. It consists of the transistor and relay. The current that the transistor receives from the comparator switches the relay on and off. 
**v. Output:** The output is two Light emitting diodes connected to the relay. The lights alternate based on the behaviour of the entire system. The output shows the performance of the intended purpose of the circuit, which is switching the high beam to low beam to prevent the glare on the approaching vehicle 

**Design and analysis -**

**_A) Light Dependent Resistor(LDR)_**
The LDR acts as a variable resistor. So, the LDR and the two resistors form a potential divider network which will decide the current in the circuit. In pitch black situations, its resistance is very high. The circuit is balanced and a very negligible current flow to the transistor. This current is not sufficient to activate the transistor.
By ohm’s law,
V=IR ……………. (1) 
The measured resistance value of the LDR at night darkness is at  6M Ohms
Supply voltage= 18V
Ib1 = V/R1 ………… (2)
      = 18/6000000
Ib1 = 0.003 mA

Where Ib1 is base current in darkness 
This current is not sufficient to activate the BJT. 
On the other hand, considering when a light source of about 800 lumens falls on the Light Dependent Resistor. 
The measured resistance(R) value of the LDR with light is 1000 Ohms
Supply voltage= 18V
Ib2 = V/R
      = 18/1000
Ib2 = 18 mA
Where Ib2 is base current in light. 
This current causes an imbalance in the circuit which triggers the transistor.


_**B) Resistor R1 and Rl**_
The resistors combined with the light dependent resistor form the potential divider network. They are used as a potential divider in order to control the base current to the transistor. (If a potentiometer is used)- varying the potentiometer increases or decreases the current going into the base of the transistor, which varies the sensitivity of the 0switching circuit. We can say that the two resistors depend on the LDR since no current flows into the loop in
From the above circuit diagram referring to the input side,

VRb = V * (Rb / Rb+Rin)


Where VRb = Transistor base resistor voltage 

V = Supply voltage = 18V 

Rb = base resistance = 33Ω 

Rin = LDR input resistance = 1000 Ohms

Hence,

VRb = 18 * (33 / 33+1000)

VRb = 0.57V

_**C) Transistor**_
The transistor (BC547). The transistor is an NPN silicon transistor. It is used as an operated in the saturated region which sets the circuit on. The transistor terminals require a fixed DC voltage to operate in the desired region of its characteristic curves. This is known as the biasing. For amplification applications, the transistor is biased such that it is partly on for all input conditions. The input signal at base is amplified and taken at the emitter. BC547 is used in common emitter configuration for amplifiers. The voltage divider is the commonly used biasing mode. For switching applications, transistor is biased so that it remains fully on if there is a signal at its base. In the absence of base signal, it gets completely off. The transistor in the circuit is used as switching sensor. The current at the base from when light is applied to the LDR turns it on and it stays on till the LDR loses illumination.

_**D) Relay**_
 
![relay](https://user-images.githubusercontent.com/37892206/172308942-652699fa-91eb-49a8-8a5a-28c93bee1473.png)

  
Relay Switching contacts and terminal sources
The Relay After the transistor is triggered, the current that flows through the collector goes into the coil of the 12V Single Pole Double Throw Relay. The relay in its default position is in the normally closed (NC) state. This current that flows through the coil causes an electromagnetic induction which disconnects the relay from the normally closed terminal to the normally open (NO) terminal. The relay contacts stay in that position till the transistor current is cut off, which will be due to the absence of light to the Light Dependent Resistor. When the trigger current from the transistor is cut off, the relay mechanically switches back to its initial (normal) position. As the relay deactivates, energy is generated from the collapsing magnetic field which will tend to move in the reverse direction towards the transistor. This current will cause damage to the transistor; hence a diode is connected across the relay to dissipate the collapsing magnetic field energy.

_**E) Diode**_
 The most common function of a diode is to allow an electric current to pass in one direction (called the diode's forward direction), while blocking current in the opposite direction (the reverse direction). Thus, the diode can be viewed as an electronic version of a check valve. As the relay coil is energized with DC, a diode is installed across the coil to dissipate the energy from the collapsing magnetic field at deactivation, which would otherwise generate a spike of voltage and might cause damage to circuit components. This diode can be seen as a freewheel diode. The diode chosen for this function is the 1N4001 as it can handle up to 1A efficiently. 

_**F) LED working**_
The LED's used in the prototype represent the actual high and low beams. 
LED 1 ( Red LED) represents the high beam light and is connected to Normally Closed (NC) terminal of the relay. When the switch is closed in the dark, the high resistance of the Light Dependent Resistor prevents current from going through the transistor so the high beam LED displays and stays on. 
On the other hand, LED 2 (Yellow LED) is the low beam light. It is connected to the Normally Open terminal of the relay which depends on the resistance of the Light Dependent Resistor and the potential divider network. It is switched on when light is incident on the LDR and current flows to the BJT. 
The entire operation of the circuit can be integrated and summarized below:
The basic operation is like that of a comparator. The transistor’s output is connected to the relay coil. The bulbs are already connected to the relay contacts as mentioned earlier. LED 1 represents the high beam bulb which is in normally closed (NC) condition with the relay. LED 2 represents the low beam bulb of the vehicle which is at the normally open terminal (NO) of the relay. Whenever a high-intense light falls on the LDR, the resistance drops thus creating an unbalance in the potential divider formed between the LDR, and two resistors R1 and R2. This will create a trigger current which turns on the transistor BC 547. The transistor gets into conduction mode and switches the relay. Hence the NC terminal will get disconnected and NO terminal will be switched. So, the vehicle’s headlight which is in bright mode (LED 1) gets turned off and the low beam mode (LED 2) gets turned on by the relay. This happens when the vehicle from the opposite side crosses our vehicle. Thus, as the other vehicle comes nearer, the intensity of that beam will increase and will hence switch our high beam light to low beam. As it moves away, the LDR will be turned away from the moving vehicle. So, the LDR resistance increases and the bridge balances. There will hence be no trigger current and the relay switches back to its normal position. This will again turn on the bright beam mode bulb in our vehicle.

_**G) Switches**_
 The switch employed is a Three Position Switch. It serves to open and close the entire circuit. Its action is same as that of the control switch around the steering wheel of the vehicle. The three states are the LOW BEAM, HIGH BEAM and AUTO. When the switch is turned to LOW BEAM, the headlamp's output is the low beam which does not change no matter the lighting condition. Also, the headlamp stays at high beam when the switch is turned to HIGH BEAM. Finally, when tuned to AUTO, the switching circuit comes into play. 
