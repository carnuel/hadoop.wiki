### Usage:
Pulling the image
* docker pull carnuel/hadoop-cluster

Running the image
* docker run -it --net="host" carnuel/hadoop-cluster "/etc/bootstrap.sh" -bash -slave|-master -config $(<cluster.cnf)

### Agreements:
The cluster configuration takes place in the file cluster.cnf. The running command (see Usage: Running the Image) reads the content of the file cluster.cnf and assigns it to the argument -config. The file must contain information to all hosts participating in the hadoop cluster. Each host gets an entry in the file in the following format
* <host_ip>;<hostname>;<?type>
* Mandatory information are the host's ip and and name. Optional is the host's running type, which is either `master` or `slave`
* One entry must be of type `master` so all hosts can find the namenode and the resourcemanager