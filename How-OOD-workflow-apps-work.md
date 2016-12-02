### 1\. how they work


1. Conceptually what does an app do from form submission to results viewing?

    Jobs are typically created via a standard web form. The user defines job specific variables that have been defined by the app developer. These variables can include the job configuration, parameters, and/or metadata. The user is also permitted to attach input files to the form. When the job form is submitted, the application takes several important steps.
     
     1. It creates a new folder in the dataroot path
     1. It copies all of the preexisting template data that has been deployed with the application to the staged directory
     1. It renders a template file provided by the developer using the data provided by the form
     1. It creates a new database record for the "workflow" that contains information regarding the status and location of the job.
     
     Interaction with the system is provided by helpful built-in methods on the workflow object.
    
     For example, a user can call the `.submit` method on the workflow object (similar to `qsub`), or the `.status` method to get the current state of the workflow (similar to `qstat`).

1. how an app is built? what a workflow is, what a job is

TODO

1. what happens when a user submits

TODO

1. updating status every request

TODO

1. when all jobs going to completed state - trigger workflow going to completed

TODO

1. summary of the algorithms we employ (could be pictures)

TODO

1. submit => copy job template, render template files, add in the files, specifying the batch jobs to submit with appropriate attributes using the staged directory

TODO

1. terminology like staged directory

TODO

### 2\. **what the appkit gems provide for this**    
* [OOD Gems](OOD-Gems)

![Statusing a Job](images/JobStatusing.png)