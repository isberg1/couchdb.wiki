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

The servers run bootscripts on startup.
 * Manager -> Installs puppetserver and r10k.
 * couchDB -> installs puppet agents

All servers are defined to a role, and puppet uses self-signed certs, they wil get the rest of their configuration from puppet.


Link to [control-repo](https://github.com/mats93/control-repo)

Link to [OpenStack-Heat](https://github.com/isberg1/Openstack-HEAT)
