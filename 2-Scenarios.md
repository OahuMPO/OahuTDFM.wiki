# Intro

Models are used to predict travel behavior given various scenarios of land use
and transport capacity. The base year scenario is used to verify that model
predictions are reasonable while future year scenarios are used to make
planning decisions.

# Base Year Scenario

The model will always come with the base year scenario at a minimum. It can be selected from the scenario drop-down list:

<img width="218" alt="image" src="https://github.com/Caliper-Corporation/OahuTDFM/assets/10221750/b3616b38-216a-47b8-8440-bfbc87cac3d4">

Once selected, find the "Create Scenario" menu item. This step will create the scenario files needed to run the model.

<img width="178" alt="image" src="https://github.com/Caliper-Corporation/OahuTDFM/assets/10221750/231d1677-dded-4c92-835a-eec7748fd345">

# Add a Scenario

Find the Add/Remove Scenarios button next to the scenario drop-down list:

<img width="191" alt="image" src="https://github.com/Caliper-Corporation/OahuTDFM/assets/10221750/d290719b-6db1-41f8-8a67-73f881030a39">

New scenarios can inherit parameters from other scenarios becoming child scenarios. Select the scenario to inherit from before clicking "Add a New Scenario". For this example, we set up a new scenario without inheriting anything by highlighting "Scenarios" first.

<img width="162" alt="image" src="https://github.com/Caliper-Corporation/OahuTDFM/assets/10221750/b5124abc-ada5-4e98-8437-116f90ed092c">

This will have the same parameters as the base year scenario, but importantly, any changes made to the base scenario's parameters will not affect the test scenario. For child scenarios, changes made to parent scenarios are inherited.

Name the new scenario, accept all other defaults, and click "OK."

<img width="241" alt="image" src="https://github.com/Caliper-Corporation/OahuTDFM/assets/10221750/e6494d6f-aa3c-49c9-a8bc-80247d0d95b2">

Click "OK" again to close the scenario dialog box.

Select the "test" scenario from the scenario dropdown box and double-click empty space in the flowchart to open the parameter editor.

The most common parameter to change will be the scenario folder location:

<img width="496" alt="image" src="https://github.com/Caliper-Corporation/OahuTDFM/assets/10221750/ccdb87c5-0d17-480d-9989-7abb097759c8">

To use a different SE data file, change this parameter:

<img width="534" alt="image" src="https://github.com/Caliper-Corporation/OahuTDFM/assets/10221750/6672034e-e5bc-4cde-9710-1134b2013688">

It is extremely rare that you would need to change other parameters in this model. 

Note that the highway and transit projects are specified in the project list csv files. These must be manually added to the scenario folder you created (e.g. scenarios\test):

<img width="169" alt="image" src="https://github.com/Caliper-Corporation/OahuTDFM/assets/10221750/678d23f6-ed17-4194-b402-88158dbfc7fa">

# Running a Scenario

Run the full model by pressing the green "Run Model Once" button.

<img width="160" alt="image" src="https://github.com/Caliper-Corporation/OahuTDFM/assets/10221750/aafbe2d0-528a-430c-9375-19b855d99ae4">

