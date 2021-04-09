## Installation
The source-code of KarambaIDEA can be opened in Visual Studio. The following software packages are needed in order to run. KarambaIDEA makes use of DLL-files. Therefore, IDEA Statica Connection and Rhino 6 should be installed in the folder specified below.

Needed software:
* IDEA Statica Connection version 20.1    ****(installed in folder C:\Program Files\IDEA StatiCa\StatiCa 20.1)****
* Rhino 7                            **(installed in folder C:\Program Files\Rhino 7)**
* Karamba3D version 1.3.3
* .NET Framework 4.8 **(to built solution)**
  

In most cases the following references are not being found, when opening the project folder for the first time. Update the following references.

References (to update):
```
* GH_IO                              path C:\Program Files\Rhino 6\Plug-ins\Grasshopper\GH_IO.dll
* Grasshopper                        path C:\Program Files\Rhino 6\Plug-ins\Grasshopper\Grasshopper.dll
* RhinoCommon                        path C:\Program Files\Rhino 6\System\RhinoCommon.dll
* IdeaStatiCa.ConnectionBasicTypes   path C:\Program Files\IDEAStatiCa\StatiCa10\IdeaStatiCa.ConnectionBasicTypes.dll
```

## Usage

This repository contains two folders: KarambaIDEA and Tester:

* The Tester folder, can be used to test the link between IDEA Statica Connection and raw data.
* The KarambaIDEA folder, is the folder that builts the plug-in. When building this folder, Rhino 6 will start. 

First time debug:
* Since this is the first time you are debugging KarambaIDEA, you need to tell Grasshopper where to look. In the Rhino command prompt, run the ```GrasshopperDeveloperSettings``` command… 

![](https://github.com/BouwenmetStaal/KarambaIDEA/blob/master/0_Documentation/GrasshopperDeveloperSettings.png)

* Uncheck the Memory load *.GHA assemblies using COFF byte arrays checkbox.

* Click the Add Folder button and add your bin output folder of your project to Grasshopper’s search path. NOTE: You only need to do this step once, unless you move the KarambaIDEA folder elsewhere.

* Run the Grasshopper command to start Grasshopper. If you don’t blink, you might see Grasshopper say it is loading ```KarambaIDEA``` in the status bar of the splash screen.
* Open one of the examples files provided on [food4rhino](https://www.food4rhino.com/app/karambaidea).
