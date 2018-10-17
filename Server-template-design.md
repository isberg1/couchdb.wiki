# server template design

    1 manager
    x clienter
    automatisk instalert puppet(boot script)
    bruker openstack sin dns tjeneste
    security groupes exsiterer alerede

***
Openstack Heat creates the following:
 * 1 router
 * subnet 192.168.180.0/24
 * 5 couchDB servers (0-5)
 * 1 manager (puppet master)
