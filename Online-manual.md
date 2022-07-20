Manual Outline (FYI- for a more clear overview please take a look at the pdf document on sharepoint: https://bit.ly/MSmanual)

# 1. Introduction **(ENIDE)** 

# 2. Installation and configuration ****(Ilias)****

## a) Technical requirements for installation of the platform (e.g., How to install the software)

## b) Creating users and access rights (once you install it you create users – admin)  

## c) How to access the platform as a non admin user 

## d) Data base configuration (e.g., explain how to connect the platform with the database of the platform. To do so one or two places need to be changed 
in the platform) 

# 3. User Functionalities (End-user) 
 
## a) End-to-end scenario – **Francesco**  
     (e.g., Guide the user from uploading a component specification to viewing results in Dashboard. Only for a specific project and its default 
      scenario.)
The building blocks of the **HARMONY MS** are the **Modelling Components**, i.e. the stand-alone models. Selecting one modelling component or combining two or more, it is possible to create a **Template** i.e., a modelling application composed by one or more stand-alone models. Once the template is created, a specific **Project** can be defined by uploading the required input files. By default, the first set of input files is used automatically by the platform to create the Default Scenario. Within the same project, it is possible to create different **Scenarios** uploading different input files or defining different parameters. Finally, it is possible to navigate among the project KPIs, to analyse the impacts and compare the results of two or more **scenarios** through the HARMONY **MS Dashboard**.

