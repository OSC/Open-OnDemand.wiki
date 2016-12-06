### 1. App development at OSC takes place on webtest04.hpc.osc.edu

### * NOTE: I'm using webtest04 because it's the only VM available from Oakley (that doesn't require a Bastion login) that I know of at this time.

You can access `webtest04` in 2 ways:

1. `ssh` into `oakley.osc.edu` and then from an Oakley login node `ssh` into `webtest04.hpc.osc.edu`

    ```
    ssh oakley.osc.edu
    ssh webtest04.hpc.osc.edu
    ```

1. from the developer dashboard at ondemand.osc.edu, go to "My Sandbox Apps" or My Shared Apps" and click the "Shell" button next to an app to open the web based shell to that directory

    __FIXME: Question: Is developer dashboard available for Ondemand?__

### 2. Environment setup: use software collections (scl)
   
Run the following command to start bash with the software packages available:

   ```bash   
   scl enable rh-ruby22 nodejs010 git19 v8314 python27 -- bash
   ```
   
   Then, verify that the `rh-ruby22` package is enabled.
   
   ```
   efranz@webtest04:~$ which ruby
   /opt/rh/rh-ruby22/root/usr/bin/ruby
   efranz@webtest04:~$
   efranz@webtest04:~$ ruby --version
   ruby 2.2.2p95 (2015-04-13 revision 50295) [x86_64-linux-gnu]
   ```

Alternatively, add this to your .bash_profile to persist these settings on login:

    ```
    if [[ ${HOSTNAME%%.*} == webtest04* ]]
    then
      scl enable rh-ruby22 nodejs010 git19 v8314 python27 -- bash
    fi
    ```
    
Note that we now use Ruby 2.2.2.

### 3. Install gems of an app in vendor/bundle

Gems are no longer system installed. All the gems your app requires should be installed with the app by running:

```
bin/bundle install --path vendor/bundle
```

This will install all the gems from GitHub or rubygems.org into $APPROOT/vendor/bundle

### 4. Dev apps are at ~/ondemand/dev and shared apps are at ~/ondemand/share

Dev apps are any directory under ~/ondemand/dev.

### 5. Access https://ondemand3-dev.osc.edu for accessing and testing apps

Development apps will be available at https://ondemand3-dev.osc.edu/pun/dev/<APP_NAME>

Shared apps will be available at https://ondemand.osc.edu/pun/share/<APP_NAME>

### 6. The web hosts are isolated from the clusters

The web hosts have access to project space and the user home directories, but not to software installed on Oakley or Ruby nor access to the module system.

### 7. Accessing production log files.

Log files are located at /var/log/nginx/<user> on the appropriate host.

Both the stdout and stderr from the app process are piped to error.log.
