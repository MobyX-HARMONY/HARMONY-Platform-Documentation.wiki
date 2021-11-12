This is a list of terms that are used in the HARMONY Modeling Suite (HMS). 

### User roles

* **HMS Developer**: Responsible for developing HMS components. 
  * Each component belongs to a transport simulation level (strategic, tactical, operational) and has a well-defined set of input and output parameters. E.g. one component may run a microscopic simulation. 
* **HMS Modeler**: Responsible for creating project templates. 
  * A project template contains one or more components that should be run in a sequence, a set of KPIs (which should be calculated based on the outputs of the components), and a visualization template that prescribes which outputs and KPIs will be visualized in the HMS dashboard.
* **HMS Planner**: Responsible for creating projects and running experiments. 
  * A project is created via choosing and instantiating a project template. A project contain a single _default experiment_ and arbitrary many _alternative experiments_. 