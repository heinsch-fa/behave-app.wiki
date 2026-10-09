**Think you found a bug in Behave<sup>7</sup>?**
* Check the **Known Bugs** below and the **[[Frequently Asked Questions (FAQs)]]** page to make sure the problem has not been reported or resolved.
* If it hasn't, contact the **[IIA HelpDesk](https://iiahelpdesk.nwcg.gov/)**.
   * Be prepared to provide a detailed description of the issue and send screenshots that help describe the issue. 
   * If possible, describe what you were doing in Behave when you found the issue.

<img src="https://placehold.co/800x200/596d30/596d30/png" width="100%" height="5" alt="divider">

## <img width="88" height="66" alt="ComputerBug_20261007" src="https://github.com/user-attachments/assets/86138558-7fff-4ba3-97e2-31f60e1343f2" /> Known Bugs, Behave Version 7.1.5 

---
> [!NOTE]
> 💡 **Interpreting the Bug Reports** 
>
> * Click on the title to view more information about a bug. Click on the title again to collapse the section.
> * If a module is listed in the title, we believe the bug only affects that module.
> * If no module is listed, the bug affects something in every module.
> * If a bug has been scheduled for resolution, the **Status** will show the version number.
> * If a bug has not yet been scheduled for resolution, the **Status** will be _Reported_. This only means it has not yet been added to the development calendar.
---

<details>

_<summary>**Multiple Modules:** Scrolling through selections for Fuel Model and GACC</summary>_

* **Description:** Select values in the the **Fuel Model** or **GACC** categories and scroll part of the way through the list. When you select a new category, you will see the middle of the list.
* **Reported:** June 11, 2026
* **Status:** Scheduled to be fixed in v7.1.6
* **Workaround**: There is no workaround for this bug.

</details>

<details>

_<summary>**Surface Only, Surface & Mortality:** Units for Fireline Intensity are “Null” in the Table Shading Filters</summary>_

