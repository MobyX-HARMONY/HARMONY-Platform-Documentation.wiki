# Vehicle Stock, Energy and Emissions Models Documentation

## Introduction
The Vehicle Stock and Energy and Emissions Models simulate vehicle fleets and emissions from passenger cars, buses and PTWs for a given future year and set of vehicle movements, in the case that emissions information is not already available elsewhere in the HARMONY model suite. These models are postprocessing models, which take the final outputs of different HARMONY network and household choice models and use them to generate additional output metrics. Although the energy and emissions models are generalisable to multiple regions, data collection and testing has been carried out for Oxfordshire and Turin only.
These models start with regional base year (2019) vehicle fleet distributions by age, size and technology. For a given use case, the projected regional fleet composition for a given region in the modelled year is first assessed. This is a function of what vehicles enter the fleet, when vehicles leave the fleet, and how vehicles are used when they are in the fleet (for example, vehicle utilisation tends to decrease with age). Second, fuel use associated with those vehicles performing a given set of trips is assessed. Because the different network models in the HARMONY model suite produce vehicle flows at different levels of aggregation, different options are available for fuel use calculation. Where full drive cycle data is available, the open-source performance model FASTsim is used. Where more disaggregate movement data is available, typical per-vkm rates of energy use derived from more detailed FASTsim runs are applied. Finally, emissions (e.g. direct and fuel lifecycle CO2, NOx, PM, etc.) associated with those vehicles and operations are calculated and are output at an individual link level. 

### Interaction with other models of the HARMONY MS
The Vehicle Stock and Energy and Emissions Models are typically the final element in the model suite framework. As such, they do not provide information to other models but instead supply additional output metrics. They can take input data from two other models: 
- For future years, the HARMONY Mobility Tool Ownership model can be used to supply projections of changes in household vehicle ownership to the Vehicle Stock Model. At present, only projections of the total fleet size (e.g., total regional car fleet) are (optionally) used, with assumptions about changes in technology choice incorporated using user-specified scenarios; however, in future changes in technology choice may be directly incorporated. 
- Vehicle movements, either link-level flows including speed information or drive cycle-type data with second-by-second speed for individual vehicles, are a necessary requirement for the Energy and Emissions model to run. These data are supplied from different network models within the HARMONY toolsuite, presently VISUM (Turin; link-level flows) and AIMSUN (Oxfordshire; drive cycle data). Depending on what type of data is supplied, different methodologies are used to estimate fuel use. 

The methodology, assumptions and data underlying the Vehicle Stock and Energy and Emissions Models are described in HARMONY D7.5. Additional information on input data an assumptions is available in HARMONY D7.4. 

## How to run
The model can be run in standalone form by running the script main.py, although generally it is intended to be run as an integrated part of the HARMONY MS using the main MS interface. As with the other HARMONY MS models, the Vehicle Fleet, Energy and Emissions model reads a range of configuration parameters from the config file (config.py). When run in standalone form, these parameters can be changed by editing config.py. When run as part of the model suite relevant input parameters can be set from within the model suite interface. Input parameters include:
- ‘user_region’: the region for which the model is run (‘Turin’ or ‘Oxfordshire’).
- ‘y’: The model run year (e.g. ‘2030’).
- ‘fleet_input_assumption’: a user specified scenario for how fleet changes over time, used in the absence of detailed modelling from the Mobility Tool Ownership Model. Config.py includes a range of possible options for this parameter (e.g. ‘linear transition to 100% BEV purchases in 2030’).
- ‘LEZ_scenario’: (Turin only at present) where a Low Emissions Zone is modelled, this parameter gives a scenario for which vehicles are assumed to comply with LEZ restrictions (e.g. ‘EURO 6 or better’).
- ‘elec_intens_changerate’: an assumed percent per year decline in the carbon intensity of electricity generation (e.g. ‘2.0’). This is used in calculating fuel lifecycle emissions from PHEV and BEV vehicles. 
- ‘base_use_case_name’: A name for the use case being run. This is used to label output files (see below).
- ‘simple_mode’: For Oxfordshire, setting simple_mode to 1 uses a lower-fidelity model based on typical speed-fuel use relationships per vehicle type rather than the full FASTsim model to simulate fuel use. This is quicker to run.
     
If the model is not being run as part of the HARMONY MS, the location of input files generated by other MS components can also be specified directly. Examples of these types of inputs are given in the file config.py. 
For Turin, large network input files may cause the model to run slowly. In this case, better performance can be achieved by splitting input files into multiple segments, running each separately, and then concatenating the resulting output files. It is not possible to do this for Oxfordshire due to the different nature of the input data. However, shorter run times can be achieved by setting ‘simple_mode’ to 1.  In either case, for large input files, run times may still be in excess of an hour.    

## Expected output
Two output files are generated per model run and are written to the folder ‘outputs’. These are named based on the region, user-specified use case name and fleet assumption described above. For example, a model run for Turin with the use case name ‘USECASE’ and fleet assumption 1 would generate the following files:
- Fleet_Turin_USECASE1.csv: projected vehicle fleets in the model year by technology and size class (e.g. ‘small diesel car’), and the fraction of these vehicles meeting different EURO emissions standards.
- Emissions_Turin_USECASE1.csv: projected fuel use and emissions at a link level by broad vehicle type (e.g. tailpipe NOx from cars on a given road segment). For Turin, input data is provided for peak and off-peak hours and so output also is segregated by peak and non-peak hour. For Oxfordshire, outputs covering the whole simulation time period are produced. Utilisation-weighted fractions of movements per link by EURO standard are also included. 

