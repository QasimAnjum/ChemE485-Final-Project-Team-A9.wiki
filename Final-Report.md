***
# Letter of Transmittal

__To whom it may concern,__

__The enclosed report encompasses our design team's estimation of the minimum break even price of cumene such that the construction and operation of a new plant, which will produce 100,000 metric tons/yr of cumene (> 99% purity), will be profitable. Our team designed and optimized a cumene production plant to minimize the break-even price of cumene C<sub>B</sub> that can sustain the set up and operation costs of the plant and then compared it with the current selling price. Our estimated C<sub>B</sub> was approximately $1.02/kg whereas the current selling price is around $1.125/kg [1]. Therefore, we are pleased to inform you that setting up and operating a cumene production plant is feasible and can generate decent profits.__

__Thank you for trusting and assigning this task to our team. I hope this report can help you make informed decisions.__

__Sincerely,__

__Team A9__

***

# Title Page

![](https://github.com/QasimAnjum/ChemE485-Final-Project-Team-A9/blob/master/Cumene.png)     
                                     
                                     Production of Cumene

                                     ChemE 485, Section AA 

                                   Process Design Final Report

                       Qasim Anjum, Brigitta Bedwell, Gabe Lozada, Dorathy Ly
***
# Abstract
Our team was delegated with the task of designing and optimizing a cumene production plant that would produce 100,000 MT/yr of >99% pure cumene. The goal of the project was to optimize the cumene production plant to find the minimum break-even cumene price C<sub>B</sub> that would be able to sustain the set up and operation costs of the plant. The given plant life was 10 years and the interest rate at which the FCI was made available was 15%. Our team designed and optimized the plant around the objective of minimizing C<sub>B</sub> and approximated it to be around $1.02/kg which is lower than the current selling price of $1.125/kg. This indicates that the plant is feasible and can generate decent profits. According to our analysis, selling the cumene at $1.1/kg, which is lower than the current selling price, would result in an after-tax profit of $8.9 million over the span of 10 years.

***

# Table of Contents

|Table of Contents|
|-----------------|
|_Abstract_|
|_Problem Statement_|
|_Process Description_|
|_Process Flow Diagram_|
|_Separations Process_|
|_Reactor Process_|
|_Economic Analysis_|
|_Fixed Capital Investment (cost of land, equipment)_|
|_Capital Costs (raw materials, chemicals, labor, utilities, etc.)_|
|_Order of Magnitude Estimate_|
|_Discounted Cash Flow_|
|_Health, Environmental, and Safety_|
|_Conclusion_|
|_References_|

***

# Introduction
Isopropylbenzene, more commonly referred to as cumene, is an important chemical in the chemical engineering industry. Its production accounts for the second-largest benzene market use, accounting for roughly 20% of benzene used in industry [2]. While cumene is not sold for use by itself, it is a crucial component in many chemical processes, specifically as a chemical intermediate in phenol and acetone, as a solvent, and as a constituent in crude oil. The conversion of benzene to cumene occurs via the following reaction kinetics: <br>

![](https://github.com/QasimAnjum/ChemE485-Final-Project-Team-A9/blob/master/ReactionKineticsFinalReport.png) 

According to Grand View Research, the global cumene market in 2016 was worth $18.8 billion [3] and is expected to grow through the year 2025 and beyond. Our team was tasked with designing and optimizing a cumene production plant producing 100,000 MT/yr of >99% pure cumene, to estimate the minimum break-even price of cumene C<sub>B</sub>, which could sustain the set up and operation costs of the plant. We were also tasked with comparing C<sub>B</sub> to the current selling price of cumene to analyze whether the process was feasible or not. In order to do so, we designed and optimized our cumene production plant around minimizing C<sub>B</sub>. We used the equation below as our objective function to find the minimum C<sub>B</sub>: <br>

___(Cumene Produced per Year) (C<sub>B</sub>) = Annuity Value of Total Installed Cost + Annual Cost of Raw Materials + Annual Utility Cost - Annual Revenue from Byproducts - Annual Credit from Fuel Gas and Steam___<br>

We achieved this by using operating conditions that resulted in high conversion and low equipment costs. We also lowered the utility costs of the plant by using a design which relied on hot and cold process streams for heat exchange instead of thermal fluids. Furthermore, we designed the plant to recycle majority of the unreacted raw materials back into the reactor which lowered the raw material costs. All these steps optimized the given objective function and gave us C<sub>B</sub>. While designing the plant we had to be mindful of certain constraints. The problem statement specified that the reaction temperature was between 300-400 ℃ and that it should not deviate more than 20 ℃ from the optimum temperature. This constrain forced us to use a longer reactor with smaller tubes to optimize the equipment and utility costs. At the end, we generated Cash Flow Diagrams to visualize how much profit would be  generated over 10 years if we priced the cumene between C<sub>B</sub> and the current selling price to analyze the viability of the project. 

# Results
## Process Flow Diagram

The design structure of the cumene production plant was modeled using Aspen Plus V8.6 simulation software via the SRK method. Figure 1 shows the process flow diagram of the cumene plant. In this process, liquid benzene and gaseous propylene are independently fed in two streams. The benzene feed and the benzene recycle feed get mixed in a mixer (V-101). The feed and recycle streams are pressurized to 41 bar in a pump (P-101) and a compressor (C-101) and then fed to a mixer (V-102). After the mixer, heat exchanger (E-101) uses the products from the reactor (~390℃) to heat up the reactor feed to 360℃ then heat exchanger (E-102) heats up the process stream to 380℃. The process stream then enters a packed bed reactor (R-101) with co-current cooling. The reactions produce cumene by the main reaction and DIPB by a side reaction. Also exiting from the reactor (R-101) are the unreacted reactants and inert propane. The process stream, after partially heating up the feed, enters the valve (Valve) where the pressure gets lowered to 1.75 bar, then a flash separator (V-103) allows the easily evaporated components (mainly propane) to leave the process before additional separations occur in two distillation towers. The first distillation tower (T-101) separates mainly benzene for recovery. The second distillation tower (T-102) separates the desired product (cumene) and the byproduct (DIPB).

![](https://github.com/QasimAnjum/ChemE485-Final-Project-Team-A9/blob/master/PDFFinal.PNG)
**Figure 1.** A comprehensive process flow diagram of the proposed plant created for optimizing cumene production. All major pieces of equipment and process streams are included. 

Table 1. below relays the conventions used to represent the equipment:

**Table 1.** Equipment Convention
|Equipment Convention|
|--------------------|
|C – compressor|
|P – pump|
|E – heat exchanger|
|R – reactor|
|T – distillation tower|
|V - mixers, flash separator |

## Stream Tables

The compositions of the streams in Figure 1 are listed below in Table 2. According to the Aspen simulation, cumene is produced at a rate of 12,950 kg/h (103,600 metric tons/year) with a purity of 99.7 wt%. Therefore, the production and purity goals have been met. 

**Table 2.** Shows the molar flow of each component, the total molar flow rate, the total mass flow rate, temperature, pressure, vapor fraction and liquid fraction of all streams.
![](https://github.com/QasimAnjum/ChemE485-Final-Project-Team-A9/blob/master/Strtblexcel.png)

## Economic Analysis

### Manufacturing Cost Summary


#### Raw Materials
**Table 3.** Shows the cost of raw materials used by the cumene plant.
|Species| Unit Cost ($/kg) | Annual Cost (million $/yr)|
|:---   |:---           |:---               |
|Benzene| 0.919         | 68.104|
|Propylene|1.44| 57.899|

#### Utility Costs 
**Table 4.** Shows the utilities used by the cumene plant and their cost. 
|Equipment| Electric Power (kW)| Cooling Water m<sup>3</sup>/hr|Medium Thermal Source (MJ/hr)|
|:---     |:---                |:---                        |:--- |
|C-101  |363| - | - |
|P-101 | 36.2| - | - |
|E-102| - | - | 922 | 
|R-101| - | 650| - |
|Totals| 399.2 | 650 | 922 |
|Total yearly cost $/yr | 191,718| 31,400 | 99,720 |

#### Equipment Costs 
**Table 5.** Shows the equipment costs of the cumene plant.
|Equipment | Purchased Equipment Cost ($)| Bare Module Costs ($) |
|:---      |:---                         |:---              |
|C-101| 685,000 | 1,650,000 |
|E-101| 34,700 | 125,000 |
|E-102| 15,400 | 50,600 |
|P-101| 10,900 | 49,600 |
|R-101| 1,350,000| 5,390,000|
|T-101| 50,400| 127,000|
|T-102| 49,600| 157,000|
|V-101| 14,300| 48,000|
|V-102| 19,600| 345,000|
|V-103| 14,200 | 62,400|
|Total| 2,244,100|8,004,600|

### Cost of Labor

The cost of operating labor per year was determined based on data obtained and presented in Turton’s Analysis, Synthesis, and Design of Chemical Processes [4]. According to this text, the number of operators per shift, N<sub>OL</sub> can be calculated using the following equation: <br>

𝑁<sub>OL</sub>=(6.29+31.7𝑃2+0.23𝑁<sub>𝑁𝑃</sub>)0.5

where P is the number of particulate processing steps and N<sub>NP</sub> is the number of non-particulate processing steps. For this analysis, P was assumed equal to zero and the N<sub>NP</sub> was determined from Table 6. below. Note that pumps are not included in the total N<sub>NP</sub> calculation. 

**Table 6.** Number of Equipment & Particulate Processing Steps.
|Equipment Type|Number of Equipment|N<sub>NP</sub>|
|--------------|-------------------|--------------|
|Compressors|1|1|
|Heat Exchangers|4|4|
|Mixers|2|2|
|Pumps|3|0|
|Reactors|1|1|
|Towers and Separators|3|3|
||**Total**|11|

Based on a P equal to zero and N<sub>NP</sub> equal to 11, the N<sub>OL</sub> is equivalent to 2.97 operators required per shift. Assuming that a typical operator works an 8-hour shift per day, 5 days per week, for 49 weeks out of the year, the number of operators needed per year is multiplied by 4.5. Rounding up, this requires the plant to employ 14 operators per year. Turton cites from the Bureau of Labor Statistics that the typical operator makes on average $59,580/yr [4]. The total cost of operating labor annually amounts to $834,120. 

### Equipment Summary

**Table 7.** Major Equipment Summary for Cumene Plant
![](https://github.com/QasimAnjum/ChemE485-Final-Project-Team-A9/blob/master/EquipmentSummaryFinalReport.PNG)

### Cash Flow Diagrams

We set the price of cumene to $1.1/kg which is higher than the minimum break-even price but lower than the current selling price of $1.125, and generated Cash Flow Diagrams to visualize how much profit can be generated over the span of 10 years. The figure below displays the Non-Discounted Discrete CFD. The Fixed Capital Investment was around $11.06 million, whereas, the the gross profit was around $4.67 million per year for 10 years.

![](https://github.com/QasimAnjum/ChemE485-Final-Project-Team-A9/blob/master/NonDiscountedDiscreteCFD.png)
**Figure 2.** Non-Discounted Discrete Cash Flow Diagram

Next, we used the 5 year MACRS method to calculate depreciation and used an interest rate of 15% to generate a Discounted Discrete CFD. The results are relayed in the figure below.

![](https://github.com/QasimAnjum/ChemE485-Final-Project-Team-A9/blob/master/DiscountedDiscreteCFD.png)
**Figure 3.** Discounted Discrete Cash Flow Diagram

Lastly, we calculated the after tax profit (tax rate of 23%) and made an After-Tax Discounted Cumulative CFD.

![](https://github.com/QasimAnjum/ChemE485-Final-Project-Team-A9/blob/master/DiscountedCumulativeCFD.png)
**Figure 4.** Discounted Cumulative Cash Flow Diagram

As it can be seen from the figure above, the plant becomes profitable during the fourth year and eventually makes around $8.9 million after-tax profit over the span of 10 years.

***

# Discussion

## Theoretical Approach
 
To get a better understanding of what to expect from our reactor, we chose to model the pressure variation along the length of our reactor with the Ergun equation shown below. 

![](https://github.com/QasimAnjum/ChemE485-Final-Project-Team-A9/blob/master/Erg.png)

Details of the equation are in the appendices. We also utilized theoretical temperature and concentration variations with respect to reactor length equations to help us further optimize our reactor. The other two equations can be found in the appendix as well. Below are the theoretical graphs that were developed. 

![](https://github.com/QasimAnjum/ChemE485-Final-Project-Team-A9/blob/master/Pressurevsreactlength.png)

**Figure 5.** Theoretical Pressure variation along the length of the reactor

![](https://github.com/QasimAnjum/ChemE485-Final-Project-Team-A9/blob/master/Temperaturevsreactlength.png)

**Figure 6.** Theoretical Temperature variation along the length of the reactor

![](https://github.com/QasimAnjum/ChemE485-Final-Project-Team-A9/blob/master/Concentrationvsreactlength.png)

**Figure 7.** Theoretical Concentration variation along the length of the reactor

From this, as well as trial and error with Aspen simulation, we were able to pinpoint optimal conditions. The Ergun equations predicted negligible pressure drop when running our reactor at 40 bar, however through Aspen simulation runs we found that 41 bar, and 380K gave us the optimal yield of cumene production. Below is a graph generated with aspen runs at constant pressures of 39, 40, and 41 bar while varying temperature from 300-400C. 

![](https://github.com/QasimAnjum/ChemE485-Final-Project-Team-A9/blob/master/Cumenevs.Reactorlength.png)

**Figure 8.** Aspen Cumene production at different pressures and temperatures. 

The optimal yield of cumene was based off of what we could converge in Aspen simulation, as well as general costs to maintain the conditions. We found that running our reactor at a pressure of 41 bar, and temperature of 380K to be the most profitable and achievable. To confirm the performance of our reactor, we generated the concentration variations along the reactor length to see how they compare to what we theorized.
 
![](https://github.com/QasimAnjum/ChemE485-Final-Project-Team-A9/blob/master/ReactorComposition.png)

**Figure 9.** Aspen Reactor Composition along the length of the reactor.

As it can be seen, we found really good agreement between our simulation, and the theoretical approach. This further corroborates the chosen optimal conditions for our reactor. 

## Reactor Process

The design of the packed bed plug flow reactor was made by taking into consideration important factors such as reaction kinetics, temperature, pressure drop, and coolant fluid. Water was chosen for the coolant fluid due to its ease of availability, efficiency in cooling, and low cost. Co-current cooling was found to be more effective because the coolest temperature of the cooling water is at the inlet side of the reactor. The reactor needs the most cooling at the inlet side of the reactor because the reaction rate is the highest at the inlet due to high reactant concentration. Therefore, co-current cooling was found to be the best fit. Countercurrent cooling was also tested and found unfit for the process. Figure 10. shows the temperature of the thermal fluid (cooling water) and process stream as a function of reactor length using co-current cooling.

![](https://github.com/QasimAnjum/ChemE485-Final-Project-Team-A9/blob/master/ReactTemp.PNG)

**Figure 10.** Thermal fluid and process stream temperature as a function of reactor length.

The reactor configuration such as number of tubes, diameter and length was optimized in Aspen by trial and error. The main deciding factors were to keep the reactor at a fairly constant temperature, obtain the highest conversion and keep the reactor volume as low as possible. The most restrictive factor was the keeping the temperature constant. An example of this constraint is that since the reaction is exothermic, it gives off heat, especially closer to the inlet where the reaction is the fastest. Therefore, a reactor with larger tube diameter can not get sufficient cooling near the inlet and a reactor with smaller tube diameter decreases the temperature significantly towards the outlet. After trying a wide variety of options, we found the following specifications to be the best fit: <br>

**Table 8.** Optimum Reactor Specifications
|Volume (m<sup>3</sup>)|Length of Reactor (m)|Number of Tubes|Diameter of Tube (m)|
|------|---------------|----------------|------|
|1700|15|400|0.03|

Lastly, we used the reactor outlet stream and extracted its energy to heat the incoming reactant feed. Throughout our design we relied heavily on process streams for heat exchange and tried to minimize the use of thermal fluids. This helped us optimize the plant to minimize the energy wasted and the use of thermal fluids, thus lowering utility costs.  

## Separation Process

The overall separations process occurs directly after the reaction vessel in one flash separator (V-103) and two distillation columns (T-101 and T-102). Exiting from the reactor are five components, propylene, propane, benzene, DIPB, and cumene. A flash separator (Flashsep) is first needed to evaporate the propylene and propane, which have respective boiling points of -47.6 °C and -42 °C. The separator is 5.2 m tall and 1 m in diameter. <br>

The main goal of the first distillation tower (T-101) is to separate benzene for recycle. This lowers both the waste and raw material cost. T-101 is carbon steel constructed tower is 26.5 m tall and 1.06 m in diameter, with a total reboiler and total condenser. There are 29 stages with 27 carbon steel sieve trays. <br>

From the bottom of T-101, cumene and DIPB enter a second distillation tower (T-102) in order to purify cumene above 99.96 w%. This column is also constructed of carbon steel. The dimensions are 30.5 m in height and 1.22 m in diameter, with 17 stages and 15 carbon steel sieve trays. Since cumene has a lower boiling point compared to DIPB,  it exits out the top of the column.<br>

The separation process was optimized in Aspen. The number of stages were determined by examining the concentration changes on each tray. If a comparatively small amount of concentration change was observed on a tray, it got removed. Then, using a DSTW distillation column, the inlet information and number of stages was inputted and Aspen provided the optimum reflux ratio and distillation to feed ratio.

***

# Environmental, Health, and Safety
When designing and constructing a plant, it is paramount to consider the environmental, health, and safety aspects of the facility. This cumene plant utilizes and/or creates six different chemical species: benzene, propylene, DIPB, propane, cumene, and water. All the compounds enter various streams and processing equipment under a wide range of temperatures and pressures. In the industrial workplace, cumene exposure is considered low because the production and reactions occur in closed systems [5]. However, special care should be taken when handling any chemicals, especially those that are volatile and exposed to high temperatures, such as benzene, cumene, and DIPB.<br>

The greatest concern is the high flammability of benzene, propylene, propane, and cumene. This can be mitigated by closely monitoring temperatures and pressures throughout the plant and ensuring that the cooling water flow is adequate to keep temperatures inside the plant equipment well controlled. Additionally, all the compounds excluding water are known skin, eye, and organ irritants. Keeping the plant well-ventilated, using explosion-proof equipment, and having access to the proper PPE, eyewash facilities, and safety showers will lessen much of the risk. <br>

Cumene, the primary product of interest in the plant, is also extremely toxic to aquatic organisms. Its production and storage should be kept well maintained. It is suggested to store cumene in locked, well-ventilated place with a tightly closed lid. 

***

## HAZOP process hazards analysis

HAZOP is the most widely used hazard analysis technique for chemical plants [4]. It is recommended to conduct during the design phase to ensure the plant safety and minimize the chance for early malfunction and shutdown. During the cumene plant HAZOP analysis, it was found to be necessary to install at minimum: flow alarms on all streams, temperature and pressure alarm on all streams and reactor, emergency self-shut off on reactor, level controls in mixers, spare pump and compressor, valve control and alarm. Furthermore, a periodical shutdown and inspection of the plant is recommended as part of proper maintenance. 

**Table 9.** HAZOP analysis for V-101.
| Process unit: | V-101 |
|--------------|--------------|
| Intention: | Mixes the benzene feed and the recycle (mainly benzene) |

| Guide Word | Deviation | Cause | Consequence | Action|
|--------------|--------------|--------------|--------------|--------------|
| No | Benzene feed flow (1) is zero | Benzene valve is fully closed | No mixing takes place | Flow alarm on benzene feed stream |
| No | Recycle stream (16) flow is zero | T-101 not working | Product impurity | Proper maintenance |
| Less | Flow leaving the pump is less than total inflow | Partial blockage in stream 2 | V-101 overflow, release of chemicals to environment |Level alarm and control |
| Less | Concentration of stream 2 is low in benzene | Feed valve is almost closed | Reaction slows down | Level alarm and control in V-101 |
| More | Liquid level in V-101 increases | Benzene feed valve is fully open | Reaction conversion decreases, raw material is wasted | Level control and alarm |
| As well as | Liquid level decreases | V-101 leaks on the bottom | Release of chemicals to environment | Proper maintenance |
| Part of | Stream 2 concentration is inconsistent | Agitator in V-101 broke | Raw material wasting | Proper maintenance |


**Table 10.** HAZOP analysis for P-101.
| Process unit: | P-101 |
|--------------|--------------|
| Intention: | Pumps liquid from V-101 to V-102 |

| Guide Word | Deviation | Cause | Consequence | Action|
|--------------|--------------|--------------|--------------|--------------|
| No | Stream 3 is empty | P-101 broke | V-101 overflows | Spare pump and level sensor |
| No | Stream 2 is empty | Pipe blockage | V-101 overflows | Liquid level control and proper maintenance |
| More | Energy usage of P-101 is unexpectedly high | Pump type unfit for work | Energy is wasted | Install a more fit pump type |
| More | P-101 is louder than normal | Piece of pump broke off and rattling inside| Loud work environment | Proper maintenance |
| Less | P-101 is running on lowest setting | Pump is too powerful | Waste of energy due to inefficient (lowest) setting | Install smaller pipe |
| As well as | Stream 3 is contaminated with oil | P-101 is leaking oil | Product impurity | Periodical shut off and inspection |
| As well as | Stream 3 is contaminated with solid particles | Pieces of P-101 are falling off | Partial pipe blockage/damage | Proper maintenance |
| Part of | P-101 leaking chemicals to environment | Pump wall damaged | Chemical release to environment | Proper maintenance, spare pump |
| Reverse | Fluid flowing from P-101 to stream 2 | Stream 3 is fully blocked | Pressure build up | Periodical inspection and level alarm |


**Table 11.** HAZOP analysis for C-101.
| Process unit: | C-101 |
|--------------|--------------|
| Intention: | Increases the pressure of propylene feed (4) |

| Guide Word | Deviation | Cause | Consequence | Action|
|--------------|--------------|--------------|--------------|--------------|
| No | Propylene feed (4) is empty | Valve fully closed | Raw material waste increases | Flow alarm and control |
| No | Propylene leaves C-101 at 1 bar | C-101 is out of service | Reactor feed is benzene rich | Spare compressor |
| More | Propylene leaves at 45 bar | Operator set C-101 to the wrong pressure | Higher pressure in reactor | Printed information sheet for operators |
| More | Propylene feed is double than expected | Valve is fully open | Raw material waste increases | Flow alarm and control |
| Less | Propylene pressure leaving C-101 is 35 bar | Compressor is not sufficient for flow rate | Reaction conversion lowers | Install proper compressor |
| Less | Lower mass flowrate out than in | Compressor is partially blocked | Dangerous propylene accumulation in compressor | Proper maintenance |
| As well as | Impurities present in C-101 | Feed is contaminated | Possible dangerous reactions and corrosion | Purchase raw material from reliable source |
| Part of | Propylene feed mass flow rate lower | Propylene reservoir emptying | Possible temporary shutdown | Reservoir pressure alarm |
| Reverse | Pressure lowers in compressor | Compressor set to 0.41 bar | Raw material waste increases | Pressure alarm |


**Table 12.** HAZOP analysis for V-102.
| Process unit: | V-102 |
|--------------|--------------|
| Intention: | Mixes benzene with propylene |

| Guide Word | Deviation | Cause | Consequence | Action|
|--------------|--------------|--------------|--------------|--------------|
| No | Stream 5 is empty | Propylene feed valve is completely closed | Raw material waste increases | Valve control and alarm |
| No | Stream 3 is empty | P-101 broke | Raw material waste increasing | Proper maintenance, spare pump |
| More | More fluid leaving than expected | V-102 leakage | Chemical release into environment | Proper maintenance |
| More | Significant amount of vapor present | C-101 broke | Raw material waste increases | Spare compressor |
| Less | Fluid leaving is less than fluid entering | Partial pipe blockage in stream 6 due to buildup on wall | V-102 overflows | Periodical shut off and inspection |
| Less | Outflow concentration is not consistent | Agitator in V-102 broke | Raw material waste increases | Concentration alarm |
| As well as | Water present in stream 6 | Rain water leakage into V-102 | Corrosion, two liquid phases in plant | Proper maintenance |
| Part of | Liquid level increases | Stream 6 partially blocked by agitator piece that fell off | Chemical release to environment | Level alarm and control |


**Table 13.** HAZOP analysis for E-101.
| Process unit: | E-101 |
|--------------|--------------|
| Intention: | Heats reactants up to 360℃ (reactor feed preparation) |

| Guide Word | Deviation | Cause | Consequence | Action|
|--------------|--------------|--------------|--------------|--------------|
| No | No flow in stream 6 | Pipe blockage| mixer overfills, possible overflow | set-point alarm and inlet shut-off|
| No | No heat transfer | E-102 stopped functioning | Exothermic reaction stopped | Alarm on temperature change in reactor |
| Less of | Less flow in stream 9 | Benzene feed pipe leakage |	Benzene release to environment | Proper maintenance |
| Less of | Less pressure in stream 6 | C-101 broke |Reaction slows down | Maintain spare compressor |
| More of | More stream 6 flow | Benzene is accumulating in the recycle | V-101 and V-102 overflow and hazardous material release to environment | Flowmeter with alarm in stream 16 |
| More of | Increase in the temperature of stream 9 | Reactor is overheating | Dangerous work conditions | High temperature alarm on R-101 and input self-shut off |
| As well as | More total mass in stream 7 than in stream 6 | Leakage inside E-101 | Less pure product | Proper maintenance |
| As well as | solid particles in stream 7 | Corrosion of E-101 | Partial blockage of valve, impure products | Periodical shut off for maintenance and inspection |
| Part of | Reactants heat up to only 350℃ | E-101 area is insufficient due to build-up on surface | Utility cost increases | Revise heat exchanger material |
| Reverse | Decrease in temperature of reactants | Thermal fluid temperature drop | No product is being made | Temperature alarm on reactor feed |


**Table 14.** HAZOP analysis for E-102.
| Process unit: | E-102 |
|--------------|--------------|
| Intention: | Heats reactants up to 380℃ (reactor feed preparation) |

| Guide Word | Deviation | Cause | Consequence | Action|
|--------------|--------------|--------------|--------------|--------------|
| No | No flow in stream 8 | E-102 is blocked | Pressure build up | Pressure alarm and self shutdown in E-102|
| No | No temperature change of stream 7 | Cooling water pipe blockage | Less reaction | Proper maintenance | 
| Less | Less heat transfer | Buildup on surface of E-102 | Less reaction, lower product purity | Consider changing heat exchanger material or schedule more frequent maintenance |
| Less | Less thermal fluid | build-up on wall of the thermal fluid pipe | Insufficient reactor inlet temperature | Flowmeter with alarm on thermal fluid flow |
| More of | Higher temperature of stream 7 | Reactor temperature increases | Fire in reactor | Emergency self-shut off |
| More of | Higher flow rate in stream 7 | Feed valve broken | Wasting reactants | Control valve sensor alarm |
|As well as | Thermal fluid present in stream 8 | Leakage of thermal fluid | Possibly dangerous reactions, contaminated products | Proper maintenance |
| As well as | Solid particles present in process stream | Impure feed | Blocking of reactor tubes | Raw material quality inspection |
| Part of | Reactants heated up to 375℃ | Amount of thermal fluid is insufficient | Less reaction | Thermal fluid flow and temperature alarm |
| Reverse | Reactants leave at lower temperature | Cooling valve is on | Less reaction | Thermal fluid temperature alarm |


**Table 15.** HAZOP analysis for R-101.
| Process unit: | R-101 |
|--------------|--------------|
| Intention: | Turns the reactants into products using a catalyst |

| Guide Word | Deviation | Cause | Consequence | Action|
|--------------|--------------|--------------|--------------|--------------|
| No | No propylene in stream 8 | C-101 out of service | No reaction | Maintain spare compressor |
| No | Temperature of stream 8 is low | E-102 is broken | No reaction | Temperature alarm on reactor |
| Less | Temperature of cooling water is low | Cooling water contamination with cold fluid | Colder reactor, less reaction | Proper maintenance |
| Less | Process stream flow rate is low | Partial pipe blockage in stream 8 | Pressure build up in stream 8 | Pressure alarm and self-shut off in reactor (low pressure) |
| More | Pressure increase in reactor | Building collapsed onto stream 9 | Dangerous pressure in reactor | Proper building maintenance |
| More | Higher than allowed reactor temperature | Cooling water valve broke | Reactor overheats | Temperature alarm and self-shut off in reactor |
| As well as | Process stream leaks through reactor wall | Damage on reactor wall | Release of chemicals into environment | Proper maintenance |
| As well as | Third unwanted reaction occurs | Unknown feed impurity reacts | Impure products, impurity accumulation | Feed purity control |
| Part of | Cooler than designed cooling water | Wrong operator input | Less reaction | Create information sheet for operators |
| Reverse | Process stream flows from the reactor to stream 8 | Partial blockage in reactor | Pressure build up | Proper maintenance |


**Table 16.** HAZOP analysis for V-103.
| Process unit: | V-103 |
|--------------|--------------|
| Intention: | Separates vapor phase components (at 1.75 bar) from liquid phase components|

| Guide Word | Deviation | Cause | Consequence | Action|
|--------------|--------------|--------------|--------------|--------------|
| No | All components exit through stream 15 |Propylene feed valve is closed | only liquid phase components in Flash separator | Composition alarm on stream 6 |
| No | All components exit through Waste stream | Reactor overheated | Dangerous operating conditions, no separation | Reactor temperature alarm and self-shut off |
| Less | Low pressure in V-103 | Valve control inaccurate | More of valuable product leaves through Waste stream |Pressure alarm in stream 13 |
| Less | Lower flow rate in Waste stream | Partially blocked vapor stream | Less separation, dangerous (unexpected) pressure | pressure sensor and alarm on V-103 |
| More | More of the less volatile components leave in vapor stream | High feed flow rate | Less conversion, more waste | Feed valve control system |
|More | Higher liquid level in V-103 | stream 15 is partially blocked | Liquid leaving through Waste stream | Level control system |
| As well as | Water present in stream 15 | Cooling water leaking into reactor | Possible corrosion, less pure products | Proper maintenance  |
|Part of | Low liquid level | Blockage in stream 13 |  Less liquid exiting through stream 15 | Liquid level control |
| Reverse | Only vapor in V-103 | Valve is barely open | Liquid components are evaporated and exit through Waste | Pressure sensor and alarm on stream 13 |


**Table 17.** HAZOP analysis for T-101.
| Process unit: | T-101 |
|--------------|--------------|
| Intention: | Separates benzene for recycle|

| Guide Word | Deviation | Cause | Consequence | Action|
|--------------|--------------|--------------|--------------|--------------|
| No | Nothing enters the column | Reactor over heated | No separation takes place | Temperature control on reactor |
| No | The column temperature is very low | Heaters E-101 and E-102 broke | All components leave through stream 17 | Temperature alarm and control system |
| Less | Pressure decreases in T-101 | Distillation column leaking | Less separation, release of chemicals to the environment | Frequent inspection and maintenance |
| More | Pressure increases in T-101 | Stream 16 stream is blocked | Product impurity increases | Proper maintenance |
| As well as | Solid particle exiting in stream 17 | A piece of pump broke off | Partial blockage of stream 17 | Flowmeters to detect accumulation |
| Part of | Compositions of stream 16 and stream 17 are less pure | Trays are weeping | Lower product purity | Pressure control system in T-101 |


**Table 18.** HAZOP analysis for T-102.
| Process unit: | T-102 |
|--------------|--------------|
| Intention: | Separates cumene and DIPB|

| Guide Word | Deviation | Cause | Consequence | Action|
|--------------|--------------|--------------|--------------|--------------|
| No | Cumene and DIPB streams are empty | Stream 17 is blocked | all products leave through waste streams, dangerous pressure | Pressure alarm and self-shut off |
| No | Short term no separation then partial separation | Some of the trays broke in the column | Product purity decreases | Proper maintenance |
|Less | Lower purity of Cumene stream | Boil up heat exchanger over heating | Products don’t meet specification | Temperature alarm in T-102 |
| Less | Lower temperature in T-102 | Boil up heat exchanger broke | Cumene leaving in DIPB stream | Temperature alarm in distillation column |
| More | Increased stream 17 flow | Valve is fully open | More waste, less product purity | Valve flow control and alarm |
| As well as | Cumene stream contaminated with water | Cooling water is leaking into the reactor | Product specifications are not met |Proper maintenance |
| Part of | Cumene stream is contaminated with oil | Oil leaking from T-102 pump | Product specifications are not met | Proper maintenance |

***

# Conclusion and Recommendations
The proposed processing design plant converts benzene and propylene into cumene using a catalyst packed-bed reactor. The cumene is then further refined and separated from other components via one flash separator and two distillation columns. The plant generates over 100,000 metric tonnes of purified (> 99%) cumene annually. Taking into account the equipment and operating costs, the fixed capital investment was $11.06 million, which was recouped during year 4 of the plant’s life. <br>

An economic analysis using the 5-year MACRS method was performed to calculate depreciation at an interest rate of 15%, resulting in the Discounted Discrete CFD. From this, after tax profits were determined, with a tax rate of 23%. By selling cumene at a rate of $1.02/kg, which is less than the current rate of $1.125/kg, net profit begins at year 4. The cumulative after tax profits were predicted to be over $8.9 million during the 10-year life span of the plant. <br>

Based on the large output of product, high profit margins, and short payback period of 4 years determined from this report, it is recommended that construction of the plant move forward. The demand for cumene will continue to soar during the plant’s life of 10 years, and any investment made into the plant is financially advantageous. <br>

***

# References
[1] "Price Analysis" https://m.echemi.com/productsInformation/pid_Rock35736-cumene.html  
[2] “Benzene Achieves Record Sales.” Ceresana Research Publishes New Market Study, Engineering Specifiers, www.engineeringspecifier.com/around-the-industry/benzene-achieves-record-sales--ceresana-research-publishes-new-market-study. <br>
[3] Cumene Market Size & Demand: Global Industry Analysis Report, 2025. Grand View Research, www.grandviewresearch.com/industry-analysis/cumene-market. <br>
[4] Turton, Richard. Analysis, Synthesis, and Design of Chemical Processes. 4th ed., Pearson Education International, 2018. <br>
[5] “Cumene: Uses, Benefits, and Chemical Safety Facts.” ChemicalSafetyFacts.org, 12 Mar. 2020, www.chemicalsafetyfacts.org/cumene/#safety-information. <br>

***

# Appendix

![](https://github.com/QasimAnjum/ChemE485-Final-Project-Team-A9/blob/master/Counter-currentTemperature.PNG)
Figure A.1. Optimized reactor temperature as a function of reactor length using counter current cooling.

![](https://github.com/QasimAnjum/ChemE485-Final-Project-Team-A9/blob/master/Aspscr.png)
Figure A.2. Main flowsheet set up of cumene plant in Aspen.


***

# Equations

## E.1 Mole Balances

![](https://github.com/QasimAnjum/ChemE485-Final-Project-Team-A9/blob/master/eq1.png)

![](https://github.com/QasimAnjum/ChemE485-Final-Project-Team-A9/blob/master/eq2.png)

## E.2 Energy Balances

![](https://github.com/QasimAnjum/ChemE485-Final-Project-Team-A9/blob/master/Equations.png)

### Equation Constants:

![](https://github.com/QasimAnjum/ChemE485-Final-Project-Team-A9/blob/master/EquationsConstants.png)