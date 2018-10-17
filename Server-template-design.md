# server template design

    1 manager
    x clienter
    automatisk instalert puppet(boot script)
    bruker openstack sin dns tjeneste
    security groupes exsiterer alerede

***
### Boot script (Puppet agent)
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

***
### Boot script: CouchDB servere (Puppet master)
```
#!/bin/bash -v
apt-get update
tempdeb=$(mktemp /tmp/debpackage.XXXXXXXXXXXXXXXXXX) || exit 1
wget -O "$tempdeb" https://apt.puppetlabs.com/puppet5-release-bionic.deb
dpkg -i "$tempdeb"
apt-get update
apt-get -y install puppetserver 
/opt/puppetlabs/bin/puppet resource service puppet ensure=stopped enable=true
/opt/puppetlabs/bin/puppet resource service puppetserver ensure=stopped enable=true
# configure puppet agent, and puppetserver autosign
/opt/puppetlabs/bin/puppet config set server localhost --section main
/opt/puppetlabs/bin/puppet config set runinterval 300 --section main
/opt/puppetlabs/bin/puppet config set autosign true --section master
# keys for hiera-eyaml TBA...
# r10 and control-repo:
/opt/puppetlabs/bin/puppet module install puppet-r10k
cat <<EOF > /var/tmp/r10k.pp
class { 'r10k':
  version => '2.6.4',
  sources => {
    'puppet' => {
      'remote'  => 'git@YOUR_CHOSEN_ID:USERNAME/control-repo.git',
      'basedir' => '/etc/puppetlabs/code/environments',
      'prefix'  => false,
    },
  },
}
EOF
/opt/puppetlabs/bin/puppet apply /var/tmp/r10k.pp

cd /etc/puppetlabs/code/environments/production/

/opt/puppetlabs/bin/puppet resource service puppetserver ensure=running enable=true
/opt/puppetlabs/bin/puppet agent -t # request certificate
/opt/puppetlabs/bin/puppet agent -t # configure manager
/opt/puppetlabs/bin/puppet agent -t # once more to update exported resources
/opt/puppetlabs/bin/puppet resource service puppet ensure=running enable=true
```