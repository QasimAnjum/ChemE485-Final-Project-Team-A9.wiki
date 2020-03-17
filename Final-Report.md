***
# Letter of Transmittal

__To whom it may concern,__

__The enclosed report encompasses our design team's estimation of the minimum price such that the construction and operation of a new plant, which will produce 100,000 metric tons/yr of cumene, will be profitable. Our team designed and optimized a cumene production plant to minimize the break-even price of cumene that can sustain the set up and operation costs of the plant and then compared it with the current selling price. Our estimated break-even price was approximately 1.07/kg whereas the current selling price is around 1.125/kg. Therefore, we are pleased to inform you that setting up and operating a cumene production plant is feasible and can generate decent profits.__

__Thank you for trusting and assigning this task to our team. I hope this report can help you make informed decisions.__

__Sincerely,__

__Team A9__

***

# Title Page
                                             Production of Cumene

                                             ChemE 485, Section AA 

                                           Process Design Final Report

                               Qasim Anjum, Brigitta Bedwell, Gabe Lozada, Dorathy Ly
***
# Abstract
Our team was delegated with the task of designing and optimizing a cumene production plant that would produce 100,000 MT/yr of cumene. The goal of the project was to optimize the cumene production plant to find the minimum break-even cumene price that would be able to sustain the set up and operation costs of the plant. The given plant life was 10 years and the interest rate at which the FCI was made available was 15%. Our team designed and optimized the plant around the objective of minimizing the break-even price of cumene and approximated it to be around $1.07/kg which is lower than the current selling price of $1.125/kg. This indicates that the plant is feasible and can generate decent profits. According to our analysis, selling the cumene at $1.1/kg, which is lower than the current selling price, would result in an after-tax profit of $11.9 million over the span of 10 years.

***

# Table of Contents

Abstract........................................................................................... 2

Problem Statement.................................................................................. 4

Process Description ............................................................................... 4 

Process Flow Diagram............................................................................... 4

Separations Process ............................................................................... 4 

Reactor Process ................................................................................... 4 

Economic Analysis ................................................................................. 4

Fixed Capital Investment (cost of land, equipment)................................................. 4

Capital Costs (raw materials, chemicals, labor, utilities, etc.)................................... 4

Order of Magnitude Estimate........................................................................ 4

Discounted Cash Flow............................................................................... 4

Health, Environmental, and Safety.................................................................. 4 

Conclusions and Recommendations.................................................................... 4
 
References......................................................................................... 5

***

# Introduction
## Results
### Process Flow Diagram

The design structure of the cumene production plant was modeled using Aspen Plus V8.6 simulation software via the SRK method. In this process, liquid benzene and gaseous propylene are independently fed in two streams. The benzene feed and the benzene recycle feed get mixed in a mixer (Mixer1). The feed and recycle streams are pressurized to 41 bar in a pump (P-101) and a compressor (C-101) and then fed to a mixer (Mixer2). After the mixer, heat exchanger (E-101) uses the products from the reactor (~370℃) to heat up the reactor feed to 360℃ then heat exchanger (E-102) heats up the process stream to 380℃. The process stream then enters a packed bed reactor (R-101) with cocurrent cooling. The reactions produce cumene by the main reaction and DIPB by a side reaction. Also exiting from the reactor (R-101) are the unreacted reactants and inert propane. The process stream, after partially heating up the feed, enters the valve (Valve) where the pressure gets lowered to 1.75 bar, then a flash separator (Flashsep) allows the easily evaporated components (mainly propane) to leave the process before additional separations occur in two distillation towers. The first distillation tower (T-101) separates mainly benzene for recovery. The second distillation tower (T-102) separates the desired product (cumene) and the biproduct (DIPB).

