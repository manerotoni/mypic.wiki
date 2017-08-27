# Microscopy Pipeline Constructor (MyPiC)

MyPiC is a Visual Basic for Application (VBA) macro to be used with Zeiss confocal microscopes running with the ZEN software (version black >= ZEN2010). The macro has been developed in the group of Jan Ellenberg, EMBL, Heidelberg and replaces the AutofocusScreenMacro.

The macro allows  

* Autofocus based on reflection and fluorescence multi-location time series
* Fluorescence based tracking using the center of mass of the fluorescence signal
* Multi-location time-lapse experiments
* Flexible combination of several independent Z-stack and channel settings
* Flexible combination of imaging with fluorescence correlation spectroscopy (FCS) experiments
* Usage of several different FCS settings 
* [Adaptive Feedback microscopy support of two triggable imaging and FCS workflows](#adaptiveFeedback)

Adaptive feedback microscopy allows to combine microscopy acquisition with online image analysis and so perform complex experiments without human supervision.



> **Disclaimer:**
> MyPiC has been tested on Zeiss LSM 780 microscopes with ZEN 2010, 2011, and 2012, and LSM880 microscopes with ZEN2.1 and ZEN2.3. We don’t guarantee that it will work on other configurations and we don’t take any responsibility for damage occuring during or after use of MyPiC.

## Definitions
Throughout this manual we will use following definitions

* **Imaging job**<a name = "imagingjob"></a>: Stores specific settings for imaging. The settings include laser power, Z-stack, pixel-dwell time etc. This are all the settings you can define in the ZEN software.
* **FCS job**<a name = "fcsjob"></a>:  Stores specific settings to be used for FCS measurements.
* **Task**<a name = "task"></a>: An imaging or FCS job associated or not with additional processing steps, e.g. tracking in XY.
* **Pipeline**<a name = "pipeline"></a>: A concatenation of tasks that will be executed one of the other. In MyPiC we have a [Default pipeline](#default) that is executed at every position and 2 pipelines ([Trigger1 and Trigger2](#trigger))that can be triggered with external commands .
* **current settings**: These are the settings that are loaded into ZEN.


## Installation and start

* Copy the file *MyPiC.lvb* (for ZEN2010 use the file *MyPiC\_ZEN2010.lvb*) and the directory  *resources* to a directory that can be accessed from the computer running ZEN. 
* In ZEN Open the *Macro* tab (*Alt-F8*), click on *Edit Macro*. 

  Load the macro into ZEN| Explanations of the buttons 
 --------------|----------------------------
 <img src="./images/loadMacro.PNG" width = "400px"> | 1. Load the macro.   Browse to the file *MyPiC.lvb* <br /> or *MyPiC\_ZEN2010.lvb* for older ZEN versions. <br /> 2. Run the macro. <br /> 3. To insert the macro in your list of macros click on the tab.
  <img src="./images/assignMacro.PNG" width = "400px"> | provide a *Menu Entry*, a text, and select *PipelineConstructor.lvb* as project. 
 
### Trouble shooting the installation
For any issues please contact one of the developers in the Ellenberg group at EMBL, Heidelberg and provide the version of the software and the full version of your ZEN software (Help->About). If you have a ZEN version higher than 2010  and the macro complains that it does not find ```Zeiss.Micro.AIM.ApplicationInterface.dll```, you may need to register it manually. 

You can try this to fix

• Open a console window (cmd.exe)

• Go to the ZEN path: ``cd ..\..\ZEN``

• Register the ```Zeiss.Micro.AIM.ApplicationInterface.dll``` 

``` C:\Windows\Microsoft.NET\Framework\v4.0.30319\RegAsm.exe /tlb /codebase Zeiss.Micro.AIM.ApplicationInterface.dll ```

• When you uninstall ZEN, make sure to un-register 

 ```C:\Windows\Microsoft.NET\Framework\v4.0.30319\RegAsm.exe/u /tlb /codebase Zeiss.Micro.AIM.ApplicationInterface.dll```



# <a name="back"></a> Setting up an experiment with MyPiC

After MyPiC has started the user proceeds through several steps before starting an experiment: 

* [Create jobs using JobSetter](#jobsetter)
	* [Create imaging jobs with the JobSetter](#jobsetterimaging)
	* [Create FCS jobs with the JobSetter](#jobsetterfcs)
* [Add tasks to the Default Pipeline](#default)
* [Set execution, saving, and processing options of a task](#taskopt)
* [Define repetitions](#repetitions)
* [Define stage positions for the Default Pipeline](#positions)
* [Define the saving options](#saving)
	* [Naming conventions](#naming)
* [Start acquisition, save and reload settings](#startstop)
* [Adaptive feedback microscopy/Online image analysis](#adaptivefeedback)



## [<img src="./images/up.PNG">](#back)<a name=jobsetter></a> Create jobs in the JobSetter

The **JobSetter** is started by clicking on the corresponding button (1) *JobSetter*


<div align = "center"><img src="./images/PipCon_upperpart.PNG"> </div>

In the JobSetter window the user can create [Imaging](#imagingjob) and [FCS](#fcsjob) jobs to be used in one or several [pipelines](#pipeline). The user specifies acquisition settings within ZEN and then upload the settings into the VBA macro as a job.  Imaging jobs can also be created by loading a set of microscopy images (czi or lsm format) previously acquired on the same microscope. 


>**Caution** Do not load settings from images acquired on a different microscope. This may not work and impair the functionality of the system.


###  <a name=jobsetterimaging></a> Create imaging jobs with the JobSetter

JobSetter >  Imaging Jobs | Explanations of the buttons
:-------| :-------------
<img src="./images/jobSetter.PNG" width = "400px">| 1. Create a new job with the current imaging settings <br /> 2. Load imaging jobs from saved images  <br/> 3. Change name of current job (highlighted job)  <br/> 4. Acquire all or one jobs and save images to disk   <br/> 5. Remove a job from the list  <br/> 6. Update current job with settings from ZEN <br/> 7. Load settings of current job into ZEN <br/> 8. Stop acquisition <br/> 9. Acquire current job <br/> 10. List of available jobs <br/> 11. Short description of current highlighted job <br/> 12. Available tracks for current job

#### Remarks for the imaging settings

* **Z-stack**: Use the option *Center* instead of *First\Last*, this has proven to be more reliable in the macro. This option is accessed when pressing the *Show all* option in the Z-stack menu-bar. Recenter the stack before loading into MyPiC.
* **Time-lapse**: The macro has its own time-lapse mode. For each time point an image is acquired and saved. However, the user can still load a job that contains Time-series. This can be useful for specific workflows. 
* **Multi-position**: The macro allows the user to define a multi-position experiment. Multi-position defined within ZEN is allowed, however in this case the position in the macro should be set to single-position. 
* **Definite Focus**: If the microscope has Zeiss *Definite focus* this can be be used within the macro. However note that the position of the focus stabilizer will be initiated at the current position stored in the macro.
* **Combine several imaging settings**: To minimize the hardware time-overhead it is best to optimize the different imaging settings so that the least hardware parts (e.g. MBS, pinhole) are modified between imaging jobs.

### <a name=jobsetterfcs></a> Create FCS jobs with the JobSetter

For FCS jobs the loading is similar as for imaging jobs. However, you can't load the settings directly from a file into the JobSetter. If using a file, please load the file into ZEN and press ```Re-use```. Several FCS settings can be stored. For this the user must use different names  of the light-path for each FCS job.

JobSetter > FCS Jobs | Explanations of the buttons
:-------| :------
<img src="./images/jobSetter_FCS.PNG" width = "400px"> | 1. Switch tab to load jobs for FCS <br /> 2. Add an FCS job. ZEN prompts the user to save the light-path configuration <br/>3. Change name of FCS job <br/> 4. Remove current FCS job <br/> 5. Update current job with settings from ZEN. ZEN promts user to save the light-path configuration  <br/> 6. Load settings of current job into ZEN <br/> 7. Stop acquisition <br/> 8. Acquire current FCS measurement  <br/> 9. List of available FCS jobs <br/> 10. Short description of current job

## [<img src="./images/up.PNG">](#back)<a name=default></a> Add tasks to the Default Pipeline 
In a pipeline the user specifies the sequential order of imaging and FCS tasks from jobs previously loaded into the macro using the JobSetter. For an FCS task, FCS positions need to be specified via the adaptive feedback method otherwise the FCS measurement will not be acquired. The **Default pipeline** is the imaging workflow executed at every position and repetition.

Add task to a Default pipeline | Explanations of the buttons 
:-------| :-------------
<img src="./images/PipCon_2DefaultPipeline_select.PNG" width = "400px"> | 1. Open select job window (3) <br/> 2. Remove current job in pipeline <br/> 3. Double click on a job to upload it in a pipeline. The GoTo jobs force the switch to a different pipeline

## [<img src="./images/up.PNG">](#back)<a name=taskopt></a>Set execution, saving, and processing options of a task


For each imaging and FCS [task](#task) several options can be specified. These determine when to execute and save a task. Furthermore,  the user can set a ```Z-offset``` with respect to the reference Z-location (see also [Define stage positions for default pipeline](#positions)).

For imaging tasks the user can specify further processing steps. For instance, the macro can compute a new XYZ position from the center of mass of the fluorescence image. The current reference position can then be updated with the computed new position (options **TrackXY** and/or **TrackZ** are on). This feature is useful to track bright objects in 3D. More complicated processing steps can be achieved when an external image analysis program is used (see also [Adaptive feedback microscopy/Online image analysis](#adaptivefeedback)).

**Task options**
<p align= center> <img src="./images/pipcon_track.PNG" width = "400px"> <p/>

** Explanations of the buttons** 

1. Set when task will be acquired. This is  every *N* repetitions, or at start or end of repetitions 
2. **Save**: Set if task should be saved or not 
3. **Z-Offset** is added/subtracted from the current reference Z-position. This does not change reference Z-position for subsequent tasks 
4. Execute all tasks in a pipeline once (use to test a pipeline) 
5. Process Image/Tracking methods 
	* **None**: Do not perform any analysis
	* **Center of mass (thr)**: Center of mass of upper 10% intensity. Optimal to compute position of glass reflection 
	* **Peak**: XYZ coordinate of maximal intensity
	* **Center of mass**: Center of mass for the intensity. Optimal to track sparse bright objects
	*  **Online img. analysis**: Adaptive feedback option. Wait for feedback from an external image analysis program
6.   **Channel**: channel to be used for precessing (does not apply for Online img. analysis) 
7.   **Track Z**: Update reference Z position with computed value 
8.   **Track XY**: Update XY position with computed value



## [<img src="./images/up.PNG">](#back)<a name=repetitions></a> Define repetitions

The user needs to define the time interval and number of repetitions executed at every position. Note that compared to ZEN ```Time Series``` mode the hardware time-overhead is higher (~0.5-2 depending on the settings) limiting the minimal time-interval. The advantage of MyPiC is to perform different type of images and optionally to combine the workflow with image analysis at every time-point and position. Each repetition is saved in a seperate file with the suffix *TXXXX*.

Pipeline repetitions | Explanations of the buttons 
:-------| -------------
<img src="./images/pipcon_repetitions.PNG" width = "400px"><img src="./images/interval_delay.PNG" width = "400px"> | 1. Delay/interval between images  <br/> 2. Specify if the delay is in seconds or minutes <br/> 3. If checked time interval is between start of an image and the start of the next image (see image inset) <br/> 4. Number of repetitions

## [<img src="./images/up.PNG">](#back)<a name=positions></a> Define stage positions for the Default Pipeline

MyPiC allows the user to acquire images using different stage positions. Positions are specified by moving the stage and pressing the ```Mark``` (8) button in MyPiC. Positions and subpositions can also be loaded from a file.

* Wells/Positions: Specifiy a number of positions where imaging is performed. This could be for example wells in a multi-well sample.
* Subpositions: Subpositions are imaging positions defined with respect to wells/positions. Each Well/position can have one or several subpositions.

Default positions | Example on how (sub)positions are imaged and named
 :---| :---
<img src="./images/stage_positions.PNG" width = "400px"> |  <img src="./images/grid_subgrid.PNG" width = "200px" >

**Explanations of the buttons**
1. **Single**: performs imaging at current stage position  
2. **Multiple**: Imaging at multiple positions specified by the user using **Mark** (8).  
3. **Grid**: Use a regularly spaced grid + subgrid. The first marked position sets the first point of the grid 
4.  **Multiple + Subgrid**: For each position specified by the user a regular spaced subgrid is used (see 13-14) 
5.  Load positions saved in a file **.pos* 
6.  Save positions to a file **.pos* 
7.  List of positions 
8.  Add current stage position to list (7) 
9.  Move to highlighted position 
10. Remove highlighted position 
11. Update highlighted position with current stage position 
12. Number of rows and columns for grid and distance between grid points
13. Number of rows and columns for subgrid and distance between grid points
14. Position of subgrid with respect to main grid position (red circle)
	* Left: Grid position is first subgrid position. 
	* Right: Grid position represents the center of the subgrid. 
15. Order of imaging 
	* Left: Image all subpositions of a well and then move to next well. 
	* Right: Image one subposition of a well and then move to next well. 
16. File name of **.pos* file  to be loaded




##  [<img src="./images/up.PNG">](#back) <a name=saving></a>Define the saving options 

Images and FCS measurements are saved in a main directory specified by the user. A sub-directory per position/subposition is automatically generated.

Saving directory | Explanations of the buttons
:--- | :---
<img src="./images/pipcon_saving.PNG" width = "400px"> |  1. Name of main folder <br/> 2. Browse through folders <br/> 3. Prefix before name ID of file <br/> 4. Format of image file. For ***AIRY images*** save as czi only

> **Airy detector** For images acquired with the Airy detector the user must use the czi format.

### <a name=naming></a>File naming convention
Each time point and each position is saved in a separate file. The file name contains the ID for well, position, and time point. For the default pipeline this reads 

``` DE_t_WXXXX_PYYYY_TZZZZ.* or basefilename_DE_t_WXXXX_PYYYY_TZZZZ.*```

where 

 * *t*: task number
 * *XXXX*: 4 digit well identifier
 * *YYYY*: 4 digit well identifier
 * *ZZZZ*: 4 digit time point identifier

Each well is saved in a separate directory

``` DE_WXXXX_PYYYY ```

If number of subpositions is > 1 then there is a subdirectory per subposition

``` 
DE_WXXXX 
	DE_WXXXX_PYYYY 
```

##  [<img src="./images/up.PNG">](#back) <a name=startstop></a> Start acquisition, save and reload settings
After all the previous steps have been performed, acquisition can be started from the main menu of MyPiC. To reload an experiment without performing every single step the user requires 

* example-files of each imaging and/or FCS job to be loaded into MyPiC with the [JobSetter](#jobsetter)  and the
* file containing the task specifications for each pipeline, *PipelineConstructor.ini*. 

A file *PipelineConstructor.ini* is automatically generated when the start-button has been pressed.

Start/stop/saving  | Explanations of the buttons
:---|:---
<img src="./images/pipcon_startstop.PNG" width = "400px"> |  1. Start acquisition <br/> 2. Start acquisition and send commands to LabView water pump controller (optional) <br/> 3. Stop acquisition <br/> 4. Stop acquistion at the end of current repetition <br/> 5. Pause acquisition <br/> 6. Load pipelines settings from *PipelineConstructor.ini* file <br/>7. Save pipeline settings to a specific location <br/> 8. Show registry keys definitions for adpative feedback/online image analysis


# [<img src="./images/up.PNG">](#back) <a name="adaptivefeedback"></a> Adaptive feedback microscopy/online image analysis

With the adaptive feedback microscopy capability of MyPiC the user can combine online image analysis and image acquisition to perform:
* Detection of rare events and start a different imaging protocol
* Time-lapse FCS measurements
* Cell tracking
* Fluorescence recovery after photobleaching (FRAP) experiments

Images are acquired by the microscope and then processed by an image analysis program that is monitoring the arrival of new images to be analysed. After the image has been analysed commands are sent to the microscope in order to start a different pipeline or update the XYZ position for tracking an object in space and time. To start a different pipeline upon event detection the settings for the [Trigger1 and/or Trigger2](#trigger) must be defined.

The communication between the image analysis software is through the windows registry, thus any program that can read and write to the windows registry can be used. An example of an application using ImageJ for online image analysis can be found in 


## Windows registry

MyPiC communicates with external programs by reading and writing in the Windows Registry 

```
HKEY_CURRENT_USER\Software\VB and VBA Program Settings\OnlineImageAnalysis\macro
```

This occurs for each imaging job when **Online img. analysis** in the Method of [Processing and Tracking](#taskopt) is set. After the acquisition of the corresponding job the key [**CodeMic**](#codemic) will be set to `wait`, [**CodeOia**](#codeoia) to `newImage` and [**filePath**](#filepath)  to the name of image to analyze. MyPiC will continuously monitor **CodeMic** until the value changes from `wait` to one of the other possible values. If **CodeMic** is `focus`, `trigger1`, `trigger2` coordinates from keys [**X, Y, Z**](#xyz) and [**FCSX, FCSY, FCSZ**](#fcsxyz) are read. Via the registry the user can also dynamically set bleaching or acquisition [ROIs](#rois) for an automated FRAP experiment. The full list of online image analysis keys can be obtained by clicking on the **Show OIA Keys** button of the main Macro window. Here we provide a list of the most important commands.

<div align='center'>
<img src="./images/windowsRegistryCommands.jpg" width = "600px">
</div>


<a name="codemic"></a>
#### Key **CodeMic**
Contains the commands for the microscope 

 Value | Meaning
----------- | ------ 
 `wait` | do not progress in imaging
 `error` | the online image analsys pipeline has encountered an error
 `nothing` | Nothing has been found
 `trigger1` | Start **Trigger1** pipeline using values given in **X**, **Y**, **Z** registry entries
 `trigger2` | Start **Trigger2** imaging using values given in **X**, **Y**, **Z** registry entries
 `focus` | Update XYZ coordinate of current imaging position. This can be used to perform object based tracking
  `setFcsPos` | Read position(s) for FCS measurement from **fcsX**, **fcsY**, **fcsZ**. <br/> Start an FCS experiment if next task in pipeline is a FCS job
  `setRoi` | Read ROIs and update ROIs for subsequent task(s) in pipeline

<a name="codeoia"></a>
#### Key **CodeOia**
Contains the commands for the image analysis program.

 Value | Meaning
------ | ------ 
`nothing` | Nothing to do
`newImage` | A new image with path **filePath** needs to be analysed

<a name="filepath"></a>
#### Key **filePath**
Contains the full path of image that needs to be analysed

 Value | Meaning
------ | ------ 
`path/to/image` | Path of image to analyse



<a name="xyz"></a>
#### Keys **X**, **Y**, **Z**
Specifies stage positions. Coordinates with respect to upper left corner of the image (in pixels) and first slice (0,0,0). Several points are separated by `;`

 Value | Meaning
----------- | ------ 
`X1;X2;X3;...` | X positions with respect to left corner in pixels
`Y1;Y2;Y3;...` | Y positions with respect to upper corner  in pixels
`Z1;Z2;Z3;...`  | Z positions with respect to bottom slice in pixels. If this key is left empty current focus position is used.

<a name="fcsxyz"></a>
#### Keys **fcsX**, **fcsY**, **fcsZ**

Specifies FCS scanner positions. Coordinates with respect to upper left corner of the image (in pixels) and first slice (0,0,0). Several points are separated by `;` 


 Value | Meaning
----------- | ------ 
`X1;X2;X3;...` | X positions with respect to left corner in pixels
`Y1;Y2;Y3;...` | Y positions with respect to upper corner  in pixels
`Z1;Z2;Z3;...`  | Z positions with respect to bottom slice in pixels. If this key is left empty current focus position is used


<a name="rois"></a>
#### Keys **roiAim**, **roiType**, **roiX**, **roiY**
A ROI is defined by 4 different keys. 

 Value | Meaning
----------- | ------ 
`roiAim` | This can take the values  `nothing`, `bleach`, `acquisition`, `acquisitionBleach`
`roiType` | This can take the values `circle`, `rectangle`, `polyline`, `ellipse`
`roiX` | The X coordinates of the ROI (in pixels) separated by a comma. 
`roiY`| The Y coordinates of the ROI (in pixels) separated by a comma.

For a circle specify 2 points: the center of the circle and one point on the circle.
For a rectangle specify 2 points: the upper left and lower right corners.
For a polyline specify at least 3 points.
For an ellipse specify 3 points: the center of the ellipse and a point on axis1 and axis2, respectively.

## <a name= trigger></a> Trigger1 and Trigger2 pipelines

The pipelines **Trigger1** or **Trigger2** are executed when the  command ```trigger1``` or ```trigger2```, respectively, is received through the windows registry [**CodeMic**](#codemic).  A typical workflow is a multi-position low-resolution imaging using the **Default** pipeline. When objects of interest are detected using online image analysis then the **Trigger1/2** pipeline is started with position(s) specified using the registry keys [**X, Y, Z**](#xyz). If no stage coordinates are specified imaging is performed at the current stage and focus position of the **Default** pipeline. 


Multiple imaging/stage positions can be imaged sequentially without returning to the **Default** pipeline. 

1. Several positions are specified at once in the registry [**X, Y, Z**](#xyz) from the analysis of a single image from the **Default** pipeline.
2. The start of the **Trigger1/2** pipeline is delayed. The pipeline starts when a certain number of stage positions are specified within a time interval. In this interval the **Default** pipeline continues. 
 

When all repetitions of all positions are finished the imaging continues with the  **Default** pipeline. The setup of the pipelines is similar as for the default pipeline. Within a **Trigger1/2** pipeline additional online image analysis steps can be specified. 


Trigger1/2 pipelines | Explanations of the buttons
:------------|:---------------------
<img src="./images/PipCon_trigger1.PNG" width = "400px"> |  1. Set thd order of tasks and Z-offset <br/> 2. Specify whether further process task <br/> 3. Set repetitions  <br/> 4. Starts pipeline after **max. waiting (sec)** interval has elapsed. Interval is  <br/> 5.  Start pipeline when at least **max # Pts** stage positions have been specified.  <br/> 6. If **Keep parent position** is unchecked then the stage position <br/>of the **Default** pipeline from which the trigger has been released is deleted. <br/> This option is useful to avoid triggering repeated false positives from the same position. 

# Example imaging workflows with MyPiC
Workflows without adaptive feedback do not require any further program.


## Without adaptive feedback
### Glass based reflection autofocus and imaging
In this workflow at each repetition the microscope acquires a XZ scan and Z-position of the reflection line. Then imaging is performed at a certain offset from this estimated position. 
In MyPiC set in the Default pipeline as first task AF with processing **Center of Mass (thr)** and **Track Z**. The second task is LR. Specify a Z-offset value to achieve the required distance from the cover glass. 

> For the XZ reflection of glass scan do not use `Fast Z line`. This mode is not precise enough.

Define an autofocus and an imaging and name them AF and LR for example. Try to use the same light-path for both jobs. For example use 433 and 561 laser to image GFP and RFP and 633 to measure the glass surface reflection. For the autofocus choose a XZ line scan with several stacks. In absence of a piezo a larger DZ and smaller Z-range needs to be used in order to attain a fast acquisition.

**LR imaging ** | **AF glass reflection**
:--- | :---
<img src="./images/acquisition_imagingSettings.PNG" width = "300px"> | <img src="./images/autofocus_imagingSettings.PNG" width = "300px"> 
**AF Scan mode** | **AF Z stack**
<img src="./images/autofocus_scanMode_line.PNG" width = "300px"> | <img src="./images/autofocus_zStack.PNG" width = "300px"> 








### Intensity center of mass based tracking
This workflow can be used to perform a tracking of bright objects in low resolution and imaging at high resolution of the object of interest. If several bright objects are in the same field of view than the workflow does not work as it only uses the fluorescence center of mass. 

Define two imaging job using the same or similar light-path. Name them LR and HR, respectively. Set a large field of view with few pixels for LR. Add to the default pipeline LR as first task with processing **Center of Mass** and **Track Z**, **Track XY**. Specify the channel to process. Add the HR job as second task. 

## <a name= adaptiveFeedback></a>Using adaptive feedback

With the adaptive feedback microscopy one can perform complex experiments. With the ImageJ/FiJi macro [Automated FCS](https://git.embl.de/politi/adaptive_feedback_mic_fiji) the user can perform 

1. Object based tracking in 4D 

2. Automated detection of rare event detection 

3. Automated FC(C)S of single cells

4. Object based tracking in 4D and FC(C)S  


A small modification of the analysis pipeline also allows for automated fluorescence recovery after photobleaching experiments.

### Adaptive feedback automated FC(C)S of single cells
The workflow can be used to obtain F(C)CS data in high-throuhput. The FCS measurements and images are linked so that the data can be used for FCS-Calibrated imaging.
For an illustration of the parameters of the image analysis program refer to [https://git.embl.de/politi/adaptive_feedback_mic_fiji.](https://git.embl.de/politi/adaptive_feedback_mic_fiji)
For FCS analysis software and FCS calibrated imaging please refer to [https://git.embl.de/politi/FCSanalyze.](https://git.embl.de/politi/FCSAnalyze/)




Cells express a fluorescent protein (mEGFP) and their DNA has been stained with SiR-DNA (far red dye). Following imaging and FCS jobs are used in MyPiC

* AF: XZ scan with reflection mode on. 
* LR: Low resolution image to detect cells expressing the protein at the correct level.
* HR: High-resolution image  is used  to automatically place FCS points. The image can also be used be used for FCS-calibration analysis.
* fcsPOI: FCS settings to measure the fluorescent protein. 

A two step workflow is used to find cell of interest and start FCS measurements

* Default pipeline: 
	* task1: A XZ scan to find the reflection of the glass
	* task2: A low resolution imaging of the fluorescent protein (Channel 1) and DNA (Channel 2). At the end of the image MyPiC waits for a command from **Automated FCS** (process **Online image Analysis**).
* Trigger 1: 
	* task1: A XZ scan to find the reflection of the glass
	* task2: A high resolution imaging of the fluorescent protein (Channel 1) and DNA (Channel 3). At the end of the image MyPiC waits for a command from **Automated FCS** (process **Online image Analysis**).
	* task3: FCS measurements


**JobSetter Imaging** | **JobSetter FCS**| **Default pipeline task 1** | **Default pipeline task 2**
:--- | :---
<img src = './images/fcscalibrated/jobsetter1.png' width = "200px" > | <img src = './images/fcscalibrated/jobsetter2.png' width = "200px" >  | <img src = './images/fcscalibrated/default1.png' width = "200px" > | <img src = './images/fcscalibrated/default2.png' width = "200px" > 
**Trigger1 pipeline task1** | **Trigger1 pipeline task2** | **Trigger1 pipeline task3**
<img src = './images/fcscalibrated/trigger1_1.png' width = "200px" >|<img src = './images/fcscalibrated/trigger1_2.png' width = "200px" > | <img src = './images/fcscalibrated/trigger1_3.png' width = "200px" > 



The FiJi plugin  [**Automated FCS**](https://git.embl.de/politi/adaptive_feedback_mic_fiji) is used analyze the image Default pipeline task2 and Trigger1 pipeline task 2. Following parameters are used

<div align = "center" > <img src = './images/fcscalibrated/automatedfcs2.png' width = "400px" ></div> 


The **Automated FCS** plugins performs:

* Job1: Cell detection using DNA channel. Cells where the fluorescent protein is within a certain range are selected. The coordinates of cells that fulfill all criteria are passed to MyPiC to start the Trigger1 pipeline.

* Job2: detects cells using the DNA stain. Chooses the cell closest to the center where the fluorescent protein is within a certain range. Determines the coordinates of the FCS measurements and pass their values to MyPiC. In task 3 of Trigger1 MyPiC will start FCS measurements at these positions.

**JOB1: Output generated for every processed image** | **JOB1: Output generated when objects of interest are found**
:--- | :---
<img src = './images/fcscalibrated/example_output.png' width = "400px" > | <img src = './images/fcscalibrated/example_output2.png' width = "400px" > 
Segmentation of the DNA channel (red) returned 17 ROIs. <br/>Only for ROI 10 and 13 is the intensity of the fluorescent protein (green) within the specified range. | Outlines for the two cells picked are shown in green.<br/> The coordinates are passed to MyPiC to execute the Trigger1 pipeline for each position.
**JOB2: Output generated for every processed image**| **JOB2: Output generated when objects of interest are found**
<img src = './images/fcscalibrated/example_output3.png' width = "400px" > | <img src = './images/fcscalibrated/example_output4.png' width = "400px" > 
Segmenation of the DNA channel (red) returned 2 ROIs. <br/> For ROI 1 and 2 the intensity of the fluorescent protein (green) is within the specified range. | Cell closest to center of image is picked (green outline).  <br/>The red outline shows a cell that has not been picked because too far from the center of the image.  <br/> Coordinates for the two FCS points are passed to MyPiC.