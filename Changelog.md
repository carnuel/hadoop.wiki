### 27.09.2015
Manuel
* Generic image still not able to successfully end tests.
* Hosts are added correctly to /etc/hosts
* XML-templates are properly edited

* Added ssh_config again 
* Added logging functionality to bootstrap.sh
* Added ip validation
* Changed the running mechanism of the image. Needs only 3 arguments (`-bash, -slave|-master, -config`)
* A single cluster configuration file `config.cnf` manages ips and hostnames for all participating hosts