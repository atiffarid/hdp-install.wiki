Welcome to the hdp-install wiki!

Select O/S at AWS: 

RHEL-6.5_HVM_GA-x86_64-4-HVM-Hourly2 - ami-63b6910a
------------------------------

Select Instance Type:

General Purpose m3.xlarge
------------------------------

Number of Instances {4}
------------------------------

Add Storage {30}
------------------------------

Configure Security Group

Security group name: atif_security1

Type: All traffic
------------------------------

Launch 

Create a new key pair

Key pair name: atifkey11
------------------------------

Use Puttygen

Convert .pem to .ppk
------------------------------

ip-172-31-5-27.ec2.internal
ec2-user@ec2-54-89-151-243.compute-1.amazonaws.com

ip-172-31-5-28.ec2.internal
ec2-user@ec2-54-175-29-96.compute-1.amazonaws.com

ip-172-31-5-29.ec2.internal
ec2-user@ec2-54-88-10-22.compute-1.amazonaws.com

sudo su -

Connect to a host in the cluster that includes the HDFS client.

Switch to the hdfs system account user.

su - hdfs

Using the HDFS client, make an HDFS directory for the user. For example, if your username is admin, you would create the following directory.

hadoop fs -mkdir /user/admin

Set the ownership on the newly created directory. For example, if your username is admin, you would make that user the directory owner.

hadoop fs -chown admin:hadoop /user/admin

