## get the latest java

you are accepting oracle jdk license with this command
```bash
wget --no-cookies --header "Cookie: gpw_e24=http%3A%2F%2Fwww.oracle.com%2F; oraclelicense=accept-securebackup-cookie" http://download.oracle.com/otn-pub/java/jdk/8u60-b27/jdk-8u60-linux-x64.rpm
sudo rpm -i jdk-8u60-linux-x64.rpm
sudo /usr/sbin/alternatives --config java
```

## elasticsearch

```bash
sudo rpm --import https://packages.elastic.co/GPG-KEY-elasticsearch
sudo vi /etc/yum.repos.d/elasticsearch.repo
```
create the file
```
[elasticsearch-1.4]
name=Elasticsearch repository for 1.4.x packages
baseurl=http://packages.elastic.co/elasticsearch/1.4/centos
gpgcheck=1
gpgkey=http://packages.elastic.co/GPG-KEY-elasticsearch
enabled=1
```
continue with commands
```bash
sudo yum install elasticsearch
sudo chkconfig --add elasticsearch
sudo vi /etc/elasticsearch/elasticsearch.yml
```
set the cluster name while editing the file
```
...
# Cluster name identifies your cluster for auto-discovery. If you're running
# multiple clusters on the same network, make sure you're using unique names.
#
cluster.name: nuxeo
...
```
continue with commands
```bash
sudo /etc/init.d/elasticsearch start
```