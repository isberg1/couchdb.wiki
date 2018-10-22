# Manuell installasjon og oppsett av CouchDB.
## Installasjon:
### Legg til repo:
```
$ echo "deb https://apache.bintray.com/couchdb-deb bionic main" \
    | sudo tee -a /etc/apt/sources.list
```

### Legg til repo nøkkel:
```
$ curl -L https://couchdb.apache.org/repo/bintray-pubkey.asc \
    | sudo apt-key add -
```

###  Oppdater og installer pakken:
```
$ sudo apt-get update && sudo apt-get install couchdb
```
## Konfigurasjon:
### Endre konfig til å lytte på alle porter:
```
 $ vim /opt/couchdb/etc/default.ini
 $ vim /opt/couchdb/etc/default.d/10-bind-address.ini
```
Her må du endra alle 'bind-address' felt til 0.0.0.0

### OpenStack Security Group:
Må ha regelen: 'Ingress på port 5984'

## Start og sjekk:
### Restart tjenesten: 
```
$ service couchdb restart
```
### Sjekk om bind-adress er korrekt:
```
$ netstat -an | grep 5984
```
Skal få outputen '0.0.0.0:5984'

### Test fra nettleseren: 
gå til 'http://\<ip-adresse\>:5984/_utils/'

***