Starting in your home directory:

```sh
mkdir -p ~/ondemand/dev/ps
cd ~/ondemand/dev/ps
vim config.ru
```

Add these contents to config.ru:

```ruby
# a minimal rack app that displays your running processes on the OOD web host
run Proc.new { |env|
  content = "<h2>Process list generated at: #{Time.now}</h2>"
  content += "<pre>" + `ps fux` + "</pre>"

  ['200', {'Content-Type' => 'text/html'}, [content]]
}
```

Access the app via /pun/dev/ps URL on your OnDemand instance i.e. https://ondemand.osc.edu/pun/dev/ps or https://webdev05.osc.edu/pun/dev/ps

To deploy to production, first add a manifest.yml YAML file specifying the title, category, and optionally icon:

```yaml
name: PS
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