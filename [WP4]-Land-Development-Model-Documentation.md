# Land Development Model Documentation

## Introduction

<br/> The Land is valuable, and its value varies according to specific type of land use. This is because different lands reveal different natural opportunities and constraints based on their unique characteristics. **Which area is the most suitable land for urban development?** We aim to build a land development model (LDM) to estimate the land suitability and land desirability of a certain place based on its land natural and social features. 

<br/>Our main target is to generate land suitability and land desirability index at a high spatial resolution. Further, we also aim to combine LDM model with Land Use and Transportation Interaction (LUTI) model to do the demographic projection predicting the distribution of the population and the possible urban development. 

<br/>The population and house distribution are vital to urban planning. However, current demographic projection has several problems: First, official demographic projection is always delayed and at a coarse spatial resolution. Second, urban planning such as infrastructure planning overlook bespoke demographic projection because it is difficult to obtain and time consuming.

<br/>Therefore, the LDM is expected to help urban planning. LUTI model can simulate the demand, population; while land development model can simulate supply, land suitability. Specifically, we can allocate the total population as floorspace to locations with the highest land desirability to exhaust the total floorspace which is then allocated to the most suitable areas.

<br/>Our initial study focuses on Oxfordshire Region. We first build an initial model for the Oxford shire case study. Further, we aim to build a model for England and Scotland and Wales (Britain). Regarding the tools, QGIS platform and Python software are our main tools during the project. QGIS help us to do spatial data processing, while we build our model in Python software.


## Interaction with other models of the HARMONY MS

<br/>The following data flow diagram show the interaction of LUTI model with the other models of the HARMONY MS. As we can seen from the chart, LUTI model is one of our data sources. We collect the job accessibility and house accessibility data from the outputs of LUTI model.



In the future, we might combine the LUTI model to do some further studies such as demographic projection.

- Formulation

- interaction with other models of the HARMONY MS





## How to run
What is the start script?

## Expected output
E.g.: If the model successfully runs, one should see X files generated in Y folder

## Code structure
Description of the software structure of the component (figure/picture of the folder breakdown with some explanation)

## Extension points
How to do simple modification to the model (which files/folders to look at)
E.g. how to change a default value that prescribes whether calibration will be done. 

## Inputs
Link to dummy input data
* [Sample_LDM_Input](https://raw.githubusercontent.com/MobyX-HARMONY/HARMONY-Platform-Documentation/main/dummy_files/ldm/inputs/sampleinput.csv)

## Outputs
Link to dummy input data
* [Sample_LDM_Output](https://raw.githubusercontent.com/MobyX-HARMONY/HARMONY-Platform-Documentation/main/dummy_files/ldm/outputs/sampleoutput.csv)


## Requirements/dependencies
Where are the requirements listed? if in requirements.py, just say this.
