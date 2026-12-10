# 2.-Design-implement-and-simulatioin-of-Integrator-and-Differentiator
**AIM:**
To design , implement and simulate  an integrator and differentiator circuits

**APPARATUS  and SOFTWARE REQUIRED:**
S.No	Name of the Apparatus	Range	Quantity
1.	Signal Generator	3 MHz	1
2.	DSO	30 MHz	1
3.	Dual RPS	(0 – 30) V	1
4.	Op-Amp	µA741	1
5.	Bread Board		1
6.	Resistors	1K,10K,100K,	2
7.	Capacitors	0.1µF,0.01µF	1
8.	Connecting wires and probes	As required	
9.  LT SPICE software

**THEORY:**

**INTEGRATOR**
A circuit in which the output voltage waveform is the integral of the input voltage waveform is the integrator. Such a circuit is obtained by using a basic inverting amplifier configuration if the feedback resistor Rf is replaced by a capacitor Cf . The expression for the output voltage is given as,
Vo = - (1/Rf C1 ) ∫ Vi dt

Here the negative sign indicates that the output voltage is 180 0 out of phase with the input signal. Normally between fa and fb the circuit acts as an integrator. Generally, the value of fa < fb . The input signal will be integrated properly if the Time period T of the signal is larger than or equal to Rf Cf . That is,
T ≥ Rf Cf

The integrator is most commonly used in analog computers and ADC and signal-wave shaping circuits.

**DESIGN:**
 
To obtain the output of an Integrator circuit with component values R1Cf = 0.1ms , Rf = 10 R1 and Cf = 0.01 µF and also if 1 V peak square wave at 1000Hz is applied as input.
We know the frequency at which the gain is 0 dB, fb = 1 / (2π R1 Cf) Therefore fb = 	 Since fb = 10 fa , and also the gain limiting frequency fa = 1 / (2π Rf Cf)
We get , R1 =	and hence Rf = 	

**DIFFEERENTIATOR:**

The differentiator circuit performs the mathematical operation of differentiation; that is, the output waveform is the derivative of the input waveform. The differentiator may be constructed from a basic inverting amplifier if an input resistor R1 is replaced by a capacitor C1 . The expression for the output voltage is given as,
Vo = - Rf C1 ( dVi /dt )

Here the negative sign indicates that the output voltage is 180 0 out of phase with the input signal. A resistor Rcomp = Rf is normally connected to the non-inverting input terminal of the op-amp to compensate for the input bias current. A workable differentiator can be designed by implementing the following steps:
1.	Select fa equal to the highest frequency of the input signal to be differentiated. Then, assuming a value of C1 < 1 µF, calculate the value of Rf.
2.	Choose fb = 20 fa and calculate the values of R1 and Cf so that R1C1 = Rf Cf.

The differentiator is most commonly used in wave shaping circuits to detect high frequency components in an input signal and also as a rate–of–change detector in FM modulators.
 
**DESIGN (DIFFERENTIATOR):**

Design an op-amp differentiator that will differentiate an input signal with fmax = 100HZ Select fa = fmax = 100 HZ = 1 / 2πRFC1
Let C1 = 0.1μF
Then RF = 1 / 2π(102)(10-7)
= 15.9KΩ
Now choose fb = 10fa = 1 / 2πR1C1 Therefore, R1 = 1 / 2π(103)(10-7)
= 1.59KΩ Since RFCF = R1C1
We get, CF = (1.59*103*10-7) / 15.9*103
= 0.01μF


**PROCEDURE:**
1.	Connections are given as per the circuit diagram
2. + Vcc and - Vcc supply is given to the power supply terminal of the Op-Amp IC.
3.	By adjusting the amplitude and frequency knobs of the function generator, appropriate input voltage is applied to the inverting input terminal of the Op- Amp.
4.	The output voltage is obtained in the CRO and the input and output voltage waveforms are plotted in a graph sheet.

 
**INTEGRATOR:**
  **CIRCUIT DIAGRAM**
<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/0263a63b-2faa-40c8-92b6-f69409528b78" />


  **MODEL GRAPH:**
<img width="1600" height="1200" alt="image" src="https://github.com/user-attachments/assets/93b89afc-8ef6-432b-a1ea-130bc58b3c39" />

<img width="1600" height="1200" alt="image" src="https://github.com/user-attachments/assets/be69d558-1119-4bff-8775-5e05c383c72d" />



  **TABULATION:**
 
<img width="1600" height="1200" alt="image" src="https://github.com/user-attachments/assets/d6d2689e-4125-4d7a-9aac-ef0dd60d2b44" />

**GRAPH:**

<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/b59e0137-bb45-4064-bc03-4d03301c6fdb" />

**DIFFERENTIATOR:**
  **CIRCUIT DIAGRAM**
<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/5bae9057-7cf6-4389-9869-33dbc456e5e9" />


  **MODEL GRAPH:**
<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/41ebe844-9c23-43cd-b3ea-5b8c3eb224f3" />


  **TABULATION:**
<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/b1580a7b-745a-4243-b3f3-5543a1df439f" />

**GRAPH:**
<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/0bb6e7f0-5e0e-4ad3-a6ad-283168f15122" />

 

**LT-SPICE Tool:PROCEDURE:**
•	Double click on LT-Spice icon.
•	New schematic window open.
•	Pick and paste the required component from the library and draw the circuit diagram .
•	Complete the connection.
•	Save the file by giving file name.
•	Click on the run option ->click advanced open ->select Ac analysis->enter the amplitude time delay stop time value.
•	Click on the run option ->simulation window opens->place the probe ->output graph is obtained.
 
  **LT SPICE**
  **CIRCUIT and Waveform**
  <img width="720" height="911" alt="image" src="https://github.com/user-attachments/assets/ce0b5ef0-734b-4e6b-b525-028f4031c7be" />
<img width="716" height="937" alt="image" src="https://github.com/user-attachments/assets/8f512ae2-f330-4873-8217-25221fbaec10" />
<img width="720" height="930" alt="image" src="https://github.com/user-attachments/assets/c5863cf0-f483-4982-b135-f85c19b4d0b0" />
<img width="720" height="997" alt="image" src="https://github.com/user-attachments/assets/f70ab0ce-0a5b-4e39-8c66-eac3941112e9" />
<img width="720" height="856" alt="image" src="https://github.com/user-attachments/assets/a80ef58e-19b8-4dc6-945a-47bc8a2aeb69" />
<img width="720" height="1029" alt="image" src="https://github.com/user-attachments/assets/e11c47b6-5961-4812-8f8c-92fd553be2c4" />
<img width="720" height="1020" alt="image" src="https://github.com/user-attachments/assets/a4671745-ba70-4cd1-8132-7be9fb616d9c" />


**RESULT:**
Thus the Integrator and Differentiator are designed and simulated performance was successfully tested using op-amp IC 741 and LT SPICE.
