# Setting up HTTPS

CA
* cd /etc/pki/CA
* touch index.txt
* echo 1000 > serial
* openssl genrsa -des3 -out private/cakey.pem 2048
* openssl req -new -x509 -days 365 -key private/cakey.pem -out cacert.pem

Webserver
* openssl req -newkey rsa:2048 -keyout websrv.key -out websrv.csr
* scp to CA

CA
* openssl ca -out websrv.crt -infiles websrv.csr
* scp back to webserver

Webserver
* yum -y install mod_ssl
* /etc/httpd/conf.d/ssl.conf
    * SSLCertificateFile /etc/pki/tls/certs/websrv.crt
    * SSLCertificateKeyFile /etc/pki/tls/private/websrv.key
* firewall-cmd --add-service=https --permanent
* firewall-cmd --reload
* systemctl restart httpd
* /etc/httpd/conf.d/rewrite.conf
```
RewriteEngine On
RewriteCond %{HTTPS} !=on
RewriteRule ^/?(.*) https://%{SERVER_NAME}/$1 [R=301,L]
```