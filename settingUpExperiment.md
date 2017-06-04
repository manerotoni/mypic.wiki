<style> 
p
{
    width:800px; 
    word-wrap:break-word;
}
li 
{
    width:800px; 
    word-wrap:break-word;
}

table {
    border-collapse: collapse;
	width:800px;
}
td {
    padding: 0;
}
</style>

# <a name="back"></a> Setting up an experiment with MicroscopyPipelineConstructor (MyPiC)

After MyPiC has started the user needs to proceed through several steps before starting an experiment. 

1. [Load imaging jobs in the JobSetter](#jobsetterimaging)
2. [Load FCS jobs in the JobSetter (optional)](#jobsetterfcs)
3. [Add jobs to the Default pipeline](#default)
4. [Define the repetitions](#repetitions)
5. [Define stage positions and/or a grid](#positions)
6. [Define the directory where to save the images](#saving)
7. [Define additional pipelines to be triggered](#trigger)
8. [Reloading settings](#reload)



##  [<img src="./images/up.PNG">](#back) <a name=jobsetterimaging></a> Load imaging jobs in the JobSetter

The **JobSetter** is started by clicking on the corresponding button (1) *JobSetter*


<img src="./images/PipCon_upperpart.PNG" width="500">

In the JobSetter window the user can create several [imaging jobs](#imagingjob) to be used in the [pipelines](#pipeline). The user first set imaging settings in ZEN and then upload them to the VBA macro either by creating a new job or updating it. Jobs can also be created by loading a set of microscopy images (.czi or .lsm) previously acquired on the same microscope. Some settings that 



> **Caution** Loading setting from images acquired on a different microscope may not work and may impair/harm the system. 

JobSetter imaging jobs | Explanations of the buttons
-------| -------------
<img src="./images/jobSetter.PNG" width="460">| 1. Create a new job with current imaging settings. <br /> 2. Load imaging jobs from saved images (.czi or .lsm). <br/> 3. Change name of current job (highlighted job).  <br/> 4. Acquire all or one jobs and save images to a file.  <br/> 5. Remove a job from the list.  <br/> 6. Update current job with settings from ZEN. <br/> 7. Load settings of current job into ZEN. <br/> 8. Stop acquisition. <br/> 9. Acquire current job. <br/> 10. List of available jobs. <br/> 11. Short description of current job. <br/> 12. Available tracks for current job.

### Remarks for the imaging settings

* Z-stack: Use the option *Center* instead of *First\Last*, this has proven to be more reliable in the macro. This option is accessed when pressing the *Show all* option in the Z-stack menu-bar. Recenter the stack before loading into MyPiC
* Time-lapse: The macro has its own time-lapse. For each time point an image is acquired and saved. However, the user can still load a job that contains Time-series. This can be useful for specific workflows (see Workflow examples).
* Multi-position: The macro allows the user to define a multi-position experiment. Multi-position defined within ZEN is allowed, however in this case the position in the macro should be set to single-position (see also Workflow examples). 
* Definite Focus: Definite focus can be specified for a specific job. The position of focus stabilizer will then be initiated at the current position in the macro. For examples see Workflow examples.
* Combine several imaging settings: To minimize the hardware time-overhead it is best to optimize the different imaging settings so that the least hardware parts (e.g. MBS, pinhole) are modified between imaging jobs. 

## [<img src="./images/up.PNG">](#back)<a name=jobsetterfcs></a> Load FCS jobs in the JobSetter
For FCS jobs the loading is similar as for imaging jobs. However, you can't load the settings directly from a file into the JobSetter. If using a file, please load the file into ZEN and press "Re-use".

JobSetter FCS jobs | Explanations of the buttons
-------| -------------
<img src="./images/jobSetter_FCS.PNG" width="500"> | 1. Switch tab for loading settings for FCS. <br /> 2. Add an FCS job. ZEN will asks to save the light-path configuration. <br/>3. Change name of FCS job. <br/> 4. Remove current FCS job. <br/> 5. Update current job with settings from ZEN. <br/> 6. Load settings of current job into ZEN. <br/> 7. Stop acquisition. <br/> 8. Acquire current job.  <br/> 9. List of available jobs. <br/> 10. Short description of current job.

## [<img src="./images/up.PNG">](#back)<a name=default></a> Add jobs to the Default pipeline 
In a pipeline the users specifies the sequential order of imaging and FCS jobs previously loaded into the macro using the JobSetter. For FCS jobs, FCS positions need to be specified via the adaptive feedback method otherwise the FCS measurement will not be acquired. The ***Default*** pipeline is the imaging workflow executed at every position and repetition. 

Add jobs to a pipeline | Explanations of the buttons 
-------| -------------
<img src="./images/PipCon_2DefaultPipeline_select.PNG" width = "700"> | 1. Pressing **+** opens a window (3) <br/> 2. Remove current job in pipeline. <br/> 3. Double click on a job to upload it in a pipeline. The GoTo jobs force to switch to a different pipeline.

## [<img src="./images/up.PNG">](#back)<a name=repetitions></a> Define the repetitions
MyPiC allows the user to define the time interval and number of repetitions that will be executed at every position. Note that compared to ZEN ```Time Series``` mode the hardware overhead is longer (~0.5-2 depending on the settings) limiting the minimal time-interval. The advantage of MyPiC is to perform different type of images optionally in combination with image analysis at every time-point and position. 

Repetions | Explanations of the buttons 
-------| -------------
<img src="./images/pipcon_repetitions.PNG" width = "700"> | 1. Delay between repetitions. This is the time between end and start   <br/> 2. . <br/> 3. Double click on a job to upload it in a pipeline. The GoTo jobs force to switch to a different pipeline.