## Code structure
Five code files are supplied. These are:
- Main.py: this reads in user config parameters from config.py and runs HARMONYFleetAndEmissions.py with these config parameters.
- Config.py: this contains config options as typically set by a user of the HARMONY MS through the MS interface.  
- HARMONYFleetAndEmissions.py: contains the main routine calculating fleet composition and emissions.
- HARMONYstockmodel_functions.py: contains supporting routines to read in and process data and make additional calculations. 
- FASTsim.py: An adapted version of the open-source FASTsim model to derive vehicle energy use from drive cycle data. 
The broad structure of HARMONYFleetAndEmissions.py, including the main subroutines called at each point, is shown below.
![Energy and emissions model code structure diagram](https://github.com/MobyX-HARMONY/HARMONY-Platform-Documentation/blob/a69ba99bc3f9a90cfd4278a0d4cc4f77c4509a30/dummy_files/eem/eem_code_structure.png)

## Extension points
There are three ways to modify the energy and emissions model:
- Via parameters in the config file (config.py). These parameters are described above. Using them, users can make simple changes to the assumptions used; for example, changing fleet_input_assumption to change to a different scenario about how new vehicle purchases change over time. 
- Via parameters in the regional parameters input file (e.g. inputs/Params_Turin.csv). This file includes assumptions by vehicle size and technology class for a given model region. This includes the rate at which new vehicle models are assumed to improve over time, the rate at which utilisation decreases with vehicle age, emissions factors by EURO standard, and parameters for vehicle retirement curves. These assumptions can be changed by editing this file.
- Via editing the code itself (typically in HARMONYstockmodel_functions.py). For example, to add a new scenario for how technology choice changes over time, you can edit the routine addNewFleet in HARMONYstockmodel_functions.py. To add a new scenario for LEZ compliance, you can edit the routine LEZ_compliance in HARMONYstockmodel_functions.py.


## Inputs
Example input files are also available on the HARMONY MS GitHub repository (branch ‘eem’, folder ‘inputs’).
- Sample base year vehicle stock input data ([Oxfordshire_stock_2019.csv](https://github.com/MobyX-HARMONY/HARMONY-Platform-Documentation/blob/a69ba99bc3f9a90cfd4278a0d4cc4f77c4509a30/dummy_files/eem/Oxfordshire_stock_2019.csv))
- Sample regional input parameter data ([Params_Oxfordshire.csv](https://github.com/MobyX-HARMONY/HARMONY-Platform-Documentation/blob/a69ba99bc3f9a90cfd4278a0d4cc4f77c4509a30/dummy_files/eem/Params_Oxfordshire.csv))
- Sample total fleet size projection input data  ([eem_sample_ratio_fleet_with_2019.csv](https://github.com/MobyX-HARMONY/HARMONY-Platform-Documentation/blob/a69ba99bc3f9a90cfd4278a0d4cc4f77c4509a30/dummy_files/eem/eem_sample_ratio_fleet_with_2019.csv))
- Sample input movement data for Turin ([FLOW_VOL_on_links_BASE_YEAR_sample.csv](https://github.com/MobyX-HARMONY/HARMONY-Platform-Documentation/blob/a69ba99bc3f9a90cfd4278a0d4cc4f77c4509a30/dummy_files/eem/FLOW_VOL_on_links_BASE_YEAR_sample.csv); format only, not full dataset)
- Sample movement lookup data for Oxfordshire ([MIVEHTRAJECTORY_format.csv](https://github.com/MobyX-HARMONY/HARMONY-Platform-Documentation/blob/a69ba99bc3f9a90cfd4278a0d4cc4f77c4509a30/dummy_files/eem/MIVEHTRAJECTORY_format.csv); format only, not full dataset)
- Sample movement data for Oxfordshire ([MIVEHDETAILEDTRAJECTORY_format.csv](https://github.com/MobyX-HARMONY/HARMONY-Platform-Documentation/blob/a69ba99bc3f9a90cfd4278a0d4cc4f77c4509a30/dummy_files/eem/MIVEHDETAILEDTRAJECTORY_format.csv); format only, not full dataset)

## Outputs
Example output files are also available on the HARMONY MS GitHub repository (branch ‘eem’, folder ‘outputs’).
- Sample fleet output data ([Fleet_Turin_testfuturefleetbase1.csv](https://github.com/MobyX-HARMONY/HARMONY-Platform-Documentation/blob/46a3af17aed4248c71de04e23ac22feddf0231bf/dummy_files/eem/Fleet_Turin_testfuturefleetbase1.csv))
- Sample emissions output data ([Emissions_Turin_usecase_sample_01_13.csv](https://github.com/MobyX-HARMONY/HARMONY-Platform-Documentation/blob/46a3af17aed4248c71de04e23ac22feddf0231bf/dummy_files/eem/Emissions_Turin_usecase_sample_01_13.csv); format only, not full dataset)

## Requirements/dependencies
Requirements consist of commonly-used python libraries only. These are listed in requirements.py.

