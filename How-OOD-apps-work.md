i.e.

running as the user
Passenger apps
convention of using dotenv gem and .env.production when deploying a shared app (app deployed in one place, read only location, but run as the user)

## The Open OnDemand Architecture

* [Zero Install Client](How-OOD-apps-work#zero-install-client)
* [Single Persistent Apache frontend](How-OOD-apps-work#single-persistent-apache-frontend)
* [Per-user NGINX server backend](How-OOD-apps-work#per-user-nginx-backend)
    * Launched by the frontend as the system user
    * Serves Open OnDemand Apps to the user
* Applications submit interactive HPC jobs to the system 

![OOD App Lifecycle](images/Interactions.png)

### Zero install client

There is no need to install any client software. Open OnDemand is designed to run in a modern web browser. (Chrome, Firefox, Safari, MSEdge, IE 11, Opera)

### Single Persistent Apache Frontend

The Apache frontend is the public point of access for Open OnDemand. The Apache process runs as an `apache` user on the system. This process is responsible for authenticating user accounts and proxying traffic between the client and backend servers.

* After users authenticate, the process searches for a [mapping](https://github.com/OSC/ood_auth_map) between the authentication source and a user account on the system. When a mapped user is discovered, the Apache process launches a NGINX web server process as that user.

* After the backend process is launched, the Apache process continues to function as a web proxy, transferring the data between the user's web client and the backend servers via HTTPS and WebSockets.

### Per-user NGINX Backend

The NGINX backend is Open OnDemand's solution to user access and control. All system interaction is accomplished via applications running under a user's system process, so applications have the same system-level access and restrictions as their controlling user. This ensures secure separation of user data and processes, while allowing the user to access shared resources on the system.

* The per-user model allows applications to submit jobs using the existing batch scheduler. Scheduled jobs are therefore properly accounted for and tracked with the existing job reporting mechanisms.
 





![OOD App Lifecycle](images/SystemActivity.png)

**might be some overlap with explaining how app sharing works as well...**

