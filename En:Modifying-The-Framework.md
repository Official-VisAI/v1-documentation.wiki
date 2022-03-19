## **[Overview Image File Missing]**

VisAI was built to be modified to the highest extent. Each blueprint contains modular, condensed logic that is easy to modify using child classes, settings, and overrides. 

If you’re unfamiliar with Inheritance(Parent and Child Classes), visit this page here. If you’re already familiar with these concepts, please continue.

![](https://github.com/Official-VisAI/v1-documentation/blob/main/en/src/Images/Getting%20Started/VisAI-Core-Files.png)

VisAI provides you all the functionality you need within a few core files. They are structured in a way that makes it easy to modify the functionality you need. 

There are a few common files that you may need to change. Those files are: **VisAI Controller, VisAI Character, and VisAI Health and Damage.** You’ll also find a full list of core files on the Framework Class Hierarchy Page.

Each VisAI Subsystem comes with a child of these files core files, ready for modification; so if you’ve created your own subsystem, you’ll find usable files there.


Settings are designed to give you control over how the framework functions. You’ll find settings in most blueprints that contain functionality. Most of the settings that affect your AI are within the common files listed above. 

## **[Settings Image File Missing]**

Above you’ll see some of the System Settings held within the AI Controller. There are many settings and there location varies depending on the system location 

To learn more about where each system is held, visit the AI Systems page and find the system you’re looking for. 

![](https://github.com/Official-VisAI/v1-documentation/blob/main/en/src/Images/Getting%20Started/Getting%20Started.png)

Once you’ve got a child class, you’ll need to locate the **Setting**, **Function**,or **Event **associated with the logic you’d like to modify or extend. If it’s a setting, simply adjust the setting and be on your way! All changes are safe within a child class. If you need to change or add to the logic in a function or event, you’ll need to use an override within a child class. 

![](![](https://camo.githubusercontent.com/3e8f8300f52d3685ebcf523d5dced0305ec511233f294540f14bf248fc56090b/68747470733a2f2f61692e7669732d666f756e646174696f6e2e636f6d2f77702d636f6e74656e742f75706c6f6164732f323032302f31312f696d6167652d31303234783337392e706e67))

That’s all for modifying the framework! If you want to learn a little more about what’s available to you, check out the AI Systems and Framework Class Hierarchy pages to get on the right track. Remember to send a message in the discord if you’re having any troubles 🙂

### **Articles**
* Overview
* Core Files
* Settings
* Getting Started
* Inheritance & Overrides