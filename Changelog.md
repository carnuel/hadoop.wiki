### 30.09.2015
Manuel
* Use `-v <path to directory>:/mnt` option to provide a host directory with resources inside the container
* `/etc/bootstrap.sh` needs the file `cluster.cnf` in `/mnt/cluster.cnf`

### 29.09.2015
Manuel
* Removed `-master|-slave` arguments, master and slave specified in cluster.cnf

### 28.09.2015
Manuel
* Changing /etc/hosts entry for 127.0.1.1 to actual ip
* Added a property to yarn-site.xml fpr pm-vm-ratio

### 27.09.2015
Manuel
* Generic image still not able to successfully end tests
* Hosts are added correctly to /etc/hosts
* XML-templates are properly edited

* Added ssh_config again 
* Added logging functionality to bootstrap.sh
* Added ip validation
* Changed the running mechanism of the image. Needs only 3 arguments (`-bash, -slave|-master, -config`)
* A single cluster configuration file `config.cnf` manages ips and hostnames for all participating hosts