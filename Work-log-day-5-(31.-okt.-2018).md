The plan for today was to split in two. One would work on making tests, and the other wold start on installing a DB cluster.

But first we had to modify our control repo to roll out couchDB to nodes from a puppet master server. This turned out to be much more difficult then we had expected. We made several errors in naming and syntax of puppet role, profile and node definition. Which resulted in puppet not beeing able to find the relevant classes when compiling the catalog.

After we had sorted out these problems we found that the catalog still wouldn't compile. But this time it was 
because of the errors we had previously encountered while running "puppet apply examples/init.pp". When these errors occurred on a puppet master - puppet slave setup they prevented installation of couchDB on the node.
After almost a full work day, we made substantial progress by identifying the souce of the porblem. Which seems 
to be the exec of  
* command => '/usr/bin/curl -sS -L https://couchdb.apache.org/repo/bintray-pubkey.asc  | sudo /usr/bin/apt-key add -',

This, we canged to:
* command => '/usr/bin/wget  -q https://couchdb.apache.org/repo/bintray-pubkey.asc  -O /tmp/key;apt-key add /tmp/key;rm /tmp/key',    

The error are no longer appearing at installation time. and we are able to run "puppet agent -t" repeatedly without any problems

For unknown reasons it now takes about 15 min for our manager node to become an opperationall puppet master. last work day this was done in under 5 min. and it takes 30 min before we are able to run "puppet agent -t" successfully on the couchDB node.

From the instance log, it looks like the 'r10k deploy' commands is causing the long wait times, maybe there is a network issue or the repo has grown to large, with all its dependencies.

For testing we use jenkins, the jenkins server will test with PDK validate metadata, puppet and PDK unit test.