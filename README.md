# Data Handling for Fluid Dynamics Laboratory
This Repository contains the raw data points of the experiment, finding required values using excel dynamic formulas and required functions and plotting the graph using excel. 

## Key excel features used
-**Automated Calculations:** Used dynamics array formulas for necessary calculations in each experiment
-**Functions and Tools Used:** =POWER(number, power), =IF(logical test, [value_if_true], [value_if_false]), =PI(), =AVERAGE(number1, [number2],...), =TRANSPOSE(array), "Insert" Ribbon -> Charts -> Scatter/Bubble charts -> Scatter for plotting data, Format Chart Area

## Experiments in this Repository
|S.No|Experiment|Content|
|---|---|---|
|1|Reynolds Number calculation and type of flow|Used excel formula for Reynolds Number and =IF(logical test, [value_if_true], [value_if_false]) function for determining the type of flow|
|2|Verification of Bernoulli's Theorem|Used excel formulas for Energy head calculation and plotted the energy head vs section graph|
|3|Finding minimum fluidization velocity|Used excel formula to find minimum fluidization velocity through Ergun's equation and the plot to find the same quantity|
|4|Plotting Head vs Discharge, Pump Efficiency vs discharge and Overall Efficiency vs Discharge graphs for Centrifugal and Reciprocating pump|Used excel formulas to find head, pump efficiency and overall efiiciency for different speed of rotation and plotted points for each speed of rotation|
|5|Plotting Cd vs Re graph|Used excel formulas to find Cd and Re and plotted graph with log-log scale|

## Documentation
- [Thermodynamics Notes](docs/THERMODYNAMICS.md)
- [Numerical Methods Setup](./NUMERICAL_METHODS.md)
