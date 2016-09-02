**Create teamcity user**
```
sudo adduser teamcity
sudo mkdir /var/log/teamcity
```
**Install Dokku**
```
wget https://raw.githubusercontent.com/dokku/dokku/v0.7.1/bootstrap.sh
sudo DOKKU_TAG=v0.7.1 bash bootstrap.sh
sudo dokku plugin:install https://github.com/dokku/dokku-postgres.git postgres
```
**Create dokku app**
```
dokku apps:create tc
dokku storage:mount tc /home/teamcity:/data/teamcity_server/datadir
dokku storage:mount tc /var/log/teamcity:/opt/teamcity/logs
dokku proxy:ports-add tc http:80:8111
dokku domains:add tc.example.com
dokku postgres:create tc
dokku postgres:link tc tc
```
**Create Dockerfile**

_As alternative to Dokerfile method you could use method described [here](http://dokku.viewdocs.io/dokku/deployment/methods/images/#deploying-from-a-docker-registry)_
```
mkdir tc
git init
vim Dockerfile
```
_Dockerfile:_
```
FROM jetbrains/teamcity-server
EXPOSE 8111
```
```
git commit -am 'Setup Dockerfile'
```
**Deploy**
```
git push dokku@tc.example.com:tc master:master
open http://tc.example.com
```