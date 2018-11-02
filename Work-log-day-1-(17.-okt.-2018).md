We agreed on using 3 github repos for the project:
* Puppet module: https://github.com/isberg1/Puppet-CouchDB
* HEAT templates: https://github.com/isberg1/Openstack-HEAT
* Control-repo: https://github.com/mats93/control-repo

For the project we would  use the Work style introduced in lab 6. We will do our coding on 1
computer. Push the result to our git control-repo. r10 would pull it down to the puppet master, who would
deploy the code to the puppet agent nodes. 

We first tried to use the server template from lab 2 and then making our own boot script
that would install puppet server, puppet agent and r10k, but we were unsuccessful as the puppet agent and manager were
unable to communicate whit each other.

Then we tried to use the server template from lab 11, but this was also quite time consuming as we had to refactor
large portions of the templates. We had problems with removing the unneeded nodes in iac_infraservices.yaml, as there
where dependencies in other files. Eventually we manage to create a stack successfully. But now we encountered problems
with things like DNS name resolution, unknown puppet resource types and puppet master and agent communication.

Since we tried to make our own, smaller version of the 'lab 11', we removed alot of the modules in the Puppetfile. This caused troubles for us, since we were missing modules needed by the profile definitions. After some trial and error, we got a version of the 'control-repo' running. 

our last task was to find a couchDB module to work on, and to find things we could improvements 
chosen moduel: https://forge.puppet.com/zpetr/couchdb

Tasks to do 
* Rewrite the module to only minialy use the "exec" resource
* Make suport for cluster
* Move data to hiera

