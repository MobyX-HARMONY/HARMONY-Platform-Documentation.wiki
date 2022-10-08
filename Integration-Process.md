## Steps performed by HARMONY MS developers (of individual components)

To enhance the HARMOMY MS with your custom functionality, the developer of HARMONY MS Component needs to follow the 
following steps to prepare their code and make it available as a Component in the HARMONY MS:  

1. Clone the [TemplateProject](https://github.com/MobyX-HARMONY/TemplateProject) and create a new branch off of the 
main branch (you need to first be given access to the Github project, since it's a private one). Give the branch 
a name that corresponds to the component you are contributing.

1. Add your (Python) code in the `src/consumer` folder. This folder has initially the following structure: 
    * `protoModel`: You do not need to change the contents of this folder. 
    * `Dockerfile`: You do not need to change this file.
    * `requirements.txt`: You need to change this file, see next steps.
    * `consumer.py`: You need to change this file, see next steps.
    * `config.py`: You need to change this file, see next steps.    
    
1. Edit the `requirements.txt` to add all the Python packages that your code depends on (do not remove any dependencies 
already listed there!). See the 
[Requirements File Format](https://pip.pypa.io/en/stable/reference/requirements-file-format/#requirements-file-format)
documentation if you are unsure how to change this file.

1. Edit the `consumer.py` to fill in the implementation of method `run_component_code` to run your custom code (which 
can reside in as many other files as you want). In this method you just need to start the execution of your component. 

1. Edit the `config.py` to add the __input parameters__ of your component. These can be either default values of 
variables or file paths. The name of each parameter should be all capital with underscore to separate the different 
words (if any). After each parameter, you should add a comment with the description of that variable. This description 
will be shown to the user of the HARMONY MS to help them provide the right input. 
    * Example 1: 
    ```.env
    inputs["COMMODITY_MATRIX"] = "<path to input file>"
    # Description: Matrix with tonnes per day between combinations origin/destination/goods type, at the level of NUTS3-regions (2014)
    ```
    * Example 2:
    ```.env
    inputs["PARCELS_PER_HH"] = 0.112
    # Description: TODO
    ```

    Please note the following important points: 
    * __If an input is a shapefile__, then the path to a zip file containing all the related files(`.shp`, `.shx`, 
    `.dbf`, but also `.cpg` and `.prj` if applicable) should be provided. Your code is responsible for 
    (programmatically) unzipping those zipped files and using them! 
        * Explanation: From the perspective of the HARMONY MS, these files represent a single input that the user 
        should provide (as a zipped file).
    * __You should strive for keeping the number of file inputs to a maximum of 20!__
    To do this, you can create zip together small files and unzipped them in your code.
        * Explanation: It becomes extremely tedious for the user of the HARMONY MS to provide more than 20 files from 
        the web interface.
        
    > _Important: When reading a file that corresponds to an input parameter of the component you are providing to the 
    platform, you should __always__ use the path value from the `inputs` dictionary (and not hard-code a path 
    anywhere else in the code)._  
         
1. Edit the `config.py` to add the __output parameters__ of your component. In most cases, 
these will be file paths. You should use the same convention as with input parameters, 
i.e. all caps + separation of words by underscores, and also provide a description 
as a comment below the definition of an output.   

    > _Important: When writing to a file that corresponds to an output parameter of the component you are providing 
    to the platform, you should __always__ use the path value from the `outputs` dictionary (and not hard-code a path 
    anywhere else in the code)._
    
1. Logging messages (`TODO`) 
    
1. Make sure that every time you write to an output file you call the method `TODO`.

1. Make sure that you send periodic progress reports via Kafka using the method `TODO`.

1. Make sure that at the very end of the execution of your code, you send a periodic progress mesage via Kafka with 
100\% progress.  


## Steps performed by HARMONY MS integrators

Once the above steps have been completed, the integrators of the HARMONY MS need to still perform some extra steps, 
in particular: 

1. Take the code pushed to the branch of the Github `TemplateProject` and add it to the main HARMONY Platform project 
(private project). 

1. Check that the `requirements.txt` includes the following lines (and add them if needed):
    ```
    protobuf==3.15.7
    confluent-kafka==1.6.1
    python-schema-registry-client==1.8.1
    requests==2.7.0
    git+https://github.com/MobyX-HARMONY/harmony_interface.git
    ```

1. Refactor the `consumer.py` in the provided code to have a class that inherits from 
[KafkaMessageReceiver](https://github.com/MobyX-HARMONY/harmony_interface/blob/main/harmony_interface/kafka_message_receiver.py) 
and implements its abstract method `def start_message_received(self, json_msg)`. 

1. After each line that generates an output file add the following line: 
    ```
    kafkaHandler.send_progress_and_outputs(scenarioId, <progress>, [{'key': <output_key>, 'value': outputs[<output_key>]}])
    ```
    Make sure that the last output created sets the `<progress>` to 100.

1. Update the `docker-compose.yml` to add a new service with the name of the new component.

1. Create the `proto` file with the specification of the inputs of the component and add it to the 
[harmony_inteface](https://github.com/MobyX-HARMONY/harmony_interface) Github project, in a new folder (with the name 
of the original branch) under the `protos` folder. 

1. Update the `check_for_start_messages` method in `kafka_message_receiver.py` to include the `ProtobufDeserializer` corresponding to the new `proto` file. 

1. Add a new method `send_start_X` in `kafka_message_sender.py` where `X` is the name of the modelId of the new component.
Commit the push the changes in this Github project! 

1. In the main HARMONY Platform project, file `manager/scenario_runner.py`: 
    * Add a new `KafkaMessageSender` for this model at the beginning of the file.
    * Update the method `start_scenario` to be able to start the component (by providing also the necessary inputs) that correponds to the experiment the user requested to run via the Web UI. 
    * Update the method 'run_scenario' to add the model id to the list of known model ids. (TODO: check whether this check is actually needed...)

1. In the main HARMONY Platform project, file `manager/kafka_admin.py`, add the new topic name to the list of topics that are created upon startup of the server. 

1. In the main HARMONY Platform project, check that all the inputs are in the list of allowed file extensions in `util/common.py`, method `allowed_file_extension`, and add new allowed extensions if needed. 

1. Build the server without cache (to reload the interfaces): `sudo docker build --no-cache server`

1. `TODO: Describe the process of integrating the visualization (dash) templates.` 

1. `TODO: Describe the process of creating the component.json, with all the inputs and output parameters of the component.`

## Steps performed by HARMONY MS modelers 

Once all the above steps are performed, then the new component can be used to within a project template. This process is 
straightforward and will be supported directly by the HARMONY MS Web UI.