Add available ood gems here.

For building a web app:

* [osc_machete_rails gem](https://github.com/AweSim-OSC/osc_machete_rails) -  [docs](http://www.rubydoc.info/gems/osc_machete_rails/) - enable Rails apps to manage batch simulations using simulation templates

* [ood_appkit](https://github.com/OSC/ood_appkit) - Provides dataroot and application and numerous helper methods for system accessibility applications.

* [awesim_branding](https://github.com/AweSim-OSC/awesim_branding) Provides an AweSim branded header and backward compatibility for applications created with `awesim_rails` gem.

* [awesim_rails_logging](https://github.com/AweSim-OSC/awesim_rails_logging) - provide custom formatter to tag production logs with user and app token. We will eventually use this to provide developers access to logs of the users of their apps.

* [rails-application-template](https://github.com/AweSim-OSC/rails-application-template) - use to generate a new app using the command `awesim rails new`

Utility:

* [osc-vnc gem](https://github.com/AweSim-OSC/osc-vnc) - [docs](http://www.rubydoc.info/gems/osc-vnc) - help launch vnc sessions on compute nodes and Oxymoron cluster

* [osc-reservations gem](https://github.com/AweSim-OSC/osc-reservations) - [docs](http://www.rubydoc.info/gems/osc-reservations) - **this is currently broken** - provide read-only information about the reserved nodes you have access to

Dependencies:

* [osc-machete gem](https://github.com/AweSim-OSC/osc-machete) - [docs](http://www.rubydoc.info/gems/osc-machete/) - submit, check the status, setup dependencies, and stop batch jobs; a generic interface that sits in front of pbs-ruby 

* [osc_machete_rails gem](https://github.com/OSC/osc_machete_rails/) - [docs](http://www.rubydoc.info/gems/osc_machete_rails/) - Build and manage simulation workflows.

* [pbs-ruby gem](https://github.com/AweSim-OSC/pbs-ruby) - [docs](http://www.rubydoc.info/gems/pbs) - provide Ruby interface to Torque libraries
