# LifeCycleAssessment_Toolkit EvaluateEPD Methods

The LifeCycleAssessment_Toolkit is currently able to evaluate objects based on assigned MaterialFragment data through the following methods: 
* Evaluate per Object
* Evaluate per Scope
* Evaluate per Life Cycle Assessment 

## Evaluate per Object 

This method represents the core functionality of the subsequent evaluation methods. It works by accessing the EPD MaterialFragment data within each object and calling the corresponding solver based on the EPD's ```QuantityType``` parameter value. Additionally you can utilise the specific methods for either Mass, Volume, or Area based calculations (```EvaluateEnvironmentalProductDeclarationByMass``` for example).

![](https://raw.githubusercontent.com/BHoM/documentation/master/wiki/images/LifeCycleAssessment_Toolkit/EvaluateObject.PNG)  

## Evaluate per Scope

This method calls the appropriate ```EvaluatePerObject``` method (```Mass```, ```Volume```, or ```Area```) per object within any scope object. To use, select the Scope object you wish to evaluate and supply an Evaluation Field. 

![](https://raw.githubusercontent.com/BHoM/documentation/master/wiki/images/LifeCycleAssessment_Toolkit/EvaluateScopeObject.PNG)  

## Evaluate per Life Cycle Assessment

This method calls the appropriate ```EvaluateScope``` method per scope within the ```ProjectLifeCycleAssessment``` object. This method returns a results object which contains important information like total Global Warming Potential. 

![](https://raw.githubusercontent.com/BHoM/documentation/master/wiki/images/LifeCycleAssessment_Toolkit/EvaluateLCA.PNG)  

## Error Handling

The evaluation methods provide warnings and messages to inform the user of any potential errors and suggestions toward providing a more holistic LCA result. Warnings can occur at each level of the respective evaluation method. 

![](https://raw.githubusercontent.com/BHoM/documentation/master/wiki/images/LifeCycleAssessment_Toolkit/GIFs/ErrorHandling.gif)  

## Processing Results

After compiling your ```ProjectLifeCycleAssessment```, you are ready to process your results. 

* [Understanding Results](https://github.com/BHoM/LifeCycleAssessment_Toolkit/wiki/Database-creation-and-baseline-studies)
