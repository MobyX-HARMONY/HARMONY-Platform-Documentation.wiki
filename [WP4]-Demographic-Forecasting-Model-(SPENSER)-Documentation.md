# Demographic Forecasting Model (SPENSER) Documentation

## **Introduction**
- Scope

The Demographic Forecasting Model (SPENSER) aims to answer the demand for a precise forecast of how and where the population will grow. SPENSER consists of a framework of models that produce population projections (people and households) at high level of spatial resolution in order to support policy making and planning processes.
In most cases, decennial censuses have been used to gather and calculate data with such a high spatial resolution for a specific population. Despite its high degree of detail and quality, the census data collection procedure is sometimes long and expensive, and the findings are often out of date when they are released. Furthermore, census data represents a snapshot of the population at the time of collection and does not give information on population growth over time. National Statistical Agencies, on the other hand, generate continuous population forecasting data at large scale aggregates on a regular basis. However, these population projections at the national, regional, and sub-regional levels do not give the degree of information required for successful infrastructure planning and evaluation. To overcome these limitations SPENSER model was created and applied in case study of Oxfordshire.

- **Formulation**

SPENSER model uses detailed geographic census data on population and households. The model is formulated in order to retrieve census information and generate consistent input data, as well as synthetic populations of households and people and project them into the future through a microsimulation and the assignment of each person to a household, and finally produce a series of output datasets and their meta data.

