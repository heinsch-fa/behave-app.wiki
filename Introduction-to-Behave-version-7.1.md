# Introduction
Behave<sup>7</sup> is a self-contained program that calculates fire behavior and fire effects. The software is driven by Amazon Corretto, allowing users to run Behave<sup>7</sup> on **Windows**, **macOS**, and **Linux**. See **[[Installation Instructions]]** for more information.

To open Behave, navigate to the location where you saved the program (ZIP or JAR) file (e.g, **C:\Workspace\Behave7**). It can take a couple of minutes for Behave<sup>7</sup> to load, so please be patient.
- If you are using the **ZIP** file, double-click on the file **Behave7.exe**.
- If you are using the **JAR** file, navigate to the app folder and click on **behave7.jar**.

<p align="center"><img width="900" height="241" alt="File names for ZIP and JAR files end in EXE and JAR, respectively" src="https://github.com/user-attachments/assets/9428ed5a-de62-4a19-8105-4f690790f7f9" /></p>

There have been many changes to Behave – both major and minor. Everything has been redesigned to provide a modern interface, easier navigation, updated code, and new calculation methods. For additional information, view the pages linked on the right-hand side and at the bottom of each page. The [**Behave website**](https://www.frames.gov/behave/home) contains additional information, including links to videos from past webinars. <i><b>Note:</b> To open the website in a new window, click <b>Ctrl</b> and then the link.</i>

These changes are organized as follows.

- **[Interface](#interface)**
- **[Workflows](#workflows)**
- **[Run Types](#run-type)**
- **[Calculators](#calculators)**
- **[Code Updates](#code-updates)**

# 1. Interface
Behave<sup>7</sup> has been completely redesigned to give users a simpler interface for users. Our goal is to make the software as easy to navigate as possible, allowing users the ability to select from several different workflows.<br> 

## Navigating through the System 
There are four sections to the interface: **Header**, **Left Panel**, **Working Area**, and **Right Panel**. The first image below shows the layout of the panels. The second image is the Behave window. Numbers are used to match elements in the window with the descriptions following it.<br>

<p align="center"><img width="600" height="401" alt="Behave7_HomeScreen_Map" src="https://github.com/user-attachments/assets/4f97a385-8321-43d4-9b87-3fca9258b550" /></p>

<p align="center"><img width="960" height="642" alt="Behave version 7 Home Screen with numbers marking elements described below" src="https://github.com/user-attachments/assets/19e8dbee-841a-46e9-ba58-b63850d870d0" /></p>

### Header

1. Click on the **Logo** to delete all current selections and return the main screen.<br>
2. Three buttons on the right-hand side allow you to <br>
    - Return **Home**; all selections are deleted. This is the same as clicking on the Logo.<br>
    - **Save** a run to your computer.<br>
    - **Print** a PDF of the Results page.<br>

### Left Panel

3. We reduced the number of modules from eight in BehavePlus v6 to four in Behave<sup>7</sup> by combining outputs into four functional areas: **Surface**, **Crown**, **Contain**, and **Mortality**. 
    - When you select a [**Run Type**](#4-run-types), the relevant modules are shown to remind users of the models used in the calculation.<br>

4. There are currently six [**Calculators**](#2-calculators) in Behave<sup>7</sup> - four tools from BehavePlus v6 and two new ones. Click on the orange calculator ( <img width="25" height="25" alt="Orange Calculator on White Background" src="https://github.com/user-attachments/assets/75a0e209-947b-401a-afbf-fec13e4f970d" /> ) to open the selection window. See [**Calculators**](#calculators) for more information.<br>

5. **Settings** contains three tabs. Click on the light blue gear ( <img width="25" height="25" alt="Light Blue Gear on White box" src="https://github.com/user-attachments/assets/1ddc467e-ef51-4dfe-b0e7-d6729efcbff5" /> ) to open it.
    - **General Units** allows you to switch between English and metric units for selected variables or all variables.
    - **Custom Fuel Models** and **Custom Moisture Scenarios** are not yet active.
        - In an upcoming release, we plan to add the ability to create and use **Custom Fuel Models** and **Custom Moisture Scenarios**. 
        - For consistency between systems, we will use the FlamMap [Custom Fuel Model File format](https://owfflammaphelp62.firenet.gov/FileTypes/PU_Custom_Fuel_Model_File.htm) and the FlamMap [Initial Fuel Moistures File format](https://owfflammaphelp62.firenet.gov/FileTypes/PU_Initial_Fuel_Moistures.htm). <i><b>Note:</b> To open the websites in a new window, click <b>Ctrl</b> and then the link.</i>

### Center Panel

6. The **Working Area** is the main window for Behave<sup>7</sup>. This is where you **set up a Run**, **select a Workflow**, **select a Run Type**, **select Outputs**, **enter Inputs**, and **review Results**.

7. Closing (Opening) each side panel individually expands (reduces) the size of the **Working Area** as follows.
    - Click on the white ″X″ on either side panel ( <img width="20" height="20" alt="White X with Dark Blue Background" src="https://github.com/user-attachments/assets/2a3a81e4-7446-49c9-b05d-c8ba3b02d5eb" /> ) to close it. Click on the "X" for each panel separately. 
    - Open either side panel to view it, which also reduces the size of the Working Area. 
        - Click on the gear ( <img width="20" height="20" alt="White Gear with Orange Background" src="https://github.com/user-attachments/assets/806522ac-af95-4d86-98f8-7a6c4cfbaf42" /> ) on the left-hand side to open the panel containing the Modules, Calculators & Settings.
        - Click on the "i" ( <img width="20" height="20" alt="White i with Orange background" src="https://github.com/user-attachments/assets/7dc34861-374d-4cd9-bc67-c4361ddbd512" /> ) on the right-hand side to open the Help panel.

8. Expand (reduce) the size of the **Working Area** by closing (opening) both size panels at the same time as follows.
    - Click on the white double-arrow ( <img width="20" height="20" alt="White Double Arrow with Dark Blue Background" src="https://github.com/user-attachments/assets/39401abf-adbd-46aa-bad6-ade2b8a64f61" /> ) in the upper right corner of the Working Area window. 
    - Click on the white square in the same location ( <img width="20" height="20" alt="White bracketed square  to reduce Working Area and open side panels and " src="https://github.com/user-attachments/assets/74250c76-ecab-45b1-8e12-1d2797e71be6" /> ) to reduce the size of the Working Area and reopen both side panels.<br>

### Right Panel

9. The **Help System** is context-sensitive and will change as you move through the variables. We continue to make updates.<br>

## Creating an analysis
Use the **Back** and **Next** buttons at the bottom of the window to navigate to the next tab or screen, one at a time.<br>
<p align="center"><img width="249" height="40" alt="Back and Next Buttons" src="https://github.com/user-attachments/assets/6d6aadd6-0a37-40f6-ae3c-9a38d4ded245" /></p>

<i><b>Note:</b> Links in this section take you to a section of the document with further information unless otherwise noted.</i>

### Getting Started 
To create a Behave<sup>7</sup> Run, select either a **New Run** or **Open an existing run** and click **Next**. 

- Outputs are stored with a run, so you do not have to recalculate the run when you open it. 
- <i>Behave<sup>7</sup> is not backwards compatible</i>; only Behave<sup>7</sup> files can be opened.<br>

<p align="center"><img width="700" height="354" alt="Select New or Existing Run" src="https://github.com/user-attachments/assets/3bdfd4e6-f16f-4806-97ca-364af6f6c220" /></p>

### Workflow
The Workflow determines how you will navigate through the run.

- Select a [**Workflow**](#workflows) (Guided or Standard) and click **Next**. 
- Navigation through a run is determined by the selected [**Workflow**](#workflows) for more information.

<p align="center"><img width="700" height="364" alt="Select Guided or Standard Workflow" src="https://github.com/user-attachments/assets/55c07ff5-4b12-4457-82b3-b8d6ab785200" /></p>

 
#### 1. Guided Workflow
The **Guided Workflow** was created to introduce new users to Behave<sup>7</sup>.

- The **Guided Workflow** contains multiple pages within both **Outputs** and **Inputs**.
- In the **Guided Workflow**, you can navigate through a run using one of three methods.
    - Combine the **Back** and **Next** buttons with the tabs at the top of the window to navigate through **Outputs** (e.g., Fire Behavior) and **Inputs** (e.g., Fuel Model) sequentially and view every page of the run. 
    - Use the tabs at the top of each page to view only the categories that you want to view in **Outputs** or and **Inputs** you want to view.
    - The **Outputs** and **Inputs** tabs in the upper right-hand corner of the **Working Area** allow you to switch between them.

####  2. Standard Workflow
The **Standard Workflow** was created for users who are familiar with BehavePlus version 6; it is similar to the BehavePlus v6 worksheet.<br>

- There are only two pages in the **Standard Workflow**: **Output Selections** and **Input Selections**.
- **Run Type** is part of the page name (e.g., Surface & Crown Outputs, Surface & Crown Inputs)
- Navigation is similar to the **Guided Workflow** with one exception. Within the **Outputs** or **Inputs** page, you can either scroll down the page or use the drop-down menu below the Outputs and Inputs tabs to view a different next category.

Regardless of the Workflow selected, a [**Progress Bar**](#progress-bar) will appear at the top of the window allowing you to quickly view sections of the analysis you have already completed. 

<i>**Note:** Runs can be opened with either workflow, regardless of how they were created. In other words, a run created with the Standard Workflow can be opened with the Guided Workflow and vice versa.</i>

### 3. **Run Type** 
Select one of the four [**Run Types**](#run-types) and click **Next**.

- **Run Types** include: Surface, Surface & Crown, Surface & Mortality, and Surface & Contain.

You now have the ability to **Add Notes** to your run to document your assumptions and limitations.

<p align="center"><img width="700" height="473" alt="Select a Run" src="https://github.com/user-attachments/assets/53304999-469c-4fb0-94a5-f57f4383e869" /></p>

### 4. **Outputs**
Once you select a **Run Type**, all associated **Outputs** are shown. 

- Select the Outputs of interest. 
    - Outputs are identified by module, which is indicated by a change in color (see [**Run Types**](#run-types)).
    - Some outputs are automatically selected, especially in the Mortality module, so you will not see them. You will enter inputs for them.
- The Outputs you select determine which inputs are required, and you <u>must</u> select at least one Output before you can view the Inputs.
<i>**Note:** Not all outputs from BehavePlus version 6 have been included in Behave<sup>7</sup> at this time. These include the intermediate values calculated as part of Rothermel's fire spread equation.</i> 

### 5. **Inputs** must be entered values for <i>all</i> requested inputs
Inputs are required for both selected and automatic outputs.

- The range of valid values is shown in the input box (See example in [**Calculators**](#calculators)).
- You can change the units (English or metric) for individual inputs when entering data or for all inputs in the **Settings**.
    - The range of valid values will be updated to reflect the units used.

### 6. **Review Inputs** allows you to check the inputs to ensure they are correct and none are missing.
In both Workflows, the **Run** button remains inactive until all inputs are entered.</i>

The **Review Inputs** tab allows you to view all inputs.
It is only available in the **Guided Workflow**.

- Click on **Change Selection** to return to the correct **Input** tab to correct it. 
    - At this time, clicking the **Change Selection** button opens the original page where you can enter or update input values.

- If inputs are missing, the word **Required** ( <img width="84" height="20" alt="Warning that a required input is missing" vsrc="https://github.com/user-attachments/assets/bed9b643-9e85-42cf-9f91-0ad05cda85cc" /> ) appears next to it. 
    - Use the **Progress Bar** to return to the **Review Inputs** window. 

- When all the inputs have been entered and look correct, click **Run**. 
    - Since there is no **Review Inputs** tab in the **Standard Workflow**, the **Run** button will not appear until you have entered all inputs <u>and</u> clicked outside of the last box. 
    - This is the <u>only</u> notification that an input is missing; there is no warning label.</i>

### 7. **Review Run** allows you to preview the outputs before producing the final results.
The **Review Run** window is included with both workflows. 
- On this page, you can **Convert to Map Units** for pre-defined outputs (e.g., Spread Distance), verify that the range of outputs looks reasonable, set **Table Shading Filters**, and **Display Graph Results**.
    - To set **Table Shading Filters**, check the box under **ENABLED?** for the variables of interest and set the appropriate **MINIMUM** and **MAXIMUM** values for your analysis. 
    - When the surface fire Direction Mode **Heading, Flanking, Backing** is selected, set a entire range of desired fire behavior in the **Table Shading Filters** all three directions for outputs such as Rate of Spread and Flame Length. Behave<sup>7</sup> will identify which the conditions under which these criteria are met for each direction of spread separately. 

### 8. **Results** includes the final tables and graphs generated during the analysis.
- View **Results** by clicking **Next** on the **Review Run** page.<br>
    - Any notes added throughout the analysis appear at the top of the page. You can also **Add Notes** on this screen. 
    - Navigate through the outputs by clicking on the **Inputs**, **Output Tables**, and **Graphs** tabs or scrolling through the window.
    - Just above the output tables is a button to **Download Results Table (csv file)** so that you can use the outputs elsewhere.
- Finally, **Save** the run as a *.bp7 file, **Print** a PDF of the Results, or return **Home**, clearing all selections so that you can create a new run. <i>Note: Clicking the **Behave<sup>7</sup> logo** does the same thing as clicking on **Home**.
    - **Save** the run to use later or to share with others. You can also save a run as a template to use in the future.
    - **Print** a PDF to use as an appendix to a burn plan or as a report to share with others. The PDF will include everything on the **Results** page.
    - Click **Home** once you have saved or printed to analysis to reset Behave<sup>7</sup> for a new analysis.

## Progress Bar
There are three different **Progress Bars** at the top of the window to navigate between various sections of the workflow. You cannot click on sections connected by a light blue line until you have met the requirements (e.g., added all inputs to calculate a run). Clicking at any point on the dark blue line will take you to that section of the analysis.

#### Progress Bar: Set-up a Run
This progress bar appears when you are setting up the run. It contains three selections: **Home**, **Workflow**, and **Run Selection**.

<p align="center"><img width="221" height="50" alt="Progress Bar to set up a run" src="https://github.com/user-attachments/assets/fa9f5396-8d0c-47fc-b28b-05fd6b9060bc" /></p>

Once you have selected a **Run Type** and clicked **Next**, you will get a Progress Bar for either the Guided or Standard Workflow.

#### Progress Bar: Guided Workflow
The progress bar for the **Guided Workflow** contains five sections: **Output Selections**, **Input Selections**, **Review Inputs**, **Review Run**, and **Results**.

<p align="center"><img width="494" height="50" alt="Progress Bar for Guided Workflow" src="https://github.com/user-attachments/assets/3ce10ee6-5dff-40b2-8425-3f01df7e41f8" /></p>

#### Progress Bar: Standard Workflow
The progress bar for the **Standard Workflow** contains four sections: **Output Selections**, **Input Selections**, **Review Run**, and **Results**.
Since all inputs are on a single page, there is no need to **Review Inputs**.

<p align="center"><img width="386" height="50" alt="Progress Bar for Standard Workflow" src="https://github.com/user-attachments/assets/15399534-dbb8-4489-8f84-f3fc66d2a4ec" /></p>

## Add Notes
Documentation is a critical part of any fire behavior run. In Behave<sup>7</sup> you can **Add Notes** on any page. Notes appear in the all output and input tabs as well as the **Review Inputs**, and **Results** pages. You can also **Add Notes** on both the **Review Inputs** and **Results** pages.
- To create a note, click on the **+ Show Notes** button at the top of the screen.<br> 
- Then click on the **+ Add Notes** button on a tab.<br>
- Select a category. Categories change depending on which **Run Type** you select.
- Enter your note and **Save** it. Once they are created, notes can be edited on any page.<br>
- Edit or delete notes on the original page, **Review Inputs**, **Review Run**, or **Results**.<br>
- You can add notes to a tab even if no outputs or inputs are selected.<br>
- Notes are saved with the run and are included with the PDF when printed.<br>

# Workflows
## Guided Workflow
The following screenshots outline elements of the **Guided Workflow**.

### Four Run Types
Once you select a [**Workflows**](#workflows), the four types appear. See [**Run Types**](#run-types) for more information.
 
### Module Outputs and Notes
Outputs are requested first as shown below for Surface Only. 
 
### Module Inputs Are Based on Selected Outputs
Behave<sup>7</sup> only requests values for those inputs required to calculate selected outputs.
 
### Some Outputs Are Calculated Automatically
Some outputs are automatically calculated, such as the outputs for Surface & Mortality (below) and Surface & Crown, in which Fire Type is automatically calculated.
 
### Inputs for Mortality Are Selected by Geographic Area
Several inputs allow you to select options by category. Mortality Tree Species is provided by geographic area (GACC). This list was created by FIA staff. 
 
### Containment Resources Are Added Individually
Resources are now added individually by clicking on Add Resource. If they are not added, Behave<sup>7</sup> calculates the Minimum Fireline Production Required for Containment.
 
## Standard Workflow
Select the Standard Workflow after choosing a new run or to open a saved run. As mentioned previously, the Standard Workflow consists of two pages: Outputs and Inputs. 

## Outputs
Outputs are related to the selected Run Type and are listed in the same order as they appear in the Guided Workflow. Subheaders are colored-coded by module (Surface is green; Crown is peach; Contain is pink). The Standard Workflow contains a shorter Progress Bar since there are fewer pages. The meaning of each step has not changed. Since all inputs are on a single page, there is no Review Inputs tab.
 
The white drop-down menu at the upper right-hand side of the Working Area allows you to navigate to a specific subheader. Once you have selected the outputs, click Next.
 
## Inputs
Once the Outputs are selected, you can enter the Inputs. Most functionality of the **Guided Workflow** is retained. 
Most Inputs are entered directly.
    - You can enter a range of values by clicking on **Range Selector**.
    - Enter values for **From**, **To**, and **Steps**. The **Result** shows the calculation. Click **Insert Range** to add them to the **Values** box.

<p align="center"><img width="632" height="168" alt="InsertRange_1hFuelMoisture_Final" src="https://github.com/user-attachments/assets/467fe8cb-d3e6-48f9-9e29-f1dedad27d6f" /></p>

Some options are entered directly, and others are selected from a pick list.
- **Fuel Models** can be selected by Fuel Type and Origin. Click on **+ Show Options** lists all of the Fuel Models.
    - Fuel Types include Grass, Grass-Shrub, Shrub, Timber Understory, Timber Litter, and Slash Blowdown.
    - Origins include Standard Fuel Models (US - Anderson, Scott and Burgan), Mediterranean Fuel Models (Fernandes et al; Portugal), and Chaparral & Coastal Sage Shrub (Weise, Southern CA).
    - You can also begin typing the fuel model code (e.g., SH5), number (e.g., 145), or name in the **Search Bar** to find them.<br>
    - Click **View** to see the fuel models you have selected.
        - Click **+ Select More** or the **-** in front of a fuel model to remove it.

- **Moisture Scenarios** can be selected in the same way. Click to select a fuel model.<br>

# Calculators
The tools in BehavePlus v6 have been renamed **Calculators**, four of which are included in this release. There are also two new calculators. Five of the calculators require you to click **Compute** to get an answer. The only exception is the **1-Hour Fuel Moisture** because it is a series of drop-down lists.

- Select a **Calculator** from the list to open it. It opens in the **Working Area**. Only one Calculator can be open at a time.
-  Calculators cannot be saved at this time, so be sure to take a screenshot of it to save the results. Once you close a Calculator, the information is deleted. In the future, we plan to save these outputs with the associated run. 

<p align="center"><img width="300" height="274" alt="Select A Calculator from the list." src="https://github.com/user-attachments/assets/d78db8bc-b76f-4a73-a138-1ad1187738e5" /></p>

- **Probability of Ignition** calculates the Probability of Ignition. It is part of the Surface module, so it is available in all four Run Types.<br>
- **1-Hour Fuel Moisture** contains the same lookup tables as Fine Dead Fuel Moisture in BP v6, the IRPG, NWCG’s Fire Behavior Field Reference Guide (PMS-437), and NWCG’s Guide to Fire Behavior Assessment (PMS-437-1).<br>
- **Slope from Map Measurements** calculates the slope using map scale, map distance, contour interval, and number of contour intervals.<br>
- **Vapor Pressure Deficit** (new in B<sup>7</sup>) is commonly reported for fire danger. The higher the VPD, the drier the air. Inputs are Air Temperature and Relative Humidity.<br>
- **Relative Humidity** is calculated using Dry Bulb Temperature, Wet Bulb Temperature, and Site Elevation. It is needed to calculate **1-Hour Fuel Moisture**.
- **Safe Separation Distance and Safety Zone Size** (new in B<sup>7</sup>) uses the latest research on safety zones, including the cumulative impact of both radiant <u>and</u> convective energy transfer. Inputs include 20-ft Wind Speed, Slope, Burning Condition, and Vegetation Height. It produces the same outputs as the online [Safe Separation Distance Evaluator](https://firesafetygis.users.earthengine.app/view/ssde-en) and is included in Behave<sup>7</sup> primarily for training purposes.

<p align="center"><img width="700" height="390" alt="Calculators in Behave version 7" src="https://github.com/user-attachments/assets/7a12d9ed-c915-4ced-8f98-e5d267587600" /></p>

# Run Types
There are four different types of runs: **Surface Only**, **Surface & Crown**, **Surface & Mortality**, and [text](url). Each one is described below.

<p align="center"><img width="1000" height="945" alt="Four Modules Included in Behave version 7" src="https://github.com/user-attachments/assets/b893ad4f-7a54-4232-8490-ec6a584cf032" /></p>

## Surface Only
The **Surface Only** module includes calculations for <i>surface fire behavior</u> (e.g., probability of ignition, rate of spread, and flame length), fire size (e.g., fire area and perimeter), and <i>spotting distance</u> from a burning pile or from a wind-driven [grass] fire.
- To calculate **Maximum Spotting Distance from a Burning Pile**, do not select any fire behavior outputs. The model assumes that fire will not spread between the piles, but it can spread by spotting into receptive fuel.
- The **Maximum Spotting Distance from a Wind-Driven Surface Fire** model is only valid for grass fires. Therefore, the inputs will only include those fuel models that meet those criteria. 

## Surface & Crown
The Surface & Crown module includes calculations for surface and crown fire behavior (e.g., probability of ignition, fire type, rate of spread, and flame length), fire size (e.g., fire area and perimeter), spotting distance (from torching trees and from an active crown fire). 
- A single set of outputs for fire behavior (rate of spread and flame length) for surface and crown fire. 
- Output values are reported by Fire Type, which is an automatic output.

## Surface & Mortality
The Surface & Mortality module includes calculations for surface fire behavior (e.g., probability of ignition, rate of spread, and flame length) and first order fire effects (e.g., probability of mortality, scorch height, crown length scorched, and crown volume scorched). 
- The user selects Surface outputs of interest. 
- Mortality outputs are generated automatically and are, therefore, not shown in the Output tabs.

## Surface & Contain
The Surface & Contain module includes calculations for surface fire behavior (e.g., probability of ignition, rate of spread, and flame length) and containment (e.g., contain status, contained area, and fireline constructed). THere are two methods for estimating containment.
- 
- A new option to  Minimum Fireline Production Required for Containment has been developed, in which you do not need to enter any resources. By knowing the minimum fireline protection required, you can better identify the resources actually needed for the projected fire behavior. The method for identifying and entering resources to ensure containment is also available. Note: The Contain Status Withdrawn is now Exhausted as reported in WFIPS. This change clarifies that the resource has timed out.

# Code Updates
The code for Behave<sup>7</sup> is available in two repositories on the [**RMRS Missoula Fire Sciences Lab GitHub**](https://github.com/firelab/). Scientific code is available in the [**behave**](https://github.com/firelab/behave) repository. Code for the interface is available in [**behave-app**](https://github.com/firelab/behave-app) repository (this repository).

When we started planning development for Behave<sup>7</sup>, the code from BP v6 was reorganized into code blocks separating the scientific code from the original interface. These code blocks can be found in the [**behave**](https://github.com/firelab/behave) repository.

To ensure that Behave<sup>7</sup> Fire Modeling System contains the best available science and is consistent with other fire behavior and fire effects software, we will continue to make modifications. When such changes are made, they will appear in the [[Change Log]], along with a description of the impacts of such changes on results.

## Probability of Containment
The code for fire containment has already been updated to match that of the [Wildland Fire Investment Planning System (WFIPS)](https://research.fs.usda.gov/firelab/products/dataandtools/wildland-fire-investment-planning-system-wfips).

