The model repository contains three main types of code:

 - Formulas for person and group-level variables
   - e.g. the ```child_benefit``` variable, defined as a function of ```person```, ```parameters```, and ```period```.
 - Simulation tools
   - e.g. functions to generate entity-level DataFrames, or MTRs for persons.
 - Parameters of implemented taxes and benefits
   - e.g. the amount of Child Benefit payable to the first child per week, from 2016 to 2020.

Formulas are organised in the following structure:
 - (applicable entity - person/benunit/household)
   - ```benefits```
     - ```computed.py``` - variables which are calculated according to policy rules
     - ```reported.py``` - variables which hold reported amounts of benefits
   - ```income.py``` - variables which hold reported or calculated non-benefit income sources
   - ```attributes.py``` - non-financial variables of the entity, e.g. ```is_male``` for ```person``` or ```is_couple``` for ```benunit```