* **Description:** On the Review Run tab, Fireline Intensity (FLI) shows units as "null" when **Direction Mode** is set to _Heading_ or _Direction of Interest_ <u>and</u> _Fireline Intensity_ is selected as an Output. Fireline Intensity in the Direction of Interest includes units. _**Note:** Fireline Intensity is calculated for a Heading fire unless otherwise specified._ To see the error, click on [this link](https://github.com/user-attachments/assets/a1022933-3d45-42cb-a57c-c80f910f761d) and view the areas highlighted yellow. _**Note:** To open the link in a new window, click **Ctrl** and then the link._
* **Reported:** August 18, 2026
* **Status:** Scheduled to be fixed in v7.1.6
* **Workaround**: Output tables and graphs show the correct units for Fireline Intensity. Continue to use it as desired. Default units for FLI are Btu/ft/s (English) or kW/m (metric).

<img width="1021" height="960" alt="Error, Fireline Intensity Units do not show in Review Inputs tab." src="https://github.com/user-attachments/assets/a1022933-3d45-42cb-a57c-c80f910f761d" />

</details>

<details>

_<summary>**Settings:** Missing or incorrect units</summary>_

* **Description:** In **Settings**, some variable domains include incorrect or incomplete unit setsm. If you select an incorrect unit, it will not appear in the worksheet.
* **Reported:** June 17, 2026
* **Status:** Scheduled to be fixed in v7.1.6
* **Workaround**: If it is an input, create a run and look at the dropdown menu to the right of a variable to view the associated list of units. Select only those that make sense for the input (for example, DBH = in, cm) or the module. There is no workaround for output variables.

<p align="center">
<img width="500" height="156" alt="Finding Valid Units for Input Variables" src="https://github.com/user-attachments/assets/5ba7b41c-0d25-4d1b-966c-46134e1e42e9" />
</p>

</details>

<details>

_**<summary>Settings are saved between versions</summary>**_

* **Description:** If you update Settings in a version of Behave, these preferences may be used in later versions.
* **Reported:** October 01, 2026
* **Status:** Scheduled to be fixed in v7.1.6
* **Workaround**: There is no workaround for this bug.

</details>

<details>

_**<summary>Surface & Contain: Individual Resources are plural</summary>**_

* **Description:** In Surface & Contain, the Individual Resources show as plural (for example, “Resources #1”, “Resources #2”)
* **Reported:** March 03, 2026
* **Status:** Scheduled to be fixed in v7.1.6
* **Workaround**: There is no workaround for this bug.

</details>

<details>

_**<summary>Surface & Mortality: Multiple tables are created for fire behavior outputs</summary>**_

* **Description:** In Surface & Mortality, if you select more than one Mortality tree species, the Fire Behavior Outputs appear in a new table for each tree species.
* **Reported:** October 06, 2026
* **Status:** Reported
* **Workaround**: There is no workaround for this bug.

</details>

<details>

_**<summary>6</summary>**_

* **Description:** blah, blah, blah
* **Reported:** August 18, 2026
* **Status:** Reported
* **Workaround**: There is no workaround for this bug.

</details>

<details>

_**<summary>5</summary>**_

* **Description:** blah, blah, blah
* **Reported:** August 18, 2026
* **Status:** Reported
* **Workaround**: There is no workaround for this bug.

</details>

<details>

_**<summary>4</summary>**_

* **Description:** blah, blah, blah
* **Reported:** August 18, 2026
* **Status:** Reported
* **Workaround**: There is no workaround for this bug.

</details>

<details>

_**<summary>3</summary>**_

* **Description:** blah, blah, blah
* **Reported:** August 18, 2026
* **Status:** Reported
* **Workaround**: There is no workaround for this bug.

</details>

<details>

_**<summary>2</summary>**_

* **Description:** blah, blah, blah
* **Reported:** August 18, 2026
* **Status:** Reported
* **Workaround**: There is no workaround for this bug.

</details>

<details>

_**<summary>1</summary>**_

* **Description:** blah, blah, blah
* **Reported:** August 18, 2026
* **Status:** Reported
* **Workaround**: There is no workaround for this bug.

</details>

<img src="https://placehold.co/800x200/596d30/596d30/png" width="100%" height="5" alt="divider">


## <img width="88" height="66" alt="Squashed Computer Bug" src="https://github.com/user-attachments/assets/3c76416c-bb41-41ab-95eb-6eaf6e4ba89d" /> Squashed Bugs

<details>

_**<summary>Version 7.1.4, Released at some point in the past</summary>**_


---

A double collapsible list didn't work. After helping me with 2 or 3 options, Gemini also gave up and sent me a list of websites that might help. I don't blame her. The code should have worked according to every site I looked at. In the meantime, here is the information I propose to capture here. IMO, details are provided in the Change Log or not at all.

BTW: Gemini is a "female" when I write about it. She always has been. Copilot is a "male". Why? No idea. I am well aware they are non-gendered software agents.

---

The following bugs were squashed (er, resolved) in Version 7.1.4. 

* **Title of Resolved Bug D**
  * **Description:** From previous Bug Report in future updates. (Remember to Delete Any Workarounds from the listing when resolved)
  * **Reported:** Fill in the Version and date (for example, Version 7.1.3, August 14 2026)

* **Title of Resolved Bug C**
  * **Description:** From previous Bug Report in future updates. (Remember to Delete Any Workarounds from the listing when resolved)
  * **Reported:** Fill in the Version and date (for example, Version 7.1.3, December 25 1842)

* **Title of Resolved Bug B**
  * **Description:** From previous Bug Report in future updates. (Remember to Delete Any Workarounds from the listing when resolved)
  * **Reported:** Fill in the Version and date (for example, Version 7.1.2, May 14 1283)

* **Title of Resolved Bug A**
  * **Description:** From previous Bug Report in future updates. (Remember to Delete Any Workarounds from the listing when resolved)
  * **Reported:** Fill in the Version and date (for example, Version 7.1.2, May 12 1283)

</details>
