## Introduction
Behave version 7 contains a completely new interface and includes many elements from BehavePlus version 6. We are actively developing Behave<sup>7</sup> to add existing BehavePlus v6 and new elements. Because of the many changes, there is a new method for installing Behave<sup>7</sup> on your computer. In addition, Behave<sup>7</sup> is <u><b>not</b></u> backwards compatible, meaning that you cannot upload runs created in BehavePlus version 6 into Behave<sup>7</sup>.

Behave<sup>7</sup> is a self-contained universal Java-based file (JAR file) that is not “installed” in the typical sense. It runs on <b>Windows</b>, <b>macOS</b>, and <b>Linux</b>. See the <u><i>Release Notice</i></u> for complete software requirements. The Behave Fire Modeling System version 7 (Behave7) is been approved for use by all federal land management agencies. As an agency employee, let us know if you have any issues installing it on your computer. We will work with the appropriate oversight group to get it approved.

## Agency Support
### US Department of Agriculture
#### USDA Forest Service
    Download the latest Windows version from the Software Center.

### Department of Interior
<i><b>Note:</b> As the US Department of Interior consolidates individual agency CIOs into a single OCIO, we will work through the necessary approval process for support. Please be patient as we do this.</i>
These instructions worked as of 22 July 2026. Contact us if these instructions no longer work.
#### BLM
    Download the latest Windows version from the Software Center.
    There are two installation options: ZIP File (Windows) and JAR File (Windows, macOS, and Linux). 
##### ZIP FILE (WINDOWS)
The ZIP file includes the following required components; users do not need to install additional software for it to run.
1. Executable file: The executable file is a self-contained Java-based (universal JAR) file that contains the code and information necessary to run Behave7.
2. OpenJDK (Amazon Corretto https://aws.amazon.com/corretto/): OpenJDK, an open-source implementation of the Java Platform, is the engine that runs Behave7. Corretto is Amazon’s version of OpenJDK.
iii.	Interface: A Chromium window is used both as an interface and to perform all calculations within the program. This window opens separately from all internet browsers and cannot connect to the internet.
b.	JAR FILE (WINDOWS, MACOS, AND LINUX)
The JAR file includes only the executable file. Users must install Java or Amazon Corretto on their computer separately to run the program. While the program opens in your default browser window, it is unable to  connect to the internet.
Note: Since Behave7 is not installed, it is not recognized by Windows as “software” and cannot be added to the Start Menu. In general, it cannot be added to the Task Bar, although some users have been able to add it to the Task Bar on their personal computers.
2.	Download and Installation
The latest version of Behave7 is available at [www.frames.gov/Behave](http://www.frames.gov/Behave) under Current Software. 
 
Click on the link, which opens the GitHub Behave Repository. Scroll to the bottom of the page to the four files. Save either the ZIP file (e.g., behave7-7.1.0-windows-amd64.zip) or JAR file (e.g., behave-v7.1.4.jar ) to your computer.
a.	INSTALLATION
We recommend saving the program file to a consistent location, such as a local workspace (e.g., C:/Workspace) so that it is easy to find.
1.	ZIP File (Windows)
Save the ZIP file (e.g., behave7.1.4-windows-amd64.zip) to your computer, unzip the folder to extract the files, and the program is ready for use. See Opening Behave7 for information.
2.	JAR File (Windows, macOS, and Linux)
The JAR file is the executable file. Save the JAR file to your computer and double-click to open it.  Users must install Java or Amazon Corretto on their computer separately to run the program. While the program opens in your default browser window, it is unable to  connect to the internet.
b.	UNINSTALL BEHAVE7
Simply delete the folder that contains Behave7 to remove it from your computer.
3.	Support
The following sources of technical support are available.
a.	LOCAL SUPPORT
The first level of technical support, particularly for the use of Behave7 for fire management, is provided through your local support channels.
b.	DEVELOPMENT SUPPORT: INTERAGENCY INCIDENT APPLICATIONS HELPDESK
Primary user support for Behave7 is provided by the Interagency Incident Applications HelpDesk (Website: https://iiahelpdesk.nwcg.gov/). The HelpDesk is available for help with software issues and cannot answer questions related to fire behavior modeling.
4.	Opening Behave7
Instructions for both the ZIP and JAR file are included below.
a.	ZIP FILE
•	Navigate to the folder where you saved Behave7.
•	In the Behave7 folder, click on the shortcut titled Behave7 to open the program.
•	Behave7 does not retain analysis information when the browser window is closed and will not prompt you to save it. Therefore, you must Save a Run to use in the future or Print a formatted PDF file to keep the run.
 
b.	JAR FILE
•	Navigate to the folder where you saved Behave7.
•	Double-click on the JAR file.
•	The first time you open it, Behave7 will try to connect to your local OpenJDK (Java or Amazon Corretto).
•	If your version of OpenJDK does not appear, select Choose another App.
•	Choose either Java or Amazon Corretto as appropriate.
•	Highlight the correct software and click Always.
 
•	The app will open in your default browser.
•	You may receive a security warning. If this happens, consider unchecking the box next to Always ask before opening this file, and click Open. 
 
	The first time you open Behave7 a Disclaimer (the License Agreement) appears. When you close it, it will not reopen unless you clear your cache. However, you can always  access it by clicking on the link at the bottom of the window.
	In future analyses, double-click on the app to open it.
5.	Does Behave7 connect to the internet?
Behave7 uses Amazon Corretto (OpenJDK) to connect with either an offline Chromium window (ZIP file) or Java / Amazon Corretto to connect to your default browser (JAR file). The browser window acts as a locally hosted interface, and Java uses the browser’s calculation power. Regardless of the interface, Behave7 is not capable of contacting the internet as shown by “localhost’ in the image below.

 
This wiki contains siz pages that provide detailed information related to Behave<sup>7</sup>. Click any link to view the page.<br> 
- [[Frequently Asked Questions (FAQs)]]
- [[Installation Instructions]]
- Known Bugs
- [[License]]
- Release Notice
- Summary of Changes

The [Behave website](https://www.frames.gov/behave/home) contains additional information, including videos from past webinars.<br>
<i><b>Note:</b> Click <b>Ctrl</b> and then the link to open the website in a new window.</i><br>
