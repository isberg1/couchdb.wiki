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
$ sudo apt-get update
$ sudo DEBIAN_FRONTEND=noninteractive apt-get -yq install couchdb
```
## Configurations:
### Creates a admin user with password 'password': 
```
$ curl -X PUT http://127.0.0.1:5984/_node/couchdb@<this-nodes-ip-address>/_config/admins/admin -d '"password"'
$ cat /opt/couchdb/etc/local.ini | grep admin
```
### Sets the bind-address to '0.0.0.0':
```
$ curl -X PUT http://admin:password@127.0.0.1:5984/_node/couchdb@127.0.0.1/_config/chttpd/bind_address -d '"0.0.0.0"'
$ cat /opt/couchdb/etc/local.ini | grep 0.0.0.0
```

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