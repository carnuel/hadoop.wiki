### 28.10.2015
Carlo

Changes to Config for multiple slaves per Host:
* 2 slaves per host:

  yarn.nodemanager.resource.memory-mb 4096 -> 2048
* 3 slaves per host:

  yarn.nodemanager.resource.memory-mb 2048 -> 1024
* 4 slaves per host: (not yet working)

  yarn.nodemanager.resource.memory-mb 1024 -> 768    (max allocated physical memory per note)

  yarn.app.mapreduce.am.resource.mb 1024 -> 768      (max needed phys mem per am.Job)

  mapreduce.map.memory.mb 1024 -> 768                (max needed phys mem per map.Job)

  mapreduce.reduce.memory.mb 1024 -> 768             (max needed phys mem per reduce.Job)

  maybe java opts need to be set to less then 768    (phys mem allocated for java heap)

### 01.10.2015
Carlo
* Branch Pipework: bootstrap.sh now deletes the old etc/hosts
* Branch Pipework: all slaves are now added to the etc/hosts of all slaves
* Tests from alexj and randomwrite now work for (Master+Slave) and (Master+Slave) + (Slave) Setup 
* () indicates containers running on the same host

### 30.09.2015
Carlo
* Pushed Branch Pipework. Pipework helps to connect containers with choosable static IPs
* Dockerhub carnuel/hadoop-pipework
* mainly changes to the bootstrap.sh to incorparate command -pipework

Example:

1. start Container with:

'sudo docker run --name="server" --hostname="server" -d carnuel/hadoop-pipework "/etc/bootstrap.sh" -pipework 136.199.51.105 hold'

2. Change IP of Container with:

'sudo pipework eth0 server 136.199.51.105/24@136.199.51.105'

3. Enter Container and finish initialization with:

'sudo docker exec -it server "/etc/bootstrap.sh" -pipework 136.199.51.105 start'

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