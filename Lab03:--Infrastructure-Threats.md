## Problem Statement

- Using your server perform cloud auditing on an AWS Cloud account and analyze the report.

https://github.com/nccgroup/ScoutSuite
- Execute OS auditing on your server and analyze the report for the same.

https://github.com/trimstray/otseca
- Execute CIS benchmarks on the MySQL setup created by you.

https://github.com/opstree-security/mysql-baseline
- Execute Nmap from your local system and scan all the open ports for your given servers.

## Solution Cloud Auditing

Using your server perform cloud auditing on an AWS Cloud account and analyze the report. Scout Suite is an open-source multi-cloud security-auditing tool, which enables security posture assessment of cloud environments.

```shell
git clone https://github.com/nccgroup/ScoutSuite.git
cd ScoutSuite
```

In order to run it, we need python3 or python, pip, and virtualenv. For this demo, we will use python3.

```shell
sudo apt-get install python3
```

Let's install pip which installs packages or libraries for python.

```shell
sudo apt-get install python3-pip
```

Install scoutsuite

```shell
pip install scoutsuite
```

![](https://github.com/PrashantKumar1291998/DevSecOps/wiki/images/lab3/6.png)

Let's check the scout suite version and help page to see attributes it supports

```shell
scout --version
```

![](https://github.com/PrashantKumar1291998/DevSecOps/wiki/images/lab3/7.png)

```shell
scout --help
```

![](https://github.com/PrashantKumar1291998/DevSecOps/wiki/images/lab3/8.png)

Also as you can see it supports multiple clouds.

**Step1: Execute scout suite on AWS**

```shell
scout aws
```

![](https://github.com/PrashantKumar1291998/DevSecOps/wiki/images/lab3/11.png)

You can see the report in chrome automatically once the process is completed. Also, the report is stored in directory scoutsuite-report in its current location.

![](https://github.com/PrashantKumar1291998/DevSecOps/wiki/images/lab3/12.png)

Now let's check the report. Let's see the EC2.

![](https://github.com/PrashantKumar1291998/DevSecOps/wiki/images/lab3/13.png)

You can see many checks like:- EBS Snapshot Not Encrypted Security Group Opens All Ports to All Security Group Opens MySQL Port to All

Let's click on Security Group Opens MySQL Port to All

It means that there are some security groups where we have allowed 0.0.0.0/0 for port 3306.

![](https://github.com/PrashantKumar1291998/DevSecOps/wiki/images/lab3/21.png)

![](https://github.com/PrashantKumar1291998/DevSecOps/wiki/images/lab3/14.png)

![](https://github.com/PrashantKumar1291998/DevSecOps/wiki/images/lab3/14.png)

So you can see all details related to the flagged security group. Let's check if this is attached to any instance. So when you scroll down you see EC2 Network interfaces. So if it is attached to any interface you can see the attached eni id.

![](https://github.com/PrashantKumar1291998/DevSecOps/wiki/images/lab3/15.png)

Also by looking at details it looks like it also has a public IP.

![](https://github.com/PrashantKumar1291998/DevSecOps/wiki/images/lab3/16.png)

So now you should explore other checks as well.

## Solution OS Auditing

**Step1: Execute OS auditing on your server and analyze the report for the same.**

```shell
git clone https://github.com/trimstray/otseca.git
cd otseca/ 
```

Install dependencies

```shell
sudo ./setup.sh install
```

Execute the script

```shell
sudo otseca --ignore-failed --tasks system,network --output /tmp/report
```

![](https://github.com/PrashantKumar1291998/DevSecOps/wiki/images/lab3/18.png)

![](https://github.com/PrashantKumar1291998/DevSecOps/wiki/images/lab3/19.png)

You can see the report on the console and it is saved to /tmp/report as well.

![](https://github.com/PrashantKumar1291998/DevSecOps/wiki/images/lab3/20.png)

## Solution Database Auditing

Chef InSpec is an open-source framework for testing and auditing your applications and infrastructure. Chef InSpec works by comparing the actual state of your system with the desired state that you express in easy-to-read and easy-to-write Chef InSpec code.

**Step1: Install inspec of chef**

```shell
curl https://omnitruck.chef.io/install.sh | sudo bash -s -- -P inspec
```

![](https://github.com/PrashantKumar1291998/DevSecOps/wiki/images/lab3/29.png)

Let's clone the mysql-baseline repository

```shell
git clone https://github.com/opstree-security/mysql-baseline.git
```

Execute chef inspec, To execute chef inspec execute the following command:-

```shell
inspec exec mysql-baseline/ --input=mysqlUser=root mysqlPassword=password host=127.0.0.1 --reporter html2:mysql.html
```

![](https://github.com/PrashantKumar1291998/DevSecOps/wiki/images/lab3/32.png)

Our checks are executed and created an HTML report with the name mysql.html

![](https://github.com/PrashantKumar1291998/DevSecOps/wiki/images/lab3/33.png)

Open the file in any web browser. In browser type absolute the location of the file

like:- /home/opstree/mysql.html

![](https://github.com/PrashantKumar1291998/DevSecOps/wiki/images/lab3/34.png)

We can get how many checks it executed. All statistics

![](https://github.com/PrashantKumar1291998/DevSecOps/wiki/images/lab3/36.png)

It supports another format as well JSON. yaml, documentation, xml

Example

To get the report in yaml Execute

```shell
inspec exec mysql-baseline/ --input=mysqlUser=root mysqlPassword=password host=127.0.0.1 --reporter yaml:mysql.yaml
```

![](https://github.com/PrashantKumar1291998/DevSecOps/wiki/images/lab3/37.png)

![](https://github.com/PrashantKumar1291998/DevSecOps/wiki/images/lab3/38.png)

## Solution NMAP

Execute Nmap from your local system and scan all the open ports for your given servers.
Nmap allows you to scan your network and discover not only everything connected to it but also a wide variety of information about what's connected, what services each host is operating

```shell
sudo apt-get install nmap -y
```

![](https://github.com/PrashantKumar1291998/DevSecOps/wiki/images/lab3/22.png)

Now let's execute Nmap in our local machine

```shell
nmap 192.168.1.73
```
We can specify it to port scan only for specific port ranges.

Like 0-2000

```shell
nmap -p 0-2000 192.168.1.73
```

![](https://github.com/PrashantKumar1291998/DevSecOps/wiki/images/lab3/25.png)