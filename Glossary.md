This is a list of terms that are used in the HARMONY Modeling Suite (HMS). 

### User roles

#### End User roles
* __Transport Modeler__: Responsible for creating Project Templates. 
* __Transport Planner__: Responsible for creating Projects and running Scenarios. 

#### Supporting roles
* __Component Developer__: Responsible for developing Modeling Components. 
* __Maintainer__: Responsible for further developing and testing platform functionalities. 

### Concepts
* __Modeling Component__: Represents the basic executable unit of the platform. It can be a simulator (e.g. Aimsun Next) or any software that performs a transportation-related function (e.g. Land Use/Transport Interaction model). Each component belongs to a transport simulation level (strategic, tactical, operational) and has a well-defined set of input and output parameters.
* __Modeling Template__: Contains one or more components that should be run in a sequence, a set of KPIs (which should be calculated based on the outputs of the components), and a visualization template that prescribes which outputs and KPIs will be visualized in the HMS dashboard.
* __Project__: Created via choosing and instantiating a Project Template from the ones available at the HMS. To do so, the Planner needs to provide a value (e.g. a number, a file, etc.) for each of the input parameters of the selected Project Template. It contains a single _Default Scenario_ and arbitrary many _Alternative Scenarios_.
* __Scenario__: Represents the basic unit of analysis of the platform. It corresponds to a single run of all the components that are specified in the Project Template for its hosting Project. We distinguish between: 
  * __Default Scenario__: This is generated automatically when a project is created. By running it, the Planner can obtain a baseline over the project. Each Project has a single Default Scenario. 
  * __Alternative Scenario__: It is specified by changing one or more of the values used in the input parameters of the Default Scenario. By running it, the Planner can obtain results that can be compared to other Scenarios in the same project (including the Default Scenario). Each Project has zero or more Alternative Scenario. 

***

Here is a graphical overview of the complete flow in the HMS: 
[[/images/HMS-flow.png| HMS flow]]