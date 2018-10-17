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
echo "Host controlRepoRead
 Hostname github.com
 StrictHostKeyChecking no
 IdentityFile /root/.ssh/controlRepoRead" > /root/.ssh/config

echo "-----BEGIN RSA PRIVATE KEY-----
MIIEowIBAAKCAQEAxgf6vAYaiCSdN671blglCC9bIfPD+MMUGMUMDwhvna+VZvFM
zE6ktvvpurk4OFPsh4g5xWWR3rRrh1r8LUH6jwRId1z3lQ4cF7HjTClyMU8uhocy
FkpUyVAr0p/paFzfdHvT8WBjUAN286NLZGjCKH0vEKRWhLpEk0HBTFlQ0YvOVsMF
VlzEwIW2zevR+NsXT0JrgIVGf3GeVMWEPzdyfFhO58RHan2YoYPpiJlYKuRH+9r9
bKR1n9NL0g9PhAdh9ZY0lvfA1HyCxbAyaFNWaYLve6zOYZQkyT3yJRtWwEEAoM7W
1VJ+RbzWD0y4N2ykty1BkguEwF2JsrvW2Dvp/wIDAQABAoIBAH0RIQuKl0sQRLKc
LqkHxiuLLPUebNA49AJIwDrmSwe9ko+3KZeGu4RNSOoCfD0m06UtJb9DTILoU1ji
34z9tG6Kd/HapwpeJOPaFwFM06/MoEeaLsnhG/cgSOz2zYR50y5P3iT9iPtJlOB+
auj5OFY16XmLMJEWyqRtzNSZO+96TefmW0eddmiswi4lraW/lrMhbXz4ZCkMFRpt
jFEW1OOEF4c8x80PeCNJPIfM9ElPumaZ+ghGkPfNrUS6NUExOgIQzJ1pZe5TumBT
06G5/2IKiSvyS0HM0SHDKfNIscvutqyRndKbbrI0RDc0SMKenFrxd6LOVXGIWrLp
Fl2/KFECgYEA4rqvkL5cyvY/Hc5B/DRvA+OknoC0EdBoMXWZ0xByxynxfUdsfOEB
3uZjcFfw1p9e4Ncv0EfGOXWDDhO/vuQdzDKc5byI2I6DKD/7/PnXCUA7x2M71YrJ
uhv61J/05K+rD8g9rnjJDZOFEwAWtuShr5hUQNAVOGKoZaqTZdVPCMsCgYEA35jV
WZ1aAWWc3JiL/LZGhHEezhwx7uttI9kBnd50Rp1L+B0uMkL6YD2fkLlZ962c9RnU
gEUQWeNw4R0B58N8aT7xQDfT44mKtfMaq7rfmh2Z3kR7d4I3MaWabO8ChBi426K3
z9oMhLzv0IvP8HtoaTRimtN3Tg/DvG+/MDx5YR0CgYBB0zdzi4D/P/zVF3Pa2BI/
C9FYXz9oSJxnd6AgQg9AuXGuEJVzsBPN9g96p115wi1Wk8MC8kOfnPlelec+cZYh
GbSpklIcpUt43RK4wIRo4Cg63BmcBr5IdSUepA4Ccun0HAukYtbkRScGfCkcEkbK
5yvW4VK32xTO53YBw6s9fwKBgQCHYeFkNjrl96Fni9HOvIqr7FYrk7TEJbXaa61n
6eZbTyhNXVW4RweUOBuiJCgOKAeN/ArHc4m381dIZijeLGXqz5qBOIxKC+B51G1E
p4x1oxCkHLDpJmXG4K9E396VHubmzXogFrVXtZI6ojzQLdiFQpulhP6KvE7WjI6l
ZShVHQKBgD294ABSFCe38Sk3aBNpqY+tJJdLt9UF8y4+RxBUUIgQg1NrDkNAcGZw
Sn2s7ArUIvkH1SfkGGKgFEShLDYnTVLCVvB1PEZFyrCNdY8wPanD9RJniVuHf+X2
wOrb7Bt2J87c7eG8pV77rCMpQ9nuTRtJXW1LBChaTx5OBXUlTaPF
-----END RSA PRIVATE KEY-----" > /root/.ssh/controlRepoRead

echo "ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQDGB/q8BhqIJJ03rvVuWCUIL1sh88P4wxQYxQwPCG+dr5Vm8UzMTqS2++m6uTg4U+yHiDnFZZHetGuHWvwtQfqPBEh3XPeVDhwXseNMKXIxTy6GhzIWSlTJUCvSn+loXN90e9PxYGNQA3bzo0tkaMIofS8QpFaEukSTQcFMWVDRi85WwwVWXMTAhbbN69H42xdPQmuAhUZ/cZ5UxYQ/N3J8WE7nxEdqfZihg+mImVgq5Ef72v1spHWf00vSD0+EB2H1ljSW98DUfILFsDJoU1Zpgu97rM5hlCTJPfIlG1bAQQCgztbVUn5FvNYPTLg3bKS3LUGSC4TAXYmyu9bYO+n/ controlRepoRead" > /root/.ssh/controlRepoRead.pub

