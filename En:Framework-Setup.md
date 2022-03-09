![](https://ai.vis-foundation.com/wp-content/uploads/2020/11/Installing-the-Framework-1024x151.png)

VisAI uses some built-in plugins that you’ll need to activate. They’re used to automate some processes for you and provide useful Editor Tools for your AI creation experience. 

Let’s get started!

![](https://ai.vis-foundation.com/wp-content/uploads/2020/11/FrameworkSetup_InstallingVisAI.png)

Enable both Editor Scripting Utilities and Python Editor Script Plugin

Restart your Editor

Import VisAI to your project. 

These plugins are not required, but not enabling will cause Editor Tool compile errors(easily fixable). You’ll also need to manually create your subsystem and AI files. Contact me in the Discord for information.

![](https://ai.vis-foundation.com/wp-content/uploads/2020/11/image-1024x379.png)

Now that you’ve enabled the plugins, restarted your editor, and imported VisAI, you can move onto creating your first Subsystem, then your first AI. 

You can find a guide to creating your own subsystem [here](https://github.com/Official-VisAI/v1-documentation/wiki/url.com).



![](https://ai.vis-foundation.com/wp-content/uploads/2020/11/Creating-a-Subsystem-1024x151.png)

As of VisAI 1.3, you’ll have access to the Subsystem Creator tool. This tool will automatically setup all the files you’ll need to get started with your own subsystem. If you’re planning on using one of the existing AI Subsystems, you can skip this step.

You can find the tool in the “Vis/AI/Base/Editor Tools” folder.

**Open the tool by right clicking it, and selecting “Run Editor Utility Widget” **
![](https://ai.vis-foundation.com/wp-content/uploads/2020/11/FrameworkSetup_SubsystemCreator-1024x576.png)

**Subsystem Name:** The desired name of your Subsystem

**Naming Convention:** The naming convention for your subsystem will be attached to all files in the subsystem, in order to provide organization between files. 

Start by entering in your desired settings, then hit the “Accept” button. The tool will place your new files in the “Vis/AI/SubsystemNameHere” folder. 

If you want more than one custom subsystem, you’ll need to run the Python Function “**restore_visai_template()**“.

![](https://ai.vis-foundation.com/wp-content/uploads/2020/11/Python-Restore.png)

* Select “Window/Developer Tools/Output Log”
* Change the selection to Python
* Enter and run the function “**restore_visai_template()**“

If you get an error, remove the old template assets in “Vis/AI/Base/Template” by right clicking and selecting “Delete”, then retry the steps above.