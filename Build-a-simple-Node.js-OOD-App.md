Starting in your home directory:

```sh
mkdir -p ~/ondemand/dev/ps
cd ~/ondemand/dev/ps
vim app.js
```

Add these contents to app.js:

```ruby
# a minimal node app that displays your running processes on the OOD web host
var http = require('http');
var exec = require('child_process').exec;

var server = http.createServer(function (request, response){
    exec('ps ufx', function(error, stdout, stderr){
        response.writeHead(200, {"Content-Type": "text/html"});
        response.write("<h2>" + new Date() + "</h2>");
        response.write("<pre>" + stdout + "</pre>\n");
        response.end();
    });
});
```

Access the app via /pun/dev/ps URL on your OnDemand instance i.e. https://ondemand.osc.edu/pun/dev/ps or https://webdev05.osc.edu/pun/dev/ps

To deploy to production, first add a manifest.yml YAML file specifying the title, category, and optionally icon:

```yaml
name: ps
category: Clusters
icon: fa://list
```

* valid categories currently are: Files, Jobs, Clusters, Desktops, Desktop Apps
* icons are Font Awesome icons

Then copy to production. Now everyone can launch the app from the Dashboard.

```sh
cd ~/ondemand/dev/ps
sudo mkdir -p /var/www/ood/apps/sys/ps
sudo rsync -rlptvu . /var/www/ood/apps/sys/ps
```

If you make a modification and need to restart the app, cd into the app directory then:

```sh
mkdir -p tmp
touch tmp/restart.txt
```