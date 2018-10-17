we agreed on using 3 git-hub repos for the project
* puppet module: https://github.com/isberg1/Puppet-CouchDB
* HEAT template: https://github.com/isberg1/Openstack-HEAT
* Control-repo: https://github.com/mats93/control-repo

For the project we would  use the Work style introduced in lab 6. we will do our coding on 1
computer. push the result to our git control-repo. and r10 would pull it down to the puppet master, who would
deploy the code to the puppet agent nodes. 

we first tried to use the server template from lab 2 and then making our own boot script
that would install puppet server, puppet agent and r10k, but we were unsuccessful as the puppet agent and manager were
unable to communicate whit each other.

then we tried to use the server template from lab 11, but this was also quite time consuming as we had to refactor
large portions of the templates. we had problems with removing the unneeded nodes in iac_infraservices.yaml, as there
where dependencies in other files. Eventually we manage to create a stack successfully. But now we encountered problems
with things like DNS name resolution, unknown puppet resource types and puppet master and agent communication.

Since we tried to make our own, smaller version of the 'lab 11', we removed alot of the modules in the Puppetfile. This caused troubles for us, since we were missing modules needed by the profile definitions. After some trial and error, we got a version of the 'control-repo' running. 

our last task was to find a couchDB module to work on, and to find things we could improvements 
chosen moduel: https://forge.puppet.com/zpetr/couchdb

tasks to do 
* rewrite the module to only minialy use the "exec" resource
* make suport for cluster
* move data to hiera

