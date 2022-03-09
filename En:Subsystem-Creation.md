<img src ="https://github.com/Official-VisAI/v1-documentation/blob/main/en/src/Images/Getting%20Started/Creating-a-Subsystem.png" width=850></img>

As of VisAI 1.3, you’ll have access to the Subsystem Creator tool. This tool will automatically setup all the files you’ll need to get started with your own subsystem. If you’re planning on using one of the existing AI Subsystems, you can skip this step.

You can find the tool in the “Vis/AI/Base/Editor Tools” folder.

**Open the tool by right clicking it, and selecting “Run Editor Utility Widget”**
![](https://github.com/Official-VisAI/v1-documentation/blob/main/en/src/Images/Getting%20Started/FrameworkSetup_SubsystemCreator.png)

**Subsystem Name:** The desired name of your Subsystem

**Naming Convention:** The naming convention for your subsystem will be attached to all files in the subsystem, in order to provide organization between files. 

Start by entering in your desired settings, then hit the “Accept” button. The tool will place your new files in the “Vis/AI/SubsystemNameHere” folder. 

If you want more than one custom subsystem, you’ll need to run the Python Function “**restore_visai_template()**“.

![](https://github.com/Official-VisAI/v1-documentation/blob/main/en/src/Images/Getting%20Started/Python-Restore.png)

* Select “Window/Developer Tools/Output Log”
* Change the selection to Python
* Enter and run the function “**restore_visai_template()**“

If you get an error, remove the old template assets in “Vis/AI/Base/Template” by right clicking and selecting “Delete”, then retry the steps above.

When you’ve done this, close and re-open the subsystem creator to use the tool again.


<img src="https://github.com/Official-VisAI/v1-documentation/blob/main/en/src/Images/General/An%20Overview.png" width=850></img>

With your new Subsystem, you’ll have access to all the features of VisAI, as well as the ability to freely modify the framework. 

Take a moment to overview some of the classes you’ll find in your subsystem: 

![](https://github.com/Official-VisAI/v1-documentation/blob/main/en/src/Images/General/VisAI_Class_Hierarchy.png)

![](https://camo.githubusercontent.com/3e8f8300f52d3685ebcf523d5dced0305ec511233f294540f14bf248fc56090b/68747470733a2f2f61692e7669732d666f756e646174696f6e2e636f6d2f77702d636f6e74656e742f75706c6f6164732f323032302f31312f696d6167652d31303234783337392e706e67)

Don’t worry too much about taking in all the information provided. After building your first AI with the framework you’ll start to get an understanding of how you can leverage it in your favor. It’s encouraged to continously look back through the examples as well, as they’ll provide insight on how to build more advanced AI with the framework. 

Now that you’ve set up your subsystem, [let’s create the files for your next AI!](https://github.com/Official-VisAI/v1-documentation/wiki/En:AI-File-Creation)