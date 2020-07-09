## LCA Data Hierarchy

To best understand the LifeCycleAssessment_Toolkit functionality, we will first discuss the four main principles that constitute the hierarchy of the LCA tools. Each of these principles contribute to the overall goal of producing an **accurate representation** and **evaluation** of any particular assessment. Evaluation methods within the toolkit will only operate within the framework identified throughout this page. So please familiarise yourself with the following concepts.  

![](https://raw.githubusercontent.com/BHoM/documentation/master/wiki/images/LifeCycleAssessment_Toolkit/LCADiagram-02.png)

* **Scope Objects** - These act as a formalised template for any LCA. Currently the scopes include: Structures, Foundations, Enclosures, MEP, and Tenant Improvement Scopes. 
* **Objects** - These are typically building elements used to create the digital model. These objects can be from any model at any stage. 
* **Materials** - These are Environmental Product Declaration Objects as MaterialFragments that can be quickly applied to any object via any LCA dataset included within the toolkit. 
* **Datasets** - Because reliable datasets provide legitimacy and reliability to any LCA, each EPD MaterialFragment is supplied from a reliable EPD source.  

## Example Workflow

A typical application of the LifeCycleAssessment_Toolkit should look like the following diagram. An LCA is comprised of various scope objects and their relevant objects as building elements. Each of these building elements should then contain their respective EPD MaterialFragment for later evaluation. 

![](https://raw.githubusercontent.com/BHoM/documentation/master/wiki/images/LifeCycleAssessment_Toolkit/LCADiagram-01.png)  

## Applying a Material Fragment

Now that we know the basic concepts of the LifeCycleAssessment_Toolkit, let's apply our first EPD MaterialFragment to an object! 

![](https://raw.githubusercontent.com/BHoM/documentation/master/wiki/images/LifeCycleAssessment_Toolkit/GIFs/AddMaterialFragment.gif)  

In this example, we take a single Bar (created with a single line in rhino) then by pressing Ctrl+Shift+B and typing ```AddMaterialFragment``` we can then add our dataset. We use EC3 data here, but know there are several datasets for you to choose from depending on your project requirements! For more information on datasets, please read through the [summary here](https://github.com/BHoM/LifeCycleAssessment_Toolkit/wiki/Accessing-Datasets).

Now that you have an object with an EPD, you are ready to either **Evaluate** it or compile a complete **Project Life Cycle Assessment**. 

* [Compile your Life Cycle Assessment](https://github.com/BHoM/LifeCycleAssessment_Toolkit/wiki/Compile-your-Life-Cycle-Assessment)
* [Evaluate your object](https://github.com/BHoM/LifeCycleAssessment_Toolkit/wiki/Evaluate-EPD-Methods)
