# Demographic Forecasting Model (lite) Documentation

## Introduction
The Demographic Forecasting Model LITE is designed to require only few inputs to estimate directly the evolution of population and households with basic equations. The idea is to use this model for simplified applications e.g., when there is no possibility to collect all the inputs needed for the SPENSER model.

The model is fed by the initial values and the future growth rates. Based on these parameters, the core equation is the same for population and households. More in details, the equations are computed on a yearly basis, for each zone, age class and gender used to collect the input data. 

- **Interaction with other models of the HARMONY MS**

    The **Demographic Forecasting Model (DFM) lite** is the first element of the model framework. Thus, the input data are directly collected, typically from the national statistical databases. On the contrary, the outputs computed by the **DFM lite** feed several models:
    - [Land Use Transport Interaction Model](https://github.com/MobyX-HARMONY/HARMONY-Platform-Documentation/wiki/%5BWP4%5D-Land-Use-Transport-Interaction-Model-Documentation)
    - [Regional Economy Model](https://github.com/MobyX-HARMONY/HARMONY-Platform-Documentation/wiki/%5BWP4%5D-Regional-Economy-Model-Documentation)
    - [Synthetic Population Model](https://github.com/MobyX-HARMONY/HARMONY-Platform-Documentation/wiki/%5BWP4%5D-Synthetic-Population-Model-Documentation)

    In particular, once population and households are computed, addition outputs are extracted to feed the other MS models. For the **REM**, the total population by year is calculated adding up all the categories. For the **LUTI**, school aged population are estimated on the basis of the age distribution. Also, university population is computed on the basis of population, specific population share and university housings' population.

    In addition to the whole dataset, the same results are saved both for the base year, and for the projection year, as separate outputs.

- **Link to theoretical background and analysis in HARMONY deliverable**

    \[*TO DO*\]

## How to run
In order to run the model, no options are required. All the configuration options are read from the `config` file, like all the other models of the **HARMONY MS**.

The **DFM lite** is coded to run in two configuration: `full` and `population only`. In the MS this double configuration is built as two different components. In the `population only` mode, all the households inputs, equations and outputs are ignored.

Either way, one can set two single years to export, e.g.: base year and projection years. Also, as explained in the [Code structure](https://github.com/MobyX-HARMONY/HARMONY-Platform-Documentation/wiki/%5BWP4%5D-Demographic-Forecasting-Model-(lite)-Documentation#code-structure) section, the model is able to check the coherence between population and households output. To do this, a threshold is set in the `config` file, thus it is possible to change this threshold to check major or minor differences.

## Expected output
All the outputs previously described are saved in the output folder, in a subfolder named as the study area. So, if one is working on Oxfordshire data, the output will be saved in the `/output/oxfordshire` folder. All the outputs are saved as comma separated values (csv) except the total population built for the **REM** model, that is saved in the *json* format.
Regarding the outputs saved for the single years, the year set is contained in the filename. So, if one specify as input that the single years should be 2019 and 2030, he will obtain PopDistr_2019.csv and PopDistr_2030.csv, as additional population outputs.

## Code structure
The code is made of two python files:
- `main.py`
- `config.py`


Additionally, all the steps of the model (input checks, parameters used, equations, etc.) are stored in the `demo.log` file during each run.

All the configurations, file paths and parameters are in the config file. A dictionary collects all this information, and is read by the main file.
First, the main checks if the input files exists, and if they contains the same age classes. Also, the rates must contain all the modelled years - except the first - so the code checks if the rates are available for all the years specified as input.
Second, the `zone mapping` is read. This mapping is coded to make possible to use one zone distribution for the population and households population, and another zone distribution for the rates. The reason is that the rates are often available in a more aggregate way (even at national level, in principle). To match the population values and the rates, one of the first functions of the DFM lite associates a rate (mapped with macro-zones) to each of the zones.

Once the input data are read and arranged with the same zone distribution, the equations of the model are computed. With the whole matrixes computed, the results are aggregated for school pupils and university population. At the moment the classes used to aggregate school and university population are hard-coded in the model, so these classes must be used in the input files.
Last, before saving the results, a coherence check is performed. Due to population and households are computed as two parallel models, the code checks if the results are similar. A difference threshold between population and households outputs (e.g.: 10%) is set in the `config` file. For each pair of year and zone that exceeds the threshold, a warning line is wrote in the log file, indicating the pair in question.

Finally, the output files are generated and stored in the `/output/area` folder. 

## Extension points
Through the **HARMONY MS** one can set only the years to export as single files. All the possible configurations in the age classes are made through the input files. These files must be named as the [sample input files](https://github.com/MobyX-HARMONY/HARMONY-Platform-Documentation/tree/main/dummy_files/dfm_lite/inputs) and all the files must contain the same age classes. One can set different age classes, without any restriction in the format, as long as all the files are coherent. At the moment, the school age classes are hard-coded in the model, thus the classes used as school classes must exist in the age classes. 
Instead, if one has direct access to the `config` file, it is possible to change the classes used to aggregate the school population. This way, it is possible to change all the age classes. Note that there is no limit in the format of the age classes, since are read as string. The only constraint is the consistency between the different input files.

Also, in the `config` file, one can change the threshold used for the consistency check, as explained in the [Code structure](https://github.com/MobyX-HARMONY/HARMONY-Platform-Documentation/wiki/%5BWP4%5D-Demographic-Forecasting-Model-(lite)-Documentation#code-structure) section.

## Inputs
As shown in the [Sample inputs](https://github.com/MobyX-HARMONY/HARMONY-Platform-Documentation/tree/main/dummy_files/dfm_lite/inputs), the inputs required for the **DFM lite**, in both the configurations, are:
- population
- population rate
- zone mapping
- years

In particular, `years` is used to set the list of base year and projected years. Instead, the `zone mapping` is used to link the population rate to the population, as explained in the [Code structure](https://github.com/MobyX-HARMONY/HARMONY-Platform-Documentation/wiki/%5BWP4%5D-Demographic-Forecasting-Model-(lite)-Documentation#code-structure) section.

If one set the `full` mode, other inputs are required:
- households
- households rate
- university housing
- university share

`Households` and `households rate` are used as `population` and `population rate`. Instead, `University housing` is the number of students living in the university housings at base year, by zone. Last, `University share` is the share of the university population, with respect to the whole population, per each age class at base year. 

## Outputs
As output, the **DFM lite** produces two main files:
- results population
- results households

These files contain a value for each zone, year, age class and gender. The first is related to population, and the second to households. To have a complete overview of the results, not only the absolute values are saved, but also the rates used. For the base year, the rate is not used, and in the output is saved as `nan` (*non a number*).

Additionally, school and university aggregations are computed, as explained in the [Code structure](https://github.com/MobyX-HARMONY/HARMONY-Platform-Documentation/wiki/%5BWP4%5D-Demographic-Forecasting-Model-(lite)-Documentation#code-structure) section. So, other outputs are saved:
- total population (json format)
- population distribution (base year and projected year)
- pupils (base year and projected year)
- university population (base year and projected year)

A list of sample outputs is available in the [Sample output](https://github.com/MobyX-HARMONY/HARMONY-Platform-Documentation/tree/main/dummy_files/dfm_lite/outputs) section.

## Requirements/dependencies
All the python packages required to run the **DFM lite** are listed in the `requirements.txt` file. The list contains both the names of the packages, and the version used.