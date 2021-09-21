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

Workflows can be created as simply as gathering all of your BHoM objects by type and mapping EPDs to each type prior to evaluation. Look here when you're ready to learn how to [Map an EPD to an object](https://github.com/BHoM/LifeCycleAssessment_Toolkit/wiki/Mapping-EPDs-to-Objects).
