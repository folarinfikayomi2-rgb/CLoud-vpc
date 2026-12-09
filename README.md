# CLoud-vpc

<picture><source media="(prefers-color-scheme: dark)" srcset="https://nextwork.ai/static/nextwork-logo-paper.svg" /><img src="https://nextwork.ai/static/nextwork-logo-leather.svg" alt="NextWork" width="300" /></picture>

# Build a Virtual Private Cloud

**Project Link:** [View Project](https://nextwork.ai/projects/7f907ac7-2473-5c15-a8be-edb36581cdba)

**Author:** Fikayomi Folarin

---

## Introducing Today's Project!

Hello Everyone, My name Is Fikayomi Folarin and In this project, I will demonstrate how to build a Virtual private cloud (VPC)  I'm doing this project to learn how to configur and gain practical knowledge on Cloud networking from what ive learnt.

## Virtual Private Clouds (VPCs)

### What I did in this step

In this step, I will navigate to the aws management console and search for vpc so it will bring the interface of the vpc. With this task, i'll gain practical knowledge on creating my first vpc in the aws cloud

### How VPCs work

VPCs are logically isolated section of the aws cloud where you can launch Aws services in a network environment you define. Without VPCs, Organisations will not have the capability of managing resources efficiently which can lead to data loss or worse, Data breaches.

### Why there is a default VPC in AWS accounts

There was already a default VPC in my account ever since my AWS account was created. This is because it grants new users access to resources they can use for learning without having to learn about creating a VPC all by theirselves to get started with the aws cloud. So aws provisioned a vpc when a new account is setup. You can also create a new custom VPC optionally

![Virtual Private Clouds (VPCs)](https://nextwork.ai/fikayomi-folarin/uploads/7f907ac7-2473-5c15-a8be-edb36581cdba_2facf927)

### Defining IPv4 CIDR blocks

To set up my VPC, I had to define an IPv4 CIDR block, which is 10.0.0.0/16, Which means the first 16 bits of the ipv4 adress is fixed and cannot be changed, While the other 8bits, Can go up to 255.255 ip ranges.

## Subnets

### What I did in this step

In this step, I will Setup a subnet in my VPC wherei will store, launch, and organise resources based on acceccibility and operational needs because a VPC without a subnet is like a city without a city, so we have to create subnets fo define where we launch our services from

### Creating and configuring subnets

Subnets are subdivision of a network where you can launch aws redources. A subnet can either be public or privae based on business needs and confidentiality. There are already subnets existing in my account, one for every availability zone in my region, I had 3 subnets available by default in my aws account

### Public vs private subnets

The difference between public and private subnets are;

\* Public subnets are used forresources that are meant to be publicly accessible over the internet and it has to have an internet gateway attached to it for it to allow internet traffic into the vpc.

\* While a Private vpc is used for internal resources which are not meant to be publicly accessible by anyone except authorized users. This Can be used in storing databases, customer records and etc.

\* For a subnet to be considered public, it has to have an internet gateway attached to it so it can allow internet traffic into the subnet

![Subnets](https://nextwork.ai/fikayomi-folarin/uploads/7f907ac7-2473-5c15-a8be-edb36581cdba_157c4219)

### Auto-assigning public IPv4 addresses

Once I created my subnet, I enabled AUTO ASSIGN PUBLIC IPV4 ADDRESS This setting makes sure that my subnet can have a public ip to access the internet

## Internet gateways

### What I did in this step

In this step, I will attach an internet gateway to my Subnet because without it, My subnet will not be able to allow/accept incoming internet traffic from users

### Setting up internet gateways

Internet gateways are the connectors of the internet and the subnet. The internet gateway allows the subnet to accept inbound internet traffic. Without it, our subnet will only be able to make requests with the vpc

Attaching an internet gateway to a VPC means resources can now access the internet and the services can now become available to users. If I missed this step, if i had a internet facing website without an internet gateway, users will not be able to access my website

![Internet gateways](https://nextwork.ai/fikayomi-folarin/uploads/7f907ac7-2473-5c15-a8be-edb36581cdba_4ae90410)


<picture><source media="(prefers-color-scheme: dark)" srcset="https://nextwork.ai/static/nextwork-logo-paper.svg" /><img src="https://nextwork.ai/static/nextwork-logo-leather.svg" alt="NextWork" width="300" /></picture>

# Creating a Private Subnet

**Project Link:** [View Project](https://nextwork.ai/projects/4e96e29d-98b8-551e-ae93-da39c36e30fd)

**Author:** Fikayomi Folarin

---

Continuing from the previous Project;


Continuing from My previous networking (VPC) project, In this project, I will demonstrate adding Private subnets  to my vpc and create route tables for it and also add security to the subnet I'm doing this project to learn more on AWS Networking (VPC)

### ✍️ What are we doing in this step?

In this step, I will create a Private subnet and add securitymeasures to it.

### ✍️ What are we doing in this step?

In this step, I will created a private subnet because i'll be hosting my private resouces into it which should not be publicly accessible

### What is Amazon VPC?

Amazon VPC is an isolatd section of the network where you can launch resources. It is useful because it gives you the ability to have your own logically isolated network and gives you full control over your network settings and security

### How I used Amazon VPC in this project

In today's project, I used Amazon VPC to create a private subnet, associate a route table, and created a NACL for the private subnet which blocks all potential access into the vpc

### One thing I didn't expect in this project was...

One thing I didn't expect in this project is how The knowledge of the previous task still gave me the clear understanding of how to go about all the tasks in this project

### This project took me...

This project took me 30minutes

## Private vs Public Subnets

The difference between public and private subnets is that:

\* A  public subnet is publicly accessible over the internet through an internet gateway. Public subnets are used launch resources which are not meant to be made public over the internet.

\* A private subnet is used to launch resources which are meant to stay confidential and not publicly accessible over the internet

Having private subnets are useful because It enhances confidentiality of services and resouces from being accessed by adversaries

My private and public subnets cannot have the same CIDR block to avoid overlapping of the subnets so i creaeda different IP range for each subnet

### ✍️ What are we doing in this step?

In this step, I will Create a route table for my private subnet because it directs my private resources where to send traffic

![Private vs Public Subnets](https://nextwork.ai/fikayomi-folarin/uploads/4e96e29d-98b8-551e-ae93-da39c36e30fd_afe1fdbd)

## A dedicated route table

By default, my private subnet is associated with The VPC aws generated when i created the vpc

I had to set up a new route table because the default route table has an internet gateway which will make my private subnet public

My private subnet's dedicated route table only has one inbound and one outbound rule that allows only traffic within my VPC

### ✍️ What are we doing in this step?

In this step, I will create a private Network ACLs because i do not want any unauthorized inbound and outbound traffic into my private subnet

![A dedicated route table](https://nextwork.ai/fikayomi-folarin/uploads/4e96e29d-98b8-551e-ae93-da39c36e30fd_b4b904b5)

## A new network ACL

By default, my private subnet is associated with with The default NACL that was created when i created the new VPC

I set up a dedicated network ACL for my private subnet because i do not want any unauthorized access into my private subnet. It should only send traffic within subnets in the VPC

My new network ACL has two simple rules an inbound rule That denies all inbound traffic and an outbound rule that denies all outbound traffic

![A new network ACL](https://nextwork.ai/fikayomi-folarin/uploads/4e96e29d-98b8-551e-ae93-da39c36e30fd_1ed2cb07)
