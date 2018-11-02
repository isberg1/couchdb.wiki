after all the trouble we had adding new repository keys to apt on our last work day, we decided we did not have time to implement a DB cluster setup. we den decided to focus more on making puppet unit tests instead. but we were unable to get even the simplest test to pass. the "pdk unit test" keep complaining it was unable to see the
parameters the program got from Hiera. we then realized that Erik had previously mentioned that that do using 
Hiera for our Data was Puppet best practice, it wasn't yet supported in the pdk program. we then abandon our plans for making automated tests, and focused on doing manual testing.

