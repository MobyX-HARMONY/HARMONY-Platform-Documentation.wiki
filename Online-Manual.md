This is the Online Manual of the HARMONY Modeling Suite (**MS** for short). It explains what the main concepts of the platform are and how an end user can use the platform. It also includes an Appendix that describes (i) how the platform can be extended with new components and (ii) how one can install the platform and create new users (useful for the maintainers of the platform).

# 1. Terminology and Overview 

The MS targets two end users - Transport Modelers (**Modelers** for short) and Transport Planners (**Planners** for short). It also assumes two supporting roles, that of Component Developers (**Developers** for short) and of platform **Maintainers**.  

There are five important concepts in the MS: 

1. **Modeling Components**
1. **Modeling Templates**
1. **Projects** 
1. **Scenarios**
1. **Dashboard**

The building blocks of the **HARMONY MS** are the **Modelling Components**, i.e. the stand-alone models created by the **Developers**. Selecting one modelling component or combining two or more, the **modellers** can create a **Template** i.e., a modelling application composed by one or more stand-alone models. Once the template is created, a specific **Project** can be defined by uploading the required input files. In this phase, also the **Planner** can use the HARMONY MS to create **projects** and **scenarios**. By default, the first set of input files is used automatically by the platform to create the Default Scenario. Within the same project, it is possible to create different **Scenarios** uploading different input files or defining different parameters. Finally, it is possible to navigate among the project KPIs, to analyze the impacts and compare the results of two or more **scenarios** through the HARMONY MS **Dashboard**.

In the figure below, a graphical representation of the HARMONY MS structure is shown.

<p align="center">
<img src="https://user-images.githubusercontent.com/90897603/182825642-95c99fe9-a653-4cdb-95a6-59319a140ca2.png" alt="00C_mainFlow_new" width="700"/>
</p>
<p align = "center">
Fig.1 - HARMONY MS Structure
</p>

