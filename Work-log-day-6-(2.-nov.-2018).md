After all the trouble we had adding new repository keys to apt on our last work day, we decided we did not have time to implement a DB cluster setup. We then decided to focus more on making puppet unit tests instead, but we were unable to get even the simplest test to pass. The "pdk unit test" kept complaining it was unable to see the
parameters the program got from Hiera. We then realized that Erik had previously mentioned that using 
Hiera for our parameters was Puppets best practice, but it wasn't yet supported in the pdk program. We then abandon our plans for making automated tests, and focused on doing manual testing.

In this stage we discovered that when we tried to restart the couchdb service, it didn't manage to start successfully. After hours of troubleshooting we discovered the problem was that we had set the DB data directory to be configurable by a Hiera parameter. When the service was restarted it didn't manage to load any database files from the directory, beause the directory was emtpy. The original data directory turned out to be a symbolic link to another location. Because we where createing a new directory, the automatically created databases was not found by couchdb on startup. As time was running out we decided to remove the ability to change the data directory from our puppet manifest.

After this issue was resolved, we where ready to test again. We set the bind-address parameter in our control-repo profile, ran r10k on the puppet master and puppet agent on our client. We went to the login-page, but nothing happened.
Our configuration files where created, with the correct settings, but couchdb would not use them. We had written files to the '/opt/couchdb/etc/local.d/' folder, which should work according to the puppet documentation page, but didnt. We then changed the file in which the configuration was written to ('/opt/couchdb/etc/local.ini). 

We once again encounter problems with adding new repository keys to apt. We suspect that the use of "exec" in puppet code works differently than the way a command works in bash. We changed our code once again and tested
repeatedly by running "puppet agent -t" on new servers. 

Occasionly vi encountered problems when running "exec" to update apt. We got errors, but they didn't abort the compilation or running of the catalog. After some more googling, we discovered a functionality in the apt module
that might do this in a safer way. Though the apt modules puppet code for this is very difficult to understand, it does seem to work so far.

We tried to use Hiera for our apt settings (repository and key for the repo), but we where unable to get it to work, because of time constraints we decided to use apt as a resource and hardcode the repository settings.

Because of the many troubles we had with getting the installation and configruation to work, we did not have time to implement the cluster functionality. 


 