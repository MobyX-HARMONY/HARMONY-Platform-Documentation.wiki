# Land Development Model Documentation

## Introduction

<br/> The main objective of the Land Development Model (LDM) is to estimate land suitability and land desirability at a high spatial resolution. While the LUTI model can provide projections of residential demand, the LDM can predict supply, in the form of residential land suitability and/or desirability.

## Interaction with other models of the HARMONY MS

<br/>The following data flow diagram shows the interaction between the LUTI model and the LDM.

![dataflow](https://user-images.githubusercontent.com/72493892/172454683-0369540d-f431-4ecf-90f8-1ae311252593.png)

## Formulation
<br/> In this model, it is assumed that land development is a function of a series of factors that pertain to different degrees of land suitability and land desirability. Considering current planning policies and laws, several land factors were chosen as variables to calculate land desirability. They can represent physical features and/or socio/economic factors: physical features, for instance, can include slope data, surface water, green areas, national reserves, etc., while socio/economic factors can include job accessibility, house accessibility, proximity to green spaces, population density etc.
In the LDM model, all variables were divided into 3 types: constraints, positive attractors, and negative attractors. Constraints are Boolean variables where residential development is either allowed or forbidden; accordingly, their values can either be 1 or 0. Surface water, flood risk areas, historical heritage areas, conservation sites, green belts, parks and gardens, areas of outstanding natural beauty, national parks, highways etc. are all examples of constraints. Positive attractors have higher values where the attractiveness (or suitability) of the area is higher. Examples of positive attractors are: job accessibility, proximity to green areas etc. Negative attractors have lower values where the land is more desirable (or suitable) for development. Examples of negative attractors are: terrain slope and proximity to brownfields/industrial sites.


## How to run

<br/>In order to run the model, no options are required. All the configuration options are read from the `config` file, like all the other models of the **HARMONY MS**.

<br/>The **LDM** model is coded to run `main.py` file in order to produce outputs. More detailed information on the process of how to run the code is described in the Code structure.

## Code structure
<br/>The following flow chart introduces separate steps to run the LDM model. Firstly, spatial variables are imported: positive attractors, negative attractors and constraints. Secondly, to answer whether this land can be used for residential development, all the constraint data are factored in. If the result is 0, it means that the land cannot be developed (as it means that at least one of the constraints has not been met); instead, if the result is 1, it means that the land can be developed, then we can use our model to calculate land suitability and land desirability.


<br/>![flowchart](https://user-images.githubusercontent.com/72493892/172455902-b7ba7c35-3e80-4c20-85c5-3427c095b92d.png)


<br/> Land suitability indicates the suitability of land for residential development, which only considers the physical features and possible constraints for land development. For land desirability, the model also takes into account socioeconomic factors such as population density, accessibility etc.


## Inputs

<br/>Based on our assumption, we assume that land development is a function of a series of factors that pertain to different degrees of land suitability and land desirability. Considering current planning policy and laws of land development, we choose 16 land factors as variables to calculate the land desirability.

<br/>As shown in the [Sample inputs](https://github.com/MobyX-HARMONY/HARMONY-Platform-Documentation/tree/main/dummy_files/ldm/inputs), the inputs required for the **LDM** model are the following (example for Oxfordshire application, equivalent data are necessary for other case studies):

**Constraints**
- green belt
- parks and gardens
- Areas of Outstanding Natural Beauty
- National Nature Reserves
- Special Scientific Sites of Interest (SSSI)
- surface water
- conservation areas
- historical heritage 
- population density 
- highways
- administrative boundaries
- green belt
- flood risky area

**Positive Attractors**
- job accessibility
- house accessibility

**Negative Attractors**
- slope degree
- distance from green spaces

## Outputs

The outputs of **LDM** model can be divided according to scenarios. For example, 4 scenarios are set up for the Oxfordshire HARMONY application combining the following constraints implementations: allowing development inside green belts, enforcing the green belt constraint, allowing development inside flood risk areas, preventing development inside flood risk areas.


A list of sample outputs is available in the [Sample_LUTI_Output](https://raw.githubusercontent.com/MobyX-HARMONY/HARMONY-Platform-Documentation/main/dummy_files/ldm/outputs/sampleoutput.csv) section.