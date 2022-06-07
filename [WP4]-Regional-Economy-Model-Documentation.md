# Regional Economy Model Documentation

## Introduction
The main objective of the **Regional Economy model (REM)** is to generate future employment by economic sector (including services, health, and educational activities), and therefore its influence on the demand for physical travel. The model is conceived to provide the other components of the **HARMONY modelling suite** with the trend of future employment to support the analysis of transport and territorial scenarios. In this sense, the Regional Economy model doesn’t have the ambition to represent a theoretically and empirically founded tool designed to explain and forecast the dynamics of sectoral employment on a regional scale.

- **Interaction with other models of the HARMONY MS**

    The Regional Economy model is one of the first components of the logical flow chart within the strategic simulator, providing information on the amount of jobs by economic sectors to the other sub-models, i.e. the [Land-Use Transport-Interaction model](https://github.com/MobyX-HARMONY/HARMONY-Platform-Documentation/wiki/%5BWP4%5D-Land-Use-Transport-Interaction-Model-Documentation), the [Synthetic population model](https://github.com/MobyX-HARMONY/HARMONY-Platform-Documentation/wiki/%5BWP4%5D-Synthetic-Population-Model-Documentation) and the [Spatial interaction  freight sub-models](https://github.com/MobyX-HARMONY/HARMONY-Platform-Documentation/wiki/%5BWP4%5D-Freight-Simulator-Documentation). 
    Nevertheless, in turn, the Regional Economy model takes projections related to population from the Demographic Forecasting model ([lite](https://github.com/MobyX-HARMONY/HARMONY-Platform-Documentation/wiki/%5BWP4%5D-Demographic-Forecasting-Model-(lite)-Documentation) or [SPENCER](https://github.com/MobyX-HARMONY/HARMONY-Platform-Documentation/wiki/%5BWP4%5D-Demographic-Forecasting-Model-(SPENSER)-Documentation)) and, in principle, can use transport cost and motorisation rate projections as input from the Activity based Passenger demand model (at Tactical level) and the Long-term Household and Individual Choices - in case the simulation of the Use-cases affects in a relevant way the trend of these variables (in comparison to the reference solution and/or scenario exogenous assumptions). Therefore, an iterative process might be needed to reach a sort of convergence.

- **Link to theoretical background and analysis in HARMONY deliverable**

    Regional economy models (REM) were created to forecast socioeconomic variables (employment, population, growth, income, consumption) at local scale. In early stages, these models were usually macroeconomic models due to lack of computational power and statistics. In the course of time, the models estimated by means of econometric methods. In conjunction with input-output tables, models have increasingly been integrated into more sophisticated models achieving specific scopes (Duranton et al, 2015). 
    In this case the model’s selection perspective, general approach was derived from the “Pyramid Model” of Regional Competitiveness (Gardiner et al, 2004), in the sense that there are interactions between competitiveness and target outcomes (employment, quality of life) that is bidirectional. While for a long period of time Regional Economic Modelling followed mostly supply-side sources of competitiveness, lately, research in human capital and demand-has been developed. 
    As employment is correlated with economic activity, the HARMONY Regional Economy model has been designed taking as a broad reference the methodology of the MASST model (Capello & Fratesi, 2012), although with some differences. Like in MASST, the model is built around two main components: on one hand the national trends and on the other hand a regional model, where the regional differential growth is represented. In this approach, regional specific components depend on elements with direct local impact and local dynamics, like public investment, income and industrial development (Drud Hanse & Zhang, 1996).

- **Formulation**

    The Regional Economy Model estimates the trend of employment by economic sector on the basis of both national and regional components. The national context represents internal features (organisational, economic) and international competitiveness (capacity to integrate in the global labour division).
    These aspects, influencing the national economy trend (as well as the interdependence with other regions), are taken as fully exogenous and not modelled in the REM. The variables providing the national economy trend are the national GDP and the corresponding trend of sectoral employment (highlighted in red in Figure 1).
    The regional component represents the capacity of the region to develop faster or slower than the national economy based on several local factors, e.g. transport investments, tourism, income, etc. The Regional growth depends on both the national and the differential growth components, taking into account also inter-sectoral interaction. 
    As a final step, an exogenous distribution of jobs by sector by zone is applied to provide the output at zone level.
    The model includes a segmentation in terms of economic sectors, which is defined as an aggregation of Eurostat NACE_r2 2-digit code classification. 

    The core equation of the model provides the estimation of jobs variation by economic sector over time. The task is split in two steps: first the preliminary jobs change is calculated considering national and regional factors, then the final estimation is performed adjusting the values according to the territorial interdependencies, i.e., representing if the input required by local activities of a given sector is provided by suppliers operating in the same region.
![Immagine1](https://user-images.githubusercontent.com/90897603/170303891-f53cdf36-733a-4135-8710-58b812c62842.png)

    - **Data gathering and parameters**

        The model structure described above is rather simple and with a limited number of equations. Nevertheless, the complexity of the model is related to the estimation of the parameters, performed where possible on the econometric approach. As an alternative, literature data have been used to integrate the set of parameters.

    - **Calibration**

        The calibration of the REM is performed in order to adapt the model to the specific characteristics of the region under analysis. The model is calibrated within the period 2012 – 2018, based on observed data. The variable used to calibrate the parameters is the number of jobs per economic sector in the whole area of analysis. The zone distribution results directly from an exogenous input, and it is therefore not considered in the calibration phase. 
        The Regional Economy model contains two types of parameters to be calibrated, for the adaptation to the regional context: multiplicative and additive parameters. The multiplicative parameters complement those estimated with an econometric approach. For each economic sector, a multiplicative parameter is associated to each national and regional factor that feed the model. With these parameters it is possible to adapt the model reactions, smoothing or enhancing the value of the parameters estimated with the econometric approach. To complement the calibration, also the additive parameter related to sectoral trends is used. This is typically needed when the jobs follow a constant increasing or decreasing trend, that cannot be explained by the macro-economic trends used as main input in the model equations. 
        To find the best set of multiplicative parameters, the Minimum Square Error method is used. The comparison is made between the jobs by sector computed by the model, and the observed data, typically collected from national statistics database.

## How to run
In order to run the model, no options are required. All the configuration options are read from the `config` file, like all the other models of the **HARMONY MS**. Through the **HARMONY MS**, one can set two years to export as separate output files. This could be useful to have an immediate comparison between the base year and the last modelled year, for example. Note that if one or both of these years are out of the time interval, the model will simply ignore it.

Instead, in case a user has access to the source code, he can enable and disable some parameters:
- `log mode`: if enabled, a log file is saved, with all the information about the model run (input, output, parameters, warnings, etc.). Default is `True`
- `calibration mode`: if enabled, the code calibrates the multiplicative parameters. By default is set to `False`, due to the calibration is not fully implemented, and it still need a supervision.
- `check calibration on total`: if calibration mode is enabled, with this additional parameter the code checks the Mean Square Error of the total jobs, too. On the contrary, the MSE is checked only on the single economy sector. 
- calibration parameters (`beta coefficients values`, `sectors to calibrate`, `beta coefficients to calibrate`)

## Expected output
All the outputs are saved in the output folder, in a subfolder named as the study area. So, if one is working on Oxfordshire data, the output will be saved in the `/output/oxfordshire` folder. All the outputs are saved as comma separated values (csv) except the YearlyJobs, that is also saved in `xslx` format. Regarding the outputs saved for the single years, the year set is contained in the filename. So, if one specify as input that the single years should be 2019 and 2030, he will obtain YearlyJobs_2019.csv and YearlyJobs_2030.csv, as additional population outputs.


## Code structure
The code is made of two python files:
- `main.py`
- `config.py`


Additionally, all the steps of the model (input checks, parameters used, equations, etc.) are stored in the `rem.log` file during each run.

All the configurations, file paths and parameters are in the `config` file. A dictionary collects all this information, and is read by the `main` file.
First, the model performs all the checks needed on the inputs, parameters and outputs. Then, the input files are read and stored in `pandas` data frames. [Pandas](https://pandas.pydata.org/) is a python library used for data analysis. Since the REM works with element-wise multiplications on big data frames, `pandas` is the appropriate library to use.

Using `pandas`, each equation is coded as a join operation between data frames. All the equation are performed in the function `rem`. During the normal run of the model, the function is used only once, but if one is using the code to calibrate the parameters, the function is used in the calibration loop.
With a data frame approach, all the equations are performed for each row of the data frame. On the contrary, not all the economic sectors need the same equation. So, many coefficients are used to enable or disable an equation for each sector. 

When all the equations are computed, the code saves the outputs and closes the `log` file. Last, a `run info folder` is created, with all the inputs used, all the outputs computed, and the log file of the run.


## Extension points
The most comfortable and fast way to change something is to modify the input files. As mentioned above, all the equations are performed on each of the REM economic sector. The beta coefficients are used to enable and module the equations. So, if one would like to enable or disable an equation, he can just modify the parameters.


## Inputs
The **Regional Economic Model** needs a list of exogenous inputs:
- `BaseJobs` (The number of jobs per economic sector at base year, on the whole study area)
- `betaCoeff` (The coefficients for the beta parameter [`TrendsPar`] in the model equations)
- `MacroEc` (The macro economic trends for the modelled years)
- `MicroEc` (The micro economic trends for the modelled years)
- `TotPopByYear` (Population on the whole area. This is an output of the Demographic ([SPENCER](https://github.com/MobyX-HARMONY/HARMONY-Platform-Documentation/wiki/%5BWP4%5D-Demographic-Forecasting-Model-(SPENSER)-Documentation) or [LITE](https://github.com/MobyX-HARMONY/HARMONY-Platform-Documentation/wiki/%5BWP4%5D-Demographic-Forecasting-Model-(lite)-Documentation)) model)
- `TechCoeff` (Inter-sector interaction coefficient)
- `TrendsCnst` (Constant factor in the equations for each economic sector)
- `TrendsPar` (Multiplicative factor in the equations for each economic sector)
- `zoneDistribution` (Share of the total jobs in the sub-zones)
- `Income` (Income of the whole area at base year)
- `YearlyJobsGroundTruth` ([Only for calibration] The validation data used to calibrate the model)

A set of sample inputs is available [here](https://github.com/MobyX-HARMONY/HARMONY-Platform-Documentation/tree/main/dummy_files/rem/inputs).

The economic sectors can be described both with a list of indexes or with labels. For convenience, in the code only the indexes are used. Here the mapping between indexes and labels is reported:

Economic Sector (EcSec) | Code
--- | --- 
Agriculture | 1
Heavy industry | 2
Low tech industry | 3
High tech industry | 4
Activity services | 5
Utilities | 6
Construction | 7
Retail | 8
Education | 9
Wholesale | 10
Transport and logistics | 11
Hotel | 12
Restaurant | 13
Communication | 14
Information technology | 15
Finance and law | 16
Real estate | 17
Engineering and architecture | 18
Scientific services | 19
Tourism | 20
Public sector | 21
Health | 22
Culture and leisure | 23
Household services | 24

The same mapping concept is implemented for the macro and micro-economic and trends:

MacroEc Trend | Code
--- | ---
National GDP | 1
Public investments | 2
Tourism | 3
Population | 4
Residential cost | 5
Base income | 6
Trcost | 7
E-commerce | 8

MicroEC Trend | Code
--- | ---
Share of housing costs in relation to income | 1
Share of transportation costs in income | 2
Delta | 3

Where `Delta` is a parameter (between 0 and 1) that takes into account the fact that a change in area prices is not fully transmitted to housing costs.

## Outputs
The **Regional Economy Model** is designed to compute the jobs in a specific time range, and for a pre-defined set of zones. Thus, the main output is the comma separated file `YearlyJobs`. Here, the number of jobs is reported per each economic sector and per each modelled year. For a more comfortable analysis, in the last row is directly reported the total amount of jobs, per each year. The same file is saved also in `xlsx` format.
The user can also set a list of years to export as single files. This way, one can obtain a file like the previously described, but with only the column of the year specified.

Due to the **REM** works with the zone distribution, a second file (`YearlyJobsZones`) is produced. Here each value of the matrix represents the number of jobs for the economic sector, the zone and the modelled year.
A third elaboration of the jobs computed is the `yearlyJobsZoneAggregated`: here the jobs are presented by zone and year, without the economic sector segmentation.

Finally, the regional income is saved in `csv` format, too. In the model, this variable is actually computed and used for other equations, but the value could be interesting for regional analysis.

A set of sample outputs is available [here](https://github.com/MobyX-HARMONY/HARMONY-Platform-Documentation/tree/main/dummy_files/rem/outputs). 

## Requirements/dependencies
All the python packages required to run the **DFM lite** are listed in the `requirements.txt` file. The list contains both the names of the packages, and the version used.
