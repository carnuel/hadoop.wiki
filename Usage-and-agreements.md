### Usage:
Pulling the image
* docker pull carnuel/hadoop-cluster

Running the image
* docker run -it -v `<path to directory>`:/mnt --net="host" carnuel/hadoop-cluster "/etc/bootstrap.sh" -bash

### Agreements:
The cluster configuration takes place in the file `cluster.cnf`. `<path to directory>` needs to point to the directory where `cluster.cnf` is saved (see Usage: Running the Image). The images reads the content of the cluster configuration and starts it accordingly (as slave or master). The file must contain information to all hosts participating in the hadoop cluster. Each host gets an entry in the file in the format `<host_ip>;<hostname>;<?type>`. In addition the following information must be considered:
* Options for `host IP`, `hostname` and a `type` can be specified
* The host's ip and name are mandatory. The host's running type is optional
* The host's running type is either `master` or `slave`
* The options are separated by a semicolon
* Exactly one host must be of type `master` so all hosts can find the namenode and the resourcemanager
* Multiple hosts must be separated by whitspace
* e.g. `127.0.0.1;hostname2.xy.z;master 127.0.0.2;hostname.xy.z`