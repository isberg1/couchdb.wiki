after all the trouble we had adding new repository keys to apt on our last work day, we decided we did not have time to implement a DB cluster setup. we den decided to focus more on making puppet unit tests instead. but we were unable to get even the simplest test to pass. the "pdk unit test" keep complaining it was unable to see the
parameters the program got from Hiera. we then realized that Erik had previously mentioned that that do using 
Hiera for our Data was Puppet best practice, it wasn't yet supported in the pdk program. we then abandon our plans for making automated tests, and focused on doing manual testing.

in this stage we discovered that when we tried to restarted the couchdb service. it didn't manage to start successfully. hours of error searching later we discovered the problem was that we had set the DB data directory to be configurable by a Hiera parameter. when the service was restarted it didn't mange to use the new directory.
in fact it needed a admin to manually edit a symbolic link. as time war running out we decided to remove the ability to change the data directory via our puppet manifest. 

we once again encounter problem with adding new repository keys to apt. we suspect that the use of "exec" in puppet code works differently  than the way a command works in bash. we changed our code once again and tested
repeatedly by running "puppet agent -t" on new servers. 

occasion vi encountered problems when running "exec" to update apt. we got errors,but they didn't abort the compilation or running of the catalog. after some more googling, we discovered a functionality in the apt module
that might do this in a safer way. though the apt modules puppet code for this is wery difficult to understand, it does seem to work so far.



 