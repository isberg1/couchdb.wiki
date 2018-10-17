# puppet design
    
    1 puppet master
    x puppet clienter
    control repo design slik som i lab 6 Patterns for Provisioning and Updating Servers
    
***
### Boot script: Puppet master
!#/bin/bash
testing
***
### Boot script: CouchDB servere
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
