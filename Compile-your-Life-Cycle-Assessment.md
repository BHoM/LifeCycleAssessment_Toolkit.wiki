## Set up your Project Life Cycle Assessment

Setting up your project LCA is as easy as creating a ```ProjectLifeCycleAssessment``` object and supplying it with a few requirements. One of those requirements being the ```LifeCycleAssessmentScope```, which is the first Scope object we will cover in this section. Keep in mind that this set of instructions is for the sole purpose of helping you stay organized within your workflows. It is not a requirement to use Scope objects in order to evaluate any Environmental Metric of a given EPD. If you're looking for evaluation methods, skip ahead to the [Evaluation Methods section](https://github.com/BHoM/LifeCycleAssessment_Toolkit/wiki/Evaluate-EPD-Methods).

![](https://raw.githubusercontent.com/BHoM/documentation/master/wiki/images/LifeCycleAssessment_Toolkit/GIFs/ProjectLIfeCycleSetup.gif)  

## LifeCycleAssessment Scope

The ```LifeCycleAssessmentScope``` object contains a key properties which help to define and guide the LCA work you are trying to perform. Although these properties do not alter the data applied within your specific objects, it will help to define the intent behind the study for more accurate comparisons between projects. This understanding will be very important for steps linking to [database storage and management](https://github.com/BHoM/LifeCycleAssessment_Toolkit/wiki/Database-creation-and-baseline-studies). 

![](https://raw.githubusercontent.com/BHoM/documentation/master/wiki/images/LifeCycleAssessment_Toolkit/LifeCycleAssessmentScope.PNG)  

## Additional Scope Objects

The ```ProjectLifeCycleAssessment``` object prompts the user to supply as many relevant discipline-specific scope objects. Although the ```ProjectLifeCycleAssessment``` will function with only a single scope object and/or building element, it is recommended that you seek to supply as many relevant objects as possible prior to finalising your LCA. 

![](https://raw.githubusercontent.com/BHoM/documentation/master/wiki/images/LifeCycleAssessment_Toolkit/ScopeObjects.PNG)  

### Scope Objects and descriptions
_Although these objects have been defined, please feel free to submit an issue to revise if needed_

### StructuresScope
* Slabs
* CoreWalls
* Beams
* Columns

### EnclosuresScope
* Walls
* CurtainWalls
* Windows
* Doors

### FoundationsScope
* Footings
* Piles
* Walls
* Slabs

### MEPScope
* Equipment
* Ductwork
* Generators
* Conduit
* Wiring
* Piping
* Batteries

### TenantImprovementScope
* Ceiling
* Flooring
* InteriorGlazing
* Furniture
* InteriorDoors
* ParitionWalls

## Complete your Project Life Cycle Assessment

Now that your ```ProjectLifeCycleAssessment``` object is now full of objects with matching EPD MaterialFragment data, you are ready to evaluate your LCA and record your results. 

![](https://raw.githubusercontent.com/BHoM/documentation/master/wiki/images/LifeCycleAssessment_Toolkit/ProjectLifeCycleAssessment.PNG) 

* [Evaluate Methods](https://github.com/BHoM/LifeCycleAssessment_Toolkit/wiki/Evaluate-EPD-Methods)
* [Database Management](https://github.com/BHoM/LifeCycleAssessment_Toolkit/wiki/Database-creation-and-baseline-studies)