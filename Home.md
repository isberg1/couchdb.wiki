# Welcome to the Puppet-CouchDB wiki

## Table of contents:
 1. [Manual installation of CouchDB](https://github.com/isberg1/Puppet-CouchDB/wiki/Manual-installation-of-CouchDB)
 2. [Project backlog](https://github.com/isberg1/Puppet-CouchDB/wiki/Project-backlog)
 3. [Puppet template design](https://github.com/isberg1/Puppet-CouchDB/wiki/Puppet-template-design)
 4. [Server template design](https://github.com/isberg1/Puppet-CouchDB/wiki/Server-template-design)
 5. [Work-log day 1](https://github.com/isberg1/Puppet-CouchDB/wiki/Work-log-day-1-(17.-okt.-2018))
 6. [Work-log day 2](https://github.com/isberg1/Puppet-CouchDB/wiki/Work-log-day-2-(22.-okt.-2018))

***
### Automatic deploy:
 * The infrastructure is created with OpenStack Heat [repo](https://github.com/isberg1/Openstack-HEAT)
 * User-data bootscripts installs puppet master and agents.
 * We use r10k on the puppet master to pull a puppet-control repo, and assign roles the our servers [repo](https://github.com/mats93/control-repo)
 * The control-repo gets the CouchDB module from the 'master' branch, from the Puppetfile.
***