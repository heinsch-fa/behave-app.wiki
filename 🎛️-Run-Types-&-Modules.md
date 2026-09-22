<!-- Visual Anchor Box for Context -->
> ### 📖 In This Section
> * **Core Objective:** Select a modeling configuration and understand how Behave7 groups calculation formulas.
> * **Estimated Reading Time:** 4 minutes.
> * **Prerequisites:** Review [[🧭 Workflows & Navigation]] to pick your basic setup and Run Type.

---

## 🧭 Functional Overview
**Run Types** dictate what models are included in your analysis and filter which inputs are required. Behave7 reduces software clutter by condensing legacy BehavePlus v6 calculations into **four consolidated mathematical modules**.

## 🛠️ Step-by-Step Instructions

### 1️⃣ Selecting Your Modeling Framework
Isolate the specific fire physics equations required for your objective.
* **Action Required:** From the setup screen, select one of the four available **Run Types**, then click **Next**.
* **Important Detail:** _You must select at least one explicit Output checkbox on the following screens before the system will unlock the dynamic Inputs data fields._

### 2️⃣ Identifying Automatic Outputs
Understand why certain variables are calculated without user selection.

* **Important Detail:** System modules automatically calculate foundational variables (primarily in mortality and containment). These essential metrics bypass the explicit selection panels and will always generate in your final report.

---

## 🖼️ User Interface

<p align="center"><img width="700" height="473" alt="Select a Run" src="https://github.com/user-attachments/assets/53304999-469c-4fb0-94a5-f57f4383e869" /></p>

### 🔍 Run Selection
* **Surface Only:** Calculates core spread variables, size tracking (area/perimeter), and pile/wind-driven spotting limits.
    * **New Feature:** Wind-driven spotting model strictly validate grass configurations and automatically filter compatible fuel models.
* **Surface & Crown:** Combines surface fire calculations with active/torching canopy crown spread equations.
    * **New Feature:** Fire behavior metrics are automatically structured and reported by active **Fire Type**.
* **Surface & Mortality:** Simulates first-order fire effects on **local timber profiles**.
    * **New Feature:** Surface parameters are user-selected; **tree death probability metrics** automatically are generated.
* **Surface & Contain:** Estimates wildland containment tracking thresholds and resource timelines.
    * **New Feature:** Features a new "Minimum Fireline Production Required" calculation to help identify required contingency resources.

### 🔍 System-Wide Color Scheme
Behave<sup>7</sup> visually color-codes calculation categories across every input tab, output table line, and workflow indicator bar to speed up data tracking.
* <img width="15" height="15" alt="SURFACE module color is light green" src="https://github.com/user-attachments/assets/c078e3c0-48c3-4ab2-9144-d3688b22077a" /> Surface Module: Identified by clean light green interface accents.
* <img width="15" height="15" alt="CROWN module color is peach" src="https://github.com/user-attachments/assets/b14ffbbf-f14b-472d-ad22-323afd468edc" /> Crown Module: Identified by soft peach interface accents.
* <img width="15" height="15" alt="MORTALITY module is tan" src="https://github.com/user-attachments/assets/a47b14bb-2cf8-4dd7-9ed8-419d08913229" /> Mortality Module: Identified by muted brown interface accents.
* <img width="15" height="15" alt="CONTAIN module is pink" src="https://github.com/user-attachments/assets/385a8a62-27d4-4cda-8eb2-4b07c8e4e717" /> Contain Module: Identified by distinct pink interface accents.

---

## 🔗 Related Resources
* 📄 **Previous:** [[🧭 Workflows & Navigation]] — Choose how to navigate through a run.
* 📄 **Next:** [[🎛️ Managing Outputs & Inputs]] — Select outputs and enter inputs in one of three ways: direct input, drop-down menus, ranges.
