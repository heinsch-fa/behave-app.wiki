# Introduction
Behave version 7 is undergoing active development as we continue to add both existing elements from BehavePlus v6 (BP v6), aspects of the First Order Fire Effects Model (FOFEM) and additional new functionality. Behave<sup>7</sup> is a Minimum Viable Product as it has enough features enough core features to be usable by early adopters while ensuring that the outputs are accurate. Since there are frequent updates, please check the the [Latest Release](https://github.com/firelab/behave-app/releases/latest) page to ensure you have the latest version. The seven documents, including this one, listed in the right-hand panel and at the bottom of the page provide information related to Behave<sup>7</sup>.

Your first level of technical support is provided through your local support channels, particularly with respect to local parameters for use in fire behavior modeling and the types of analyses used most often. Primary user support for Behave<sup>7</sup> installation and use is provided by the Interagency Incident Applications HelpDesk: (https://iiahelpdesk.nwcg.gov/). The HelpDesk is available for help with software issues only and cannot answer fire behavior questions. The [[Frequently Asked Questions (FAQs)]] page has answers to the most common questions we receive. Finally, if these sources may not be able to answer your questions, or if you find a bug, contact the project co-leads: Faith Ann Heinsch, ([faith.heinsch@usda.gov](mailto:faith.heinsch@usda.gov)) or LaWen Hollingsworth ([lawen.t.hollingsworth@usda.gov](mailto:lawen.t.hollingsworth@usda.gov)).

# Summary of Changes, Behave Version 7.1.5

### Table Shading Filters Were Updated
- When the option for **Heading, Flanking, Backing** is the selected direction of spread (Direction Mode), Table Shading Filters apply to <u>all three directions of spread combined</u> rather than to each spread direction individually. 
    - The minimum and maximum allowed for the filters are a result of the <u>combined outputs</u> from all three direction modes.
    - This makes it easier for users to specify the desired rate of spread, while the software identifies to conditions in each spread direction(s) under  which these criteria are met. 
- The style for the Table Shading Filter has been updated to make it easier to read. 
    - A green circle with a white checkmark identifies conditions that meet all relevant outputs, while a red circle with a white X identifies one or more outputs that did not meet the specified criteria

- Table Shading Filter Values Include Decimals. 
    - Decimals can be added to the criteria for Table Shading Filters, even if they have not been applied to the outputs.
    - Rounding results in the Table Shading Filters also apply to the Output Tables, providing consistency among results.



### There is consistency between rounding results in the Output Tables and the Filters

## Results Display
- When Results include **Fire Type**, the Output Tables have an Optional color code, based on whether a fire is Surface, Torching, or Crowning
- The Results now have distinct **Table Settings** and **Graph Settings**. 
-- Graph Settings have been moved to the Results page
- When **three-ranged inputs** are provided, the Output Table colors are updated to make them easier to distinguish. This also applies to Heading, Flanking, Backing.
- If a result is less than one, then it appears as "<1". This applies only to outputs that have whole numbers. If you still wish to see a decimal, this can be adjusted in the settings
- **Map Units** appear in a separate Output Table, when enabled
The default Output Tables for single-ranged Inputs show the Outputs as the rows, instead of columns
The "CSV Download" option is now a clear button and appears above the Output Tables
Graph axes are updated to always be above the maximum value
The Graph Legend for single ranged Inputs no longer displays
Contain specific updates
The Contained Acres diagram is an automatic output when the Contain Mode is Calculate Minimum Production Rate
When the Contain Mode is Add Resources, the Minimum Fireline Production Rate Summary Table no longer appears in Results
Worksheet Updates

When Wind-Driven Surface Fire is an Output, the worksheet appropriately now says "Fuel Model" and not "Flame Length"
Standard Worksheet display are updated for easier reading and to create consistency with the Guided workflow
In Contain, Elapsed Time is now Fire Size at Report, with acres or hectares as accepted inputs
Heading is now displayed as pre-selected for Direction Mode in Surface & Crown
The order of the title in the Worksheet header always shows Surface first
Bug fixes
In the Guided workflow, Fire Behavior will always appear in results and be calculated, even if the sub-module is not selected
Dead, Live Herb, and Live Woody Categories" will always have a Dead Moisture input
Notes Updates

Notes now have a drop-down menu option for categories. You can still choose "Other" with a write-in options. Categories are dependent on run types
Notes can now be added to the Review Run and Results pages
New lines can be added to Notes
Additional Bug Fixes & Updates

Validations have been added to the Calculators to see valid min/max inputs
The default Elevation Difference in the 1-HR Fuel Moisture calculator is set to Level.
Units in the Settings no longer show inappropriate or extraneous options