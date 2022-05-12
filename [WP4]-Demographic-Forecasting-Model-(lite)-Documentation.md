# Demographic Forecasting Model (lite) Documentation

## Introduction
The Demographic Forecasting Model LITE is designed to require only few inputs to estimate directly the evolution of population and households with basic equations. The idea is to use this model for simplified applications e.g., when there is no possibility to collect all the inputs needed for the SPENCER model.

The model is fed by the initial values and the future growth rates. Based on these parameters, the core equation is the same for population and households. More in details, the equations are computed on a yearly basis, for each zone, age class and gender used to collect the input data. 

#### Interaction with other models of the HARMONY MS
The **Demographic Forecasting Model (DFM) lite** is the first element of the model framework. Thus, the input data are directly collected, typically from the national statistical databases. On the contrary, the outputs computed by the **DFM lite** feed several models:
- [Land Use Transport Interaction Model](https://github.com/MobyX-HARMONY/HARMONY-Platform-Documentation/wiki/%5BWP4%5D-Land-Use-Transport-Interaction-Model-Documentation)
- [Regional Economy Model](https://github.com/MobyX-HARMONY/HARMONY-Platform-Documentation/wiki/%5BWP4%5D-Regional-Economy-Model-Documentation)
- [Synthetic Population Model](https://github.com/MobyX-HARMONY/HARMONY-Platform-Documentation/wiki/%5BWP4%5D-Synthetic-Population-Model-Documentation)

In particular, once population and households are computed, addition outputs are extracted to feed the other MS models. For the **REM**, the total population by year is calculated adding up all the categories. For the **LUTI**, school aged population are estimated on the basis of the age distribution. 

#### Link to theoretical background and analysis in HARMONY deliverable
\[*TO DO*\]

## How to run
What is the start script?
***config full \| config pop only***

## Expected output
E.g.: If the model successfully runs, one should see X files generated in Y folder

## Code structure
Description of the software structure of the component (figure/picture of the folder breakdown with some explanation)

## Extension points
How to do simple modification to the model (which files/folders to look at)
E.g. how to change a default value that prescribes whether calibration will be done. 

## Inputs
***zone mapping***

Link to dummy input data
* [Sample_DFM_lite_Input](https://raw.githubusercontent.com/MobyX-HARMONY/HARMONY-Platform-Documentation/main/dummy_files/dfm_lite/inputs/sampleinput.csv)

## Outputs
Link to dummy input data
* [Sample_DFM_lite_Output](https://raw.githubusercontent.com/MobyX-HARMONY/HARMONY-Platform-Documentation/main/dummy_files/dfm_lite/outputs/sampleoutput.csv)


## Requirements/dependencies
Where are the requirements listed? if in requirements.py, just say this.
