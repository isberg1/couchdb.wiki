researched couchDB config options to be set at install time by puppet


the options where found in the official documentation: [link](http://docs.couchdb.org/en/stable/index.html)


Then we made a list out of the ones we prioritized

we decided to base our modules map structure and file naming on the module gossinbackup.

afterwards we made a Puppetfile, hiera.yaml, common.yaml, install.pp(mostly done), init.pp(only params) and config.pp(made based on the previously mention list of config features we prioritized)

late that day we discovered that puppet forge had an "apt" module that would allow us to install couchdb in a cleaner way then we had been doing(less use of "exec")

