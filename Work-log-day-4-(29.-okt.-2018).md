we fixed many syntax errors in our code and managed to get our module to compile
then we tested our manifests on many couchDB nodes in openstack.
we git cloned into /etc/puppetlab/code/environment/producton/modules/
and ran puppet apply on examples/init.pp
it then compiled and installed couchDB
but we still had some errors when installing, butt they did not prevent installation
we did not have time to test the database functionality. 
