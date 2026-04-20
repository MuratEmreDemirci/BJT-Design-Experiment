# BJT-Design-Experiment

Design and analysis of BJT circuits including DC characteristics, HFE variation and experimental validation
# 🔬 BJT Design Experiment



\## 👤 Student Information



\* \*\*Name:\*\* Murat Emre Demirci

\* \*\*Student ID:\*\* 1316180150



\---



\## 📘 Course



Electronics Circuits Laboratory I



\---



\## 📌 Objective



The aim of this design experiment is to analyze the DC operating characteristics of a Bipolar Junction Transistor (BJT) and investigate the effect of base resistance (RB) on current gain (HFE).



The relationship between current and voltage is studied both theoretically and experimentally. 



\---



\## ⚙️ Circuit Description



The circuit includes:



\* NPN Transistor (BC546B)

\* Collector resistor (RC)

\* Emitter resistor (RE)

\* Variable base resistor (RB)

\* DC Power Supply



The transistor terminals are connected as:



\* Collector → Vcc through RC

\* Base → controlled via RB

\* Emitter → Ground



\---



\## 🔬 Experimental Procedure



\* Different RB values are applied (1kΩ to 200kΩ)

\* Base current (IB) and collector current (IC) are measured

\* Voltage values (VB, VC, VE) are recorded

\* HFE (current gain) is calculated



From the setup (see page 3), measurements are taken using multimeter and breadboard circuit.



\---



\## 📊 Theoretical Analysis



The following relations are used:



```id="eqbjt"

IB = (VCC - VBE) / (RB + (β + 1)RE)

IC = βIB

IE = IB + IC

```



\* Typical value: VBE ≈ 0.7V

\* HFE = IC / IB



\---



\## 📈 Results



From the data tables (page 5–7):



\* Increasing RB → decreases IB

\* IC remains relatively stable

\* HFE increases with RB



Example observations:



\* RB = 1kΩ → low gain

\* RB = 200kΩ → high gain (\~270+)



The table shows close agreement between theoretical and simulation results.



\---



\## 📊 Observations



\* High RB → low base current, higher HFE

\* Low RB → higher base current but reduced gain

\* Experimental and simulation results are consistent

\* Deviations increase at low RB values



According to the results, deviation remains mostly between 3%–13%. 



\---



\## 📂 Repository Structure



```bash

screenshots/

circuits/

report.pdf

README.md

```



\---



\## 📎 Report



Detailed report:

👉 



\---



\## 🛠️ Tools Used



\* Multimeter

\* Power Supply

\* Breadboard

\* LTSpice (simulation)



\---



\## 🚀 Conclusion



This experiment demonstrates that:



\* BJT current gain depends on base resistance

\* Increasing RB improves gain but reduces base current

\* Theoretical, simulation and experimental results are consistent

\* Circuit design parameters strongly affect transistor behavior



\---



\## 👨‍💻 Author



Murat Emre Demirci



