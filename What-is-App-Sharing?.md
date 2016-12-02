"App Sharing" is the process of running a single application installation across many web servers.

Under the App Sharing model, a developer has control of a single codebase, which users access via a NGINX web server process running as their user account. By running each app as the user, this model allows a web to run system commands as the logged-in user. The benefit of this scheme is that it allows management of the batch job submission process via a web-based interface, thus removing the necessity of command-line batch processing.

There are two ways to share and access a deployed application.

## 1. Option A: deploy an app, others run it. OOD_DATAROOT and isolating user data

* Developers have the option of sharing an application under `~/ondemand/share/<APP>`, this will share the application directly from the developer's home directory with users who are granted permission to access the application.
    * TODO OOD_APPKIT
        * TODO OOD_DATAROOT
    * TODO nfs4 facls

## 2. Option B: share a git repo and others install a copy in their sandbox

* Developers have the option of distributing their code to others, who can clone a repository to their own sandbox environment and run directly.
    * TODO `pun/dev`
