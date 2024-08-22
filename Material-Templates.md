## Setting Up Your Material Template

The Material Template is typically an Excel sheet where you assemble a series of `BHoM Material Objects` that consist of a Density, an Environmental Product Declaration (an entry from a Dataset), and a MaterialName. The material name should match the object's material name or names - depending on the number of layers (think of a layered wall or floor assembly). These material names could be assigned in Revit, or they can be assigned directly within your BHoM workflow.

### Material Name
Before you start your Excel workbook, you'll want to query the objects you want to evaluate for their Material names using this handy Query Engine method called 'ElementMaterialNames'. Then in your Excel workbook you can add those names to Column A via copy/paste (we won't want any spelling mistakes here!) 

![image](https://github.com/user-attachments/assets/1f6bc4f5-9070-4c6b-a80a-ba612fdf83be)

### Density
The mass per unit volume, in kg/m3 (BHoM is always in SI!), place this in your next column in Excel.

### Environmental Product Declaration
This is where you get to select from the many [Environmental Product Declaration Datasets](https://github.com/BHoM/LifeCycleAssessment_Toolkit/wiki/Accessing-Datasets) in BHoM, using the Excel CreateData dropdown, where you'll go to LifeCycleAssessment and your dataset of choice.

![image](https://github.com/user-attachments/assets/88a64fea-9590-4bf4-9c54-5fe8a38b782f)

### Material Object
Then you get to assemble your Material object, first you select the object itself either by using (Ctrl+Shift+B) and searching for Material (the one with the Density, Properties and Name) or by searching in the menu. 
![image](https://github.com/user-attachments/assets/7192eda5-735e-4d82-97ea-7f2a71d6709b)

You'll then use the Excel prompts to enter your Density cell, EPD cell and Name cell into the Material object. You'll do this for each of the materials that you want to construct.
![image](https://github.com/user-attachments/assets/8fd195cd-80a1-447b-b950-1123376a9b1d)

### Push Your Materials as a 'MaterialTemplate' JSON File
The last step is pushing all of those materials you made as a single JSON file. You'll want to set up a 'FileAdapter' and a 'Push' component, with a 'PushType' enum, the File Name, Folder Name and FALSE are all text. 

![image](https://github.com/BHoM/LifeCycleAssessment_Toolkit/assets/34316256/d28bb9fb-677c-4f53-88d4-c2cb7446e641)

You can imagine the way these materials would be assembled in Grasshopper, see an example here:

![image](https://github.com/BHoM/LifeCycleAssessment_Toolkit/assets/34316256/76a9db40-c012-4428-9d39-436a83a5bb88)

Now that we know the basic concepts of the LifeCycleAssessment_Toolkit, let's now map our first EPD MaterialFragment to an object! It will look something like this in grasshopper: 

![](https://github.com/BHoM/documentation/blob/master/wiki/images/LifeCycleAssessment_Toolkit/SetProperty_Physical%20Objects.PNG)

In this example, we first need any Physical object, a Column will be used here. By creating the Column we first note that it has the following data schema (this is important to note as we will be modifying these properties in order to map an EPD): `Property > ConstantFramingProperty > Material > MaterialProperty > AluminumMaterial` 

This hierarchy of object properties and values is what we will need to modify in order to map an EPD. Because EPDs are `MaterialFragments` we can apply them like any material. We can do that by simply using a `SetProperty()` command and supplying the correct location as a target for the EPD or `Property.Material`in this case. 
