<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Launching VPC Resources

**Project Link:** [View Project](http://learn.nextwork.org/projects/aws-networks-ec2)

**Author:** asif naeem  
**Email:** asifnaim0123@gmail.com

---

## Launching VPC Resources

![Image](http://learn.nextwork.org/delighted_chartreuse_swift_buddha's_hand_citron/uploads/aws-networks-ec2_8ee57662)

---

## Introducing Today's Project!

### What is Amazon VPC?

Amazon VPC is a private and isolated section in amazon cloud and it is useful because it gives a full control over the resources and internal and extarnal traffic control between and outside our isolated logical presence, in short cloud.

### How I used Amazon VPC in this project

I used Amazon VPC to create ec2 instances as part of both private and public subnet.

### One thing I didn't expect in this project was...

One thing I didn't expect in this project had so many technical terms to learn while doing the hands on.

### This project took me...

This project took me around one hour to complete.

---

## Setting Up Direct VM Access

Directly accessing a virtual machine means configuring or installing software, running scripts to the Ec2 instance, 

### SSH is a key method for directly accessing a VM

SSH traffic means traffic through Secure Shell, is the protocol we use for this secure access to a remote machine. When we want to connect to the instance, SSH verifies that we  possess the correct private key corresponding to the public key on the server, ensuring only authorized users can access the instance.

### To enable direct access, I set up key pairs

Key pairs are private and public key pair, where private key is kept with user and public key is saved in the server. It is a way to allow only the specific user/user group to comminicate directly with the server. Server generates a challenge with the public key, that can be resolved only with the other part of the pair that is the private key.

A private key's file format means the format of the file that contains the key, i.e. where the key is saved. Not every file format is readable to sort of OS. My private key's file format was .pem.

---

## Launching a public server

I had to change my EC2 instance's networking settings by replacing the default VPC to my created VPC named as 'Test Vpc one', then I provided my public subnet, added the security group I have created. 

![Image](http://learn.nextwork.org/delighted_chartreuse_swift_buddha's_hand_citron/uploads/aws-networks-ec2_88727bef)

---

## Launching a private server

My private server has its own dedicated security group because the accessiblity for both of the servers are different. Public server is created so that it can be accessible from internet, but private server should be more restrictive to any random access. That's why the security groups differ for both of the servers.

My private server's security group's source is my public server's security group which means only from the resources of the public server can have access to our private server.

![Image](http://learn.nextwork.org/delighted_chartreuse_swift_buddha's_hand_citron/uploads/aws-networks-ec2_4a9e8014)

---

## Speeding up VPC creation

I used an alternative way to set up an Amazon VPC! This time, I used 'VPC and more' option to create a vpc, where I have typed the tag name of the vpc, and resource map shows the associated subnets, route tables and network connections with the given name tag.

A VPC resource map is a architecctural view of a VPC and its subnets, route tables , network connections. It gives a better view showing how they are all connected with another route table/internet gateway or which subnet(private) is not connected to any IG(internet gateway).

My new VPC has a CIDR block of '10.0.0.0/16' It is possible for my new VPC to have the same IPv4 CIDR block as my existing VPC because usually any two AWS VPCs in same or differetent zone are isolated from each other and they do not raise any IP conflict with each other.

![Image](http://learn.nextwork.org/delighted_chartreuse_swift_buddha's_hand_citron/uploads/aws-networks-ec2_1cbb1b88)

---

## Speeding up VPC creation

### Tips for using the VPC resource map

When determining the number of public subnets in my VPC, I only had two options: 0 or 2 This was because as we have picked 2 availablity zone, so that if either of the public subnet is unavailable the other one will still serve.

The set up page also offered to create NAT gateways, which are the gatways that enable the private subnets to update for their security patch but at the same time restrict any inbound traffic while keeping the private IP unexposed to public network.

![Image](http://learn.nextwork.org/delighted_chartreuse_swift_buddha's_hand_citron/uploads/aws-networks-ec2_8ee57662)

---

---
