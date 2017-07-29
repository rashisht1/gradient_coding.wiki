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
    + Define plugins in the config file to add MPI and [mpi4py] (http://pythonhosted.org/mpi4py/) to the EC2 cluster machines --- these are used in our implementation, and are not part of standard [AMIs](http://star.mit.edu/cluster/docs/0.93.3/manual/list_public_amis.html) provided by StarCluster
        ```
        [plugin mpich2]
        SETUP_CLASS = starcluster.plugins.mpich2.MPICH2Setup
        
        [plugin mpi4py]
        SETUP_CLASS = starcluster.plugins.pypkginstaller.PyPkgInstaller
        PACKAGES = mpi4py
        ```
    + Add a cluster configuration to launch on EC2. Here is a sample configuration we used:
        


## Usage Instructions