- **Interaction with other models of the HARMONY MS**

    The **Demographic Forecasting Model (SPENSER)** together with DFM lite are the first elements of the Strategic MS framework. Thus, the input data are directly collected from exogenous courses (e.g. UK census API, National Statistics, etc.). On the contrary, the outputs computed by the **DFM SPENSER** feed several models:
    - [Land Use Transport Interaction Model](https://github.com/MobyX-HARMONY/HARMONY-Platform-Documentation/wiki/%5BWP4%5D-Land-Use-Transport-Interaction-Model-Documentation) (Oxfordshire case study)
    - [Regional Economy Model](https://github.com/MobyX-HARMONY/HARMONY-Platform-Documentation/wiki/%5BWP4%5D-Regional-Economy-Model-Documentation) (Oxfordshire case study)
    - [Synthetic Population Model](https://github.com/MobyX-HARMONY/HARMONY-Platform-Documentation/wiki/%5BWP4%5D-Synthetic-Population-Model-Documentation) (Oxfordshire case study)



    In particular, once population and households are computed, additional outputs are extracted to feed the other MS models. Both for **REM**, **LUTI** and **SP** models, the total population per year, sex, age, ethnicity and ONS code for geographical area is calculated. Moreover, the synthetic households results are used as an input from Synthetic Population model.


- **link to theoretical background and analysis in HARMONY deliverable**

For more details regarding theoretical background and analysis of **DFM SPENSER**, see Deliverable 4.2 (link is missing).
## How to run
In order to run the model, no options are required. All the configuration options are read from the `config` file, like all the other models of the **HARMONY MS**.

To produce outputs from **SPENSER** model, the user only needs to run the `main.py` file. Inside the main the user has to insert his/her personal NOMIS API key in order to store census data. The code of `household microsynthesis`, `microsimulation`, `Humanleague` and `UKPopulation` packages is called in the main, so the user doesn’t need to run other files. More detailed information is described in the Code structure section.

## Expected output
All the outputs of the model are defined in the `config.py` and saved in the output folder. All the outputs are saved as comma separated values (csv) except the metadata produced by the model in order to explain the synthetic population data, which is in *json* format.

## Code structure
The code is made of two python files:
- `main.py`
- `config.py`

All the configurations, file paths and parameters are in the config file. A dictionary collects all this information, and is read by the main file. Then the user should register with [nomisweb](https://www.nomisweb.co.uk) to retrieve an API key. Once registered, the user will find the API key on [this page](https://www.nomisweb.co.uk/myaccount/webservice.asp). The user should copy and paste this key to `STEP 1 - NOMIS API KEY` section in the main.

In step 2 the `do_hh` function from `/dfm_oxf/src/household_microsynth/scripts/run_microsynth.py` is called in the main and the code is also reading the content of the inputs (Oxfordshire LAs, Reference year, Projection year and Resolution) in order to run the household microsynthesis. Moreover, the `main_people` and `main_hh` functions from `/dfm_oxf/src/microsimulation/scripts/run_ssm.py` and `dfm_oxf/src/microsimulation/scripts/run_ssm_h.py` accordingly are called in the main to perform people population and household population microsimulation. Before the microsimulation runs, a json configuration file for the people population and a json configuration file for the household population are written.

In step 3 the `main_ass` function from `/dfm_oxf/src/microsimulation/scripts/run_assignment.py` is called in the main in order to run people population to household population assignment. Before the assignment process starts, a json configuration file for the the assignment algorithm is written.

In step 4 all the outputs generated by the steps described above will be stored in the `dfm_oxf/src/outputs` folder.

The workflow of the code is also described in the following flowchart:

![SPENSER_code](https://user-images.githubusercontent.com/72497198/171844764-da2310d0-5921-4a74-a60c-65285a451f7b.jpeg)

## Extension points
Although **SPENSER** is a specialized model that is only eligible for UK case studies, there are two points in which the model can be extended. 


National population projections (NPP) are the responsibility of ONS who provide the data for each country within the UK, including 15 variants covering a number of possible future scenarios. The current data is based on 2018 population estimates. The table below outlines the availability of different (experimental) projection scenarios for England and UK. By default, the model utilises the “principle” projection, i.e., “ppp”, but if the user navigates to microsimulation section of the python code and changes the “projection” cell with the one of the codes below, different scenarios can be experimented.

![spenser](https://user-images.githubusercontent.com/72497198/171744412-2067bea6-becf-4840-9d24-a5d11436936c.PNG)

The other extension refers to census data. When the most updated data from 2021 census is released, the user has the potential to navigate again to microsimulation section of the python code and change the "census_ref_year" cell from 2011 to 2021.

For additional details on how to customise the application of the SPENSER model, refer to SPENSER's components official documentation. Here, a complete description of the processes taking place in the software to forecast future population, details on how populations of people and households are formed, on the assignment of individuals to households and validation techniques can be found:
* [UKCensusAPI](https://github.com/virgesmith/UKCensusAPI)
* [ukpopulation](https://github.com/nismod/ukpopulation)
* [household_microsynth](https://github.com/nismod/household_microsynth)
* [humanleague](https://github.com/virgesmith/humanleague)
* [microsimulation](https://github.com/nismod/microsimulation)


## Inputs

As shown in the [Sample inputs](https://github.com/MobyX-HARMONY/HARMONY-Platform-Documentation/tree/main/dummy_files/dfm/inputs), the inputs required for **SPENSER** are:
- Oxfordshire Local Authorities (LAs)
- Reference year
- Projection year
- Resolution
- Nomis API key

More specifically, `Oxfordshire local authorities` refers to the model's zonning system, while `reference` and `projection year` refers to the base year that the model is based and to the future years for which the model will produce population projections. Accordingly, `resolution` iputs refer to the geographic resolution and can be one of: LA, MSOA11, LSOA11 or OA11 respectively. `Nomis API key` is a key number to retrieve NOMIS data from the web that contain UKPopulation, Household Microsynthesis and Microsimulation information.

## Outputs

As outputs, **SPENSER** produces the following files:
- Total population by year (json format)
- Population projections
- Households' projections
- Population - Household assignment projections

Population - Household assignment projections are two different files: the first one contains the people assignment to households an the second one the the households assignment to people.

A list of sample outputs is available in the [Sample_DFM_Output](https://github.com/MobyX-HARMONY/HARMONY-Platform-Documentation/tree/main/dummy_files/dfm/outputs) section.


## Requirements/dependencies

All the python packages required to run the **DFM SPENSER** are listed in the `requirements.txt` file. The list contains both the names of the packages, and the version used.
