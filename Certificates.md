Debian
Jak vidno z dokumentu z března 2014, Debian již nadále nedistribuuje kořenové certifikáty CACert jako součást svých instalačních balíčků.

Můžete však i nadále importovat kořenové certifikáty CAcert takto:


$ wget http://www.cacert.org/certs/root.crt http://www.cacert.org/certs/class3.crt
$ sudo cp root.crt /usr/local/share/ca-certificates/cacert-root.crt
$ sudo cp class3.crt /usr/local/share/ca-certificates/cacert-class3.crt
$ sudo update-ca-certificates
Výstup by měl vypadat asi takto:


$ sudo update-ca-certificates
Updating certificates in /etc/ssl/certs... 2 added, 0 removed; done.
Running hooks in /etc/ca-certificates/update.d....
Adding debian:cacert-class3.pem
Adding debian:cacert-root.pem
done.
done.
To je všechno. Pro další informace viz man update-ca-certificates a /usr/share/doc/ca-certificates/README.Debian z balíčku ca-certificates.

http://wiki.cacert.org/FAQ/ImportRootCert/CZ#Debian