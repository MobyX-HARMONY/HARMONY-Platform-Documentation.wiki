This is a list of terms that are used in the HARMONY Modeling Suite (HMS). 

### User roles
* __Developer__: Responsible for developing Components. 
* __Modeler__: Responsible for creating Project Templates. 
* __Planner__: Responsible for creating Projects and running Experiments. 

### Concepts
* __Component__: Represents the basic executable unit of the platform. It can be a simulator (e.g. Aimsun Next) or any software that performs a transportation-related function (e.g. Land Use/Transport Interaction model). Each component belongs to a transport simulation level (strategic, tactical, operational) and has a well-defined set of input and output parameters.
* __Project Template__: Contains one or more components that should be run in a sequence, a set of KPIs (which should be calculated based on the outputs of the components), and a visualization template that prescribes which outputs and KPIs will be visualized in the HMS dashboard.
* __Project__: Created via choosing and instantiating a Project Template from the ones available at the HMS. To do so, the Planner needs to provide a value (e.g. a number, a file, etc.) for each of the input parameters of the selected Project Template. It contains a single _Default Experiment_ and arbitrary many _Alternative Experiments_.
* __Experiment__: Represents the basic unit of analysis of the platform. It corresponds to a single run of all the components that are specified in the Project Template for its hosting Project. We distinguish between: 
  * __Default Experiment__: This is generated automatically when a project is created. By running it, the Planner can obtain a baseline over the project. Each Project has a single Default Experiment. 
  * __Alternative Experiment__: It is specified by changing one or more of the values used in the input parameters of the Default Experiment. By running it, the Planner can obtain results that can be compared to other experiments in the same project (including the Default Experiment). Each Project has zero or more Alternative Experiments. 

***

Here is a graphical overview of the complete flow in the HMS: 
[[/images/HMS-flow.png| HMS flow]]