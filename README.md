# 1.Design-implement-and-simulation-of-Inverting-noninverting-and-Differential-amplifier

**AIM:**
To design , implement and simulate  an inverting, non- inverting and differential amplifiers

**APPARATUS  and SOFTWARE REQUIRED:**
S.No	Name of the Apparatus	Range	Quantity
1.	Function Generator	3 MHz	1
2.	DSO	30 MHz	1
3.	Dual RPS	(0 – 30) V	1
4.	Op-Amp	µA741	1
5.	Bread Board		1
6.	Resistors	1K,10K	2
7.	Connecting wires and probes	As required	
8.  LT SPICE software

**THEORY:**
Op-amp in open-loop configuration has a very few application because of its enormous open-loop gain. Controlled gain can be can be achieved by taking a part of output signal to the input with the help of feedback. This is called as Closed- Loop Configuration. The three basic types of closed-loop amplifier configuration are:
1.	Inverting amplifier.
2.	Non-inverting amplifier.
3.	Differential amplifier.
The entire configuration can be operated with either AC or DC input.

**INVERTING AMPLIFIER:**
This is the most widely used op-amp. Here, the output voltage Vo is feedback to the inverting input terminal through the Rf – R1 network. The negative sign in gain indicates the phase shift of 180ο.
The circuit closed-loop voltage gain is Avcl= -RF / R1

**NON - INVERTING AMPLIFIER:**
If signal is applied to the non-inverting input terminal of op-amp without inverting the input signal such a circuit is called non-inverting amplifier. Here the output is feedback to the inverting input terminal. The phase shift of input signal does not occur in non-inverting terminal.
The circuit closed-loop voltage gain is ACL = 1 + ( RF / R1)

**DIFFERENTIAL AMPLIFIER**
A circuit that amplifies that amplifies the difference between two input signals is called as differential amplifier. It is useful in instrumentation amplifier. If the two input signals are the same, the output should be zero. Differential amplifier with a single op-amp has the exact gain of an inverting amplifier and it is given as
𝐴	= 	𝑉𝑜/(V2-V1) = −𝑅𝑓/R1

**DESIGN:**

**Inverting amplifier:**
    Gain is     A = -Rf/R1
        Take  A = 10
        Rf =10 R1
        Choose R1 = 1kΩ, Rf=10kΩ
        
**Non inverting amplifier:**
    Gain is    A = 1+ Rf/R1
      Take A = 2
      Rf = R1
      Choose Rf = 10kΩ, R1=10kΩ
      
**Differential amplifier**
  Gain is 𝐴=	𝑉𝑜/(𝑉1− V2)= − 𝑅𝑓/𝑅1
Take  A = 10
 Rf =10 R1
Choose R1 = 1kΩ, Rf=10kΩ

**PROCEDURE:**
**Inverting and Non-inverting amplifier:**
1.	Select R1 as a constant value and choose a value of Rf.
2.	Connect the circuit as per as the circuit diagram.
3.	Apply the constant amplitude input voltage to the circuit.
4.	Measure the output voltage amplitude for different value of V1 from DSO.
5.	Calculate the practical Voltage for different value of V1& compare it with theoretical output.
6.	Practical gain & theoretical voltage should be approximately equal.
7.	Plot the graph of the input wave versus output wave for any one practical case.
   
** Differential amplifier:**
1.	Select the value of R1, R2, R3 & Rf such that R1=R2 and R3=Rf.
2.	Connect the circuit as per as the circuit diagram.
3.	Provide constant input voltage Vin1 to Non-inverting terminal of op-amp through R1 & constant input voltage Vin2 to inverting terminal of op-amp through R2.
4.	Measure the output voltage using DSO.
5.	Calculate the theoretical Vo and compare it with practical Vo.
6.	Practical output & theoretical calculation should be approximately equal.
7.	Plot the graph of the input wave versus output wave for any one practical case.
 
**PIN DIAGRAM:**
<img width="1080" height="552" alt="image" src="https://github.com/user-attachments/assets/b4d267a3-569b-479c-8f08-b7195e67f182" />

**INVERTING AMPLIFIER:**
  **CIRCUIT DIAGRAM**
<img width="1648" height="1124" alt="image" src="https://github.com/user-attachments/assets/f807a68f-4055-47bb-b250-e44f04df7e22" />


  **MODEL GRAPH:**

<img width="1889" height="2267" alt="image" src="https://github.com/user-attachments/assets/0c7ac772-805f-494e-89ea-82b7dc742eec" />



  **TABULATION:**
 <img width="1688" height="855" alt="image" src="https://github.com/user-attachments/assets/32fae6dc-c32d-4a16-a940-8b7b80af1bbe" />


**CALCULATION**
<img width="1681" height="1653" alt="image" src="https://github.com/user-attachments/assets/29c3e64b-7bda-4cfd-b503-653cf5cb0d20" />


**NON INVERTING AMPLIFIER:**
  **CIRCUIT DIAGRAM**
<img width="1733" height="954" alt="image" src="https://github.com/user-attachments/assets/f22133ea-8e0c-40ec-9c16-95e8e4b71cfc" />


  **MODEL GRAPH:**
<img width="1889" height="2267" alt="image" src="https://github.com/user-attachments/assets/0ba3c748-9fdb-41bc-8d77-08a18f26adda" />

  **TABULATION:**
<img width="2026" height="1107" alt="image" src="https://github.com/user-attachments/assets/772b9f92-4e6b-483c-b808-a423a7f4a60d" />

  **DIFFERENTIAL AMPLIFIER:**
  **CIRCUIT DIAGRAM**
<img width="1756" height="855" alt="image" src="https://github.com/user-attachments/assets/f1f5eef0-e75c-4d42-b4fe-57d9a840cec1" />

  **MODEL GRAPH:**
<img width="899" height="975" alt="image" src="https://github.com/user-attachments/assets/e6dca48a-1093-4d3e-b5d4-056bbf6b8c08" />

  **TABULATION:**
<img width="1587" height="873" alt="image" src="https://github.com/user-attachments/assets/5609eae7-4d8f-4f22-aebe-7c2b2a12e8d8" />

**LT-SPICE Tool:PROCEDURE:**
•	Double click on LT-Spice icon.
•	New schematic window open.
•	Pick and paste the required component from the library and draw the circuit diagram .
•	Complete the connection.
•	Save the file by giving file name.
•	Click on the run option ->click advanced open ->select Ac analysis->enter the amplitude time delay stop time value.
•	Click on the run option ->simulation window opens->place the probe ->output graph is obtained.

**LT SPICE WAVEFORM**

<img width="987" height="1280" alt="image" src="https://github.com/user-attachments/assets/8597d3a9-adad-4ebc-8294-4ec53230b3d3" />
<img width="656" height="868" alt="image" src="https://github.com/user-attachments/assets/81fd6761-4138-4678-9abc-7b488e096986" />
<img width="612" height="768" alt="image" src="https://github.com/user-attachments/assets/0e4ef621-f247-4979-9600-f9fe7379f8cb" />

 **RESULT:**
Thus the Inverting, Non-Inverting and Differential Amplifiers are designed and simulated performance was successfully tested using op-amp IC 741 and LT SPICE.


 














