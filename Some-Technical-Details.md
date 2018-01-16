### Dynamically registered Plugin Steps
When you save a form containing multi-select controls, the system receives information about the options you selected inside the controls (only in case you changed selected options) via Plugins. 
When you create "Item Set Configuration" records, the system creates required Plugin Steps automatically as necessary.
For each of the entity mentioned in the "Item Set Configuration" records, the system creates a set of 4 plugin steps.
Pre-Validation and Post-Operation steps for _Update_ message fire only when special attributes ("Dummy Saving Attributes") have some value specified (in order to minimize impact on performance): 

![image](Images/PluginSteps_01.png)

### Control's Web Resources 
...

### Custom Save Actions
...

### PowerShell scripts to export / import solutions 
...

### Other technical notes: 
...