# Manuel installation and configuration of CouchDB
## Installation:
### Add couchdb repo:
```
$ echo "deb https://apache.bintray.com/couchdb-deb bionic main" \
    | sudo tee -a /etc/apt/sources.list
```

### Add repo key:
```
$ curl -L https://couchdb.apache.org/repo/bintray-pubkey.asc \
    | sudo apt-key add -
```

###  Update and install the package (skip wizard):
```
$ sudo apt-get update && sudo apt-get install -y --no-install-recommends couchdb
```
## Configurations:
### Change config to listen to all ports:
```
 $ vim /opt/couchdb/etc/default.d/10-bind-address.ini
```
Change all 'bind-address' fields to '0.0.0.0'

### OpenStack Security Group:
Must have the rule: 'Ingress on port 5984'

## Start og check:
### Restart the service: 
```
$ service couchdb restart
```
### Check if the bind-adress is correct:
```
$ netstat -an | grep 5984
```
Should get the output '0.0.0.0:5984'

### Test from browser: 
'http://\<ip-adresse\>:5984/_utils/'

***