All the files used in this paragraph can be found [here](https://www.dropbox.com/home/HARMONY%20models/specifications).

### i) Create a Modelling Component
As mentioned above, a **Modelling Component** is a stand-alone model, thus it needs inputs and it produces outputs. To create the Modelling Components, one have to specify which are the inputs and which are the outputs.
There are two ways to do it:
- **Using a specification file.** The **HARMONY MS** is able to read all the Modelling Components specifications from a `json` file. The developers created the specification files for all the HARMONY models. Therefore, moving to the tab **_Components_** of the **HARMONY MS**, one can click on the button **_Upload Component_** and select the correct `json` file. It is a common practice to name this kind of files as `components.json`.

- **Manually specifying inputs and outputs.** Again in the tab **_Components_**, one can choose to use the button **_Create Component_**. This button leads to the **_Create Component_** page, in which it is possible to add name, description and model ID of the Modelling Component that is under creation. The user also needs to specify which are the inputs and which are the outputs of the Modelling Component.

In both cases, in the **_Components_** tab, beside the component name, it is possible to view the component page by clicking on the button **_view_**. The aim of the component page is to show the component structure, as a list of files and in a visual representation.

### ii) Build a Template
Once one or more Modelling Components have been created, it is possible to combine each other to create a **Template**. The aim of this phase is to specify the linkages between the models, e.g. the _Demographic Forecasting Model_ feeds the _Regional Economy Model_ with the `Total Population by Year`.
Again, there are two ways to do it:
- **Using a specification file.** Another `json` file can be used to describe the **Template** in the **HARMONY MS**. The developers created the specification files also for a list of templates, in order to avoid errors and to speed up the procedure. Thus, moving to the tab **_Templates_** and clicking on the button **_Upload Template_**, one can simply pick the correct file and upload it on the **HARMONY MS**. 

- **Manually specifying the linkages between the Modelling Components.** On the other hand, by clicking on the button **_Create Template_**, one can manually add the Modelling Components to use, and link each other through the inputs and outputs. It is required to specify a name of the **Template**, a description and a Template ID. Then, one can specify how many Modelling Components would like to use in the Template. The linkages are specified through the **_generated inputs_**. Therefore, if we consider the DFM (Demographic Forecasting Model) that feeds the REM (Regional Economy Model), when the REM is described, it is necessary to add a **_generated input_**, which is the `Total Population by Year`, and specify that the DFM is the feeder model. 

In both cases, in the **_Templates_** tab, beside the template name, it is possible to click on **_view_** to check which are the inputs, which are the outputs, and see the visual representation of the Template. Here, in addition to the visual representation of the single modelling components, it is showed the linkages among the models used for the Template.

### iii) Use input files and templates to create a Project
To create a Project, one can navigate to the **_Projects_** tab, choose which of his Templates use, and click on **_Create Project_**.  In the _Create Project_ tab, it is possible to move from a modelling components to another one, and to upload the input files. The **HARMONY MS** is able to automatically recognize the input files, if the names are those described in the component specifications. Otherwise, one can simply click on the input files that is not recognized, and select the corresponding input of the modelling component. 
Until now, only equations have been described. Instead, from now on - by uploading input files - the Modelling Components and the Templates will be applied to real case studies. Here not only developers and modelers can use the HARMONY MS, but also planners can work on it. Here the inputs needed are listed, and if an input is generated by another modelling component it is excluded from the list, and included in the list of the _Generated Inputs_.
Once all the input files of all the modelling components of the template are correctly uploaded, one can click on **_Create_** button, and come back to the Project tab.

> ### TIP: the _clone_ functionality
>
> Since the procedure described above it is time-consuming, it is possible to re-use some steps of the work already done. 
>
> For example, if one would like to create a template slightly different from another one that already exists on the HARMONY MS, he can just navigate the tab **_Templates_**, choose the template to clone and click on **_Clone_**. This will lead to another template creation page, with all the features of the previous template, but editable. 
>
> In the same way, it is possible to create different projects, cloning an already created project, and changing only a few input files.

### iv) Run the model 
Now, in the tab **_Scenarios_** of the HARMONY MS, it is possible to find the default scenario newly created. Here, by clicking on `Start`, the HARMONY MS will run the model with all the features and input files already specified. A percentage bar is real-time updated, to show the progress of the model run. Once the 100% is reached, it is possible to click on **_View_** and access to the **HARMONY MS Dashboard** (See [Section vi](https://github.com/MobyX-HARMONY/HARMONY-Platform-Documentation/wiki/Online-manual#vi-compare-different-scenarios-in-the-harmony-ms-dashboard)).

### v) Create different Scenarios
One of the main goals of the HARMONY MS is to compare different scenarios, through an easy and customizable dashboard. To do it, it is necessary to create different scenarios. Thus, with the same Modelling Components, Template and Project, one can navigate again to the **_Project_** tab and click on the **_Add Scenario_** button. The same procedure of input files upload in needed here, and it will produce an additional scenario, that is visible in the **_Scenarios_** tab. Again, it is possible to run the scenario in the HARMONY MS and check the progress of the run with the progress bar.

### vi) Compare different Scenarios in the HARMONY MS Dashboard
Once at least a Scenario has been run, it is possible to click on **_View_** and go to the **HARMONY MS Dashboard**. Here, on the left it is specified the project to which the scenario belongs. Below, there is the list of all the scenarios created and run, belonging to this project. 
By clicking on a scenario name, it is possible to analyse it, through the project KPIs. One can delete a KPI from the visualization or add a KPI choosing from the list at the top of the page.

In addition, other functionalities have been implemented:
- by clicking on _Configuration_, it is possible to see the visual representation of the Project, with all the inputs, outputs, and linkages. 
- here, it is possible to see how an input or an output is structured, or to directly download it. To do it, one should click on the input or output desired, and click on the symbol of the download or of the view. 
- by dragging and dropping a KPI already shown, it is possible to rearrange the visualization. 

The same things can be done with more than one scenario. If one clicks on the name of the Project, on the left side, a white page will be shown. Here, it is possible to choose which scenario compare, and with which KPI.

## b) Main screens - **Giannis** 
     (e.g., Go through the different capabilities of the interface. Show the different options and buttons and explain what can be done, screenshots or 
      video tutorial).  

### i) Home page 

### ii) View components 

### iii) Create component 

### iv) View templates 

### v) Create template 

### vi) View projects 

### vii) Create project 

### viii) View scenarios 

### ix) Create scenario 


## c) Dashboard - ****Giannis****
     D2.3 

# 4. Extending the MS - **Ilias** 

## a) Modifying an existing modelling component 

### i) Modifying the code - Pending (Ilias) 

### ii) Modifying the interface - Pending (Ilias) 

## b) Developing and integrating a new modelling component 
      https://github.com/MobyX-HARMONY/HARMONY-Platform-Documentation/wiki/Integration%20Process  

## c) Extending the dashboard KPIs - Pending (Ilias) 

# 5. FAQs and troubleshooting – **Everyone + Konstantinos** 
   (e.g., Any extra questions/troubleshooting that is not covered above.  
   Once we have all the above, everybody should go through the manual, and modelers who have demo accounts (platform MS) to see if anything is missing 
   from the manual.  
   Responsible for adding the input – Konstantinos.   
   All of us can add some questions and answer them). 