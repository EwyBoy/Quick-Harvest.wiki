# What will this guide explain?

This guide will take you through how to make Quick Harvest apply to your own crops. This process allows you to customise every part of the harvesting process.

# Step 1

Use a deferred regsiter or add create a listener for the Registry event for Harvesters. 

# Step 2 (Optional)

Create a custom harvester, which extends the Harvester class. (If your harvester is very simple, you will want to make use of the AbstractHarvester class as all the provided Harvesters for vanilla plants do.) To add functionality, you will need to implement all the inherited methods and use their documentation as a guide for what to do in them.

# Step 3

Register the a harvester for your plant using either a custom harvester or one of the default ones used in the mod.