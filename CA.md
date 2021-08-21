
Create certificates for SSL certification

E.g. to set up Apache2 mod_SSL for HTTPS

Create pfx and then extract the necessary certs from it. Note:

- Chrome require min size RSA of 2048
- Chrome ignore CN and requires SAN (Subject Alternative Name) [article](https://alexanderzeitler.com/articles/Fixing-Chrome-missing_subjectAltName-selfsigned-cert-openssl/) [extract certs](https://www.jasonheckman.com/technology/converting-a-pfx-certificate-bag-to-use-with-apache-ssl/)

To extract certs:

    sudo openssl pkcs12 -in server.pfx -nocerts -out server.pem -nodes

    sudo openssl pkcs12 -in server.pfx -clcerts -nokeys -out nswarm.crt

    sudo openssl pkcs12 -in server.pfx -nocerts -out server.key

    # make correct format
    sudo openssl rsa -in server.key -outform PEM -out server.pem.key

    sudo openssl pkcs12 -in server.pfx -cacerts -nokeys -out server_cabundle.pem
