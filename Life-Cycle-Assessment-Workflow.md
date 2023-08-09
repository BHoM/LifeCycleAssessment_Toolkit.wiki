The LifeCycleAssessment_Toolkit is best understood through a workflow diagram describing its inputs, processes and outputs. 

![image](https://github.com/BHoM/LifeCycleAssessment_Toolkit/assets/34316256/a8737c4a-ce52-4e2c-9667-48cb1c599699)

## **Inputs**

**Objects:** These are typically building elements created within a digital workspace (Revit, Rhino or Grasshopper), these objects can be from any model at any stage (see BHoM's many adapters for interoperability with different software platforms).

**Environmental Product Declaration Datasets:** These are BHoM Datasets which are collections of Environmental Product Declarations that contain life-cycle environmental impact information related to your objects that come from various independently verified and registered documents and sources.

## **Processes**

**Material Template:** The Material Template is typically an Excel sheet where you are able to assemble a series of BHoM materials that consist of a Density, an Environmental Product Declaration (an entry from a Dataset), and a MaterialName. The material name should match the object's material name or names - depending on the number of layers (think of a layered wall or floor assembly). These material names could be assigned in Revit, or they can be assigned directly within your BHoM workflow.

## **Outputs**

**Environmental Results:** EnThe Material Template is typically an Excel sheet where you are able to assemble a series of BHoM materials that consist of a Density, an Environmental Product Declaration (an entry from a Dataset), and a MaterialName. The material name should match the object's material name or names - depending on the number of layers (think of a layered wall or floor assembly). These material names could be assigned in Revit, or they can be assigned directly within your BHoM workflow.

---------------
Workflows can be created as simply as gathering all of your BHoM objects by type and mapping EPDs to each type prior to evaluation. Look here when you're ready to learn how to [Map an EPD to an object](https://github.com/BHoM/LifeCycleAssessment_Toolkit/wiki/Mapping-EPDs-to-Objects).
