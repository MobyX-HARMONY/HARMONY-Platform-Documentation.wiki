# Land Development Model Documentation

## Introduction

<br/> The Land is valuable, and its value varies according to specific type of land use. This is because different lands reveal different natural opportunities and constraints based on their unique characteristics. **Which area is the most suitable land for urban development?** We aim to build a land development model (LDM) to estimate the land suitability and land desirability of a certain place based on its land natural and social features. 

<br/>Our main target is to generate land suitability and land desirability index at a high spatial resolution. Further, we also aim to combine LDM model with Land Use and Transportation Interaction (LUTI) model to do the demographic projection predicting the distribution of the population and the possible urban development. 

<br/>The population and house distribution are vital to urban planning. However, current demographic projection has several problems: First, official demographic projection is always delayed and at a coarse spatial resolution. Second, urban planning such as infrastructure planning overlook bespoke demographic projection because it is difficult to obtain and time consuming.

<br/>Therefore, the LDM is expected to help urban planning. LUTI model can simulate the demand, population; while land development model can simulate supply, land suitability. Specifically, we can allocate the total population as floorspace to locations with the highest land desirability to exhaust the total floorspace which is then allocated to the most suitable areas.

<br/>Our initial study focuses on Oxfordshire Region. We first build an initial model for the Oxford shire case study. Further, we aim to build a model for England and Scotland and Wales (Britain). Regarding the tools, QGIS platform and Python software are our main tools during the project. QGIS help us to do spatial data processing, while we build our model in Python software.


## Interaction with other models of the HARMONY MS

<br/>The following data flow diagram show the interaction of LUTI model with the other models of the HARMONY MS. As we can seen from the diagram, LUTI model is one of our data sources. We collect the job accessibility and house accessibility data from the outputs of LUTI model.


