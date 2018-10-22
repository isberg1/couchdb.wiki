We tried to test out existing Puppet modules for a couchDB installation, but was not succesfull to get them working.

We tried the following modules from the [Puppet forge](https://forge.puppet.com/): 
 * https://forge.puppet.com/zpetr/couchdb
 * https://forge.puppet.com/jonbrouse/couchdb 

We had trubles with the dependencies of the modules. After trying multiple version of the dependencies we gave up, and decided to make our own module.
***
To get a better understanding of the CouchDB application, we tried to install it manually, we followed to instructions at [the official documentation site](http://docs.couchdb.org/en/latest/install/unix.html#installation-using-the-apache-couchdb-convenience-binary-packages).

We created a wiki to describe the steps taken to install it [(link)](https://github.com/isberg1/Puppet-CouchDB/wiki/Manual-installation-of-CouchDB).
***
We created a smal puppet file to install CouchDB, and it worked.

We used "PDK new module couchdb" to generate the files and folders in the repo, and added the 'testing' branch.

We added the repository 'master' branch in the Puppetfile of our control-repo. This repo is now pulled when running "r10k deploy environment -pv".

***
we agreed on the following work plan:

make a backlog of possible tasks to do based on features found in the official documentation [(link)](http://docs.couchdb.org/en/latest/index.html)

try to get Erik Hjelmås to help us with prioritizing the backlog tasks.

make puppet code for implementing those tasks.