A more detailed definition of the above roles and main concepts is available in the [MS Glossary](https://github.com/MobyX-HARMONY/HARMONY-Platform-Documentation/wiki/Glossary).

# 2. Walkthrough of Main Functionalities 
 
A walkthrough of the main functionalities (and corresponding screens) of the MS is described in the sections below.
If you want to try out the examples, the mentioned files can be found [here](https://www.dropbox.com/sh/2rzhf3k5w4k3qbl/AACkATR1sHTtm0RRW21rKpE9a?dl=0).

The first step as an end user (Modeler or Planner) is to **login** to the platform (Fig. 2). For this, the user needs to navigate to the URL of the platform and use the user name and password provided to them by the platform maintainers. The User Type option needs to be "User" (preselected) and not "Admin".  

<p align="center">
<img src="https://raw.githubusercontent.com/MobyX-HARMONY/HARMONY-Platform-Documentation/main/figures/HMS-login-08-01-23.png" alt="Login" width="700"/>
</p>
<p align = "center">
Fig.2 - MS login page.
</p>

When a user successfully logs in to the platform, they see the MS home page (Fig. 3). This includes shortcuts to the four main screens of the MS: Modeling Components, Modeling Templates, Projects, Scenarios. They can be accessed by clicking on the corresponding name or small figure above the name. Clicking on the "Run Scenario" or "View Scenarios" button brings the user to the Scenarios page. 

<p align="center">
<img src="https://raw.githubusercontent.com/MobyX-HARMONY/HARMONY-Platform-Documentation/main/figures/HMS-home-08-01-23.png" alt="00_Homepage" width="700"/>
</p>
<p align = "center">
Fig.3 - MS home page.
</p>

For instance, if the user clicks on the "Modeling Components" in the home page, they are redirected to the corresponding page, which will look like the one of Fig. 4. Note that depending on the components that are so far created or uploaded, different components would appear in the list. However, each of the main screens (Modeling Components, Modeling Templates, Projects, Scenarios) has the following in common: 

1. The **logo** of the MS appears at the top left of the screen - [1] in Fig. 4.
1. The **active screen** is highlighted in blue background in the left side-menu - [2]. 
1. The **name** of the logged-in user appears at the bottom left - [3]. 
1. Links to the [MS **Glossary**](https://github.com/MobyX-HARMONY/HARMONY-Platform-Documentation/wiki/Glossary) and [MS **Online Manual**](https://github.com/MobyX-HARMONY/HARMONY-Platform-Documentation/wiki/Online-manual) (the current site) appear directly below the user name at the bottom left - [4]. 
1. **Copyright** information appears at the bottom of the screen - [5].
1. **Links** to the MS **About** page and its **Terms and Conditions** page appear at the bottom right, along with a **log out** button - [6]. Clicking on the log out button terminates the current user session and brings the user to the MS login screen. 

<p align="center">
<img src="https://raw.githubusercontent.com/MobyX-HARMONY/HARMONY-Platform-Documentation/main/figures/HMS-components-page-example-08-01-23-annotated.png" alt="Example of a Modeling Components page" width="700"/>
</p>
<p align = "center">
Fig. 4 - Example of a Modeling Components page.
</p>

The following sections A, B, C, D, and E explain in turn the main functionalities of the MS, which are:

<ol type="a">
  <li><a href="#A-Include-a-Modelling-Component-in-the-MS">Include modeling components</a> (done by Modelers)</li>
  <li><a href="#B-Build-a-Modelling-Template">Create modeling templates</a> (done by Modelers)</li>
  <li><a href="#C-Use-input-files-and-templates-to-create-a-Project">Create projects</a> (done by Modelers and Planners)</li>
  <li><a href="#D-Run-scenarios">Run scenarios</a> (done by Modelers and Planners)</li>
  <li><a href="#E-Compare-different-Scenarios-in-the-HARMONY-MS-Dashboard">View and compare scenario results</a> (done by Modelers and Planners using the MS Dashboard)</li>
</ol>

## A) Include a Modelling Component in the MS
A **Modelling Component** is a stand-alone model, developed exogenously with respect to the HARMONY MS and requiring a set of inputs in order to run and produce outputs indicators. To include a Modelling Component in the MS, one has to upload it and specify which are the inputs and which are the outputs files.

<p align="center">
<img src="https://user-images.githubusercontent.com/90897603/181219264-8fbcafc1-ad77-4a7a-9b58-cc8fea4ae30e.png" alt="01_components" width="700"/>
</p>
<p align = "center">
Fig.5 - Modelling Components Upload and Create options
</p>

There are two ways to do it:
- **Using a specification file.** The **HARMONY MS** is able to upload the Modelling Components specifications reading from a `json` file. The developers have already created the specification files for the models developed in the HARMONY project. Therefore, moving to the tab **_Components_** of the **HARMONY MS**, one can click on the button **_Upload Component_** and select the related `json` file. It is a common practice to name these files as `modelname_components.json`.

- **Manually specifying inputs and outputs files.** In the tab **_Components_**, one can choose to use the button **_Create Component_**. This button leads to the **_Create Component_** page, in which it is possible to add name, description and model ID of the Modelling Component that is under creation. The user also needs to specify the inputs and outputs files of the Modelling Component.

<p align="center">
<img src="https://user-images.githubusercontent.com/90897603/181220878-ba13684e-d70b-457d-9cef-5aa3594f3a68.png" alt="02_create_component" width="400"/>
</p>
<p align = "center">
Fig.6 - Fields to be filled in when creating the component
</p>

In both cases, in the **_Components_** tab, beside the component name, it is possible to view the component' description page by clicking on the button **_view_**. The aim of the component page is to show the component structure in terms of input and output, both as a list of files and in a schematic visual representation.

<p align="center">
<img src="https://user-images.githubusercontent.com/90897603/181221602-6cdafdba-1c42-4001-9997-69abd7853348.png" alt="03_visual repr" width="700"/>
</p>
<p align = "center">
Fig.7 - Visual representation of a Modelling Component (Inputs highlighted in red, Outputs highlighted in green)
</p>

## B) Build a Modelling Template

<p align="center">
<img src="https://user-images.githubusercontent.com/90897603/182787505-766c2b0f-126e-4d3f-ba98-8063131aa463.png" alt="04B_template_scheme" width="700"/>
</p>
<p align = "center">
Fig.8 - Template created as combination of one or more Modelling Components
</p>

Once one or more Modelling Components are available in the MS, it is possible to combine them to create a **Modelling Template**. In case of a single component, the template is simply replicating its structure. Otherwise, the aim of this process is to specify the linkages between two or more modelling components, e.g. the _Demographic Forecasting Model_ feeding the _Regional Economy Model_ with the variable `Total Population by Year` which is calculated in a specific output file and read in a specific input file.

<p align="center">
<img src="https://user-images.githubusercontent.com/90897603/181222928-2c512879-c3c6-4a1e-9b40-683a0f54c538.png" alt="04_templates" width="700"/>
</p>
<p align = "center">
Fig.9 - Templates Upload and Create options
</p>

There are two ways to do it:
- **Using a specification file.** The **HARMONY MS** is able to upload  the **Template** specifications reading from a `json` file. The developers have already created the specification files for a list of templates implemented in the HARMONY project, in order to avoid errors and to speed up the procedure. Thus, moving to the tab **_Templates_** and clicking on the button **_Upload Template_**, one can select the `json`  file of the related template and upload it in the **HARMONY MS**.  

- **Manually specifying the structure of the template.** By clicking on the button **_Create Template_**, one can manually add the Modelling Component(s) to use, and specify the linkages between each other through the input and output variables (and files). First of all, it is required to specify the name of the **Template**, the description and the Template ID. Then, one can specify the Modelling Component(s) to be included in the Template: it could be a single Modelling Component or two or more. This is defined by specifying the number of tasks and using the `add(+)` button to include the related Modelling components. As an example, if we consider a **Template** with the DFM (Demographic Forecasting Model) that feeds the REM (Regional Economy Model), the following steps are needed: 
    - click on the `add(+)` button to specify the order of the Modelling components: i.e., Task 1 is the DFM model (by selecting from the menu) and the next step is represented by Task (Modelling component) 2. 
    - click again on the `add(+)` button, to specify that Task 2 is the REM model (by selecting from the menu)
    - within the same window, add a **_generated input_**, by clicking on the button `add(+)` beside the label _generated input_
        - to specify which is the feeder Modelling Component, i.e. the generator task (task 1, which is the DFM in this example) from the menu
        - to specify the name of the output variable of the first modelling component (`PopYearTot`)
        - to specify the name of the input variable (receiving input) for the current modelling component, which is the `Total Population by Year` in this example (as defined in the REM)
        - to specify that the DFM is the feeder model. 

<p align="center">
<img src="https://user-images.githubusercontent.com/90897603/181224402-db9b8c1f-e722-47a6-899c-4d18193f606a.png" alt="05_create_template" width="700"/>
</p>
<p align = "center">
Fig.10 - Creating a Template using the "Create Template function"
</p>

<p align="center">
<img src="https://user-images.githubusercontent.com/90897603/181224640-f7b6e1ea-37e4-4dbd-9a18-47c83fb5a851.png" alt="06_create_template_generated_inputs" width="700"/>
</p>
<p align = "center">
Fig.11 - Adding Generated Inputs to a Modelling Component fed by another one
</p>

In both cases, in the **_Templates_** tab, beside the template name, it is possible to click on **_view_** to check the template structure, i.e., the Modelling components included, with their inputs, outputs and linkages, and see the visual representation of the Template. With respect to the latest, in addition to the visual representation of the single modelling component, also the linkages between the models used for the Template are represented with purple arrow(s).

<p align="center">
<img src="https://user-images.githubusercontent.com/90897603/181225094-4e250bb3-7b02-4673-8e7d-1dfe4c177c69.png" alt="07_visual_repr_template" width="700"/>
</p>
<p align = "center">
Fig.12 - Visual representation of a Template, with the Modelling Components and their linkages
</p>


## C) Use input files and templates to create a Project

<p align="center">
<img src="https://user-images.githubusercontent.com/90897603/181226094-8310ffb3-f8f2-4334-8f87-321cf6f19414.png" alt="08_projects" width="700"/>
</p>
<p align = "center">
Fig.13 - Select a Template to create a Project with it
</p>

Once the modelling **template** has been created, it can be used to upload the input files representing the metropolitan area of interest and initialize the related **Project**. By uploading input files related to a specific context, the Modelling Components and the Templates are applied to the case studies within the **Project**. With this step, not only developers and modellers can use the HARMONY MS, but also planners can play with it. 

<p align="center">
<img src="https://user-images.githubusercontent.com/90897603/182788316-c004879a-bc51-4108-b8c1-fb04f4de55a1.png" alt="08B_project_sheme" width="700"/>
</p>
<p align = "center">
Fig.14 - From a Template, different Projects can be created
</p>

To create a Project, one can navigate to the **_Projects_** tab, choose the Template to use, and click on **_Create Project_**.  In the _Create Project_ tab, it is possible to move from a modelling component to another one, uploading the required input files. 
The inputs needed are listed under the label _File key and description_: if an input is generated by another modelling component, it is excluded from the list on the right, and included in the list of the _Generated Inputs_.

<p align="center">
<img src="https://user-images.githubusercontent.com/90897603/181227066-6d3f78bf-c505-4d75-9047-ecbe995e3c2a.png" alt="09_create_project" width="700"/>
</p>
<p align = "center">
Fig.15 - Creating a Project
</p>

The **HARMONY MS** is able to automatically recognize the input files, if the names are matching those described in the component specifications. Otherwise, one can simply click on the input file not recognized, and select manually the corresponding input file of the modelling component in the related folder. 
Once all the input files of all the modelling components of the template are correctly uploaded, one can click on **_Create_** button, and come back to the Project tab. For each project, a default scenario is automatically generated.

<p align="center">
<img src="https://user-images.githubusercontent.com/90897603/181227081-66bea783-a8e0-44dc-b773-95f7adb3a2ea.png" alt="10_uploading_files" width="400"/>
</p>
<p align = "center">
Fig.16 - Uploading files when creating the Projects. 
</p>


> ### TIP: the _clone_ functionality
>
> Since the procedure described above it is time-consuming in case of many input files, it is possible to re-use some steps of the work already done. 
>
> For example, if one would like to create a template slightly different from another one already existing in the HARMONY MS, it is possible to navigate the tab **_Templates_**, choose the template to clone and click on **_Clone_**. This will lead to another template creation page, with all the features of the previous template, but editable. 
>
> In the same way, it is possible to create different projects, cloning an already existing project, and changing only a few input files.

## D) Run scenarios

### i) Run the default scenario
Moving to the tab **_Scenarios_** of the HARMONY MS, the _default scenario_ automatically generated with the creation of the Project is available. Here, by clicking on `Start`, the HARMONY MS will run the modelling project with the features and input files already specified for the related context. A percentage diagram is real-time updated, to show the progress of the model run. Once 100% is reached, it is possible to click on **_View_** and access to the **HARMONY MS Dashboard** to explore the results (See [Section vi](https://github.com/MobyX-HARMONY/HARMONY-Platform-Documentation/wiki/Online-manual#vi-compare-different-scenarios-in-the-harmony-ms-dashboard)).

<p align="center">
<img src="https://user-images.githubusercontent.com/90897603/190126545-e353d9fa-e54c-42de-8993-2f464e27dfac.png" alt="11_scenarios" width="700"/>
</p>
<p align = "center">
Fig.17 - Scenarios created and run for the Project specified in the top right corner. On the right the options for each scenario.
</p>

### ii) Create different Scenarios
One of the main goals of the HARMONY MS is to compare different scenarios, through an easy and customizable dashboard. Thus, with the same Modelling Components, Template and Project, one can simulate different scenarios by navigating to the **_Project_** tab and clicking on the **_Add Scenario_** button. Following the same procedure described above for uploading the input files, an additional scenario will be created and made visible in the **_Scenarios_** tab. By clicking on `Start`, it is possible to run the scenario in the HARMONY MS and check the progress until 100% is reached.

<p align="center">
<img src="https://user-images.githubusercontent.com/90897603/182788823-2069f892-cf5e-4c62-96f9-b8f2e5f8a0d5.png" alt="11B_scenarios_scheme" width="700"/>
</p>
<p align = "center">
Fig.18 - Different Scenarios can be created for the same Project.
</p>

## E) Compare different Scenarios in the HARMONY MS Dashboard

Once at least a Scenario has been run, it is possible to click on **_Results_** and open the **HARMONY MS Dashboard**. Here, on the left on top the Project to which the scenario belongs is specified. Below, the list of all scenarios belonging to this project (created and run), is shown. 
By clicking on a scenario, it is possible to visualize its results, through the selected project KPIs.
The list of KPIs is available from a menu at the top of the page: it is possibile to add a KPI to the dashboard by choosing it and clicking on the button `ADD KPI`.

<p align="center">
<img src="https://user-images.githubusercontent.com/104624274/182834760-1dc7a889-3059-41a6-9044-ab9079ab506e.png" alt="configuration" width="700"/>
</p>
<p align = "center">
Fig.19 - Selecting a KPI in the HARMONY MS Dashboard.
</p>

Once a KPI is added, using the buttons at the bottom of the KPI (Fig. 20), it is possible to (going through the buttons from left to right):
1. delete it.
1. enlarge it (its width is set to the width of the dashboard - see Fig. 21).
1. shrink it (its width is set to one third of the width of the dashboard, so that three small sized KPIs can be shown next to each other - see Fig. 20).
1. download its data (in CSV format).
1. select it (for a batch action - so far deletion is supported).

Several KPIs can be deleted by first selecting them and then clicking on the red `DELETE` button (next to the `ADD KPI` button at the top).


<p align="center">
<img src="https://raw.githubusercontent.com/MobyX-HARMONY/HARMONY-Platform-Documentation/main/figures/kpis.png" alt="KPIs" width="700"/>
</p>
<p align = "center">
Fig.20 - Three KPIs in a row of the dashboard.
</p>

<p align="center">
<img src="https://raw.githubusercontent.com/MobyX-HARMONY/HARMONY-Platform-Documentation/main/figures/kpis-enlarged.png" alt="KPIs enlarged" width="700"/>
</p>
<p align = "center">
Fig.21 - KPI 1 is enlarged (compare to Fig. 20).
</p>


In addition, the following functionality is available by clicking at the `Configuration` button at the top:
- by expanding the _Configuration_ menu, it is possible to see the visual representation of the **Template**, with all the inputs, outputs, and linkages (in case of more than one modelling component). 
- by clicking on each input / output, it is possible to see how it is structured, or directly download it. To do it, one should  click on the symbol to `download` or `view` it. 

<p align="center">
<img src="https://user-images.githubusercontent.com/90897603/182828505-087b0ca9-3496-40ab-8306-7c55a7b00ec8.png" alt="configuration" width="700"/>
</p>
<p align = "center">
Fig.22 - View or download input and output files in the HARMONY MS Dashboard.
</p>

When more than one scenario is simulated, it is possible to compare them through the **HARMONY MS Dashboard**.
By clicking on the name of the Project on the left side, on top of the page it is possible to choose:
- from the first menu the _Scenarios_ to be compared, 
- from the second menu the _KPI_ to be used for comparison, clicking on the button `ADD KPI` as explained above.

<p align="center">
<img src="https://user-images.githubusercontent.com/90897603/181229554-e0652bcc-5020-4cb5-80ba-9c43eabbdad7.png" alt="12_Dash_comparison" width="700"/>
</p>
<p align = "center">
Fig.23 - Comparing a KPI for different scenarios in the HARMONY MS Dashboard.
</p>

# 3. Extending the MS 

The MS can be extended by developing and integrating new modeling components. 
Such components can be written in any programming language as long as they communicate via Kafka and are deployed using Docker. 
The integration of a modelling component to the HMS is rather complex process in which both Component Developers and MS Maintainers are involved. We describe each role’s tasks in turn.

## A) Tasks of Component Developer

The first task of the Component Developer is to provide the specification of the modelling component. This comprises:
1. The name of the component.
2. A short description of its functionality.
3. Its ID used to uniquely identify the component in the code of the platform.
4. A description of its inputs – the parameters that need to be set so that the modelling component can be executed.
5. A description of its outputs – the files that are generated once a component is executed. 

The above are provided in a single, JSON-formatted file, called “component specification”. An example of such file can be found [here](https://github.com/MobyX-HARMONY/HARMONY-Platform-Documentation/blob/main/demo_component.json).
 
When preparing such a specification, one needs to consider the following: 
- The `name` of the component (line 2) is the name that will be shown in the user interface of the platform (e.g., in the overview of components of the “Modelling Components” page)
- The `description` of the component (line 3) is the description that will be shown in the user interface of the platform (e.g., in the overview of components of the “Modelling Components” page)
- The `modelId` of the component (line 4) is the ID of this modelling component. This is not shown at the user interface of the platform but is important for uniquely identifying components and Kafka topics as will be described later.
- The specification of each input and output needs to include the keys `fieldType`, `key`, `label`, and `description`.
- The `label` is the name of the parameter what will be shown in the user interface of the MS.
- The `description` will be shown in the user interface of the MS as well (currently this is shown when a user puts the mouse over the name of a parameter in the “Create Project” and “Create Scenario” pages).
- The `key` is used for uniquely identifying the parameter in the code of the platform.
- The `fieldType` **of an input** can be `textbox`, `dropdown`, or `file`. `Textbox` corresponds to an input that is a value (a string or a number), `dropdown` corresponds to a choice between predefined options, and `file` corresponds to a file that needs to be provided as input.
  - In case of `textbox`, then
    - a `scalarType` needs to be specified which can be `string`, `int` or `float`.
    - a `value` needs to be specified which will be shown in the user interface of the MS as the default value for this parameter.
  - In case of `dropdown`, then 
    - a dictionary with name `options` needs to be specified, to provide the options to choose from. Each option is specified by a key (what is shown in the user interface of the MS) and value (the representation of the option in the code of the platform).
    - a `value` needs to be specified which will determine the default (initial) option when this dropdown is shown in the user interface.
  - In case of `file`, no additional information needs to be provided. 
- The `fieldType` **of an output** can only be `file`. 
- The values of all keys need to follow the mixedCase naming style: initial lowercase character, capital initial letter for any other word.

> Note: Such a JSON-formatted specification file can be uploaded directly by the user interface of the MS to create a new modelling component that modelers can use to create Modelling Templates.

The next step of the Component Developer is to provide the source code of the modelling component. Within HARMONY, a private Github repository has been used to collect the source code of the different modelling components from the different HARMONY partners. A partner contributing a modelling component needs to create a new branch off the master branch of the repository, commit and push their code there, and notify the HMS maintainers, i.e., the team from MOBY responsible for the development and maintenance of the platform during the project. The source code of a modelling component needs to satisfy two important requirements: 

1. Wherever the code reads an input file or write to an output file, the file paths are read by the runtime structure (e.g., in Python, this is a dictionary). This is a prerequisite for the following integration steps, where MS maintainers modify the source code so that this runtime structure is updated with the paths to the input and output files managed by the platform (and communicated to the modeling component via Kafka messages, as explained later). 
2. All the dependencies (e.g., external libraries, modules) need to be resolved at runtime, so that the MS maintainers can successfully run the code. The way the code is run, as well as any steps to be done before running the code (e.g., downloading libraries, setting up local environment), need to be documented in a file called README.md that is shipped with the code. **The preferred way of packaging the code so that the dependencies can always be resolved is for Component Developers to provide a Docker container image**.

> Note: An MS modelling component can be written in any programming language. However, most of the modelling components (more than 90%) are written in Python. To simplify and speedup the development in such a case, we have provided a template project in a private Github repository that a Component Developer can use as a starting point for structuring their components. 

## B) Tasks of MS Maintainer

Given a new modelling component that needs to be integrated to the platform, the MS Maintainer (a role that during the HARMONY project is undertaken by Moby) has the following tasks:
1. Create the specification of the Kafka messages that will be exchanged between the platform and the modelling component.
2. Ensure that the code of the modelling component (i) can receive the relevant Kafka messages, (ii) is packaged as a Docker container.
3. Copy the code of the modelling components to the code base of the MS.
4. Perform the necessary changes in the code base of the MS for the integration to be successful.

The **first task** of the MS Maintainer is to create the specification of the Kafka messages that will be exchanged between the platform and the modelling component. The communication between the workflow engine of the platform backend and each modelling component is done via **Kafka**. Two types of messages exist in this interaction:

1. `start` messages that are sent by the workflow to the modelling components. Once a modelling component receives such a message, it must start its execution. These messages are sent to a Kafka topic named after the ID of the modelling component (to which the code of the component subscribes to). 
2. `progress_and_output` messages that are sent by the modelling components to the workflow. These contain a number representing the completion percentage of the execution of the component and, optionally, a dictionary of generated outputs. When a message with completion percentage of 100 is received by the workflow, the workflow assumes that the execution of that component is completed. These messages are sent to a Kafka topic with name `<component_id>` + `“_progress_output”`.

As an example, we can take the [start message specification for the TFS component](https://github.com/MobyX-HARMONY/harmony_interface/blob/main/harmony_interface/protos/tfs/start_tfs.proto). The specification is written in a language called **Protocol Buffers**. At runtime, the **Schema Registry** of the HMS checks whether the messages exchanged in a Kafka topic conform to its specification. If they do not (e.g., an input is missing, or an input is in the wrong format), then an error is thrown. This helps the troubleshooting in the platform since communication errors can be seen and resolved early.

Hence, the first task of the HMS Maintainer is effectively to map the JSON-based specification to the Protocol Buffers-based specification of start message for this component. In this mapping, it is important to note that: 
- The name of an input or output in the Protocol Buffers-based specification corresponds to the key of the corresponding input of output in the JSON-based specification. 
- Inputs with fieldType `textbox` and scalarType `string` are mapped to string inputs.
- Inputs with fieldType `textbox` and scalarType `int` are mapped to int32 inputs.
- Inputs with fieldType `textbox` and scalarType `float` are mapped to float inputs.
- Inputs with fieldType `dropdown` are mapped to `string` inputs.
- Inputs and outputs with fieldType `file` are mapped to `string` inputs. 
> When it comes to a file input or output, only its path is sent over Kafka (as a string), not the actual file. This is an important decision taken in MS: files are not sent “over the wire” from the platform backend to the modelling components or vice versa. Instead, both the platform backend and all the modelling components have access to a common file system (which is implemented as a Docker Volume in the current version of the platform) and are able to write to it and read from it. This decision reduces the amount of data that need to be communicated between components – since it is much easier and faster to send the path of a file than the actual file (that can be of several MBs). On the downside, this decision means that the modelling components and the platform backend need to be either be deployed on the same machine (our current setup on AWS) or have access to the same network drive.

We note also here that the specification of `progress_and_output` messages is shared among all modelling components – hence no action is needed on this end by the HMS Maintainers. Such specification can be found [here](https://github.com/MobyX-HARMONY/harmony_interface/blob/main/harmony_interface/protos/common/progress_outputs.proto).

Such a message can contain one or more (`repeated` keyword) generated outputs. An output is comprised by a `key` (which needs to match one of the keys of the outputs in the start message) and a `value`, which is the path to the file that was generated by the modelling component. 

Once the Protocol Buffer specification of the start message of the modelling components is created, the MS Maintainer needs to add it under the protos folder of a publicly available Github project called [harmony-interface](https://github.com/MobyX-HARMONY/harmony_interface). The next time the platform will be built, it will then include the newly created specification. 

The **second task** of the HMS Maintainer is to ensure that the code of the modelling component:
1. Can receive `start` Kafka messages and send `progress_and_output` Kafka messages. The code needs to be adapted to start the execution of the modelling component upon receiving a start message, and to send several `progress_and_output` messages at different points in its execution. This step is specialized and clearly depends on the implementation language used for the development of the modelling component. We have documented the necessary steps in full detail for the most common case – that of Python – in a [separate Wiki page focusing on the Integration process](https://github.com/MobyX-HARMONY/HARMONY-Platform-Documentation/wiki/Integration%20Process).
2. Is packaged as a Docker container. This might already be the case for certain provided components in which case no further action is needed. If a modelling component will not be run as a Docker container (contrary to this preferred option), then the necessary setup scripts (depending on the operating system where the platform is deployed) need to be prepared.

The **next tasks** of the HMS Maintainer are summarized below: 

1. Update `docker-compose.yml` to add a new service with the name of the new component. This is only needed in the (preferred) case where the modelling component is packaged as a Docker container. Docker-compose is a utility used by the platform to handle the lifecycle of all the Docker containers in the platform, i.e., to start and stop their execution. When a docker container of a modelling component starts, it should simply wait for `start` messages in its Kafka topic. 
2. Make the following changes to the source code of the `harmony-interface` project so that the new modelling component is correctly recognized by the platform, in particular:
    - Update the `check_for_start_messages` method in `kafka_message_receiver.py` to include the ProtobufDeserializer corresponding to the proto file of the new component.
    - Add a new method `send_start_X` in `kafka_message_sender.py` where X is the ID of the new modelling component. 
3. Make two following changes to the source code of the platform’s backend: 
    - In file `manager/scenario_runner.py`:
      - Add a new `KafkaMessageSender` for this component at the beginning of the file.
      - Update the method `start_scenario` to be able to start the component when requested by the users in the platform’s user interface. 
    - In file `manager/kafka_admin.py`, add the new topic name to the list of topics that are created upon startup of the server.
4. Build the server without cache (to reload the interfaces). This can be done, e.g., by issuing
`sudo docker build --no-cache server`

> As already mentioned, this integration process is also described in [this separate Wiki page](https://github.com/MobyX-HARMONY/HARMONY-Platform-Documentation/wiki/Integration%20Process). 

# 4. Installation and initial configuration of the MS

## A) System requirements
Make sure following software/tools are installed in the target machine:
1. Python 3.6
2. Docker-compose
3. Kafka-Zookeeper
4. Mongodb
5. Makefile
6. Node (version 12), npm, nvm

## B) Installation

1. Please clone the Harmony platform from the following Link:
https://github.com/MobyX-HARMONY/HARMONY-Platform.git
1. To use the platform please open the terminal, go to `HARMONY-Platform/src`
1. To start the platform issue: `make build` and then `make start`
1. To stop the platform issue `make down`
1. To see the logs, please open the browser, go to the following link `http://localhost/9999` and you should be able see all the containers and logs.

## C) Running the server
  	
To run the server, please make sure you have the correct credential file in json format. Open the terminal and please go inside server directory (`cd HARMONY-Platform/src/server`). 
	
Put the `credentials.json` file inside the server directory. Server will read this file,load the required configuration and should run properly.

## D) Running the Database

Since the MS database is password protected, it requires creating a database user upfront to run it properly. To run the database properly, please make sure you have the following file and put them inside the directory `HARMONY-Platform/src`. The files are:		
1. `mongo-init.sh`
2. `Init_harmony_mongodb.js`

Inside the `src` directory please run the command `./mongo-init.sh`. This should run our database properly.

## E) Running the client app

To run the client app please go inside the client app directory and run the following commands
```
			cd HARMONY-Platform/src/client-app
			npm install
			ng serve
```

Please, open the browser and go to the link `http://localhost:4200/login`. If everything goes alright, the below screen should  appear and that ensures the app successfully installed.

## F) Creating first user

The platform allows us to create a user to use the platform. In order to create a user, please log in as Admin. The login credentials can be found  inside the `credentials.json` file.  

A successful login as Admin will represent the following screen. Click the add user button which will show a user registration pop. Please fill up relevant information to create the user.

<p align="center">
<img src="https://raw.githubusercontent.com/MobyX-HARMONY/HARMONY-Platform-Documentation/main/figures/create-user.png" alt="Create user" width="700"/>
</p>
<p align = "center">
Fig.24 - Creating a new user.
</p>


<!--

Manual Outline (FYI- for a more clear overview please take a look at the pdf document on sharepoint: https://bit.ly/MSmanual)
------------------------------------------------------------------------------------

# X. Installation and configuration

## a) Technical requirements for installation of the platform (e.g., How to install the software)

## b) Creating users and access rights (once you install it you create users – admin)  

## c) How to access the platform as a non admin user 

## d) Data base configuration (e.g., explain how to connect the platform with the database of the platform. To do so one or two places need to be changed in the platform) 

# X. FAQs and troubleshooting – **Everyone + Konstantinos** 
   (e.g., Any extra questions/troubleshooting that is not covered above.  
   Once we have all the above, everybody should go through the manual, and modelers who have demo accounts (platform MS) to see if anything is missing 
   from the manual.  
   Responsible for adding the input – Konstantinos.   
   All of us can add some questions and answer them). 

# X. More on the Dashboard 
The Dashboard main screen can be split into three different sections of functions. On the top of the screen, Section 1 presents the name of the scenario for which results are presented and a short description of the scenario. It also indicates via a point icon whether the scenario is complete or still running. 
<img width="444" alt="Picture 1" src="https://user-images.githubusercontent.com/17545428/187221081-5a8ce52e-6f1d-41ac-9159-4d6cefc51fb8.png">
![image](https://user-images.githubusercontent.com/17545428/187221179-913e2b26-a6e2-471d-acbc-51ee784190f6.png)
By clicking on the configuration button the user can see an interactive graph with the components and data sources utilized to run the scenario, as shown in Figure 3
By clicking on the left-hand Section 2, the user may navigate through the different scenarios and view individual results. When clicking on the project page button the user is navigated to a page where they can customize the available scenarios to be shown in the dashboard and allocate specific KPIs for each scenario. 
Section 3 contains the results of the scenario run, in the form of the pre-mapped KPIs, presented with different visualization modules. The user can interact with the KPIs in a various of intuitive ways:
a)  Increase and decrease the size of a KPI  
 
<img width="496" alt="image" src="https://user-images.githubusercontent.com/17545428/187221597-569106d8-6cd4-4371-8b59-d1bc4a329b59.png">
<img width="496" alt="image" src="https://user-images.githubusercontent.com/17545428/187221638-e1d151c9-f6a4-4dc7-8e21-04a535146792.png">

Figure 5 Changing the size of a KPI
b)  Delete the KPI, using the delete button
c)  Download the KPI using the download button
d)  Select multiple KPIs to perform comparative analyses
e)  Drag and drop a KPI to change their order in the sequence  
<img width="496" alt="image" src="https://user-images.githubusercontent.com/17545428/187221666-a82ee72f-60b2-4157-bad1-f6a6f5632995.png">f)  Add a KPI from an existing list of specified KPIs using the add KPI ribbon
The user role of the planner may perform their comparative analyses by accessing the Project Page, inserting the two (or more) scenarios that they would like to compare and choose the KPIs for which the comparison will happen.
 
<img width="496" alt="image" src="https://user-images.githubusercontent.com/17545428/187221703-cb4ce2d5-418c-4dfd-af98-a5d37a04b128.png">

It should be mentioned that the MS Dashboard has incorporated the dash-leaflet component in order to support the agile and interactive use of maps to visualize respective KPIs.

<img width="496" alt="image" src="https://user-images.githubusercontent.com/17545428/187221777-064899e1-31af-4278-8670-ab54194ff1d9.png">

-->