![](https://github.com/QasimAnjum/ChemE485-Final-Project-Team-A9/blob/master/ProPfd.PNG)

Figure x: This is a comprehensive process flow diagram of the proposed plant created for optimizing cumene production. Included on the figure are all major pieces of equipment and process streams. Note that the following conventions are used to represent equipment: C – compressor, P – pump, E – heat exchanger, R – reactor, and T – distillation tower.

### Stream Tables

The stream names listed in the tables below correspond directly to the process flow diagram. For each stream, the following information is provided: temperature, pressure, total and component molar flow rates, and vapor/liquid mole fractions.

Table #:

**Insert table here**

### Reactor Process

The design of the packed bed plug flow reactor was made by taking into consideration important factors such as reaction kinetics, temperature, pressure drop, and coolant fluid. Water was chosen for the coolant fluid due to its ease of availability, efficiency in cooling, and low cost. The reactor is **6 m** in height with a diameter of **7.62 cm**. Insert sentence about the materials of construction. The primary goal of this plant is to produce at least **100,000** metric tons of cumene per year, which means that at minimum of **97.5 kmol/hr** of cumene must be produced in the reactor. Using Aspen to simulate this process, the proposed plant was found to greatly surpass this goal with a reactor output flow rate of cumene at **146.6 kmol/hr.**

### Separation Process

The overall separations process occurs in two separators, one being a flash, and two distillation columns.

## Economic Analysis

### Manufacturing Cost Summary

MANUFACTURING COST SUMMARY

The plant produces approximately 220462000 pounds of cumene per year. Selling the product at a rate of $0.51 per pound results in a total revenue of $112500000 per year. The yearly cost of raw materials, found in Table x, is $58666870. After subtracting the cost of raw materials from the revenue, the plant still makes $53.8 million per year. This large profit will cover set-up/installation, land costs, fixed capital investment, utilities, and operating costs associated with running the plant, while still resulting in a sizable annual profit for the company.

Below are the raw material costs for the plant producing 220462000 lbs of cumene per year:


|Benzene|Propylene| 
|-------|---------|
|Price [$/lb]|Price [$/lb]|
|0.3583384|0.095|
|Amount Needed [lbs/yr]|Amount Needed [lb/yr]|
|143275537.2|77113091.6|
|Yearly Cost [$/yr]|Yearly Cost [$/yr]|
|51341126.5|7325743.7|
|**Total Yearly Cost [$/yr]**|
|58666870.2|

### Cost of Labor

The cost of operating labor per year was determined based on data obtained and presented in Turton’s Analysis, Synthesis, and Design of Chemical Processes [1]. According to this text, the number of operators per shift, NOL can be calculated using the following equation: 𝑁𝑂𝐿=(6.29+31.7𝑃2+0.23𝑁𝑁𝑃)0.5

where P is the number of particulate processing steps and NNP is the number of non-particulate processing steps. For this analysis, P was assumed equal to zero and the NNP was determined from Table x.

### Investment and Equipment Summary

### Cash Flow Diagrams

The figure below shows the Non-Discounted Discrete CFD. The Fixed Capital Investment was around $10.8 million. Whereas, the the gross profit was around $7.7 million per year for 10 years.

![](https://github.com/QasimAnjum/ChemE485-Final-Project-Team-A9/blob/master/NondiscountedDiscreteCFD.png)

Next, we used the 5 year MACRS method to calculate depreciation and use an interest rate of 15% to generate a Discounted Discrete CFD. The results are relayed in the figure below.

![](https://github.com/QasimAnjum/ChemE485-Final-Project-Team-A9/blob/master/DiscreteDiscountedCFD.png)

Lastly, we calculate the after tax profit (tax rate of 40%) and made an After-Tax Discounted Cumulative CFD.

![](https://github.com/QasimAnjum/ChemE485-Final-Project-Team-A9/blob/master/DiscountedCumulativeCFD.png)

As it can be seen, the plant becomes profitable during the third year and eventually makes around $16.5 million after-tax profit.

***

# Discussion

***

# Conclusions

***

# Recommendations

***

# References

***

# Appendix

***

# Equations