![dataflow](https://user-images.githubusercontent.com/72493892/172454683-0369540d-f431-4ecf-90f8-1ae311252593.png)


<br/>In the future, we aim to couple the LDM model and LUTI model to do the future research such as demographic projection.

## Formulation
<br/>The LDM model is a simple composite structure. To get the land desirability index, first we use constraint layers to see which area can be developed for urban development. Then within this developable area, we assume selected factors affect the land suitability, and the weight reflect the magnitude of the impact.  In our first version model, we assume an ideal situation, that is, GIS layers have the same effect on it, so the weight of each factor is equal. Finally, we compute the product of each layer and the weight, so we can get the land suitability and desirability index.

## How to run

In order to run the model, no options are required. All the configuration options are read from the `config` file, like all the other models of the **HARMONY MS**.

The **LDM** model is coded to run `main.py` file in order to produce outputs. More detailed information on the process of how to run the code is described in the Code structure.

## Code structure
The following flow chart introduces separate steps to run the LDM model step by step. Firstly, we imported spatial variables, positive attractors, negative attractors and constraints and given weights. Secondly, to answer whether this land can be used for land development, we multiply all constraint data. If the result is 0, it means that this land cannot be developed, and if the result is 1, it means that this piece of land can be developed, then we can use our model to calculate land suitability and land desirability index.

![flowchart](https://user-images.githubusercontent.com/72493892/172455902-b7ba7c35-3e80-4c20-85c5-3427c095b92d.png)

Through our model, we can get land suitability and land desirability. Land suitability and land desirability are two different concept but connected tightly. Compared to land desirability, land suitability is a ideal result. It indicate the suitability of land for urban development, which only considers the natural features and possible constraints for land development. For land desirability, it not only consider  natural features and constraints for land development but also consider socioeconomic factors of the land such as population density, accessibility. Therefore, Land desirability is more realistic, considering the natural and socioeconomic factors of the current land.



## Extension points
### Scenario Discussion: 
<br/>In this part, we will use scenario discussion to show the LDM outputs and explain LDM applications in detail.

<br/>The scenario analysis is necessary because some data layers are controversial in terms of planning policy. For example, among our initial selected data layers, the development in flood risky areas and green belt areas is not strictly forbidden. Due to their potential development risky such as safety and bad effect on local environment, the development on these areas need to obey complex rules and has complex steps. Generally, developers need to submit formal development applications, and only after the evaluation and approval by government departments can developers get permission to proceed with development.

- Green Belt 

<br>One of our controversial variables is green belt layer. In British town planning, the green belt is a policy issue and the main target of it is to prevent the urban sprawl.  National Planning Policy Framework (NPPF) paragraph 79 states that: the fundamental aim of Green Belt policy is to prevent urban sprawl by keeping land permanently open; the essential characteristics of Green Belts are their openness and permanence.

<br/>England has 14 Green Belt sites designated zones around major towns, cities and settlements covering around 16,140km2 at the end of March 2021. So far, nearly 94% of the Green Belt area was undeveloped land in 2018 while developed areas were for roads and other transport infrastructure construction. Residential buildings accounted for 0.3% of Green Belt land.

<br/>Green Belt development should be approved only in “very special circumstances”. The NPPF requires that there should be “exceptional circumstances” before Green Belt boundaries can be developed.

- Flood risky area

<br/>Another controversial layer is flood risky area. In our model, we use flood zone 3 area represent our flood risky area. Flood zone 3 areas means areas within flood zone 3 have been shown to be at a 1% or greater probability of flooding from rivers or 0.5% or greater probability of flooding from the sea. Considering the potential development risky, we incorporate this factor into scenario discussion. 

<br/>Development in flood zone 3 has strict restrictions but still possible. The types of development that can occur within flood zone 3 is controlled by the vulnerability of these usages. Similar to green belt development, flood zone 3 development needs to submit a flood risk assessment as part of its planning application which determines if the site is classified as flood zone 3 as well as reviewing flood risk on the site and proposing suitable mitigation.

- Scenario discussion
<br/>Considering the complexity regarding flood zones and green belt development, we carry scenario discussion to analyse the final outputs. The table below shows 4 scenarios:


## Inputs
As shown in the [Sample inputs](https://github.com/MobyX-HARMONY/HARMONY-Platform-Documentation/tree/main/dummy_files/ldm/inputs), the inputs required for the **LUTI** model are the following:
- population per zone and age
- employment per zone
- household floorspace or number of dwellings
- retail floorspace
- school floorspace
- number of hospital beds or hospital floorspace
- cost matrices per transportation mode
- observed / modelled trips matrices per mode
- zoning system of each case study

In particular, `population per zone` is used as an input in journey to retail and to hospitals and `population per zone` split by age is used in journey to schools to define the number of pupils in each educational level (primary, secondary / middle, high and university). `Employment per zone` and `household floorspace` (Athens and Turin) or `number of dwellings` (Oxfordshire) are used for the journey to work model. `Retail floorspace` and `schools floorspace` are used as attractors for journey to retail and school accordingly. `Hospital floorspace` (Oxfordshire) and `number of hospital beds` (Turin) are used as attractors for journey to hospital. `Cost matrices` are used for all sub-models and case studies. `Observed trips` (Oxfordshire) and `Modelled trips` (Turin) matrices are used in journey to work model, while in Athens case study accurate statistics were used, due to the lack of such inputs. The `zoning system` refers to the zone code and the name of zones for each case study.


## Outputs

The outputs of **LUTI** model can be divided according to each sub-model:


**Journey to Work**
-	flows of commuters (csv and geojson)
-	probabilities of flows
-	predicted population
-	predicted employment
-	housing accessibility (csv, shp and PNG)
-	jobs accessibility (csv, shp and PNG)
-	population change (csv, shp and PNG)


**Journey to retail**
-	flows of people
-	probabilities of flows


**Journey to school**
-	flows of pupils / students
-	probabilities of flows


**Journey to hospital**
-	flows of patients
-	probabilities of flows


The csv files that contain flows and probabilities of flows are matrices that their first column is the code of origin zone and their first row is the code of destination zone. All the other csv files contain a column with the code of each zone and a column with the predicted value (e.g. population, job accessibility, etc.).


A list of sample outputs is available in the [Sample_LUTI_Output](https://raw.githubusercontent.com/MobyX-HARMONY/HARMONY-Platform-Documentation/main/dummy_files/luti/outputs/sampleoutput.csv) section.



## Requirements/dependencies
Where are the requirements listed? if in requirements.py, just say this.
