researched couchDB config options to be set at install time by puppet


the options where found in the official documentation: [link](http://docs.couchdb.org/en/stable/index.html)


Then we made a list out of the ones we prioritized

we decided to base our modules map structure and file naming on the module gossinbackup.

afterwards we made a Puppetfile, hiera.yaml, common.yaml, install.pp(mostly done), init.pp(only params) and config.pp(made based on the previously mention list of config features we prioritized)

late that day we discovered that puppet forge had an "apt" module that would allow us to install couchdb in a cleaner way then we had been doing(less use of "exec") but this proved to be very difficult and in the end we were not able to get the "apt" module to work without issuing errors. we might have found a puppet bug her.
we locked down the execution of the installing manuscript to a strictly sequential order, but the errors we got indicated that it was running in a different order. what was viewed was that couchdb was working even though we got the errormessages

