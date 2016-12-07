### 1\. how they work


### 1. Conceptually what does an app do from form submission to results viewing?

   Jobs are typically created via a standard web form. The user defines job specific variables that have been defined by the app developer. These variables can include the job configuration, parameters, and/or metadata. The user is also permitted to attach input files to the form. When the job form is submitted, the application takes several important steps.
     
   1. It creates a new folder in the dataroot path
   1. It copies all of the preexisting template data that has been deployed with the application to the staged directory
   1. It renders a template file provided by the developer using the data provided by the form
   1. It creates a new database record for the "workflow" that contains information regarding the status and location of the job.
     
   Interaction with the system is provided by helpful built-in methods on the workflow object.
    
   For example, a user can call the `.submit` method on the workflow object (similar to `qsub`), or the `.status` method to get the current state of the workflow (similar to `qstat`).

### 1. how an app is built? what a workflow is, what a job is

TODO

### 1. what happens when a user submits

TODO Make a graph for this one

When a user submits a job via an OOD app workflow, several processes take place automatically. 
 
  * First, a new stage directory is created at a location defined by the OOD Dataroot. 
  * The workflow object is updated to maintain this path, which is used for job submission and accessing results.
  * The Job template files are then rendered into the the staged directory. During this process, a file or files that has been prepared using the [mustache](https://mustache.github.io/) templating syntax is filled in by the methods defined on the workflow model.

### 1. updating status every request

Each time a workflow record of a running job is accessed in the database, a callback method is fired that checks the system for the status, and it updates the database record accordingly. If the pbsid of a job is no longer in the system, the status is updated to completed. The programmer is responsible for providing job validation via a hook method that calls a `results_valid` method, which is used to validate job output data to determine if the job has run successfully.

### 1. when all jobs going to completed state - trigger workflow going to completed

A workflow contains one or more jobs. On each update, the workflow checks the status of all jobs in the workflow. When all of the jobs in the workflow are completed, the workflow itself is updated to reflect the completed state.

### 1. summary of the algorithms we employ (could be pictures)

TODO What are these?

### 1. submit => copy job template, render template files, add in the files, specifying the batch jobs to submit with appropriate attributes using the staged directory

TODO

### 1. terminology like staged directory

TODO
 
**JOB TEMPLATE** - A templated pbs script prepared with [mustache](https://mustache.github.io/) markup. This template will be populated by the web app and the result submitted to the batch scheduler.

**STAGED DIRECTORY** - When a workflow is staged, a new directory is created that the jobs template and working files are copied into. The job is submitted from the staged directory and the results, as well as the PBS outputs, are returned to the staged directory.

**WORKFLOW** - The workflow is the application's record of a specific job or chain of jobs. The workflow is maintained as a database record that tracks the name of the workflow, the staged directory (if set), the script name, and the batch host that the workflow was submitted to.

  


### 2\. **what the appkit gems provide for this**    
* [OOD Gems](OOD-Gems)

![Statusing a Job](images/JobStatusing.png)
