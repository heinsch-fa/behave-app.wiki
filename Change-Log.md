# Introduction
Behave version 7 is undergoing active development as we continue to add both existing elements from BehavePlus v6 (BP v6), aspects of the First Order Fire Effects Model (FOFEM) and additional new functionality. Behave<sup>7</sup> is a Minimum Viable Product as it has enough features enough core features to be usable by early adopters while ensuring that the outputs are accurate. Since there are frequent updates, please check the the [Latest Release](https://github.com/firelab/behave-app/releases/latest) page to ensure you have the latest version. The seven documents, including this one, listed in the right-hand panel and at the bottom of the page provide information related to Behave<sup>7</sup>.

Your first level of technical support is provided through your local support channels, particularly with respect to local parameters for use in fire behavior modeling and the types of analyses used most often. Primary user support for Behave<sup>7</sup> installation and use is provided by the Interagency Incident Applications HelpDesk: (https://iiahelpdesk.nwcg.gov/). The HelpDesk is available for help with software issues only and cannot answer fire behavior questions. The [[Frequently Asked Questions (FAQs)]] page has answers to the most common questions we receive. Finally, if these sources may not be able to answer your questions, or if you find a bug, contact the project co-leads: Faith Ann Heinsch, ([faith.heinsch@usda.gov](mailto:faith.heinsch@usda.gov)) or LaWen Hollingsworth ([lawen.t.hollingsworth@usda.gov](mailto:lawen.t.hollingsworth@usda.gov)).

# Summary of Changes, Behave Version 7.1.5

### Table Shading Filters Were Updated
- When the Direction Mode is **Heading, Flanking, Backing**, the same Table Shading Filter criteria are applied to results for <u>all three directions of spread</u>. Before, there were different criteria for each rate of spread, making it impossible to apply a single set of criteria. 
    - The minimum and maximum allowable values for the filters include the <u>combined outputs</u> from all three direction modes. 
    - This makes it easier for users to specify a desired range for fire behavior (e.g., rate of spread or flame length), while Behave<sup>7</sup> identifies conditions in all spread direction(s) that meet these criteria.
In the example shown below, Flame Length must be less than or equal to 7 ft, and Fire Area must be less than or equal to 1200 acres. 

<p align="center"><img width="480" height="230" alt="Criteria for Table Shading Filters" src="https://github.com/user-attachments/assets/f641b4a9-1ab8-44a7-8a3d-ca2f3dab7be1" /></p><br>

- The style for the Table Shading Filter has been updated to make it easier to read. 
    - A green circle with a white checkmark identifies outputs that meet all relevant criteria, while a red circle with a white X identifies outputs that do not meet the specified criteria. 
    - Outputs that do not meet these criteria are marked with a red circle. Related outputs are also marked with a red circle.
        - Heading fire behavior does not meet those conditions if the 1-hr Fuel Moisture is 5%, or if the 1-hr Fuel Moisture is 10% and the 20-Foot Wind Speed is 10 mi/h or more because the Flame Length values exceed the threshold. 
        - Flanking fire behavior does not meet those criteria if 1-hr Fuel Moisture is 5% and the 20-Foot Wind Speed is 10 mi/h or more. 
        - Backing fire behavior (not shown) met all criteria. 
        - Criteria for Fire Perimeter and Fire Area are the same as for Heading Fire Behavior since Heading Rate of Spread is an input to these calculations, but Flanking ROS and Backing ROS are not.

<p align="center"><img width="960" height="398" alt="Results from Table Shading Filter for Rate of Spread and Flame Length" src="https://github.com/user-attachments/assets/ed915ce0-236f-4ad5-aeb5-362f4adf8bb3" /></p>

- Table Shading Filter Values Include Decimals. 
    - Decimals can be added to the criteria for **Table Shading Filters**, even if outputs are rounded to the nearest whole number (no decimals). Behave<sup>7</sup> stores the actual value in the background regardless of what is displayed. Therefore, it can identify if a use criteria that contain a decimal.
    - Rounding results in the **Table Shading Filters** also apply to the Output Tables, providing consistency among results.
- There is consistency between the Table Shading Filters and Output tables when results are rounded to the nearest number.
    - This was especially noticeable when outputs appeared as "<1" since values that were < 0.5 were considered to be "0" by the Table Shading Filter and values > 0.5 were considered to be "1". This led to values of "<1" potentially having different table shading with no context, even though they looked the same.

## Results Display
- When **Surface & Crown Results** include **Fire Type**, Output Tables have an Optional color code, based on whether a fire is Surface, Torching, or Crowning.
    - **Color by: Fire Type** is selected by default. To turn it off, click on the white button below Table Settings.
- Results now have distinct **Table Settings** and **Graph Settings**. 
- Graph Settings have been moved to the Results page
- When **three inputs have multiple values**, Output Tables  colors are updated to make them easier to distinguish. 
    - This also applies when the Direction Mode is set to **Heading, Flanking, Backing**.
- If a result is less than one, it appears as "<1". This only applies to outputs that have whole numbers. 
    - If you want to see values less than one (e.g., 0.1, 0.6), adjust the number of decimal places in **Settings > General Units**.
- **Map Units** appear in a separate Output Table, when enabled, making them easier to find and share.
- When all Inputs have a single value (single-ranged Inputs), Output Tables show the Outputs as the rows by default, instead of columns.
- The "**CSV Download**" option has been moved above Output Tables and appears as a single button.
- **Graph axes** are updated to always be above the maximum value
- The **Graph Legend** is no longer displayed for single ranged Inputs
- specific updates: **Surface & Contain Workflow** 
    - The **Contained Acres** diagram is automatically generated when the Contain Mode is set to **Calculate Minimum Production Rate**.
    - When the Contain Mode is set to **Add Resources**, the **Minimum Fireline Production Rate Summary Table** no longer appears in Results.
    
## Worksheet Updates
- When **Wind-Driven Surface Fire** is an Output, the worksheet appropriately now says "Fuel Model" and not "Flame Length".
- The **Standard Worksheet** display was updated for easier reading and to create consistency with the Guided workflow.
- In **Contain**, Elapsed Time is now Fire Size at Report, with acres or hectares as accepted inputs.
- In **Surface & Crown**, Heading is the default Direction Mode and is displayed with the inputs. This cannot be changed because of assumptions built into the crown fire models.
- **Worksheet headers** will always show Surface first, making them consistent with the workflows.
- Bug fixes
    - In the **Guided workflow**, Fire Behavior will always appear in results and be calculated, even if the sub-module is not selected.
    - If the Fuel Moisture option "**Dead, Live Herb, and Live Woody Categories**" is selected, a Dead Moisture Input must always be entered since all standard fuel models contain at least one dead fuel category.

## Notes Updates
- Notes now have a **drop-down menu** option for Categories. 
    - Notes are not required, but are highly recommended,
    - **Categories** are dependent on workflow.
   - You can still choose "**Other**" with a write-in options. 
 - Notes can now be added to the **Review Run** and **Results** pages.
- You can now use the "enter" key to add **New Lines to Notes**.

## Additional Bug Fixes & Updates
- All **Calculators** show <i>Validations</i> for the range of allowable input values.
- The default Elevation Difference in the **1-HR Fuel Moisture calculator** is set to Level.
- The **General Units** categories in Settings no longer allow inappropriate or extraneous options.