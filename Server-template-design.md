# server template design

    1 manager
    x clienter
    automatisk instalert puppet(boot script)
    bruker openstack sin dns tjeneste
    security groupes exsiterer alerede

***
### Boot script: CouchDB servere (Puppet agent)
```
#!/bin/bash -v

# Installing puppet agent:
tempdeb=$(mktemp /tmp/debpackage.XXXXXXXXXXXXXXXXXX) || exit 1
wget -O "$tempdeb" https://apt.puppetlabs.com/puppet5-release-bionic.deb
dpkg -i "$tempdeb"
apt-get update
apt-get -y install puppet-agent

# Puppet settings:
/opt/puppetlabs/bin/puppet resource service puppet ensure=stopped enable=true
/opt/puppetlabs/bin/puppet config set server MANAGER_IP --section main         # MANAGER_IP = Puppet server.
/opt/puppetlabs/bin/puppet agent -t                                            # Requests Cert.
/opt/puppetlabs/bin/puppet agent -t                                            # Configures.
/opt/puppetlabs/bin/puppet resource service puppet ensure=running enable=true
```