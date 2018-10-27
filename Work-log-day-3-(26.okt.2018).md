researched couchDB config options to be set at install time by puppet


the options where found in the official documentation: [link](http://docs.couchdb.org/en/stable/index.html)


Then we made a list out of the ones we prioritized

we decided to base our modules map structure and file naming on the module gossinbackup.

afterwards we made a Puppetfile, hiera.yaml, common.yaml, install.pp(mostly done), init.pp(only params) and config.pp(made based on the previously mention list of config features we prioritized)

late that day we discovered that puppet forge had an "apt" module that would allow us to install couchdb in a cleaner way then we had been doing(less use of "exec") but this proved to be very difficult and in the end we were not able to get the "apt" module to work without issuing errors. we might have found a puppet bug her.
we locked down the execution of the installing manuscript to a strictly sequential order, but the errors we got indicated that it was running in a different order. what was viewed was that couchdb was working even though we got the errormessages

```
changes in config to be made in 


"/opt/couchdb/etc/local.ini" 
or
"/opt/couchdb/etc/local.d/*.ini" ?????

configurable features in hiera
* database_dir http://docs.couchdb.org/en/stable/config/couchdb.html
* file_compression http://docs.couchdb.org/en/stable/config/couchdb.html
* max_dbs_open http://docs.couchdb.org/en/stable/config/couchdb.html
* uuid http://docs.couchdb.org/en/stable/config/couchdb.html
* max_document_size http://docs.couchdb.org/en/stable/config/couchdb.html
* couch_peruser http://docs.couchdb.org/en/stable/config/couch-peruser.html
* ip addres and port "chttpd" http://docs.couchdb.org/en/stable/config/http.html

* Logging options http://docs.couchdb.org/en/stable/config/logging.html
 
security
* default_security http://docs.couchdb.org/en/stable/config/couchdb.html
* authentication_handlers http://docs.couchdb.org/en/stable/config/http.html
* administrate couchDB by curl comands(default port 5986) httpd http://docs.couchdb.org/en/stable/config/http.html
* ssl http://docs.couchdb.org/en/stable/config/http.html
* Server Administration http://docs.couchdb.org/en/stable/config/auth.html
* Authentication Configuration http://docs.couchdb.org/en/stable/config/auth.html
```
