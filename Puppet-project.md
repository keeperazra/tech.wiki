Installing a new server setup.

# TO DO
1. Update puppet modules so that some resources (service restarts) use notify and refreshonly
2. Push puppet modules to github to see and edit them easier
3. Use hieradata to allow for proxy to use the httpd module but install its specific httpd.conf file.

# Servers
* fw - opensense firewall, 10.0.7.2
* puppet - puppet master and DNS, 10.0.7.5
* db - master database server, 10.0.7.6
* mw1 - mediawiki server, 10.0.7.7
* mw2 - mediawiki server, 10.0.7.8
* workstation - windows, 10.0.7.50
* proxy - httpd proxy, 10.0.7.9

These all need to be cabled onto the same vmware network (in this case, we're using vmnet7).

## fw
* Setup with one interface on bridged, and the other on vmnet7.
* Configure firewall as normal.

## DNS on puppet
Puppet server is a crazy, as it functions as the DNS server. I would recommend 3+ GB of RAM and two processors with two cores each.  
Start by setting up DNS
* yum install bind bind-chroot bind-utils
* ensure that the DNS lookup is going back to itself (`DNS1=10.0.7.5`)
* [/etc/named.conf](https://github.com/keeperazra/tech/blob/master/puppet/named.conf)
* [/var/named/alex.local.zone](https://github.com/keeperazra/tech/blob/master/puppet/alex.local.zone)
* [/var/named/alex.local.rev](https://github.com/keeperazra/tech/blob/master/puppet/alex.local.rev)
* systemctl start named
* systemctl enable named
* firewall-cmd --add-port=53/udp --permanent
* firewall-cmd --add-port=53/tcp --permanent  ; bug in curl libs does dns resolution over tcp
* firewall-cmd --reload
Now, every other server can be configured to use 10.0.7.5 as their DNS server.

## Installing puppet on all servers
Puppet should be installed on puppet, mw1, and mw2. For puppet, install puppetserver instead of puppet-agent
* rpm -Uvh https://yum.puppet.com/puppet6-release-el-7.noarch.rpm
* yum install puppet-agent

## puppet
* Edit /etc/sysconfig/puppetserver
    * JAVA_ARGS="-Xms1g -Xmx1g"  ; but do be sure to keep whatever else is in there
* Add `dns_alt_names = puppet.alex.local` to /etc/puppetlabs/puppet/puppet.conf
* On all puppet agents add `server = puppet.alex.local` to the same file
* systemctl start puppetserver
* systemctl enable puppetserver
* firewall-cmd --add-port=8140/tcp --permanent
* firewall-cmd --reload
* run `puppet resource service puppet ensure=running enable=true` on all puppet agents
* puppetserver ca list
* puppetserver ca sign --all
* Then we need to actually do something with puppet.

## db
* yum install mariadb-server
* systemctl start mariadb
* systemctl enable mariadb
* mysql
    * UPDATE mysql.user SET password=PASSWORD("REMOVED") WHERE user="root";
    * DROP USER ""@"%";
    * repeat the previous command with whatever modifications are necessary for as long as there are blank entries in SELECT user FROM mysql.user;
    * CREATE USER 'www-data'@'mw1.alex.local' IDENTIFIED BY "REMOVED";
    * CREATE USER 'www-data'@'mw2.alex.local' IDENTIFIED BY "REMOVED";
    * CREATE DATABASE wiki;
    * GRANT ALL ON wiki.* TO 'www-data'@'mw1.alex.local';
    * GRANT ALL ON wiki.* TO 'www-data'@'mw2.alex.local';
* verify mysql users are properly secured.

## mw*
~~On both mw servers, the command `setsebool -P httpd_can_network_connect 1` needs to be run in order to connect to the database. SELinux is annoying.~~ Handled by puppet runs, will update with more info later.

## proxy
Install httpd and replace the bottom of [httpd.conf](https://github.com/keeperazra/tech/blob/master/puppet/httpd.conf):
```
<Proxy balancer://mwservers>
    BalancerMember http://mw1.alex.local
    BalancerMember http://mw2.alex.local
    ProxySet lbmethod=bytraffic
</Proxy>

ProxyPass "/" "balancer://mwservers/"
ProxyPassReverse "/" "balancer://mwservers/"
```