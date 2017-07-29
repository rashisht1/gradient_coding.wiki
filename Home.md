## Welcome to the gradient_coding wiki!

This page contains instructions for running the associated implementation on Amazon EC2. We use a cluster management toolkit called StarCluster (http://star.mit.edu/cluster/) to manage a cluster of EC2 machines.

### StarCluster setup for Amazon EC2

* Install the StarCluster toolkit (http://star.mit.edu/cluster/)

* To configure StarCluster, edit the config file (found in `.starcluster` folder) as follows: 
    + Add AWS Security Keys in the fields `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY`. See [here](http://docs.aws.amazon.com/general/latest/gr/managing-aws-access-keys.html) for more details.
    + Add AWS User Id in the field `AWS_USER_ID`. See [here](http://docs.aws.amazon.com/general/latest/gr/acct-identifiers.html) for more details.
    + Generate an EC2 Key pair (see [here](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-key-pairs.html) for more details). Add the key location in the StarCluster config file, by defining a "key" in the config file, for e.g.  
        ```
        [key myrandomkey]   
        KEY_LOCATION = ~/myrandomlocation/myrandomkey.pem
        ```
    + Define plugin templates in the config file to add MPI and [mpi4py](http://pythonhosted.org/mpi4py/) to the EC2 cluster machines --- these are used in our implementation, and are not part of standard [AMIs](http://star.mit.edu/cluster/docs/0.93.3/manual/list_public_amis.html) provided by StarCluster.
        ```
        [plugin mpich2]
        SETUP_CLASS = starcluster.plugins.mpich2.MPICH2Setup
        
        [plugin mpi4py]
        SETUP_CLASS = starcluster.plugins.pypkginstaller.PyPkgInstaller
        PACKAGES = mpi4py
        ```
    + Define volume templates in the config file to attach an EBS volume to an EC2 cluster via NFS-share --- these may be used to store data. You will need the [volume id](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ebs-describing-volumes.html) of the EBS volume to attach it.
        ```
        [volume mydata]
        VOLUME ID = vol-123123123123
        MOUNT_PATH = /mydatapath
        ```
    + Define cluster templates in the config file to launch a cluster on EC2. Here is a sample configuration we used:
        ```
        [cluster myclusterconf]
        KEYNAME = myrandomkey
        CLUSTER_SIZE = 21
        CLUSTER_USER = sgeadmin
        CLUSTER_SHELL = bash
        NODE_IMAGE_ID = ami-6b211202
        NODE_INSTANCE_TYPE = t2.micro
        MASTER_IMAGE_ID = ami-3393a45a
        MASTER_INSTANCE_TYPE = m1.small
        PLUGINS = mpi4py, mpich2
        SPOT_BID = 0.5
        SUBNET_ID = subnet-9999a99b9
        PUBLIC_IPS = True
        VOLUMES = mydata
        ```
    + Some EC2 instances can only be launched on a subnet. See [here](http://docs.aws.amazon.com/AmazonVPC/latest/UserGuide/VPC_Subnets.html) to create it. Also, SPOT_BID specifies a spot bid for [spot type instances](https://aws.amazon.com/ec2/spot/)
* Once you have edited the config file and added a cluster template (`myclusterconf` in the above example), you can launch an EC2 cluster as:
    ```
    starcluster start -c myclusterconf mynewcluster
    ```
* You may ssh to the Master node in your cluster as:
    ```
    starcluster sshmaster mynewcluster
    ```
* Finally, you may terminate your cluster as:
    ```
    starcluster terminate mynewcluster
    ```

## Usage Instructions
* Launch an EC2 cluster using StarCluster.
* Clone this repository into the Master node of your cluster
* Specify the data path in the Makefile, or use make gen_data to generate an artificial dataset (of size specified in the Makefile)
* Edit the learning rate schedules in ...
* Specify the number of stragglers, and the total number of workers in the Makefile
* Use make ... to run gradient descent in the Naive mode, Fractional Repetition mode, Cyclic Repetition mode, or Ignoring Stragglers mode respectively. 