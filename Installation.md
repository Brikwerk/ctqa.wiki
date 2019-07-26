## Prerequisites

+ An Instance of Orthanc PACS Server [Download/Install here](https://orthanc-server.com/download.php)
+ One Of:
  + Windows XP or higher (32 or 64 bit)
  + Windows Server 2008 R2 or higher (32 or 64 bit)

  **Note:** If a version of Windows Server is used, "Desktop Experience" must be available to allow for usage of OpenCV.

## Installing

1. Please download the latest compatible release distribution from [here](https://github.com/Brikwerk/ctqa/releases/latest)

2. Extract the executable to a sensible location (CTQA will run from where you extract it). Please keep in mind extra files and folders will be created when the executable is run! There should be two extracted sitting in the directory of your choice (CTQA.exe and CTQA-Install.pdf).

3. Run the executable (CTQA.exe). Click "Yes" to the first time setup prompt. If you plan on manually setting up the utility later, you can skip this and the following next few steps.

<p align="center">
  <a href="" rel="noopener">
 <img src="https://i.imgur.com/FnXiYiL.png" alt="CTQA Installation First Run Prompt"></a>
</p>

4. The CTQA options panel should pop up as the beginning of the first run setup. The options available are:
    - **Source**: Where CTQA searches for images. Two options are available to choose: Orthanc and Test. The Orthanc option pulls images from an Orthanc Server instance while Test pulls images from an internal testing set.
    - **Days to Forecast:** How many days into the future CTQA will predict to check if a machine is drifting out of set bounds.
    - **Days to Graph (Daily):** How many days to graph on reports generated from the daily audit.
    - **Dailys to Graph (Weekly)** How many days to graph on reports generated from the weekly audit.
    - **(Orthanc Specific Option) Orthanc Rest Address:** The web address for the Orthanc server instance. This utility does not currently support Orthanc endpoints with a login.
    - **(Orthanc Specific Option) Last Image Number:** The number corresponding to the last image audited by CTQA. This is used to keep track of new images added to the Orthanc server instance. This number can be reduced and a manual audit run to re-audit older images.

    It's recommended that you choose the "Orthanc" option from the sources list and enter the Orthanc web address into the Orthanc REST address entry box. The address should include an "http://" or an "https://" and will usually end with a port (Orthanc's default is port 8042, as seen in the example picture below).

    After you've configured the settings to your liking, click the "Save Configuration" button and then click "Next".

<p align="center">
  <a href="" rel="noopener">
 <img src="https://i.imgur.com/A3hyXMa.png" alt="CTQA Installation Service Configuration"></a>
</p>

5. a) The Audit Profiles settings window should open (as seen in the image below). At this stage, you'll be configuring CTQA to identify and accurately audit images that machines will be submitting.

    If the Orthanc instance already has existing images from the machines you wish to audit, click the "Auto Find Profiles" button. If the machine you wish to audit has not submitted yet, please proceed to step 5b to manually enter machine settings.

    To auto find all machine profiles, CTQA will need to download all images from the selected Orthanc Instance. A popup should appear asking to confirm the download. Please pay attention to the download size and **ensure you have enough space on your machine to download.**

    If you do not have enough space to download all images, proceed to step 5b to manually enter machine configuration settings.

<p align="center">
  <a href="" rel="noopener">
 <img src="https://i.imgur.com/q3aYaqu.png" alt="CTQA Installation Service Configuration Auto Find Profiles"></a>
</p>

<p align="center">
  <a href="" rel="noopener">
 <img src="https://i.imgur.com/cijL53h.png" alt="CTQA Installation Service Configuration"></a>
</p>

**Note:** If you encounter the error pictured below, this typically means that the Orthanc REST Address entered in step 4 was incorrect. You can either proceed to step 5b, manually enter your machine's settings, and correct the address later or click the "Next" button and edit the config within the main GUI to include the correct address.

<p align="center">
  <a href="" rel="noopener">
 <img src="https://i.imgur.com/M0ANVgh.png" alt="CTQA Installation Service Configuration Auto Find Prompt"></a>
</p>

