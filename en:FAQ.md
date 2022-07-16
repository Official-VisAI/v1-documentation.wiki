# Overview
Hello! This is the FAQ for VisAI version 1.x. If you think of something that could be added here, [reach out to us](https://github.com/Official-VisAI/portal/wiki/en:Community)!

# Common Issues

> ## **I'm seeing a AI controller compile error.**

This is due to a bug in the engine, I've submitted the steps to reproduce to Epic. It's only present in 4.26+. The easy fix is to go into the Parent AI Controller, Compile it, and then return to your child controller and compile it as well. This only happens when you add/remove b/g/p's to the enumeration file. This will not be present in version 2 but unfortunately doesn't look like it will be fixed anytime soon in version 1 as it relied on bug fixes to the engine. 

> ## **Nothing is happening when I try to create an AI** 

Make sure that the subsystem you're using exists. If it exists, it will have it's own folder within the "Vis/AI" folder. Check your spelling and capitalization as well. It will be exactly the same as the folder. Make sure to also check that you've gone through the framework setup :) 

> ## Lots of errors in a newly created subsystem

This is due to an engine bug introduced in 4.26.2(seems like lots of stuff is changing!). To keep it short, files are not being correctly refreshed when moved. You can find the fix [here](https://bit.ly/3oq71MS)