chmod 600 /root/.ssh/controlRepoRead
chmod 600 /root/.ssh/controlRepoRead.pub
# r10 and control-repo:
/opt/puppetlabs/bin/puppet module install puppet-r10k
cat <<EOF > /var/tmp/r10k.pp
class { 'r10k':
  version => '2.6.4',
  sources => {
    'puppet' => {
      'remote'  => 'git@controlRepoRead:Mats93/control-repo.git',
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

***
### Kopiering av SSH:
```
# mkdir /root/.ssh ?

echo "Host controlRepoRead
 Hostname github.com
 StrictHostKeyChecking no
 IdentityFile /root/.ssh/controlRepoRead" > /root/.ssh/config

echo "-----BEGIN RSA PRIVATE KEY-----
MIIEowIBAAKCAQEAxgf6vAYaiCSdN671blglCC9bIfPD+MMUGMUMDwhvna+VZvFM
zE6ktvvpurk4OFPsh4g5xWWR3rRrh1r8LUH6jwRId1z3lQ4cF7HjTClyMU8uhocy
FkpUyVAr0p/paFzfdHvT8WBjUAN286NLZGjCKH0vEKRWhLpEk0HBTFlQ0YvOVsMF
VlzEwIW2zevR+NsXT0JrgIVGf3GeVMWEPzdyfFhO58RHan2YoYPpiJlYKuRH+9r9
bKR1n9NL0g9PhAdh9ZY0lvfA1HyCxbAyaFNWaYLve6zOYZQkyT3yJRtWwEEAoM7W
1VJ+RbzWD0y4N2ykty1BkguEwF2JsrvW2Dvp/wIDAQABAoIBAH0RIQuKl0sQRLKc
LqkHxiuLLPUebNA49AJIwDrmSwe9ko+3KZeGu4RNSOoCfD0m06UtJb9DTILoU1ji
34z9tG6Kd/HapwpeJOPaFwFM06/MoEeaLsnhG/cgSOz2zYR50y5P3iT9iPtJlOB+
auj5OFY16XmLMJEWyqRtzNSZO+96TefmW0eddmiswi4lraW/lrMhbXz4ZCkMFRpt
jFEW1OOEF4c8x80PeCNJPIfM9ElPumaZ+ghGkPfNrUS6NUExOgIQzJ1pZe5TumBT
06G5/2IKiSvyS0HM0SHDKfNIscvutqyRndKbbrI0RDc0SMKenFrxd6LOVXGIWrLp
Fl2/KFECgYEA4rqvkL5cyvY/Hc5B/DRvA+OknoC0EdBoMXWZ0xByxynxfUdsfOEB
3uZjcFfw1p9e4Ncv0EfGOXWDDhO/vuQdzDKc5byI2I6DKD/7/PnXCUA7x2M71YrJ
uhv61J/05K+rD8g9rnjJDZOFEwAWtuShr5hUQNAVOGKoZaqTZdVPCMsCgYEA35jV
WZ1aAWWc3JiL/LZGhHEezhwx7uttI9kBnd50Rp1L+B0uMkL6YD2fkLlZ962c9RnU
gEUQWeNw4R0B58N8aT7xQDfT44mKtfMaq7rfmh2Z3kR7d4I3MaWabO8ChBi426K3
z9oMhLzv0IvP8HtoaTRimtN3Tg/DvG+/MDx5YR0CgYBB0zdzi4D/P/zVF3Pa2BI/
C9FYXz9oSJxnd6AgQg9AuXGuEJVzsBPN9g96p115wi1Wk8MC8kOfnPlelec+cZYh
GbSpklIcpUt43RK4wIRo4Cg63BmcBr5IdSUepA4Ccun0HAukYtbkRScGfCkcEkbK
5yvW4VK32xTO53YBw6s9fwKBgQCHYeFkNjrl96Fni9HOvIqr7FYrk7TEJbXaa61n
6eZbTyhNXVW4RweUOBuiJCgOKAeN/ArHc4m381dIZijeLGXqz5qBOIxKC+B51G1E
p4x1oxCkHLDpJmXG4K9E396VHubmzXogFrVXtZI6ojzQLdiFQpulhP6KvE7WjI6l
ZShVHQKBgD294ABSFCe38Sk3aBNpqY+tJJdLt9UF8y4+RxBUUIgQg1NrDkNAcGZw
Sn2s7ArUIvkH1SfkGGKgFEShLDYnTVLCVvB1PEZFyrCNdY8wPanD9RJniVuHf+X2
wOrb7Bt2J87c7eG8pV77rCMpQ9nuTRtJXW1LBChaTx5OBXUlTaPF
-----END RSA PRIVATE KEY-----" > /root/.ssh/controlRepoRead

echo "ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQDGB/q8BhqIJJ03rvVuWCUIL1sh88P4wxQYxQwPCG+dr5Vm8UzMTqS2++m6uTg4U+yHiDnFZZHetGuHWvwtQfqPBEh3XPeVDhwXseNMKXIxTy6GhzIWSlTJUCvSn+loXN90e9PxYGNQA3bzo0tkaMIofS8QpFaEukSTQcFMWVDRi85WwwVWXMTAhbbN69H42xdPQmuAhUZ/cZ5UxYQ/N3J8WE7nxEdqfZihg+mImVgq5Ef72v1spHWf00vSD0+EB2H1ljSW98DUfILFsDJoU1Zpgu97rM5hlCTJPfIlG1bAQQCgztbVUn5FvNYPTLg3bKS3LUGSC4TAXYmyu9bYO+n/ controlRepoRead" > /root/.ssh/controlRepoRead.pub

chmod 600 /root/.ssh/controlRepoRead
chmod 600 /root/.ssh/controlRepoRead.pub
```