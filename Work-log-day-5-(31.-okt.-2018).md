the plan for today was to split in two. one would work on making tests, and the other wold start on installing a DB cluster.

but first we had to modify our control repo to roll out couchDB to nodes from a puppet master server. this turned out to be much more difficult then we had expected. we made several errors in naming and syntax of puppet role, profile and node definition. which resulted in puppet not beeing able to find the relevant classes when compiling the catalog.

after we had sorted out those problem we fount that the catalog still wouldn't compile. but this time it was 
because of the errors we had previously encountered while running "puppet applay examples/init.pp". when these errors occurred on a puppet master - puppet slave setup they prevented installation of couchDB on the node.
after almost a full work day  we made substantial progress by identifying the souce of the porblem. which seems 
to be the exec of  
* command => '/usr/bin/curl -sS -L https://couchdb.apache.org/repo/bintray-pubkey.asc  | sudo /usr/bin/apt-key add -',

this we canged to:
* command => '/usr/bin/wget  -q https://couchdb.apache.org/repo/bintray-pubkey.asc  -O /tmp/key;apt-key add /tmp/key;rm /tmp/key',    

  

for unknown reasons it now takes about 15 min for our manager node to become an opperationall puppet master. last work day this was done in under 5 min
