## Quality criteria for developing a HARMONY MS component

While developing and before integrating a component to the HARMONY MS, the following checks need to be performed: 

1. The code should run and produce the expected outputs. No errors should be thrown. 

2. A component needs to provide a `component.json` that specifies all its inputs and outputs as mentioned in the [README of the HARMONY-Components-Python project](https://github.com/MobyX-HARMONY/HARMONY-Components-Python). 
An example of such a file can be found [here](https://github.com/MobyX-HARMONY/HARMONY-Components-Python/blob/main/src/component.json).
  * For each input, the following properties need to be present: `type`, `key`, `label`, `description`, `value`, and `required`
    * Each input of type `textbox` should also specify the extra attribute `scalarType`
    * Each input of type `dropdown` should also specify the extra attribute `options`
  * For each output, the following properties need to be present: `type`, `key`, `label`, `description`, `value`

3. All the inputs that are included in the `component.json` (and only those) should also be present in a single configuration file (for Python components, this file is the `config.py`, see below).

4. All file paths used in the code should be defined as inputs in the above configuration file. No file paths should be present in the code in any other place other than that configuration file. 

5. All input and output files should follow the `mixedCase` naming style (initial lowercase character, capital initial letter for any other word). 
    * Note: When using acronyms, capitalize all the letters of the acronym. Thus e.g. `dataHTTP` is better than `dataHttp`.

### For all components written in Python:
1. The single configuration file for inputs and outputs should be called `config.py` and be placed at the parent folder of the component code. An example of such a file can be found [here](https://github.com/MobyX-HARMONY/HARMONY-Components-Python/blob/main/src/config.py). 

#### Naming conventions
2. Function names should be lowercase, with words separated by underscores as necessary to improve readability.

3. Variable names follow the same convention as function names. 

4. Always use `self` for the first argument to instance methods. Always use `cls` for the first argument to class methods.