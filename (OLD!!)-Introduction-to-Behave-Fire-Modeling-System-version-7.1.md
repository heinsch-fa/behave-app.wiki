# Introduction
Behave<sup>7</sup> is a self-contained program that calculates fire behavior and fire effects. The software is driven by Amazon Corretto, allowing users to run Behave<sup>7</sup> on **Windows**, **macOS**, and **Linux**. See **[[Installation Instructions]]** for more information.

To open Behave<sup>7</sup>, navigate to the location where you saved the program (ZIP or JAR) file (e.g, **C:\Workspace\Behave7**). It can take a couple of minutes for Behave<sup>7</sup> to load, so please be patient.
- If you are using the **ZIP** file, double-click on the file **Behave7.exe**.
- If you are using the **JAR** file, navigate to the app folder and click on **behave7.jar**.

<p align="center"><img width="900" height="241" alt="File names for ZIP and JAR files end in EXE and JAR, respectively" src="https://github.com/user-attachments/assets/9428ed5a-de62-4a19-8105-4f690790f7f9" /></p>

Everything has been redesigned to provide a modern interface, easier navigation, updated code, and new calculation methods. Given the many changes – both major and minor, we have created this wiki to introduce you to Behave<sup>7</sup>. Pages are linked on the right-hand side and at the bottom of each wiki page. The [**Behave website**](https://www.frames.gov/behave/home) contains additional information, including links to videos from past webinars. <i><b>Note:</b> To open the website in a new window, click <b>Ctrl</b> and then the link.</i>

Changes are organized as follows.
<i>**Note: [Creating an Analysis](#creating-an-analysis)** provides a general overview and links to more detailed information, including screenshots, in [**The Nitty Gritty**](#the-nitty-gritty).</i>

- [**Interface**](#interface)
- [**Creating an Analysis**](#creating-an-analysis)
- [**The Nitty Gritty**](#the-nitty-gritty)
    - [**Workflows**](#workflows)
    - [**Run Types**](#run-types)
    - [**Outputs**](#outputs)
    - [**Inputs**](#inputs)
    - [**Documentation**](#documentation)
- [**Calculators**](#calculators)
- [**Code Updates**](#code-updates)

Most links take you to another locations on this page. Links to external sources are accompanied by the following statement:
<i><b>Note:</b> To open the website in a new window, click <b>Ctrl</b> and then the link.</i>

# Interface
Behave<sup>7</sup> has been completely redesigned to give users a simpler interface for users. Our goal is to make the software as easy to navigate as possible, allowing users the ability to select from several different workflows.<br> 

## Navigating through the System 
There are four sections to the interface: **Header**, **Left Panel**, **Working Area**, and **Right Panel**. The first image below shows the layout of the panels. The second image is the Behave window. Numbers are used to match elements in the window with the descriptions following it.<br>

<p align="center"><img width="600" height="401" alt="Behave7_HomeScreen_Map" src="https://github.com/user-attachments/assets/4f97a385-8321-43d4-9b87-3fca9258b550" /></p>

<p align="center"><img width="900" height="602" alt="Behave version 7 Home Screen with numbers marking elements described below" src="https://github.com/user-attachments/assets/19e8dbee-841a-46e9-ba58-b63850d870d0" /></p>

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
        - For consistency between systems, we will use the FlamMap [**Custom Fuel Model File format**](https://owfflammaphelp62.firenet.gov/FileTypes/PU_Custom_Fuel_Model_File.htm) and the FlamMap [**Initial Fuel Moistures File format**](https://owfflammaphelp62.firenet.gov/FileTypes/PU_Initial_Fuel_Moistures.htm). <i><b>Note:</b> To open the websites in a new window, click <b>Ctrl</b> and then the link.</i>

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

## Creating an Analysis
Before beginning any analysis, identify the question you are trying to answer. Which fire behavior or fire effects outputs can help you answer that question? Once you have identified the outputs you need, you can begin an analysis.

### 1. Getting Started 
<i>**Behave<sup>7</sup> is not backwards compatible**</i>; only Behave<sup>7</sup> files can be opened.<br>
<i>**Note:** It is tedious, but you can recover data from BehavePlus version 6 files (*.bpr) files. Since the files are actually XML files, you can open them in Notepad, Microsoft XML Notepad, or an online XML viewer. While it is better to start from scratch with a new run, this may help you recover information you cannot otherwise retrieve. Remember, however, that answers obtained using Behave<sup>7</sup> are likely different from those calculated using BehavePlus version 6.</i>

- To create a Behave<sup>7</sup> Run, select either a **New Run** or **Open an existing run** and click **Next**. 

<p align="center"><img width="700" height="354" alt="Select New or Existing Run" src="https://github.com/user-attachments/assets/3bdfd4e6-f16f-4806-97ca-364af6f6c220" /></p>

### 2. Select a Workflow
The [**Workflow**](#workflows) determines how you will navigate through the run.

There are currently two Workflows: [**Guided Workflows**](#guided-workflow) and [**Standard Workflows**](##standard-workflow).

- The **Guided Workflow** was created to introduce new users to Behave<sup>7</sup> and provide a sequential approach for analyzing fire behavior. 
- The **Standard Workflow** was created for users who have used BehavePlus version 6 and the BehavePlus v6 worksheet.<br>

- Select a Workflow and click **Next**.

### 3. **Run Type** 
[**Run Types**](#run-types) determine what is included in the analysis and which outputs are available as part of that analysis.

Current [**Run Types**](#run-types) include: **Surface**, **Surface & Crown**, **Surface & Mortality**, and **Surface & Contain**.

<p align="center"><img width="700" height="473" alt="Select a Run" src="https://github.com/user-attachments/assets/53304999-469c-4fb0-94a5-f57f4383e869" /></p>

For best practice document the assumptions and limitations associated with the run by adding [**Documentation**](#documentation), called Notes in Behave<sup>7</sup>.

- Select a **Run Type** and click **Next**.

### Navigating through a Run
The two Workflows are slightly different, and therefore, there are differences in how to navigate through them. 

In general, you can use the **Back** and **Next** buttons at the bottom of the window to navigate to the next tab or screen, one at a time.
You can also use the Outputs and Inputs tabs in the upper right-hand corner of the run, and the Progress Bar.

<p align="center"><img width="249" height="40" alt="Back and Next Buttons" src="https://github.com/user-attachments/assets/6d6aadd6-0a37-40f6-ae3c-9a38d4ded245" /></p>

### 4. **Outputs**
Once you select a **[Run Type](#run-types)**, all associated **Outputs** are shown. 

- Select **Outputs** of interest. 
    - [**Outputs**](#outputs) are identified by module, which is indicated by a change in color.
    - Some outputs are automatically selected and do not appear in the selection list. 
        - Automatic outputs are always calculated if a given module is selected. 
        - These are mainly related to mortality and containment.

- The outputs you select determine which inputs are required, and you <u>must</u> select at least one **Output** before you can view the **Inputs**.
<i>**Note:** Not all outputs from BehavePlus version 6 are available in Behave<sup>7</sup> at this time. These include the intermediate values calculated as part of Rothermel's fire spread equation.</i> 

### 5. **Inputs**
Inputs must be entered for <u>all</u> automatic and selected outputs. Enter single values for most inputs, while you can select a range of values for one to three inputs (e.g., Fuel Model, 1-Hr Fuel Moisture, and Wind Speed (Midflame or 20-ft)).

- The range of valid values is shown in the input box (See [**Inputs**](#inputs)).
- You can change the units (English or metric) for individual inputs when entering data or for all inputs in the **Settings**.
    - The range of valid values will be updated to reflect the units used.

In the **Guided Workflow**, click **Next** to view the **Review Inputs** screen and verify that all inputs have been entered.

In the **Standard Workflow**, click **Run** to calculate the run and view the **Review Run** page. <i>***Note:** The **Run** button remains inactive until all inputs are entered.</i>
- Since there is no **Review Inputs** tab in the **Standard Workflow**, the **Run** button will not appear until you have entered all inputs <u>and</u> clicked outside of the last box. This is the <u>only</u> notification that an input is missing; there is no warning label.</i>


### 6. **Review Inputs**
The **Review Inputs** tab allows you to view all inputs and is only available in the [**Guided Workflow**](#guided-workflow).
This page allows you to see all inputs on a single page to verify that they are correct and that none are missing. 

If inputs are missing, the word **Required** ( <img width="84" height="20" alt="Warning that a required input is missing" vsrc="https://github.com/user-attachments/assets/bed9b643-9e85-42cf-9f91-0ad05cda85cc" /> ) appears next to it. 

At this time, you cannot edit values on the **Review Inputs** page. 
- Click on **Change Selection** to return to the correct **Input** tab and correct the input values. 
- Once the input values have been corrected, use the **Progress Bar** to return to the **Review Inputs** window. 

- When all the inputs have been entered and look correct, click **Run** to open the **Review Run** page. 

### 7. **Review Run**
The **Review Run** window is included with both workflows and allows you to preview [**Outputs**](#outputs) before producing the final results.

- On this page, you can do the following.
    - **Table Settings** (Off by default)
        - Convert distance (e.g., Spread Distance) to map units using **Convert to Map Units**.
        - Verify that the range of outputs looks reasonable
        - Set **Table Shading Filters**
  - **Show Graphs **  (On by default)
        - **Display Graph Results**.
    - Modify additional **Table Settings** on the **Results** page.

See [**Review Run**](#review-run) in [**The Nitty Gritty**](#the-nitty-gritty) for more information on setting these options. You can modify specific aspects of the tables and graphs on the **Results** page.

### 8. **Results**
The Results page shows a table of inputs used and outputs. The outputs include a downloaded CSV file, tables, and graphs generated as a result of the analysis. Any notes added throughout the analysis appear at the top of the page. Add additional notes specific to the results by clicking on [**+ Show Notes**](show-notes).

- View **Results** by clicking **Next** on the **Review Run** page.
    - Navigate through the outputs by clicking on the **Inputs**, **Output Tables**, and **Graphs** tabs or scrolling through the window.
    - Just above the output tables is a button to **Download Results Table (csv file)** to save all of the results in a comma-delimited format.

- Finally, you can return **Home**, **Save**, or **Print**the Run. or return **Home**. 
    - Click **Home** to clear all selections <u>after</u> you have saved or printed the analysis.
        - Clicking on **Home** resets Behave<sup>7</sup> for a new analysis. <i>Note: Clicking the **Behave<sup>7</sup> logo** does the same thing as clicking on **Home**.
    - **Save** the run as a *.bp7 file to use later or to share with others. You can also save a run as a template to use in the future.
    - **Print** a PDF to use as an appendix to a burn plan or as a report to share with others. The PDF will include everything on the **Results** page.

# The Nitty Gritty

## Workflows
The **Workflow** determines how you navigate through a run. The [**Guided**](#guided-workflow) and [**Standard**](#standard-workflow) Workflows are described below.

<p align="center"><img width="700" height="364" alt="Select Guided or Standard Workflow" src="https://github.com/user-attachments/assets/55c07ff5-4b12-4457-82b3-b8d6ab785200" /></p>

### Guided Workflow
The **Guided Workflow** was created to introduce new users to Behave<sup>7</sup> and provide a sequential approach for analyzing fire behavior. 

- There are multiple pages within both **Outputs** and **Inputs**. Each **Run Type** is designed in the same way but limits users to using specific outputs.
- You can navigate through a run using one of three methods.
    - Combine the **Back** and **Next** buttons with the tabs at the top of the window to navigate through **Outputs** (e.g., Fire Behavior) and **Inputs** (e.g., Fuel Model) sequentially and view every page of the run. 
    - Use the tabs at the top of each page to view only the categories that you want to view in **Outputs** or and **Inputs** you want to view.
    - The [**Outputs**](#outputs) and [**Inputs**](#inputs) tabs in the upper right-hand corner of the **Working Area** allow you to switch between the two types of variables.

###  Standard Workflow
The **Standard Workflow** was created for users who have used BehavePlus version 6 and the BehavePlus v6 worksheet.<br>

There **Standard Workflow** contains two pages: **Output Selections** and **Input Selections**.
- The **Run Type** is part of the page name (e.g., Surface & Crown Outputs, Surface & Crown Inputs)
- Navigation is similar to the **Guided Workflow** with one exception. Within the **Outputs** or **Inputs** page, you can either scroll down the page or use the drop-down menu below the Outputs and Inputs tabs to view a different next category.

Regardless of the Workflow selected, a [**Progress Bar**](#progress-bar) located at the top of the window allowing you to quickly view sections of the analysis you have already completed. 

<i>**Note:** Runs can be opened with either Workflow, regardless of how they were created. In other words, a run created with the Standard Workflow can be opened with the Guided Workflow and vice versa.</i>

### Progress Bars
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

## Run Types
Once you select a [**Workflows**](#workflows), you will select a **Run Type**: **Surface Only**, **Surface & Crown**, **Surface & Mortality**, and [text](url). Each one is described below. Behave7 only requests input values required to calculate outputs you have selected. Available outputs are based on Run Type you select. Some outputs are selected automatically and will always be calculated for a given Run Type.

<p align="center"><img width="900" height="900" alt="Modules_Colors_Final" src="https://github.com/user-attachments/assets/24f965f2-0dd0-495f-8464-d4e7cb055b3d" /></p>

### Surface Only
The **Surface Only** module includes calculations for <i>surface fire behavior</u> (e.g., probability of ignition, rate of spread, and flame length), fire size (e.g., fire area and perimeter), and <i>spotting distance</u> from a burning pile or from a wind-driven [grass] fire.
- To calculate **Maximum Spotting Distance from a Burning Pile**, do not select any fire behavior outputs. The model assumes that fire will not spread between the piles, but it can spread by spotting into receptive fuel.
- The **Maximum Spotting Distance from a Wind-Driven Surface Fire** model is only valid for grass fires. Therefore, the inputs will only include those fuel models that meet those criteria. 

### Surface & Crown
The Surface & Crown module includes calculations for surface and crown fire behavior (e.g., probability of ignition, fire type, rate of spread, and flame length), fire size (e.g., fire area and perimeter), spotting distance (from torching trees and from an active crown fire). 
- A single set of outputs for fire behavior (rate of spread and flame length) for surface and crown fire. 
- Output values are reported by Fire Type, which is an automatic output.

### Surface & Mortality
The Surface & Mortality module includes calculations for surface fire behavior (e.g., probability of ignition, rate of spread, and flame length) and first order fire effects (e.g., probability of mortality, scorch height, crown length scorched, and crown volume scorched). 
- The user selects Surface outputs of interest. 
- Mortality outputs are generated automatically and are, therefore, not shown in the Output tabs.

### Surface & Contain
The Surface & Contain module includes calculations for surface fire behavior (e.g., probability of ignition, rate of spread, and flame length) and containment (e.g., contain status, contained area, and fireline constructed). There are two methods for estimating containment.
- There is a new option to calculate **Minimum Fireline Production Required for Containment*. Providing basic information, you can estimate the minimum fireline production needed to contain the fire. With this information, you can better determine which contingency resources are needed for the projected fire behavior. 
- You can also calculate containment based on the type and number of resources available. <i>**Note:** A **Contain Status** of <u>Withdrawn</u> is now <u>Exhausted</u> as was reported in WFIPS. This change more clearly indicates that the resource has timed out.</i>

## Outputs
**Outputs** are related to the selected Run Type and are listed in the same order as they appear in both Workflows. In the **Guided Workflow**, outputs appear on several pages by category. In the **Standard Workflow**, all outputs appear on the same page.
- Outputs appear in the same order in both workflows.
- Sub-headers are colored-coded by module (Surface is green; Crown is peach; Contain is pink). The **Standard Workflow** contains a shorter Progress Bar since there are fewer pages. The meaning of each step has not changed. Since all inputs are on a single page, there is no Review Inputs tab.
 
The white drop-down menu at the upper right-hand side of the Working Area allows you to navigate to a specific sub-header. Once you have selected the outputs, click **Next**.
 
## Inputs
Once the **Outputs** are selected, you can enter the **Inputs**. Most functionality of the **Guided Workflow** is retained. 
- Most values are entered directly.
    - You can enter a range of values by clicking on **Range Selector**.
    - Enter values for **From**, **To**, and **Steps**. The **Result** shows the calculation. Click **Insert Range** to add them to the **Values** box.

<p align="center"><img width="632" height="168" alt="Insert Range of 1 hour Fuel Moisture" src="https://github.com/user-attachments/assets/467fe8cb-d3e6-48f9-9e29-f1dedad27d6f" /></p>

- Other Inputs can be selected from a pick list or a drop-down menu.
- **Fuel Models** can be selected by Fuel Type and Origin. Click on **+ Show Options** lists all of the Fuel Models.
    - Fuel Types include Grass, Grass-Shrub, Shrub, Timber Understory, Timber Litter, and Slash Blowdown.
    - Origins include Standard Fuel Models (US - Anderson, Scott and Burgan), Mediterranean Fuel Models (Fernandes et al; Portugal), and Chaparral & Coastal Sage Shrub (Weise, Southern CA).
    - You can also begin typing the fuel model code (e.g., SH5), number (e.g., 145), or name in the **Search Bar** to find them.<br>
    - Click **View** to see the fuel models you have selected.
        - Click **+ Select More** or the **-** in front of a fuel model to remove it.

- **Moisture Scenarios** can be selected in the same way. Click to select a fuel model.<br>

## Results
There are two pages associated with the Results: "Review Run" and "Results. Both are described in more detail below.

### **Review Run**
The **Review Run** window is included with both workflows and allows you to preview [**Outputs**](#outputs) before producing the final results. This page was described previously. Below are the steps required to set up **Convert to Map Units**, **Table Shading Filters**, and **Showing Graphs**.

- **Convert to Map Units** option is turned <u>off</u> by default. 
    - To calculate map units, check the box to the left of the title.
    - Select Map Units of inches (in, English) or centimeters (cm, metric). 
    - Set the **Map Representative Fraction**. For topography maps such as the 7.5-Minute Quadrangles (scale = 1:24000)
    - Inputs look like those shown below, with the **Map Units** set to inches and the **Map Representative Fraction (1:x)** set to 24000.

<p align="center"><img width=380" height="100" alt="Convert To Map Units" src="https://github.com/user-attachments/assets/b7038f19-cf51-4697-b3f0-f88197ed3f9b" /></p>

- **Table Shading Filters** are turned <u>off</u> by default. To set **Table Shading Filters**, first check the box under **ENABLED?** ( <img width="21" height="20" alt="Table Shading Enabled " src="https://github.com/user-attachments/assets/b9d0354a-5bf4-4f58-b5f3-289820327083" /> ) for the variables of interest and set the appropriate **MINIMUM** and **MAXIMUM** values for your analysis. 
    - In **Run Types** **Surface Only** and **Surface & Mortality**, you can select the surface fire Direction Mode **Heading, Flanking, Backing**.
    - If selected, you should set the entire range of desired fire behavior in the **Table Shading Filters** regardless of Direction Mode.
    - Behave<sup>7</sup> will identify which the conditions under which these criteria are met for each direction of spread separately.
    - To prevent misinterpretation, only **Outputs** affected by the calculations will have table shading. This differs from BehavePlus version 6.
    - An example is shown below in which **Flame Length** must be less than or equal to 7 feet and **Fire Area** must be less than or equal to 1200 acres. <i>**Note: **This is only an example. It is rare to set Table Shading based on Fire Area.</i>

<p align="center"><img width="558" height="200" alt="Table Shading Criteria set for Flame Length and Area" src="https://github.com/user-attachments/assets/92a7764c-1ed7-4366-b5f5-af9a28e1a9e8" /></p>

- **Display Graph Results** is turned <u>on</u> by default.
    - This setting determines if graphs will be printed or not.
    - Modify **Graph Settings** on the **Results** page.

<p align="center"><img width="200" height="75" alt="Show Graphs" src="https://github.com/user-attachments/assets/72370dee-ead1-4ef7-96d0-5b3a5acedf9c" /></p>

## Documentation
Documentation is a critical part of any fire behavior run. In Behave<sup>7</sup> you can add notes by clicking on **+ Show Notes** on any page. Notes appear in the all output and input tabs as well as the **Review Inputs**, and **Results** pages. You can also **Add Notes** on both the **Review Inputs** and **Results** pages.
- To create a note, click on the **+ Show Notes** button at the top of the screen.<br> 
- Then click on the **+ Add Notes** button on a tab.<br>
    - Select a category. Categories change depending on which **Run Type** you select.
    - Enter your note and **Save** it. Once created, notes can be edited on any page, including **Review Inputs**, **Review Run**, or **Results**.
- You can add notes to a tab even if no outputs or inputs are selected.
- Notes are saved with the run and are included with the printed PDF as documentation.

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

# Code Updates
The code for Behave<sup>7</sup> is available in two repositories on the [**RMRS Missoula Fire Sciences Lab GitHub**](https://github.com/firelab/). Scientific code is available in the [**behave**](https://github.com/firelab/behave) repository. Code for the interface is available in [**behave-app**](https://github.com/firelab/behave-app) repository (this repository).

## Code Blocks
When we started planning development for Behave<sup>7</sup>, the code from BP v6 was reorganized into code blocks separating the scientific code from the original interface. These code blocks can be found in the [**behave**](https://github.com/firelab/behave) repository.

To ensure that Behave<sup>7</sup> Fire Modeling System contains the best available science and is consistent with other fire behavior and fire effects software, we will continue to make modifications. When such changes are made, they will appear in the [[Change Log]], along with a description of the impacts of such changes on results. Major changes will be retained in the [[Summary of Changes]] (under construction) that contains all changes from DOS BEHAVE, BehavePlus Fire Modeling System versions 1-6, and Behave Fire Modeling System version 7.

## Probability of Containment
The code for fire containment has already been updated to match that of the [Wildland Fire Investment Planning System (WFIPS)](https://research.fs.usda.gov/firelab/products/dataandtools/wildland-fire-investment-planning-system-wfips).