5. b) To begin creating a settings profile for a machine, click the "+" button located in the bottom left corner (pictured below), above the "Auto Find Profiles" button.

    The following settings in the machine's profile should be filled out according to the DICOM tags found within any image output by that machine.

    - **Station Name:** Please enter the value found in the DICOM tag (0008,1010). This is typically a value unique to the machine.
    - **Manufacturer:** Please enter the value found in the DICOM tag (0008,0070). This is usually the name of the company that made the machine (Eg: GE Medical Systems, Toshiba, etc)
    - **Manufacturer Model:** Please enter the value found in the DICOM tag (0008,1090). This is usually the model name of the machine.
    - **Institution Name:** Please enter the value found in the DICOM tag (0008,0080). This is typically the formal name of the institution where the machine is located.

    The other values can be configured as per your requirements. Descriptions of each setting are found below:

    - **Homogeneity Slice Location:** This value corresponds to the slice location (DICOM tag 0020,1041) that CTQA will extract from a series to audit for homogeneity values.
    - **Upper Homogeneity Limit:** This value indicates the upper bound on homogeneity values recorded for this machine. If a value goes outside this bound or values are predicted to exceed the bound, a failure or warning is issued.
    - **Lower Homogeneity Limit:** The lower level for homogeneity values. Acts the same as the upper limit.

    This step can be repeated for as many machines as you'd like. 
    
    Once you are done, click the "Save Profiles" button.

<p align="center">
  <a href="" rel="noopener">
 <img src="https://i.imgur.com/9AAZM28.png" alt="CTQA Installation Service Configuration Manual Add"></a>
</p>

<p align="center">
  <a href="" rel="noopener">
 <img src="https://i.imgur.com/cf8kbcb.png" alt="CTQA Installation Service Configuration Manual Settings"></a>
</p>

6. After either step 5a or 5b, your machine's settings profiles should look something like the image below.

    Click the "Next" button to proceed.

<p align="center">
  <a href="" rel="noopener">
 <img src="https://i.imgur.com/J9huz2f.png" alt="CTQA Installation Service Configuration Filled Out"></a>
</p>

7. The main GUI for CTQA should now be open (pictured below). In the future, launching the application with the executable will now open this interface.

    If the Orthance server you're using has images ready to be audited, please click the "Manual Audit" button (second image below) located in the top right area of the utility. This will initiate an audit and, if everything is setup correctly, generate the appropriate reports.

    If everything executed correctly, reports should be available to view under the "Reports" section. Double click any of the reports to open them. An example is pictured in the third image below.

<p align="center">
  <a href="" rel="noopener">
 <img src="https://i.imgur.com/6PEFDln.png" alt="CTQA Installation Manual Audit"></a>
</p>

<p align="center">
  <a href="" rel="noopener">
 <img src="https://i.imgur.com/zpVoST6.png" alt="CTQA Installation Reports"></a>
</p>

<p align="center">
  <a href="" rel="noopener">
 <img src="https://i.imgur.com/OFRFftQ.png" alt="CTQA Installation Example Report"></a>
</p>

8. Next, to ensure CTQA runs automatically, two tasks need to be installed. To begin the installation, click the "Install Services" button, pictured below.

    You will be prompted twice to allow a task to be installed. Please click "Yes" on both prompts.

<p align="center">
  <a href="" rel="noopener">
 <img src="https://i.imgur.com/AdY4CHf.png" alt="CTQA Installation Service Install"></a>
</p>

9. Finally, we'll check if the two tasks were installed. 

    Please search for and open "Task Scheduler". Once Task scheduler has opened, please confirm that the tasks "CTQA" and "CTQA-Weekly" exist.

    If both exist, you've successfully installed CTQA!

<p align="center">
  <a href="" rel="noopener">
 <img height=500px src="https://i.imgur.com/4KzDcam.png" alt="CTQA Installation Windows Search"></a>
</p>

<p align="center">
  <a href="" rel="noopener">
 <img src="https://i.imgur.com/QO1R1QM.png" alt="CTQA Installation Task Scheduler"></a>
</p>