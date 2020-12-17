Binary Saves are a type that holds all the variables for editing and manipulation. You have two options. Two different ways of editing this data at your disposal. Create it on save, or create the type and save it later.

### Creating When Saved
If you prefer to create all your data using other variable types data, the easiest solution is to create it directly when saving occurs. The default behaviour is to save from an external source, as your variable data. To save directly in the unit, open up the graph inspector when selecting a Save Binary unit. The 'Promote To Input Port' toggle should be unchecked, in order to forgo needing an external Binary Save object.

![Internal Save](https://www.lifeandstylemedia.com/images/manuals/bolt/binarysave/createdata_internal.png)

### Creating From External Source
You can optionally leave the 'Promote To Input Port' checked. If you do this, a port is added that requires a BinarySave object. To create a new one, add a Create Binary unit to your graph. Now, at any point, you can add new save data, use logic to change the data, and much more.

![External Save](https://www.lifeandstylemedia.com/images/manuals/bolt/binarysave/createdata_external.png)